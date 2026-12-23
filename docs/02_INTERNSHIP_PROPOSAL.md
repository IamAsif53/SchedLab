# 02 — Internship Project Proposal (Ready to Submit)

> Copy this document directly (or export it to PDF/Notion/Slack) to submit your idea and 2-day execution plan to your internship mentor or engineering lead.

---

## Project Title
**Kernel Panic — Interactive OS Scheduler Simulator & Benchmark Observatory**
*(Naming note: "Kernel Panic" is a classic systems term used by other tools/games; if publishing externally under a unique brand later, clean drop-in alternatives include **SchedLab**, **RunQueue**, or **TickZero**.)*

## One-Line Pitch
A clean, browser-based interactive systems simulator where you act as a 4-core OS scheduler managing live CPU workloads, thermal throttling, I/O waits, and memory leaks — then replay the exact same workload against classic scheduling algorithms (**FIFO**, **SJF**, **Round-Robin**, **Priority + Aging**) to benchmark your decisions with real metrics.

---

## Why This Project?
1. **Real computer science depth:** Instead of a standard CRUD app, this builds a deterministic discrete-event simulation engine modeling real OS mechanics: process states (`NEW → READY → RUNNING → BLOCKED → TERMINATED / KILLED`), Process Control Blocks (PCBs), context-switch latency, DVFS thermal throttling, resident memory leaks, and OOM-killer behavior.
2. **Immediately testable & zero-friction demo:** Opens directly in a browser with zero backend or cluster setup. Mentors can play a 60–90 second incident shift themselves and immediately see an algorithmic comparison report.
3. **Production engineering discipline:** Pure headless simulation engine decoupled from UI rendering, strict TypeScript contracts, deterministic seeded PRNG replay, automated unit/invariant/fuzz/balance tests in GitHub Actions CI, and zero fake telemetry.

---

## High-Level Architecture

```text
  Seeded Workload Generator (Mulberry32 PRNG)
                  │
                  ▼
  ┌──────────────────────────────────────────────┐
  │   Headless OS Simulation Engine (Pure TS)    │
  │   • Fixed 20 Hz tick loop (dt = 50 ms)       │
  │   • 4 CPU cores + 1024 MB RAM + Kernel 128MB │
  │   • Context-switch, Thermal & I/O state      │
  │   • Benign cache growth vs. unbounded leaks  │
  │   • Command transcript + Real Event Sampler  │
  └───────────────┬──────────────────────────────┘
                  │
        ┌─────────┴──────────┐
        ▼                    ▼
  Interactive UI       Deterministic Replay
  (React 19 + SVG)     Comparator (< 25 ms UX)
  • Ready Queue        • You (recorded transcript)
  • 4 Core Blades      • FIFO
  • I/O Wait Strip     • SJF (Non-preemptive)
  • PCB Inspector      • Round-Robin (q = 2.0s)
  • Live Kernel Feed   • Priority + Aging
```

---

## Tech Stack
- **Language & Build:** TypeScript (strict mode), React 19, Vite 6
- **Styling & Design:** Tailwind CSS v4 with semantic CSS tokens, bundled Inter + JetBrains Mono variable fonts, tabular numerals, inline SVG data visualizations
- **Testing & Quality:** Vitest, Testing Library, ESLint 9 (flat config), Prettier, GitHub Actions CI (typecheck → lint → test → build)
- **Audio (Optional Polish):** Procedural Web Audio API (zero external asset files)
- **Hosting:** Static SPA build (`dist/`) — deployable to Vercel, Netlify, or GitHub Pages in minutes

---

## 48-Hour Execution Plan

| Phase | Timeline | Deliverables |
| :--- | :--- | :--- |
| **Phase 0: Scaffold, Config & CI** | Day 1, Hours 0–2 | Vite + React + TS strict + Tailwind v4 + Vitest + favicon + `base: './'` + CI workflow |
| **Phase 1: Core OS Engine** | Day 1, Hours 2–8 | Deterministic PRNG, PCB models, fixed-tick loop, CPU/RAM/thermal/context-switch/I/O/benign-grower/leak/OOM physics + unit tests |
| **Phase 2: Algorithms, Balance & Fuzz** | Day 1, Hours 8–14 | FIFO, SJF, Round-Robin, Priority + Aging, fair OOM watchdog, leak-free RAM & CPU balance gate (`balance.test.ts`), 240-run fuzz suite (`fuzz.test.ts`) |
| **Phase 3: UI Shell & Launch** | Day 1, Hours 14–18 | Obsidian observability design system, top telemetry bar, Launch screen with 3 real scenario cards, clean layout grid |
| **Phase 4: Playable Cockpit** | Day 2, Hours 0–8 *(H 18–26)* | Interactive Ready Queue, 4 CPU Core Blades, I/O Wait Strip, PCB Inspector, live kernel event log, click/keyboard/drag controls |
| **Phase 5: Post-Mortem & Replay** | Day 2, Hours 8–14 *(H 26–32)* | Benchmark table, per-class breakdown, real SVG charts, visual replay (`1×/2×/4×`, incl. `You` transcript), shareable `?scenario=&seed=` URLs, OS Concepts drawer |
| **Phase 6: QA & Ship** | Day 2, Hours 14–18 *(H 32–36)* | Smoke tests, browser overflow & zero-console-error check, build polish, README & live deployment + demo rehearsal |

---

## Included in v1 (48 Hours — Prioritized Descope Ladder)
- **Must-Have (Core Deliverable):** Pure deterministic engine, 1 flagship scenario (`Flash Sale Spike`), click/keyboard scheduling, `FIFO` + `SJF` + `Round-Robin` + `Priority + Aging` comparison table with unbiased OS metrics & per-class breakdown.
- **Should-Have (High Demo Impact):** All 3 balanced scenarios (`Boot Sequence`, `Flash Sale Spike`, `Production Outage`), benign warm-cache growers vs. runaway leaks, inline SVG charts, visual replay (`1×/2×/4×`, including your own run), shareable `?scenario=&seed=` URLs.
- **Could-Have (Cut First If Time Runs Short):** Drag-and-drop polish, procedural Web Audio cues, `ConceptsDrawer` state diagram polish.

**Intentionally deferred beyond v1:**
- Backend persistence, accounts, multiplayer, or custom level marketplace
- Heavy WebGL/3D scenes or external runtime assets

---

## Mentor Approval Ask & Evaluation Criteria

**What I am asking for today:**
1. Green light to proceed with the **Must-Have + Should-Have** scope above over the next 48 hours.
2. **IP / repository ownership confirmation before I start:** should this live under my personal GitHub portfolio or the company's internal org, and who owns the resulting code? I will not push to either until this is confirmed in writing.
3. Any specific OS scheduling metric or company workload pattern (e.g., bursty webhook spikes vs. long batch jobs) you would love represented in the flagship scenario.
4. Confirmation that using the name **"Kernel Panic"** internally is acceptable, or a preference among the alternatives in the naming note above.

**Proposed Evaluation Criteria for Review:**
- **Correctness & Determinism:** All Vitest unit, fuzz (20 seeds), and scenario balance tests pass in CI.
- **CS Authenticity:** Convoy effect (`FIFO`), heavy-job starvation (`SJF`), context-switch overhead (`Round-Robin`), and triage under false-positive memory growth are clearly observable in real benchmark outputs.
- **Engineering Polish:** Clean decoupled architecture, strict TypeScript, zero fake data, zero console errors, verified layout at `1280×720`.

---

## Demo Deliverable
- Live browser URL (plus local offline `dist/` backup)
- Clean source repository with automated test suite, GitHub Actions CI, and architecture documentation
- 60-second live interactive walkthrough comparing a human shift vs. Round-Robin & Priority + Aging
