**English** · [Русский](../ru/02-dictor-local-voice-ai.md) · [← Back to Index](../../README.md)

# Case 02 — Dictor: Privacy-First Local macOS Voice AI on 8 GB M1

**Role:** Systems & Local AI Engineer  
**Status:** MVP complete (Blocks B0–B9) + post-MVP voice edit commands (B10) & streaming architecture (B11)  
**Stack:** Python 3.12, `whisper.cpp` (v1.9.2, Metal GPU), `sounddevice`, `httpx`, Pydantic v2, SQLite, macOS Native APIs (`pyobjc` — `Quartz` / `CGEventTap`, `Cocoa`, `ApplicationServices` / `AX API`), `rumps`, `py2app`, `codesign`, `pytest`

---

## 1. Problem & Hardware Constraints

Most modern dictation tools (Aqua Voice, Wispr Flow) stream every spoken word to cloud APIs and charge subscriptions, while open-source local wrappers fail badly on **Russian-English technical code-switching** (e.g., *"задеплоить backend на FastAPI и написать интеграционный тест на PostgreSQL"*).

**Hard constraints:**
* **100% local & offline:** zero network calls, zero paid APIs — audio never leaves the machine.
* **Target hardware:** base **MacBook Air M1, 8 GB RAM** where macOS + browser + IDE already leave only **1.5–2.5 GB** free (measured swap during benchmarks: **6.7 / 8.2 GB**).
* **Bilingual technical accuracy:** Russian speech mixed with English software terms, plus per-app formatting profiles (IDE ≠ messenger ≠ browser).

---

## 2. Phase-0 ("E0") Empirical Recon: 6 of 10 Assumptions Disproven

Before writing application code, I ran structured benchmarks on the target 8 GB M1 (`E0-REPORT.md`). **Six out of ten initial technical assumptions turned out to be wrong:**

| Hypothesis in Initial Spec | Measured Reality on M1 (8 GB) | Architectural Impact |
|---|---|---|
| `medium` is ~33% faster than `large-v3-turbo` | **Disproven:** `turbo q5_0` was faster (**2449 ms** vs **2874 ms**) and used less RAM (**628–683 MB** vs **823 MB**) | Dropped `medium` & `small` completely (`turbo` has 4 decoder layers vs 24 in `medium`) |
| Whisper outputs English tech terms in Cyrillic | **Disproven:** `large-v3-turbo` natively Latinizes tech terms when primed with `initial_prompt` | Simplified post-processing; dual-use dictionary (`initial_prompt` + regex cleanup) |
| `whisper-server` RSS will be 1.1–1.3 GB | **2× better:** actual RSS **628–683 MB**; cold start **764–889 ms** | Viable as isolated child process with idle unload |
| Separate Python Silero VAD is required | **Disproven:** VAD is built directly into `whisper-server` | Eliminated Python VAD dependency & latency |
| `threads = 4` tuning matters significantly | **Disproven:** 2 / 4 / 8 threads fell within measurement noise | Stopped tuning CPU thread count; focused on GPU encoder window |
| `POST /v1/audio/transcriptions` works out of the box | **Disproven:** server only exposed `/inference` without extra flag | Adapted HTTP client contract immediately |

### Discovery #1: `audio_ctx` Speedup & Non-Monotonic Collapse
Whisper always encodes a 30-second window (75–80% of runtime) even for a 5-second phrase. Shrinking `audio_ctx` yielded a **2–3.5× speedup** — but testing revealed **non-monotonic off-distribution collapse**:
* `ac=1500`: 5,137 ms (reference text)
* `ac=768`: **2,449 ms** (8/8 identical to reference)
* `ac=640`: 1,911 ms (tech terms degraded back into Cyrillic)
* `ac=512`: 1,831 ms (**hallucination loop — phrase repeated 5×**)

This produced a safety-margined formula (`1.4×` buffer): `audio_ctx = max(256, ceil(len_s / 30 * 1500 * 1.4 / 64) * 64)`, reaching **1,205 ms p50** on 6-second phrases and **976 ms** on 4.6-second phrases.

### Discovery #2: Production `flash_attn` Bug → Streaming Architecture (B11)
In live usage, 33-second dictations still waited **9.0–9.2 seconds** after key release. Profiling exposed a subtle bug between `whisper-cli` (used in E0) and `whisper-server` (used in production): **with `flash_attn=1`, the Metal encoder graph allocates once at model load, silently ignoring per-request HTTP `audio_ctx` overrides!**

**Solution — Fixed-Chunk Silence-Cut Streaming:**
```mermaid
sequenceDiagram
    participant Mic as Audio Capture (B1)
    participant Cut as Silence Splitter (RMS ±1.5s)
    participant ASR as whisper-server (-ac 640 fixed)
    participant Stitch as Word-Overlap Stitcher
    participant OS as macOS Injection (AX / Cmd+V)

    Note over Mic,ASR: Chunks 1..3 transcribe in parallel while user is still speaking
    Mic->>Cut: Stream PCM frames
    Cut->>ASR: Chunk 1 (8s, 0.4s overlap)
    Cut->>ASR: Chunk 2 (8s, 0.4s overlap)
    Cut->>ASR: Chunk 3 (8s, 0.4s overlap)
    Note over Mic: User releases Right Option hotkey
    Cut->>ASR: Chunk 4 (tail only)
    ASR-->>Stitch: Partial transcripts
    Stitch->>OS: Dedup up to 8-word boundary -> rules -> inject (~3s wait)
```

* Because chunk length is fixed (8s → `-ac 640` passed at server startup), `whisper-server` actually shrinks the Metal graph.
* Total GPU time rises slightly (12s vs 9s on 33s speech), **but 3 of 4 chunks complete while the user is still speaking**, cutting perceived wait after key release from **9.2s → ~3s**.
* Short phrases (<8s) bypass streaming to avoid overhead.

---

## 3. macOS Systems Engineering Craft

Building a reliable macOS resident app in Python exposed three real OS-level traps solved cleanly in the codebase:
1. **Two-tier text injection (B6):** Prefers native **Accessibility API** (`kAXSelectedText` after checking `AXUIElementIsAttributeSettable` to filter false-positive fields — **67%** of live insertions, ~12 ms p50, zero clipboard pollution) with automatic **clipboard + synthetic `⌘V` fallback** (restoring previous clipboard contents — **33%**, used for Electron apps like Cursor/Slack/Discord and terminals).
2. **Real codesigning for TCC survival:** Ad-hoc signatures change `cdhash` on every rebuild, causing macOS to silently revoke `Input Monitoring` (`CGEventTap`) and `Accessibility` permissions. `make build` signs the `.app` bundle with a persistent local signing identity so TCC permissions survive rebuilds.
3. **Atomic binary installation (`cp → mv`) on Apple Silicon:** macOS caches code signatures per **inode**. Overwriting `whisper-server` in place with `cp` corrupted the kernel's inode signature cache and triggered silent `SIGKILL (-9)` on `exec`. Installing via temporary file + atomic `mv` creates a fresh inode and eliminated the crash completely.

---

## 4. Telemetry & Verification

* **296 passing autotests** (`tests/`: ASR, audio worker, hotkey, AX injection, state machine, supervisor, streaming stitcher, voice edit commands, packaging, wake/sleep recovery).
* **Built-in SQLite observability (`history.db`):** Logs both `raw_text` and `final_text` alongside per-stage latency (`dictor stats` computes p50/p95/max for ASR, rule post-processing, and injection + AX vs clipboard ratio) — creating an empirical dataset to decide whether local LLM post-processing is even worth adding later.
* **Measured live stage latencies (6s typical phrase):** ASR **1,205 ms p50** / 2,250 ms p95 · Rules **0 ms** · Injection **12 ms p50** / 48 ms p95.
