**English** · [Русский](../ru/01-ru-market-ai-harness.md) · [← Back to Index](../../README.md)

# Case 01 — RU Market AI: Real-Time Voice & Multi-Agent Financial Harness

**Role:** Applied AI / Agent Harness Engineer & Product Builder  
**Status:** Phases 0–2 live on private HTTPS/PWA staging; Phase 3 research engine & 6-role multi-agent code complete (external xAI integration acceptance pending)  
**Stack:** Python 3.12, FastAPI, Pydantic v2, PostgreSQL 17 (`pgqueuer`, `psycopg`), Google Gemini Live API (`google-genai`, WSS), xAI Grok Responses API, T-Invest Read-Only REST API, Vite/JS PWA, Playwright E2E, `pytest-asyncio`, `ruff`, GitHub Actions CI

---

## 1. Problem & Core Constraint

Active equity traders juggling desktop and mobile workflows need three tightly coupled loops: **idea screening**, **single-instrument deep dive**, and **portfolio/risk review** — ideally via natural voice dialogue without giving up dense tabular verification or clicking controls.

The fatal failure mode of naive "AI trading assistants" is letting an LLM compute position sizes, infer stale prices, silently switch tickers, or fabricate certainty when market data is incomplete.

**Design invariant:** *Deterministic Python computes every number, indicator, and risk gate; AI models only interpret and explain immutable, SHA256-verified, fact-ID-tagged artifacts. Zero trade execution endpoints exist anywhere in the codebase (strict read-only allowlist).*

---

## 2. System Architecture & Harness Design

```mermaid
flowchart TB
    subgraph Client["Desktop & Mobile PWA (Dark/Light Dense Terminal)"]
        UI["Charts (9 native intervals)<br/>Watchlist · Risk Form · Journal"]
        Audio["Mic Stream & Playback Queue<br/>(30s cap · interrupt epoch)"]
    end

    subgraph Harness["FastAPI Agent Harness & Deterministic Core"]
        Auth["HttpOnly Cookie + One-Time WSS Ticket"]
        Market["Read-Only Market Adapter<br/>(8 allowlisted REST methods · Decimal)"]
        Strat["Deterministic Python Engine<br/>(Pullback D1 0.2 · Decimal Risk Sizing)"]
        Voice["Voice Session Controller<br/>(Snapshot Pin · Render ACK · Read-Recovery)"]
        Jobs["Durable Job Runner<br/>(pgqueuer · lease/heartbeat · budget reserve)"]
    end

    subgraph Models["External AI Providers (Read-Only Interpretation)"]
        Gemini["Gemini Live API (WSS)<br/>Real-Time Voice Dialogue"]
        Grok["xAI Grok Responses API<br/>4 Readers -> Skeptic -> Chief"]
    end

    DB[("PostgreSQL 17<br/>Immutable Snapshots · Ideas CAS · Journal")]

    UI -->|"HTTP + snapshot_id"| Harness
    Audio <-->|"WSS (loopback + Tailscale Funnel)"| Voice
    Voice <-->|"Facts + Metadata only (no raw candle arrays)"| Gemini
    Voice -->|"Render ACK required before tool response"| UI
    Market -->|"Validated Decimal + SHA256"| DB
    Strat --> DB
    Jobs -->|"1. Reserve budget -> 2. Call -> 3. Atomic commit"| Grok
    Jobs --> DB
```

---

## 3. Key Agent Harness & Reliability Patterns

### 3.1 Snapshot-Pinned Voice Protocol & Render ACK (ADR 0004–0007)
Instead of letting a live voice model query arbitrary instruments or hallucinate chart state:
* **Server-side pinning:** Every voice session binds to the exact `(ticker, interval, snapshot_id)` active on screen. Tool schemas do **not** expose ticker-switching arguments; any mismatched `snapshot_id` returns `HTTP 409`.
* **UI Render ACK gate:** When the model calls a tool, the backend returns the shared artifact to the client first and waits for a matching `render ACK` before feeding the tool response back to Gemini Live — guaranteeing UI and voice never diverge.
* **Interruption & staleness guards:** User barge-in flushes the 30-second audio playback queue and increments an `epoch` counter so late audio frames are dropped cleanly. Switching instruments aborts in-flight fetches, terminates the active voice session, and clears ephemeral turn context.
* **Bounded read-recovery:** If the user asks an explicit factual question and the voice model skips calling the read tool, the harness triggers a deterministic bounded read-recovery pass rather than allowing an ungrounded answer.
* **Hard session caps:** Single active session, max 60s duration, max 8 tool calls, max 10 text turns, 2,048 output tokens, zero paid fallback.

### 3.2 Multi-Agent Research DAG with Crash-Safe Billing (ADR 0009)
Rather than pulling in a heavy generic agent framework or Redis/Celery, Phase 3 runs directly on PostgreSQL + `pgqueuer`:
* **6-role research graph:** `4 specialized readers → 1 skeptic → 1 chief synthesizer` (`concurrency = 2`), sharing a single immutable input bundle with verifiable `fact_id` references.
* **No fake consensus:** If sentiment/expectations lack sample coverage, the agent must emit `insufficient_data` rather than inventing a narrative. ADR 0009 explicitly documents that *structural JSON validity is not proof of semantic truth*, and *blind bundles do not erase pretrained LLM lookahead bias*.
* **Crash-safe budget reservation:** Durable SQL jobs use short transactions with lease/heartbeat; external HTTP runs *outside* SQL transactions. Each step **reserves budget first → calls provider → persists artifact atomically**. If the process dies between billing and persistence, the unknown step requires explicit operator resolution — preventing silent double-spend retries.

### 3.3 Deterministic Finance, Strict Gates & Immutable Lifecycle (ADR 0002, 0005, 0008)
* **Strict read-only broker boundary:** Only 8 read-only REST endpoints (`GetAccounts`, `GetPortfolio`, `GetPositions`, `ShareBy`, `TradingSchedules`, `GetDividends`, `GetCandles`, `GetLastPrices`, plus `GetOrders`/`GetStopOrders` in Phase 2). Zero order placement/modification methods.
* **All money in `Decimal`:** Exact `units/nano` conversion, tick-up entry / tick-down stop rounding, lot-multiple binary search sizing accounting for two-way commissions, minimum fee, slippage, liquidity cap, concentration, and stress. Missing policy values return `policy_not_set` and keep `actionable_lots = null`.
* **Honest data quality gates:** During Phase 0, an empirical audit found incomplete historical corporate-action ledgers. Rather than faking backtest returns, the system **hard-blocked real-market replay** (`insufficient_data` even when `numerical_match = true`) behind an explicit operator-attested data gate.
* **Immutable idea journal:** Ideas transition `watching → paper_active → paper_closed | cancelled` via compare-and-swap (CAS) version checks, deduplicated by `(instrument_uid, spec_hash, signal_bar)`. Intrabar SL+TP collisions are marked `ambiguous_sl_tp` instead of guessed.

---

## 4. Verification & Empirical Gates

| Verification Layer | Measured Result |
|---|---|
| **Backend & Real-DB Integration** | **246 `pytest` tests** against live PostgreSQL 17 (including queue leases, CAS concurrency, all 9 native candle intervals, and idempotent `request_id` hash checks) |
| **Frontend & Browser E2E** | **11 JS unit tests** + **48 desktop & mobile Playwright E2E tests** + `ruff` + Vite build passing in GitHub Actions CI |
| **Live Voice Transport Gate** | 20 Russian domain/jargon phrases piped via TTS → fake-mic Chromium → HTTPS → Gemini Live API: **20/20 transport pass** (initial run exposed playback-queue overflow & auth-limit exhaustion — fixed and logged transparently with historical failure records retained) |
| **Native Interval Live Probe** | Verified all 9 broker intervals (`1m`–`1mo`) on real MOEX data (e.g., 3,099 `M1` bars down to 109 `MN1` bars), catching an undocumented live-API `400` when combining `limit` + `candleSourceType` |

---

## 5. Key Takeaways

1. **Harness design beats prompt engineering:** Most production reliability came from snapshot pinning, render ACKs, idempotency keys, CAS state transitions, and explicit `stale` / `insufficient_data` contracts — not prompt phrasing.
2. **Negative Phase-0 results are wins:** Catching incomplete corporate-action data and API schema discrepancies in Phase 0 prevented building misleading backtest metrics on top of bad assumptions.
