**English** · [Русский](./README.ru.md)

# Engineering & Product Case Studies

Public architecture breakdowns, sanitized ADRs, empirical benchmarks, and post-launch product audits from private production and client repositories by **Mikhail Makarov ([`@trillnb`](https://github.com/trillnb))**.

> **Why this repo exists:** Commercial and personal systems often cannot have their full source code open-sourced due to client boundaries, operational configs, or private business data. This repository documents the **real architecture, trade-offs, disproven hypotheses, verification gates, and measurable outcomes** behind each build — without exposing proprietary code, credentials, or personal data.

---

## Case Studies Index

| # | Case Study | Category | Core Systems & Outcomes | Read |
|---|---|---|---|---|
| **01** | **RU Market AI** | Applied AI · Agent Harness · Voice | Deterministic Python + real-time **Gemini Live** voice + 6-role **xAI Grok** DAG (`4 readers → skeptic → chief`); snapshot-pinned tools + render ACK + bounded read-recovery; PostgreSQL `pgqueuer` budget-reserved jobs; **246 pytest + 11 JS + 48 Playwright E2E** green in CI | [Read Case 01 →](./cases/en/01-ru-market-ai-harness.md) |
| **02** | **Dictor** | Local AI · macOS Systems | 100% local Russian/English voice dictation on **8 GB M1** (`whisper.cpp` + Metal); Phase-0 benchmarks disproved **6 of 10 assumptions**; silence-cut 8s streaming chunks cut 33s latency from **9.2s → ~3s**; native AX API + codesigned TCC survival; **296 autotests** | [Read Case 02 →](./cases/en/02-dictor-local-voice-ai.md) |
| **03** | **RACK** | AI Product Builder · Local-First | Program-centric Telegram Mini App built from 5-archetype competitor study → 7-type polymorphic JSONB target model → **Dexie local-first** React/TS + FastAPI/PostgreSQL; live DB audit caught **15→2** activation cliff & 20/36 empty sessions → retention pivot | [Read Case 03 →](./cases/en/03-rack-product-lifecycle.md) |
| **04** | **One-of-One Vintage Commerce** | Fullstack · Multi-Channel Ops | Unified **Telegram Mini App + Web** e-commerce platform (`initData` + cookie sessions, multi-tenant, 4-tier RBAC, `SELECT FOR UPDATE` inventory lock); LQIP + WebP persistent cache; **69 tests**; full SMB & white-label SaaS unit economics | [Read Case 04 →](./cases/en/04-vintage-commerce-platform.md) |
| **05** | **HITL Automation Pipelines** | B2B Automation · Reliability | **889 Lead Aggregator** + **Classifieds Price Radar**: Principle #0 Human-in-the-Loop (zero spam), controlled anti-bot A/B/C testing, `robots.txt`-compliant two-tier scraping (**700–900 → 25–60 req/day**), HTML fixture tests, transparent TCO trade-offs | [Read Case 05 →](./cases/en/05-hitl-automation-pipelines.md) |

*Also public as full source code:* **[`trillnb/entropy`](https://github.com/trillnb/entropy)** — autonomous prediction-market & crypto research agent built around a two-layer **Claude (Anthropic)** analytical engine.

---

## Recurring Engineering Patterns Across These Builds

1. **Empirical Phase-0 Gates (`E0-REPORT` / `PHASE0_ACCEPTANCE`):** Before committing to an architecture, I test the riskiest external assumptions on real hardware and real APIs — and explicitly document negative results (blocked replay on incomplete corporate-action ledgers in *RU Market AI*; disproven `medium`-vs-`turbo` speed in *Dictor*; dead RSS endpoints in *889*; headless-vs-headful A/B/C proof in *Price Radar*).
2. **Deterministic Boundaries Around Probabilistic AI:** LLMs never compute financial sizing (`Decimal` + tick/lot rounding), never mutate external accounts without human sign-off (HITL), and never silently fabricate missing data (`insufficient_data`, `stale`, `ambiguous_sl_tp`).
3. **Production-Grade Verification:** Real PostgreSQL integration suites, browser E2E across desktop and mobile viewports, offline HTML fixture tests to detect third-party markup drift, and automated backup-restore checks.
4. **Honest Post-Launch Audits:** Treating launch as step one — auditing live usage aggregates (like *RACK*'s onboarding cliff) and shipping targeted fixes instead of piling on unused features.
