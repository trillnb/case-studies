**English** · [Русский](../ru/04-vintage-commerce-platform.md) · [← Back to Index](../../README.md)

# Case 04 — One-of-One Vintage Retail Platform: Dual-Channel TMA + Web Commerce

**Role:** Fullstack Architect & Product Builder  
**Status:** Production-ready pilot (TMA + Web storefront + Bot + Ops + Business Model); **69 passing tests**  
**Stack:** FastAPI, SQLAlchemy 2.0 (async), PostgreSQL 16, Alembic, Pydantic v2, `aiogram 3`, `APScheduler`, `slowapi`, `python-jose`, Pillow, React 18, TypeScript, Vite, Zustand, `@telegram-apps/sdk-react`, Docker Compose, Nginx, TLS/Certbot

---

## 1. Business Context & Core Domain Constraint

Physical vintage and curated secondhand stores operate under a strict inventory constraint: **every single item is 1-of-1 (quantity = 1)**. In typical Telegram channel sales, two shoppers message a manager about the same jacket, or a shopper travels across town only to find the item sold an hour earlier.

**Product goal:** Build an omnichannel Click & Collect platform — **Telegram Mini App + browser website sharing one backend and one PostgreSQL database** — providing real-time stock truth, deposit-backed holds, shift management for store staff, and owner funnel analytics.

---

## 2. Architecture, Concurrency & Media Pipeline

```mermaid
flowchart TB
    subgraph Channels["Dual Frontend on One Codebase"]
        TMA["Telegram Mini App<br/>(HMAC initData Auth)"]
        Web["Browser Storefront<br/>(HttpOnly Cookie Session)"]
        Bot["aiogram 3 Bot<br/>(Staff Commands · Webhook/Polling)"]
    end

    subgraph Core["Docker Compose Stack"]
        NG["Nginx (TLS / SPA / Proxy)"]
        API["FastAPI Async Core<br/>(4-Tier RBAC · Multi-Tenant · slowapi)"]
        IMG["Persistent Media Pipeline<br/>(LQIP <=24px · WebP 480px & 1080px)"]
        SCHED["APScheduler<br/>(6 Operational Jobs)"]
        DB[("PostgreSQL 16<br/>SELECT FOR UPDATE Stock Locks")]
        BK["Backup Container<br/>(pg_dump -> gzip -> Off-Site TG)"]
    end

    TMA --> NG
    Web --> NG
    NG --> API
    Bot <--> API
    API <--> DB
    API <--> IMG
    API -.-> SCHED
    BK --> DB
```

### 2.1 Concurrency-Safe 1-of-1 Reservation State Machine
To prevent double-booking on single-unit inventory, order creation acquires a PostgreSQL row lock (`SELECT FOR UPDATE`) inside an atomic transaction.

```mermaid
stateDiagram-v2
    [*] --> AVAILABLE
    AVAILABLE --> ON_HOLD: Reserve (24h free / 7d 5% deposit / 30d 10% deposit)
    AVAILABLE --> SOLD: Direct online purchase
    ON_HOLD --> SOLD: Manager handoff (deposit credited)
    ON_HOLD --> AVAILABLE: Cancelled or TTL expired (deposit burned)
```

* **4-tier inherited RBAC (`client < manager < owner < admin`)** stored in DB, including an admin *"View As"* impersonation toggle to audit UI per role.
* **Multi-tenant schema (`tenant_id`)** and idempotent catalog seeding designed from day one so the pilot can convert into a white-label engine.

### 2.2 Seamless Mobile Image Performance
Loading raw full-resolution Telegram photos in a scrolling catalog kills mobile UX. Built a **4-layer media pipeline**:
1. **Inline LQIP (≤24px blur data-URI)** shipped directly inside catalog JSON → instant zero-jank placeholders.
2. **Server-side WebP variants** (`thumb` 480px for cards, `md` 1080px for zoom carousel) stored on a persistent Docker volume (`raw/thumb/lqip`) that survives restarts.
3. **Two-pass background warm-up** on startup + immediate warm-up upon manager item upload.
4. **Client-side dual cache** (in-memory blob cache + browser Cache Storage API) with progressive `thumb → md` carousel preloading and infinite-scroll virtualization.

### 2.3 Operations, Automation & Reliability
* **6 APScheduler jobs:** reservation expiry (every 5m), customer expiry reminders (2h/24h before TTL), automatic shift closing + owner daily digest (23:59), monthly analytics summary (1st of month: AOV, hold→sale conversion, stale >60d inventory, view→like→hold→buy funnel), startup thumbnail warm-up, and a 2-minute DB/disk health watchdog alerting via Telegram.
* **Production hygiene (`PROD-LAUNCH.md`):** Automated `alembic upgrade head` in container entrypoint, `gen-secrets.sh`, `preflight.sh` (blocks boot if demo placeholders remain in `.env`), env-toggled webhook/TLS switch with zero code edits, and **verified off-site backup/restore** (caught and fixed a silent empty-dump bug caused by missing `PGPASSWORD` in `pg_dump`).
* **Testing:** **69 passing tests**, including real-PostgreSQL integration suites with an explicit fixture safety guard refusing to run unless the database name contains `test`.

---

## 3. Product & Business Modeling (`BUSINESS-MODEL.md`)

Alongside engineering, I documented the commercial unit economics for SMB retail pilots vs white-label SaaS:
* **Infra cost:** ~1,000–2,500 RUB/month (2–4 GB VPS + domain + object backups + zero-cost Telegram API) — proving infrastructure is negligible compared to engineering & support time.
* **Pricing & scope boundary:** Explicitly separated fixed monthly SLA retainer (uptime & bug fixes) from scoped hourly feature development to avoid the classic SMB support-creep trap.
* **White-label scaling fork:** Evaluated single-stack-per-client (faster start via deployment scripts) vs multi-tenant SaaS (near-100% infra margin, higher operational complexity), noting the hard Telegram constraint that every store requires its own branded bot token.
