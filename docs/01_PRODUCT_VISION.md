# 01 — Product Vision

## 1. Executive Summary

**Kernel Panic** is a browser-based, real-time **OS Scheduler & Systems Simulator** disguised as a crisp, high-tension strategy game.

Instead of reading dry textbook diagrams of CPU queues, context switches, and Out-of-Memory killers, the player **becomes** the operating system kernel scheduler managing a 4-core production server (`1024 MB RAM`). When a 60–90 second shift finishes (or crashes with a Kernel Panic), a single click replays the **exact same deterministic workload** through four classic OS scheduling algorithms — **FIFO**, **SJF**, **Round-Robin**, and **Priority + Aging** — producing a transparent, side-by-side systems engineering benchmark.

---

## 2. The Problem It Solves

1. **Textbook OS concepts feel abstract:** Students and junior engineers memorize "convoy effect," "context-switch thrashing," "starvation," "DVFS thermal throttling," and "OOM killer" without ever *feeling* the trade-offs under load.
2. **Most 48-hour intern projects look like tutorials:** CRUD apps, clones, and static dashboards rarely stand out to startup founders and senior engineers.
3. **Demos fail when setup is fragile:** Multi-container cloud demos break on conference Wi-Fi or take 5 minutes to explain. Kernel Panic opens in 1 second in any browser, teaches itself in 10 seconds, and invites mentors to play immediately.

---

## 3. Product Pillars

| Pillar | What It Means in Practice |
| :--- | :--- |
| **Real Systems First** | Every mechanic maps 1:1 to a real Linux/OS concept: process control blocks (PCBs), ready/blocked states, context-switch overhead, thermal throttling, bounded warm-cache growth vs. unbounded RSS leaks, and OOM grace windows — with explicit documentation of every intentional simplification. |
| **Playable in 10 Seconds** | Click a task, click a core (or drag it). No multi-page tutorial wall. Clear visual affordances explain urgency, I/O wait, and growing memory automatically. |
| **Honest Triage, Not an Oracle** | Growing memory is ambiguous on purpose: bounded benign warm-cache growers plateau, unbounded leaks do not. The player must read live `Δ MB/s` and growth totals — a live process's true identity is never revealed, only judged after `SIGKILL`. |
| **Zero Fake Data** | Not one decorative chart, fake log line, or invented percentage exists anywhere. Every visible number is live output from the deterministic simulation engine. |
| **Calm, Precision UI** | Aesthetic inspiration: Linear × Vercel Observability × macOS Activity Monitor. Quiet obsidian surfaces, crisp borders, high-contrast typography, tabular numerals, color reserved strictly for system meaning. |
| **Scientifically Fair Benchmarks** | Human performance is compared against real algorithms running on the identical seeded process stream with the exact same physics and a clearly documented OOM Watchdog policy. |

---

## 4. Target Audience

- **Startup CTOs & Engineering Mentors** evaluating systems intuition, product taste, code discipline, and execution speed.
- **Software Engineers & CS Students** who want an intuitive visual lab for CPU scheduling and memory pressure.
- **Hackathon / Portfolio Visitors** who should understand the entire value proposition within 10 seconds of landing on the page.

---

## 5. User Journeys

### Journey A — First-Time Play (60–90 seconds)
1. Land on the clean **Launch Screen**. See 3 crisp scenario cards (`Boot Sequence`, `Flash Sale Spike`, `Production Outage`) with real specs (`Cores`, `RAM`, `Duration`, `SLA Limit`) and neutral load-shape copy that never reveals how many leaks a scenario contains.
2. Click **Start Simulation** on `Flash Sale Spike` (default recommended) or `Boot Sequence` (gentle warmup).
3. Immediately see tasks arriving in the **Ready Queue**, click/drag tasks onto the **4 CPU Cores**, preempt slow compute jobs when urgent tasks arrive, watch I/O jobs pause themselves in the **I/O Wait Strip**, inspect growing RAM, and `SIGKILL` a leaking process before OOM panic — with only post-hoc feedback on whether the kill was right.
4. Shift ends (`SURVIVED`) or crashes (`KERNEL PANIC: OOM` / `SLA BREACH`).
5. **Benchmark & Post-Mortem View** appears instantly with real comparison table + real SVG charts comparing `YOU` vs `FIFO`, `SJF`, `Round-Robin`, and `Priority + Aging`.

### Journey B — Algorithm Observatory (Watch & Learn)
1. From the Launch Screen (or after any run), click **Watch Algorithm** on any scenario.
2. Select `FIFO`, `SJF`, `Round-Robin`, or `Priority + Aging`.
3. Watch the exact same scenario execute live across the 4 CPU cores at `1x`, `2x`, or `4x` speed — visually seeing FIFO suffer the convoy effect, Round-Robin incur context switches, and SJF starve heavy jobs.

### Journey C — Deterministic Retry & Shareable Seeds
1. From Post-Mortem, click **Retry Same Seed** to beat your previous completion rate and effective latency on the exact same workload — or share the validated URL query string (`?scenario=rush&seed=2048`; non-integer/out-of-range seeds are clamped safely to `[1, 999999]`) so teammates play the identical wave stream.
2. Personal best **real** run stats persist locally per scenario (`localStorage`).

---

## 6. Explicit Non-Goals (48-Hour Scope Guard)

To guarantee an ultra-polished, bug-free delivery within 2 days, the following are **intentionally out of scope** for v1:
- No backend server, database, authentication, or cloud leaderboards.
- No multiplayer networking or WebSockets.
- No custom drag-and-drop wave editor / level marketplace.
- No 3D WebGL graphics, particle-storm backgrounds, or sprite sheets.
- No light/dark theme switcher (single perfected obsidian observability theme avoids double QA surface).
- No multi-language i18n in v1 (clean English copy only).
- No AI/LLM API calls during gameplay.

---

## 7. Success Metrics (How We Judge "Done")

| Metric | Target |
| :--- | :--- |
| Time to first dispatch without reading docs | `< 10 seconds` |
| Time to understand memory-triage cues (`Δ MB/s` plateau) | `< 20 seconds` |
| Time from opening URL to active gameplay | `< 2 seconds` (`1 click`) |
| Full 4-algorithm benchmark replay runtime | Target `< 15 ms` · UX budget `< 25 ms` · CI hard bound `< 50 ms` |
| Active gameplay frame rate | Solid `60 FPS` on `1280×720`+ |
| Console errors / warnings (incl. favicon 404s) | `0` |
| Fake / hardcoded runtime telemetry values | `0` |
| Unit, fuzz, determinism & balance test suite pass rate | `100%` |
| Production build size (gzipped) | `< 150 KB` JS (excluding fonts) |
