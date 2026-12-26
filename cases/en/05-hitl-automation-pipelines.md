**English** · [Русский](../ru/05-hitl-automation-pipelines.md) · [← Back to Index](../../README.md)

# Case 05 — Compliant Human-in-the-Loop (HITL) Automation Pipelines

**Role:** Automation & Applied AI Systems Engineer  
**Projects Covered:** **889 Lead Aggregator & Studio Mini-CRM** + **Classifieds Price & Deal Radar** *(both private B2B systems)*  
**Stack:** Python 3.12, Playwright (headful Chromium + Xvfb), SQLAlchemy 2.0 (async), SQLite / PostgreSQL (`aiosqlite`, `asyncpg`), `aiogram 3`, `APScheduler`, `httpx`, BeautifulSoup4, `lxml`, Pydantic v2, `structlog`, Docker Compose, `pytest`, `ruff`

---

## 1. Why Pair These Two Systems?

Most freelance "AI automation" scripts break within a week: they spam platforms until accounts get banned, burn LLM tokens where a regex belongs, ignore `robots.txt`, or silently return zero items the moment a website changes one CSS class.

Both of these production B2B pipelines demonstrate the opposite philosophy: **empirical source reconnaissance, deterministic filtering before AI spend, strict compliance, and Human-in-the-Loop execution.**

---

## 2. System A — 889 Lead Aggregator & Telegram Mini-CRM

### Problem & Principle #0 (Human-in-the-Loop by Design)
Manually monitoring multiple freelance marketplaces and Telegram chats for web/bot/automation leads takes hours per day. Yet naive auto-outreach bots fail on four fronts:
1. **Account ban risk** (violating platform/Telegram ToS kills the exact channel you need).
2. **Terrible conversion** (generic bot spam loses to a fast, tailored human proposal).
3. **Reputation damage** in tight-knit B2B communities.
4. **Read ≠ Write asymmetry:** passive ingestion operates well within platform limits; automated outbound messaging does not.

**Principle #0:** *Automation discovers, normalizes, deduplicates, scores, and drafts. A human always reviews, edits, and sends.*

```mermaid
flowchart LR
    S1["Marketplace RSS<br/>(FL.ru)"] --> Reg["Connector Registry<br/>(Per-Source Adapter)"]
    S2["Embedded JSON<br/>(Kwork window.stateData)"] --> Reg
    Reg --> Norm["Unified Lead Model<br/>(Budget Parser + HTML Clean)"]
    Norm --> Dedup["DB-Level Dedup<br/>(UNIQUE dedup_hash)"]
    Dedup --> Score["Deterministic Scorer<br/>(Word-Boundary RU/EN Keys + Floor)"]
    Score --> Bot["889 Telegram Mini-CRM<br/>(aiogram 3 + APScheduler)"]
    Bot --> Human["Human Decision<br/>(Draft · Open · Take · Hide)"]
```

### Engineering Highlights
* **Live endpoint audit before coding:** Tested major Russian/global freelance platforms first — discovered closed feeds (Habr Freelance), deprecated RSS (Upwork/Weblancer), and Cloudflare walls, pivoting directly to live login-free sources (`FL.ru` RSS + `Kwork` embedded `window.stateData` project feed).
* **Deterministic precision before LLM cost:** Word-boundary regex matching (preventing false positives like Russian *"работа"* matching *"бот"*), bilingual keyword/stop-word scoring tuned for high recall in `config.py` (editable without code changes), and zero-cost template response drafts (`draft.py`) — deferring paid AI drafts to an optional on-click phase.
* **Integrated Mini-CRM:** Shared core between the CLI/scheduler pipeline and an `aiogram 3` studio bot handling both inbound client requests and outbound lead triage (`[Draft | Open | In Progress | Hide]`). Covered by **12 offline integration tests** on saved real-world fixtures.

---

## 3. System B — Classifieds Price & Deal Radar

### Problem & Controlled Empirical Recon (`E0-REPORT.md`)
A regional used-electronics reseller needed fast alerts on underpriced used iPhones while filtering out ~70% reseller/store listings, Android devices, replicas, iCloud-locked units, and scam posts.

Instead of guessing anti-bot behavior, I ran a **controlled A/B/C experiment** from the same IP against the same URL:

| Client Mode | HTTP Status | Observed Outcome |
|---|---:|---|
| `curl` (browser User-Agent) | **429** | Instant block + CAPTCHA |
| Headless Chromium | **429** | Instant block + CAPTCHA |
| **Headful Chromium (real window)** | **200** | **50 cards/page**, zero blocks across 4-page series (199 unique items, ~40s pass) |

**Root-cause diagnosis:** Blocking was triggered by TLS/headless fingerprints — not IP reputation or request rate.

### `robots.txt`-Compliant Two-Tier Architecture
Inspecting `robots.txt` showed parameterized sorting/price URLs (`s=`, `pmin=`, `pmax=`, `/api/`) were disallowed while the default category listing was permitted.
* **Tier 1 (Category Sweep):** Fetches only allowed default category pages via headful Playwright (4–6 pages, ~50 cards/page). All price, model, memory, reseller, and scam filtering runs **locally on our side**.
* **Tier 2 (Detail Fetch):** Opens individual listings *only* for shortlisted deals (5–20/day).
* **Result:** Cut daily source load from **700–900 requests/day** in the original spec down to **~25–60 requests/day**, while isolating scraping behind a clean `SourceAdapter` interface (allowing Telegram/VK channels to plug in for real-time drops).

### Anti-Scam Rules, Testing & Honest Client Engineering
* **Rule-based enrichment (`enrich.py` + `geo.py`):** Filters ~70% store/reseller noise, detects **Cyrillic/Latin homoglyph spoofing** (scammers mixing Cyrillic characters inside *"iPhone"* to evade platform filters) and half-market price anomalies, and tags distance zones (`near` / `mid` / `far`).
* **Layout-drift protection:** HTML fixture tests (`test_parser.py`, `test_enrich.py`, `test_geo_scam.py`) catch markup changes in CI instead of failing silently with empty digests.
* **Transparent trade-off memo (`CLIENT-OPTIONS.md`):** Documented two concrete paths for the client without upselling — the **compliant 2–3 min headful browser path** (zero recurring proxy/cookie spend, self-owned) vs a **30–60 sec mobile-API proxy/cookie path** (2× maintenance cost, third-party cookie vendor dependency, continuous ban/rotation churn) — letting the client make an informed TCO decision.
