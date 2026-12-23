# 08 — UI/UX Design System & Layout Specification

> **Design North Star:** *Industrial Systems Precision* — inspired by **Linear**, **Vercel Observability**, and **macOS Activity Monitor**. Quiet, razor-sharp, calm under chaos, zero clutter, and **100% honest real data**.

---

## 1. Visual Design Principles (Non-Negotiable)

1. **Restraint creates hierarchy:** 90% of every screen uses calm obsidian neutrals and crisp `1px` hairlines. Saturated color is **earned** — it appears only to communicate **observable** OS state (running, urgent, throttled, I/O blocked, growing RSS, panic). Color never encodes a live process's hidden identity.
2. **Zero fake data, zero filler chrome:** No fake sparklines on the menu, no decorative terminal gibberish, no "AI STATUS: ONLINE" sci-fi badges, no dummy graphs. Empty states are crisp, honest, and tranquil (`Queue empty — CPU idle`, `0 processes waiting on I/O`, `No events yet`).
3. **Tabular numerals everywhere:** Every changing number (clock, PID, RAM MB, temperature, remaining burst, latency, score, percentage) MUST use `font-variant-numeric: tabular-nums` (`tabular-nums`) so digits NEVER jitter horizontally during 20 Hz updates.
4. **Zero-scroll cockpit (`100dvh`):** On desktop (`≥ 1280×720`), the entire active simulator fits comfortably inside one viewport. Only the Ready Queue list and Kernel Event Feed scroll internally if they exceed panel height.
5. **Generous breathing room:** Every panel has consistent `16px` padding (`p-4`), consistent `12px` gutters (`gap-3`), and consistent corner radii (`rounded-xl` for panels, `rounded-lg` for cards, `rounded-md` for chips/buttons).
6. **Accessible contrast:** Primary text `#F3F4F6` on `#090A0D` exceeds **18:1**. Secondary text `#9CA3AF` on `#101217` exceeds **7:1**. Muted labels `#64748B` are used strictly for metadata hints.

---

## 2. Exact Color Palette & Semantic Tokens (`src/styles/tokens.css`)

### Neutral Surfaces & Borders
| Token | Hex / Value | Usage |
| :--- | :--- | :--- |
| `--bg-canvas` | `#090A0D` | Root viewport background |
| `--bg-surface` | `#101217` | Primary column panels, top bar, modal surface |
| `--bg-card` | `#151820` | Interactive cards (process rows, core blades, scenario cards) |
| `--bg-card-hover` | `#1B1F2A` | Hovered card / interactive row |
| `--bg-elevated` | `#202533` | Selected row highlight / dropdown / tooltip |
| `--border-subtle` | `rgba(255, 255, 255, 0.06)` | Quiet panel dividers & grid hairlines |
| `--border-default` | `rgba(255, 255, 255, 0.11)` | Card outlines, inactive buttons |
| `--border-strong` | `rgba(255, 255, 255, 0.22)` | Focused input, selected process outline |

### Typography Colors
| Token | Hex | Usage |
| :--- | :--- | :--- |
| `--text-primary` | `#F3F4F6` | Headings, process names, primary metric figures |
| `--text-secondary` | `#9CA3AF` | Field labels, secondary metadata, subtitles |
| `--text-muted` | `#64748B` | Keyboard shortcut hints, timestamps, empty-state captions |

### Semantic Signal Colors (Use ONLY for Real System State!)
| Token | Solid Hex | Soft Tint (`12%` BG) | Border Tint (`30%`) | Exact Meaning |
| :--- | :--- | :--- | :--- | :--- |
| `--signal-compute` | `#3B82F6` | `rgba(59, 130, 246, 0.12)` | `rgba(59, 130, 246, 0.35)` | Active CPU execution, `COMPUTE` (`heavy`) job |
| `--signal-healthy` | `#10B981` | `rgba(16, 185, 129, 0.12)` | `rgba(16, 185, 129, 0.35)` | `MICRO` (`short`) job, healthy temp, `SURVIVED`, `EXIT` |
| `--signal-urgent` | `#F59E0B` | `rgba(245, 158, 11, 0.12)` | `rgba(245, 158, 11, 0.38)` | `VIP` (`urgent`), `CONTEXT_SWITCH`, `THROTTLED`, elevated RSS (`≥24 MB` — may still plateau!) |
| `--signal-critical` | `#EF4444` | `rgba(239, 68, 68, 0.14)` | `rgba(239, 68, 68, 0.42)` | Critical RSS (`≥76 MB`, exceeds `60 MB` benign cap), `<2.5s` deadline, `OOM`, `SIGKILL`, `PANIC` |
| `--signal-io` | `#8B5CF6` | `rgba(139, 92, 246, 0.12)` | `rgba(139, 92, 246, 0.35)` | `I/O` process type, `BLOCKED` waiting on disk/network I/O |

### Strictly Forbidden Visual Clichés
- **NO** purple-to-cyan gradients or rainbow glowing shadows
- **NO** fake CRT scanlines, matrix rain, or blinking neon borders
- **NO** emojis inside headers, KPI tiles, or buttons (use crisp `lucide-react` icons only)
- **NO** giant box shadows — rely on surface elevation + crisp `1px` borders (only subtle red border pulse during active OOM Grace Countdown!)

---

## 3. Typography System

- **UI Sans:** `'Inter Variable', 'Inter', system-ui, -apple-system, sans-serif`
- **Data Mono:** `'JetBrains Mono Variable', 'JetBrains Mono', ui-monospace, SFMono-Regular, monospace`

| Role | Font | Size / Weight | Line Height | Notes |
| :--- | :--- | :--- | :--- | :--- |
| Hero Title (Launch) | Sans | `36px / 650` | `1.1` | Tracking `-0.03em` |
| Page / Outcome Title | Sans | `22px / 600` | `1.2` | Tracking `-0.02em` |
| Panel Header | Sans | `11px / 600` | `1.2` | Uppercase, tracking `+0.08em`, `--text-secondary` |
| Primary KPI Figure | Mono | `18–22px / 600` | `1.1` | `tabular-nums` |
| Process Name | Mono | `13px / 500` | `1.3` | e.g., `checkout-tx` |
| Body / Description | Sans | `13px / 400` | `1.5` | Max width `62ch` |
| Dense Metadata / PID / Log | Mono | `11px / 500` | `1.4` | `tabular-nums` |
| Micro Keycap Hint (`1`–`4`, `K`) | Mono | `10px / 600` | `1.0` | Bordered pill `rgba(255,255,255,0.12)` |

---

## 4. Screen 1 — Launch / Overview Layout (`launch`)

Calm, centered, zero scrolling, generous negative space (feels like Vercel or Raycast landing):

```text
┌────────────────────────────────────────────────────────────────────────────┐
│  [logo icon] KERNEL PANIC              [OS Concepts]  [Mute]               │
│                                                                            │
│                 You are the OS scheduler.                                  │
│     Keep a 4-core server alive under real load, then benchmark your        │
│       shift against FIFO, SJF, Round-Robin, and Priority + Aging.          │
│                                                                            │
│  ┌──────────────────────┐ ┌──────────────────────┐ ┌────────────────────┐  │
│  │ BOOT SEQUENCE  Intro │ │ FLASH SALE  Default  │ │ OUTAGE    Critical │  │
│  │ Gentle ramp, I/O &   │ │ Traffic burst, I/O   │ │ Sustained load, high │  │
│  │ cache vs. drift      │ │ storm & RSS triage   │ │ saturation & VIPs    │  │
│  │                      │ │                      │ │                    │  │
│  │ 60s · 4c · 1024 MB   │ │ 90s · 4c · 1024 MB   │ │ 90s · 4c · 1024 MB │  │
│  │ SLA Limit: 8 misses  │ │ SLA Limit: 12 misses │ │ SLA Limit: 14 miss │  │
│  │ Best: No runs yet    │ │ Best: No runs yet    │ │ Best: No runs yet  │  │
│  └──────────────────────┘ └──────────────────────┘ └────────────────────┘  │
│                                                                            │
│              [ ▶ Start Simulation ]     [ Watch Algorithm ▾ ]              │
│                                                                            │
│          Seed #2048  ·  100% deterministic  ·  Zero fake telemetry         │
└────────────────────────────────────────────────────────────────────────────┘
```

- **Strict Anti-Clutter Check:** Only 3 scenario cards, 1 primary button, 1 secondary algorithm preview dropdown/button, and 1 quiet footer line showing the real seed & subtle OS Concepts drawer trigger. Zero fake background charts!
- Scenario card copy stays **neutral** — it may describe load shape (`Gentle ramp`, `Traffic burst`, `Sustained saturation`) but must never state how many leaks exist or that one is "obvious", since that would spoil the triage decision.

---

## 5. Screen 2 — Active Simulation Cockpit (`playing` & `replaying`)

Single-viewport `grid-rows-[56px_1fr] h-[100dvh] overflow-hidden`:

```text
┌──────────────────────────────────────────────────────────────────────────────┐
│ KERNEL PANIC · Flash Sale  │ RAM ████████░░ 640/1024 │ HEAT 68°C │ 00:42/01:30 │ SLA 1/12 │ ⏸ 1× 🔊 [?] [×] │
├─────────────────────┬──────────────────────────────────────┬─────────────────┤
│ READY QUEUE (5)     │ CPU CLUSTER · 4 CORES                │ INSPECTOR       │
│ [Urg][FIFO][CPU][RAM]│ ┌────────────────┐ ┌───────────────┐ │ PID 114         │
│                     │ │ CORE 0  [RUN]  │ │ CORE 1 [CTX]  │ │ cache-sync      │
│ ▌PID 118 checkout-tx│ │ img-resize     │ │ → pg-query    │ │ ─────────────── │
│  VIP  2.1s  48 MB   │ │ █████░░░ 62%   │ │ Switching…    │ │ State   RUNNING │
│  ████████░░  3.4s   │ │ 76°C  [P] [K]  │ │ 49°C   0.15s  │ │ RSS     118 MB  │
│                     │ └────────────────┘ └───────────────┘ │ Delta  +26 MB/s │
│ ▌PID 119 cache-hit  │ ┌────────────────┐ ┌───────────────┐ │ Wait      0.8 s │
│  MICRO 1.4s 32 MB   │ │ CORE 2 [THROT] │ │ CORE 3 [IDLE] │ │ Preempts      0 │
│  ██████████  8.2s   │ │ hash-batch     │ │ Click a task  │ │ [Preempt][Kill] │
│                     │ │ ██████░░ 78%   │ │ or press [4]  │ ├─────────────────┤
│ ▌PID 114 cache-sync │ │ 86°C · 0.6×    │ │ 39°C          │ │ KERNEL LOG      │
│  DAEMON  118 MB     │ └────────────────┘ └───────────────┘ │ 42.0s DISPATCH  │
│  Δ +26 MB/s (+62MB) │                                      │ 41.7s IO_WAIT   │
│                     │ ── I/O WAIT (2) ──────────────────── │ 41.2s EXIT 112  │
│                     │ [PID 115 pg-query · 1.2s] [116 · 0.6]│ 40.5s THROTTLE  │
└─────────────────────┴──────────────────────────────────────┴─────────────────┘
```

### Column Proportions (`grid-cols-[minmax(280px,28%)_1fr_minmax(260px,24%)]`)
- **Top Telemetry Bar (`56px` fixed):**
  - Left: Compact brand mark + active scenario badge (or `REPLAY · ROUND-ROBIN` pill in violet/blue when watching an auto-scheduler!).
  - Center: **4 crisp real KPIs separated by `1px` vertical dividers:**
    1. **RAM Bar + Exact MB:** `640 / 1024 MB` (thin `4px` segmented bar showing static `128 MB` kernel portion in slate + live process portion colored emerald `<65%`, amber `65–85%`, crimson `>85%`).
    2. **Peak Core Temp:** `68°C` (amber when `>= 78°C`, crimson when throttled `>= 82°C`).
    3. **Shift Clock:** `00:42 / 01:30` (with ultra-thin progress hairline along the bottom edge of the top bar!).
    4. **SLA Misses:** `1 / 12` (scenario-specific: `8` / `12` / `14`).
  - Right: `Pause [Space]`, `1×` (locked badge in play; clickable speed in replay), `Mute [M]`, `Concepts [?]`, `Exit`.
- **OOM Grace Alert Banner (Appears ONLY when `oomPressureTicks > 0`!):**
  - Crisp `36px` crimson alert strip right beneath the Top Bar: `OOM IMMINENT — 1056 / 1024 MB · Kernel panic in 1.1s · SIGKILL runaway growth`. Zero clutter when RAM is safe!
- **Warmup Contextual Hint Pill (Appears ONLY in `Boot Sequence` scenario when relevant):**
  - Quiet `1-line` amber/blue inline note at the bottom of the CPU Cluster (e.g., first time ANY process exceeds `+24 MB` growth: `"Growing RSS detected — check live Δ MB/s before killing; benign caches plateau"`). Never blocks interaction!

### Component Anatomy — Ready Queue Row (Max 3 Compact Lines!)
- **Line 1:** `2px` left semantic accent bar + `PID` (muted mono) + `process.name` (primary mono) + tiny right-aligned **Key Type Badge** (`MICRO`, `COMPUTE`, `VIP`, `I/O`, `DAEMON` — never a magical `LEAK` oracle!).
- **Line 2:** `Burst` (`2.1s`), `RAM` (`48 MB`, turns amber at `>= +24 MB` growth or crimson at `>= +76 MB` growth — showing observed `actualDeltaMbPerSec`, e.g., `Δ +26 MB/s` or `0 MB/s`), right-aligned **Deadline Countdown** (`3.4s`).
- **Line 3:** Ultra-thin `3px` **Deadline Progress Bar** (`remaining / total`, shrinks smoothly; turns amber `<40%`, crimson `<20%`).
- **Selected State:** `--bg-elevated` background + crisp `1px solid --border-strong` + subtle right chevron hint (`Click Core 1–4`).
- **Zero extra clutter:** No descriptions, no sparklines, no floating badges on queue rows!

### Component Anatomy — CPU Core Blade (Generous, Calm, Tactile)
- Fixed height balanced symmetrically in a **2×2 CSS Grid** (`min-h-[200px]`, fills available space cleanly).
- **Header:** `CORE 0` + keycap `[1]` on left | Status Pill (`IDLE` slate / `RUNNING` blue / `CTX SW` amber / `THROTTLED` crimson-amber) on right.
- **Body (when `IDLE`):** Centered quiet dashed reticle (`Idle` + subtle `"Assign task or press 1"` only while a Ready task is selected).
- **Body (when `CONTEXT_SWITCH`):** Clear `"Context Switching"` label + target PID/name + crisp `0.25s` progress bar in amber.
- **Body (when `RUNNING`):**
  - Process PID + bold mono name + type pill (plus factual `Δ +26 MB/s` / `+62 MB` pill ONLY if currently growing or grown!).
  - Clean `6px` horizontal **Execution Progress Bar** (colored semantically by task type).
  - Real `tabular-nums` footer stats: `Remaining 2.4s` | `RSS 96 MB` | `Heat 76°C` (paired with a tiny `3px` temperature gauge).
  - Subtle `PREEMPT [P]` and `SIGKILL [K]` icon-text buttons revealed cleanly at bottom-right (always accessible, highlighted clearly on hover/selection).
- **Drop / Preempt Target Affordance:**
  - While a Ready task is selected (or dragged over), idle cores highlight subtly in `--signal-compute` border (`Assign PID 118`), and busy cores highlight in `--signal-urgent` border (`Preempt PID 109 → PID 118`).

### Component Anatomy — I/O Wait Strip
- Slim horizontal dock (`min-h-[56px]`) below the 2×2 CPU grid.
- Shows `"I/O WAIT"` label + real count (`0` when empty with muted `"No processes blocked on I/O"` — crisp & honest!).
- When processes are blocked, renders compact violet chips showing `PID`, `name`, `RAM MB`, and tiny countdown bar until returning to `READY`. Clicking a chip inspects it in the right panel (and allows `SIGKILL` if ever needed!).

### Component Anatomy — Right Column (Inspector + Live Kernel Log)
- **Top (~48% height): PCB Inspector**
  - Clean 2-column key-value grid showing **real** fields of the selected process (`PID`, `State`, `Priority`, `Burst Rem.`, `Wait Time`, `RSS Memory`, `Live Δ MB/s` showing actual instantaneous rate — `0 MB/s` when queued/capped, `RSS Growth` `+XX MB`, `Preemptions`, `Deadline Rem.`), plus primary action buttons (`Assign Best Core` when READY, `Preempt` when RUNNING, `SIGKILL` always available).
  - Empty state when nothing selected: concise 4-line static summary of the current cluster (`Active Cores: 2/4`, `Ready Queue: 5`, `Context Switches: 14`, `Throttle Time: 1.2s`).
- **Bottom (~52% height): Kernel Event Log**
  - Scrollable monotonic log displaying latest real events newest-first (`42.0s  EXIT  PID 112 cache-hit`).
  - Color-coded 3-letter/short event tag ONLY — timestamps and messages remain calm monochrome for rapid scanning.
  - Empty state: `"Awaiting kernel events…"`.

### Replay Control Bar (Only Visible When `screen === 'replaying'`)
- Replaces the subtle warmup hint with a clean floating pill strip at the bottom of the CPU Cluster:
  - Algorithm selector (`FIFO` | `SJF` | `Round-Robin` | `Priority + Aging`)
  - Speed toggle (`1×` | `2×` | `4×`)
  - `Jump to Results` button

---

## 6. Screen 3 — Benchmark & Post-Mortem View (`postmortem`)

Scrollable clean report layout (`max-w-[1160px] mx-auto px-6 py-8`):

1. **Outcome Header:**
   - Left: Crisp status pill (`SURVIVED` emerald or `KERNEL PANIC · OOM` / `SLA BREACH` crimson), bold headline (`Flash Sale Spike · Seed #2048`), factual 1-line root-cause summary (e.g., `"Completed 71/75 tasks · Beat 3 of 4 OS schedulers · Peak RAM 768 MB"` OR `"OOM panic at 58.5s caused by PID 114 (cache-sync, +348 MB leaked)"`).
   - The root-cause line is generated from real `RunSummary` fields only — never a canned string. On `OOM` it names `crashOffenderPid` and its `memoryGrowthMb`; on `SLA BREACH` it names the first timed-out class and tick.
   - Right: Action buttons — **`Retry Same Seed`** (primary), **`Copy Shareable Seed Link`** (secondary; copies `?scenario=<id>&seed=<seed>` to the clipboard with a quiet `Copied` confirmation), **`Next Scenario`**, **`All Scenarios`**.
2. **Comparison Table (Primary Artifact!):**
   - Clean 5-row table comparing **`You`**, **`FIFO`**, **`SJF`**, **`Round-Robin`**, **`Priority + Aging`** ordered or badged by **real OS rank** (`rankByOsMetrics`), with subtle highlight on `You` and muted `best` indicator dot on winning cells:
   - Columns: `Scheduler` | `Leak Policy` | `Outcome` | `Completed` | `Eff. Latency` | `Avg Wait` | `Max Wait` | `CPU Util` | `Ctx Sw` | `Misses` | `Peak RAM` | `Score` | `Action` (`Watch` button works on **ALL 5 rows including `You`**!).
   - Hover/expand chip on `You` row discloses `pausesUsed` transparently (e.g., `Manual · 2 pauses`).
   - Quiet footnote directly below: *"Eff. Latency avoids survivorship bias and stays monotone (timeouts and unfinished work = deadline offset). Auto-schedulers share a fair earlyoom-style watchdog (kills RSS growth ≥ 120 MB above 72% RAM; benign warm-cache growers cap ≤ 60 MB)."*
3. **2 Real Side-by-Side Inline SVG Charts + Compact Per-Class Breakdown:**
   - **Chart A — Effective Latency (`s`) & Completion Rate (`%`):** Clean horizontal comparison bar chart across all 5 schedulers with exact numeric labels directly on the bars.
   - **Chart B — RAM Pressure Over Time (`MB`):** Clean multi-series line chart (`0s → duration`) plotting `You` (bold crisp white `#F3F4F6`), `FIFO` (muted slate), `Round-Robin` (blue dashed), `Priority + Aging` (emerald), plus subtle dashed horizontal line at `1024 MB` (`OOM`) and `128 MB` (`Kernel Reserve`). Hover shows exact tooltip at that real sample tick!
   - **Per-Class Latency Breakdown Strip (Compact Table):** Shows `MICRO`, `COMPUTE`, `VIP`, `I/O` avg wait & misses per scheduler — making the **FIFO convoy effect** (`VIP` wait spike!) and **SJF heavy-job starvation** immediately unmistakable!
4. **Compact Insights Row (3 factual metric callouts computed from real run data):**
   - **OS Rank vs. Algorithms** (e.g., `#2 of 5` by survival → completion → effective latency — beat `FIFO`, `SJF`, `Round-Robin`)
   - **Bottleneck & Throttle Cost** (exact `maxWaitSec`, `throttleCoreSec`, and `contextSwitches` cost)
   - **Memory Triage Accuracy** (`leaksKilled / leaksSpawned` + `healthyKilled` count)

---

## 7. Slide-Over OS Concepts Drawer (`?` button anywhere)

A calm right-hand sheet (`max-w-[420px]`) explaining the real CS behind the simulator (so mentors and newcomers can appreciate the depth without polluting the cockpit!):
- Clean inline SVG **OS Process State Diagram** (`NEW → READY → RUNNING ↔ BLOCKED → TERMINATED / KILLED`)
- Concise 2-line definitions of **FIFO**, **SJF**, **Round-Robin (`q=2.0s`)**, **Priority + Aging**, **Context-Switch Cost**, **DVFS Thermal Throttling**, and **Fair OOM Watchdog**.
- Keyboard shortcut cheat sheet (`1–4`, `P`, `K`, `Space`, `Enter`, `M`, `Esc`).

---

## 8. Motion & Transition Budget

- **Easing:** `cubic-bezier(0.22, 1, 0.36, 1)` (crisp, damped, zero bouncy springs!)
- **Hover / selection / pill color:** `120ms ease`
- **Progress bars & thermal gauge width:** `linear 60ms` (smoothly follows `20 Hz` ticks without rubber-banding)
- **Drawer & modal entrance:** `180ms` slide/fade
- **Micro screen shake (optional):** Only `2px` amplitude for `160ms` strictly on `KERNEL PANIC` — disabled automatically if `prefers-reduced-motion: reduce` is set!

---

## 9. Responsive Behavior

- **`≥ 1280px`:** Full 3-column zero-scroll cockpit (`100dvh`).
- **`1024px – 1279px`:** Tighter 3-column cockpit (`minmax(240px,28%) 1fr minmax(230px,23%)`), compact padding (`p-3`).
- **`< 1024px`:** Graceful vertical stack (`overflow-y-auto`): CPU Cluster first, Ready Queue second, I/O Strip third, Inspector + Log fourth.

---

## 10. Anti-Clutter & Zero-Fake-Data UI Audit Checklist

Before marking Phase 4 or Phase 5 complete, visually verify:
- [ ] Every single number on screen traces back to `EngineState`, `ScenarioDefinition`, `RunSummary`, `SamplePoint[]`, or real `localStorage`.
- [ ] Zero jitter when numbers update (`tabular-nums` verified on clock, RAM, temp, burst, wait, PID, percentages).
- [ ] Zero horizontal overflow or clipped buttons at `1280×720`.
- [ ] Idle Launch screen feels calm, refined, and uncluttered — no fake widgets or noisy animations.
- [ ] Color appears strictly for semantic OS states (no rainbow tags or neon outlines).
