**English** · [Русский](../ru/03-rack-product-lifecycle.md) · [← Back to Index](../../README.md)

# Case 03 — RACK: Product-First Local-First Telegram Mini App & Live Retention Pivot

**Role:** AI Product Builder & Fullstack Engineer  
**Status:** Phases 0–4 shipped & live in production; post-launch retention audit completed and implemented  
**Stack:** React 18, TypeScript, Vite, Zustand, **Dexie (IndexedDB local-first)**, FastAPI, SQLAlchemy 2.0 (async), PostgreSQL 16, Alembic, `aiogram 3`, `APScheduler`, `rapidfuzz`, `pypdf`, Docker Compose, Nginx, Tailscale Funnel, `pytest-asyncio`, `vitest`

---

## 1. Market Research → Product Thesis

Before writing a line of code, I conducted a structured competitor audit (`01-market-analysis.md`) separating the fitness tracker market into **5 distinct archetypes**:
1. *Pure Loggers* (Strong, FitNotes) — fast input, stagnating growth.
2. *Social Loggers* (Hevy, 15M+ users) — winning by adding adaptive programming on top of social retention.
3. *Program Marketplaces* (Boostcamp, TrainHeroic).
4. *Algorithmic Coaches* (Alpha Progression, Fitbod).
5. *Methodology Frameworks* (RP Hypertrophy, Juggernaut AI).

**Real user pain uncovered in discovery:** *"I already have great training programs, but they live in scattered Excel / Google Sheets files — nobody wants to pinch-zoom a spreadsheet next to a barbell."*

**Core product decision:** Make the **Program** — not a blank workout log — the first-class entity. The app opens directly to the user's program library, imports existing spreadsheets/Google Sheets, runs an explainable weight-recommendation engine during sessions, and reuses the exact same `owner → assignee` model for future coach-to-athlete workflows.

---

## 2. Data Model & Offline-First Architecture

Auditing **13 real training spreadsheets** revealed that **10 of 13** used qualitative intensity (*"heavy / medium / light"*) rather than `%1RM` or `RPE`. Hardcoding a single progression format would have broken real programs.

**Solution — 7-Type Polymorphic JSONB Set Target:**
```jsonc
{"type": "intensity_label", "value": "heavy"}              // primary real-world format
{"type": "percent_1rm",     "percent": 80}                 // auto-calculated from 1RM
{"type": "rpe",             "value": 8}
{"type": "rir",             "value": 2}
{"type": "progression",     "rule": "double", "step_kg": 2.5}
{"type": "absolute",        "weight_kg": 100}
{"type": "free"}
```

```mermaid
flowchart LR
    subgraph Client["Telegram Mini App (Gym-Floor Local-First)"]
        UI["Custom Numpad · Rest Timer<br/>Plate & Warm-up Calculators"]
        Dexie[("Dexie IndexedDB<br/>Local State + Mutation Queue")]
        Store["Zustand Store"]
    end

    subgraph Edge["Docker Compose Infrastructure"]
        TS["Tailscale Funnel Container<br/>(Userspace HTTPS · Docker DNS)"]
        NG["Nginx Reverse Proxy"]
        API["FastAPI + Async SQLAlchemy<br/>(HMAC initData Auth)"]
        Bot["aiogram 3 + APScheduler<br/>(Reminders · Shareable Cards)"]
        DB[("PostgreSQL 16 + Alembic")]
    end

    UI <--> Store
    Store <-->|"Instant 0ms set logging"| Dexie
    Dexie -->|"Background sync when signal returns"| TS
    TS --> NG --> API <--> DB
    Bot <--> DB
```

**Engineering highlights:**
* **Gym-floor reliability:** Basements and gyms have terrible reception. Logging a set writes immediately to **Dexie (IndexedDB)** via a mutation queue and syncs asynchronously — zero lost reps.
* **Import & cycle engine:** Imports from `.xlsx`, `.pdf`, raw text, Google Sheets, and Telegram bot messages, fuzzy-matching against a **248-exercise bank** (`rapidfuzz`) + a 3-preset strength cycle generator.
* **Containerized HTTPS tunneling:** Solved Telegram Mini App's strict HTTPS requirement and local host DNS quirks by running a userspace Tailscale Funnel container inside Docker Compose so it routes via internal Docker DNS (`http://nginx:80`).

---

## 3. Brutally Honest Post-Launch Audit (`20-review.md` → `21-retention-plan.md`)

After shipping Phases 1–4 (workouts, PR celebrations, muscle radar charts, stagnation detection, calendar, friends, coach mode, light/dark themes), I audited aggregate production database metrics instead of assuming success:

| Live Production Metric (Aggregates Only) | Value | Diagnosis |
|---|---:|---|
| Users who opened the bot | 15 | Initial friend wave |
| Users who created/received ≥1 program | 9 | **6 users hit an empty state & bounced** |
| Users who "completed" ≥1 workout | 5 | Looks decent on the surface... |
| **Users who actually logged ≥1 set** | **2** | **Severe activation cliff** |
| Regular users | 1 *(15 workouts, median 22 sets / 51 min)* | Solved the original user's pain, failed new users |
| **Empty "completed" workouts in DB** | **20 of 36** | **Data integrity bug** polluting history, coach cards ("0 kg"), and calendar streaks |

**Root cause:** The product was built around *"bring your own spreadsheet"* — friends didn't have spreadsheets, landed on an empty library, tapped around, created empty sessions, and left.

### Immediate Retention Pivot (Shipped in One Pass)
1. **Hard domain invariant:** *"A workout with zero logged sets cannot exist."* `POST /sessions/{id}/finish` on an empty session deletes it (`204`), unlinks the calendar day, and suppresses coach/friend notifications. Existing 20 empty rows cleaned via an explicit post-backup ops command (never silently inside a schema migration).
2. **Zero-friction cold start:** Built a **7-template ready-made program gallery** (`beginner`, `fullbody`, `upper-lower`, `ppl`, `strength`, `home`, `bodyweight`) using qualitative intensity labels (no 1RM math required) + optional one-click calendar scheduling.
3. **3-question first-run onboarding:** Detects zero programs/workouts, asks *where you train* (gym / dumbbells / bodyweight), and lands a new user in a live ready-to-run program in under 60 seconds.
4. **Native-feel polish:** Re-tapping an active tab pops overlay screens and scrolls to top; unified dark-theme `#101216` bot summary cards.

---

## 4. Key Takeaways

* **Building fast with AI only matters if you verify real adoption.** Writing `20-review.md` on live production data saved weeks of building Phase-5 monetization features for a broken activation funnel.
* **Domain modeling prevents rewrites:** Investing upfront in polymorphic JSONB targets and owner/assignee separation allowed Phases 2–4 (recommendations, coach mode, templates) to plug in without schema rewrites.
