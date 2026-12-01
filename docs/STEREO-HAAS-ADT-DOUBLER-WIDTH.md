# Stereo Doubler, Haas Effect (`12–28 ms`) & Mono-Safe ADT Routing Guide

This guide documents Ultrarig single-guitar **Artificial Double Tracking (`ADT`)** and **Haas Precedence Delay (`12–28 ms`)** setups (*Abbey Road Tape ADT*, *John Petrucci / TC Electronic Mimiq* live single-guitarist doubling), showing how to achieve huge wall-of-guitars stereo width without metallic comb-filtering collapse when summed to mono.

---

## Haas Precedence Physics & The Mono Comb-Filter Trap

Human hearing locates sounds horizontally using the **Haas (Precedence) Effect**: when identical audio plays from Left (`0 ms`) and Right (`14–26 ms` delayed), the brain perceives a single ultra-wide stereo guitar rather than two distinct echoes. However, naive Haas delays suffer two classic pitfalls:

- **Mono Sum Comb-Filtering ($f_n = \frac{2n+1}{2\Delta t}$):** Summing an unmodified `0 ms` Left channel with a `20 ms` Right copy creates deep notch cancellations every `50 Hz` (`25 Hz, 75 Hz, 125 Hz...` across the entire spectrum), turning heavy power chords thin, hollow, and phasy whenever a club PA, phone speaker, or stage monitor plays in mono.
- **How Real Double-Tracking & Smart ADT Avoid Comb Filtering:** When a guitarist genuinely double-tracks two rhythm takes, each take differs slightly in **micro-timing (`8–22 ms` drift)**, **micro-pitch (`±6 to ±15 cents`)**, and **cabinet/EQ tone**. Adding subtle **random/LFO delay wobble (`±2–4 ms`)**, gentle **pitch detune**, and **asymmetric cabinet IRs** decorrelates the Left and Right waveforms enough to minimize harsh stationary comb notches!
- **Precedence Volume Balance (`-2 dB` to `-4 dB` on Delayed Side):** Because the brain locks onto whichever ear hears the signal *first* (`0 ms`), leaving the delayed Right channel at `0 dB` often makes the guitar pull subjectively toward the Left ear! Trimming the `0 ms` side by `-0.5 dB` or boosting the delayed side slightly (or applying **different Cab IRs** L vs. R) restores balanced center-wide stereo symmetry.
- **Sub-Bass Mono Guard (`<150 Hz` Mono Sum or Side HPF):** Never apply Haas delay to sub-bass fundamentals below $140\text{ Hz}$—out-of-phase sub cancellation destroys palm-mute punch.

---

## Recommended Ultrarig Mono-Safe ADT Matrix

```
[Amp Output (Or Split Pre-Amp into Two Distinct Amp/Cab Voicings!)]
   │
   ├──► [LEFT: Primary Tight Anchor (Pan -85% to -100%)]
   │       ├─► Cab IR A (e.g. V30 SM57 Cap Edge, 0.0 ms Delay)
   │       └─► Subtle Mid Focus (+1 dB @ 1.4 kHz)
   │
   └──► [RIGHT: ADT / Haas Double Wing (Pan +85% to +100%)]
           ├─► High-Pass Pre-Delay Filter @ 140 Hz (keeps sub-bass out of Haas comb!)
           ├─► Variable Micro-Delay (15–24 ms) + Slow Random/Tape Wobble (±2.5 ms @ 0.3–0.8 Hz)
           ├─► Micro-Pitch Shift (+7 to +12 cents, OR subtle -9 cents tape drift)
           └─► Distinct Cab IR B (e.g. Greenback / G12K-100 + MD421, LPF 7.4 kHz)
   │
   ▼
[Master Mono-Check Bus] ──► Toggle Mono Sum: Adjust Wobble/Cab Contrast until phasy hollow vanishes!
```

### The Dual-Cab IR Trick (Best Comb-Filter Cure)
Simply using **two different Speaker IRs** on Left (`Mesa V30 SM57`) and Right (`Marshall Greenback / G12K MD421`) eliminates up to 70% of metallic ADT comb-filtering automatically, because the two speakers' phase responses already differ organically across the midrange!

---

## Parameter Specifications

| Stage / Parameter | Tight Live Rhythm ADT | Vintage Abbey Road Tape ADT | Ambient / Clean Wide | Engineering Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Base Haas Delay** | $14\text{ ms} - 20\text{ ms}$ | $22\text{ ms} - 34\text{ ms}$ | $18\text{ ms} - 28\text{ ms}$ | Too short (`<10 ms`) = phaser comb; too long (`>35 ms`) = slapback echo |
| **Modulated Drift / Wobble** | $\pm 1.5\text{ ms} - 2.5\text{ ms}$ (`0.5 Hz`) | $\pm 3.5\text{ ms}$ (`0.25 Hz` Tape) | $\pm 2.5\text{ ms}$ (`0.35 Hz`) | Breaks up static stationary comb notches during sustained chords |
| **Micro-Pitch Offset** | $+8\text{ to }+12\text{ cents}$ (Right) | $\pm 6\text{ cents}$ (Tape Varispeed) | $+9\text{ cents}$ L / $-9\text{ cents}$ R | Mimics natural human string-tension and fretting micro-differences |
| **Delayed-Side HPF** | **$130\text{ Hz} - 165\text{ Hz}$** | $100\text{ Hz} - 130\text{ Hz}$ | $120\text{ Hz}$ | Prevents low-end phase cancellation on heavy palm mutes |
| **Cab IR Pairing (L / R)** | `V30 SM57` / `G12M MD421` | `2x12 Alnico` / `1x12 Jensen` | `Twin Open` / `JC-120 Stereo` | Decorrelates L/R frequency curves for organic studio double-track feel |
| **Delayed-Side Pan** | $\pm 75\%$ to $\pm 100\%$ | $\pm 65\%$ to $\pm 85\%$ | $\pm 90\%$ | Narrow slightly (`±70%`) in live rooms for safer mono compatibility |
| **Delayed-Side Level** | $-1.0\text{ dB}$ to $+0.5\text{ dB}$ | $-2.0\text{ dB}$ (Natural Tape) | $0\text{ dB}$ | Balances Precedence-Effect loudness bias so one side doesn't dominate |
| **Mono Compatibility Test** | Mandatory Check (`> +0.25`) | Verify on Center Chords | Verify on Arpeggios | Ensures guitar still hits cleanly when PA folds down to mono |

---

## Curated Ultrarig Scenes

### 1. Single-Guitarist Live Power-Trio Metal Doubler (Mimiq Style)
- **Target Use:** Solo guitarists playing heavy rock/metal live who want the massive spread of two rhythm tracks.
- **Chain:** *Left (`-90%`):* `5150 / Mesa Amp` → `V30 SM57 IR (0 ms)` | *Right (`+90%`):* `150 Hz HPF` → `17 ms Delay (±2 ms Random Drift)` → `+10 cents Micro-Pitch` → `G12M Greenback MD421 IR (LPF 7.4 kHz)`.
- **Character:** Instant two-guitarists-on-stage wall of sound that stays heavy when summed to mono wedges.

### 2. Abbey Road 1966 Reel-to-Reel Tape ADT (Beatles / Tame Impala)
- **Target Use:** Classic psychedelic pop rhythms, crunchy Vox/Plexi riffs, and organic lead vocals/solos.
- **Chain:** *Left (`-75%`):* `Vox AC30 Top Boost + Alnico Blue IR` | *Right (`+75%`):* `26 ms Tape Delay (Wow/Flutter ±3.5 ms, 15 ips Saturation +2 dB VU, LPF 6.5 kHz)`.
- **Character:** Lush, breathing analog studio double-track motion without modern digital chorus sheen.

### 3. Wide Clean Jazz/Funk Chordal Blanket
- **Target Use:** Clean Strat/Tele chord accompaniments behind vocals without drowning in hall reverb.
- **Chain:** *Left (`-85%`):* `Fender Twin + 2x12 Jensen IR` | *Right (`+85%`):* `20 ms Haas Delay` → `+8 cents Detune` → `1x12 Open-Back IR` → `Short Studio Room (0.8 s)`.
- **Character:** Crisp, dry-feeling rhythmic sparkle pushed cleanly to the sides so center vocals sit effortlessly in the pocket.

### 4. Subtle 12-ms Lead Widener (No Chorus Warble)
- **Target Use:** Making single-note high-gain solos sit big in stereo headphones while staying punchy in the mix.
- **Chain:** `Center Lead Amp` → `Split L/R: Left 0 ms + Right 13 ms (HPF 180 Hz, +6 cents, -3.5 dB Return Level)` → `Stereo Plate (1.5 s)`.
- **Character:** Adds spacious dimension around solos without sounding obviously detuned or heavily echoed.

---

## Hardware Controller & Preset Mapping

### M-VAVE Tank-G / Tank-B + Ultrarig Stereo ADT
Because compact units output a mono (or basic stereo mod/delay) path without independent dual-cab `L/R` IR splitting:
- **Tank-G Quick Approximation:** Set a short `Digital/Analog Delay` block to **`18–24 ms`, `0% Feedback` (`1 repeat only`), `MIX 50%`** (if mono-out, keep `MIX` down at `25%` to avoid comb hollowness!) — true stereo Haas separation works cleanly when routed into **Ultrarig's Stereo Bus**.
- **Black Box + Ultrarig Dual-Cab ADT:** Feed your clean Black Box amp model over USB into **Ultrarig's Left/Right Dual-IR Doubler** (`Left: V30 0 ms` / `Right: Greenback 17 ms + 150 Hz HPF + ±2 ms wobble`), unlocking pro-studio dual-track stereo width live.
