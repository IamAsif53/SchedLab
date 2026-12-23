# 60-Second Demo Cheat Sheet & CTO Q&A Prep

Keep this handy right before presenting **Kernel Panic** to your mentor, team, or CTO.

---

## 1. The 60-Second Live Walkthrough Script

1. **Seconds 0–10 (Launch Screen):**
   > *"I wanted to build a 48-hour project that goes deeper than CRUD — so I built **Kernel Panic**, a real-time OS scheduler simulator. You act as the kernel for a 4-core, 1024 MB server with zero fake data — every bar, temp, and event is computed live by a deterministic discrete-event engine."*
2. **Seconds 10–35 (Play `Flash Sale Spike` or Show Live `Watch Algorithm`):**
   - Click **Start Simulation** on `Flash Sale Spike` (`Seed #2048`).
   - Dispatch 2–3 jobs quickly using click or keys `1`–`4`.
   - Point out one **I/O job** freeing its CPU core automatically while keeping RAM in the I/O Wait Strip.
   - Preempt a heavy compute job for an urgent VIP — point out the **`0.30s` context-switch overhead** in amber.
   - Distinguish a **benign warm-cache grower** (plateaus at `0 MB/s`, capped `≤ 60 MB`) from a **runaway leak** (still `Δ +26 MB/s` past `76 MB`!), press `K` (`SIGKILL`), and show the RAM meter drop instantly.
3. **Seconds 35–55 (The Punchline — Post-Mortem Benchmark):**
   - Jump to Post-Mortem (finish a short `warmup` or pre-completed `Watch Algorithm → Jump to Results`).
   - Show the **5-row comparison table**: *`You` vs `FIFO`, `SJF`, `Round-Robin`, `Priority + Aging`* run on the **exact same seed** (`target < 15 ms`!) — highlighting unbiased **Effective Latency**, **Max Wait**, **Leak Policy**, and the **Per-Class Breakdown** exposing FIFO's `VIP` convoy wait spike!
   - Hover over the **RAM Pressure SVG Chart** showing exact MB spikes and the `128 MB` kernel reserve line.
   - Click **`Watch`** on `FIFO` (or even **`You`**!) at `4×` speed to visually replay the run.
4. **Seconds 55–60 (Hand Over the Keyboard):**
   > *"Want to try beating Priority + Aging on seed 2048?"*

---

## 2. Likely Engineering Questions & Crisp Answers

| Question | Strong, Concise Answer |
| :--- | :--- |
| **"Is the comparison against algorithms actually fair?"** | *"Yes. Every algorithm emits the exact same `DISPATCH` / `PREEMPT` / `SIGKILL` commands into the same physics engine, with identical context-switch costs, thermal throttling, and seeded spawns. Latency includes timeouts and unfinished work at deadline offset so surviving or crashing early can't cheat. Benign cache growers cap ≤ 60 MB, and the disclosed `earlyoom` watchdog only fires at ≥ 120 MB growth above 72% RAM — and I even surface `pausesUsed` transparently on the `You` row."* |
| **"How do you guarantee determinism?"** | *"Zero `Math.random()`, zero `Date.now()`, zero DOM imports inside `src/engine/`. All spawns come from a Mulberry32 PRNG keyed by `(scenarioId, seed)`, and time advances in strict integer `50 ms` ticks. My Vitest suite verifies identical deep-equal metrics across repeated runs."* |
| **"How fast is the 4-algorithm replay?"** | *"Under ~15 ms synchronously in the browser for all four 90-second runs combined (7,200 total ticks), because the headless engine is completely decoupled from React rendering."* |
| **"Why DOM + SVG instead of Canvas?"** | *"Typography, keyboard accessibility, drag-and-drop, crisp hairlines, and Retina sharpness are strictly better in DOM + SVG for an observability-grade UI with ~35 active elements — zero heavy charting library needed."* |
| **"What broke or was hardest to get right?"** | *"Three things: modeling bounded warm-cache growth so memory triage isn't a mindless oracle, removing survivorship bias from average latency when a run crashes early, and preventing thermal oscillation around `82°C` using a `4°C` hysteresis band."* |
| **"What would you build next if given 2 weeks?"** | *"NUMA/cache affinity penalties for migrating processes between cores, a deadlock Banker's algorithm scenario, shareable URL-encoded replay transcripts, and importing real anonymized Kubernetes trace CSVs."* |

---

## 3. Pre-Demo Safety Checklist
- [ ] Local production server verified: `npm run preview -- --port 4173` (backup if Wi-Fi fails)
- [ ] Live deployed URL open in second pinned tab (zoom `100%`, fresh browser profile / DevTools closed)
- [ ] `localStorage` checked so there are no awkward test runs cluttering the Launch cards
- [ ] Browser tab audio muted or system volume set low (~25%)
- [ ] `git status` clean and tests green (`npm test`)
