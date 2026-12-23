# 10 — Procedural Sound & Subtle Tactile Feedback Spec

> **Design Rule:** Feedback should feel like a **precision mechanical switch and quiet server telemetry chime** — crisp, minimal, never arcade-loud or annoying during a startup demo. Zero external audio files (`.mp3` / `.wav`) are used.

---

## 1. Procedural Web Audio Synthesizer (`src/audio/soundEngine.ts`)

Implemented using pure native `AudioContext` oscillators + short exponential gain envelopes (typically `30–140 ms`, peak gain `0.04–0.09` so it stays refined and never clips).

### Browser Autoplay & Mute Rules
- Lazily instantiate `AudioContext` only after the first user click or keydown (`unlock()`).
- If `AudioContext` is unavailable (e.g., jsdom tests or restricted browser), degrade silently as a safe no-op.
- Respect `soundMuted` persisted in `localStorage` (`M` key or Top Bar icon button).
- Never queue more than one overlapping copy of the same chime within `80 ms` (anti-spam cooldown during `2x`/`4x` replay or mass spawns).
- During visual replay at `4x`, mute micro-events (`dispatch`, `exit`) and only play subtle state transitions (`throttle`, `oomWarn`, `panic`).

### Exact Cue Palette

| Cue Method | Trigger Event | Waveform | Pitch / Envelope | Character |
| :--- | :--- | :--- | :--- | :--- |
| `playDispatch()` | User assigns task to core | `triangle` | `520 Hz → 660 Hz`, `45 ms`, gain `0.045` | Soft tactile click-tick |
| `playPreempt()` | Process preempted | `triangle` | `460 Hz → 320 Hz`, `65 ms`, gain `0.045` | Gentle muted swap down |
| `playExit()` | Normal process completes | `sine` | `740 Hz → 980 Hz`, `70 ms`, gain `0.035` | Subtle pleasant confirmation |
| `playKillLeak()` | Post-hoc: `SIGKILL` terminated a true leak | `sine` + `triangle` | `620 Hz` then `930 Hz` (+45ms), `110 ms`, gain `0.06` | Clean surgical resolution |
| `playKillFault()` | Post-hoc: `SIGKILL` killed a healthy process | `sawtooth` (low-pass `600 Hz`) | `190 Hz → 130 Hz`, `120 ms`, gain `0.05` | Dull warning thud |
| `playTimeout()` | Process misses SLA deadline | `square` (low-pass `800 Hz`) | `240 Hz → 180 Hz`, `95 ms`, gain `0.045` | Brief low drop |
| `playThrottle()` | Core crosses `82°C` | `sine` | `380 Hz`, `100 ms`, gain `0.035` | Quiet thermal hum tick |
| `playOomWarn()` | Enters OOM grace window | `triangle` | `440 Hz` double-pulse (0ms & 120ms), gain `0.06` | Calm urgent alert |
| `playPanic()` | `KERNEL PANIC` crash | `sawtooth` (low-pass `500 Hz`) | `220 Hz → 78 Hz`, `280 ms`, gain `0.08` | Unmistakable server shutdown |
| `playSurvived()` | Shift finishes cleanly | `sine` triad | `523 Hz → 659 Hz → 784 Hz` staggered `60 ms`, gain `0.05` | Crisp calm victory chord |

> **Design note — post-hoc audit feedback, not a live oracle:**
> `playKillLeak()` vs `playKillFault()` (and the emerald vs crimson `SIGKILL` event tag) fire **only after** a process has been terminated. They never reveal a live process's true identity, so the amber/crimson RSS triage decision stays genuinely ambiguous until the player commits. This is intentional: the feedback teaches the player whether their judgment was right.

---

## 2. Subtle Visual Feedback ("Juice" Without Clutter)

All CSS animations respect `@media (prefers-reduced-motion: reduce)` and user preference `reducedMotion`:

| Interaction | Visual Response | Duration |
| :--- | :--- | :--- |
| Selecting a process row | Crisp `--border-strong` border + `--bg-elevated` fill | `100 ms` |
| Assigning to Core Blade | Brief subtle top highlight flash on the Core Blade | `180 ms` |
| Completing a process (`EXIT`) | Quiet emerald ring pulse on Core header badge | `200 ms` |
| Killing a leak (`SIGKILL` on a true leak) | Immediate RAM bar contraction + clean emerald event tag | `140 ms` |
| Killing a healthy process (`SIGKILL` on a non-leak) | Immediate RAM bar contraction + crimson event tag | `140 ms` |
| Core thermal throttling (`>= 82°C`) | Status pill shifts cleanly to amber-red `THROTTLED · 0.6×` | `120 ms` |
| Active OOM Grace Countdown | Subtle crimson inset border pulse on `OomAlertBanner` & Top Bar RAM meter | `900 ms` loop |
| `KERNEL PANIC` trigger | One-shot `2px` horizontal micro-shake on cockpit container | `160 ms` |
| Opening `ConceptsDrawer` | Smooth slide-in from right (`translateX(16px → 0)` + opacity) | `180 ms` |

No confetti explosions, no screen flashes, no spinning cards, no bouncing icons — keep it sharp enough to show a senior systems engineer with pride.
