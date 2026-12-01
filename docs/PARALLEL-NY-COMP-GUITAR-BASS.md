# Parallel "New York Style" Compression for Clean Guitar, Acoustic & Bass

This guide documents Ultrarig **Parallel ("New York") Compression** routing (`Dry Transient Path` + `10:1–20:1 Crushed Sustain Wing`), classic post-crush `1073/API` "smile" EQ shaping, phase-coherent latency compensation, and hardware preset mappings for clean funk guitars, fingerstyle acoustics, and punchy bass rigs.

---

## Parallel Compression Physics: Weight Without Squashed Attack

When players chase endless sustain on clean guitars, funk chords, fingerstyle acoustics, or slap bass using heavy **serial** (`10:1` inline) compression, the pick transient gets flattened into a lifeless, rubbery thud (`pumping` and transient dullness). **New York Parallel Compression** resolves this cleanly:

- **Path A — Pure Uncompressed Dry Core (`0 dB` Reference):** Carries 100% of your natural pick snap, string-to-string dynamics, and airy high transients untouched (`0 dB` gain reduction).
- **Path B — Hyper-Compressed Sustain Wing (`-12 dB` to `-6 dB` Blend):** Runs a parallel copy through an ultra-aggressive FET/VCA smash compressor (`1176 All-Buttons-In / Distressor` at **`12:1` to `20:1`**, **`Attack 1–3 ms`**, fast-medium `Release 60–110 ms`, pulling **`-12 dB` to `-18 dB` gain reduction**).
- **Upward Sustain Illusion:** Because Path B's loud transient spikes get crushed down while quiet decay tails get boosted +15 dB by make-up gain, blending Path B underneath Path A **raises the quiet sustain floor** without dulling a single dry pick attack!
- **Classic NY "Smile" Post-Crush EQ (`+3 dB` @ `100 Hz` & `8 kHz`):** New York mixing engineers traditionally boost gentle lows (`85–120 Hz`) and top-end harmonic sheen (`6–10 kHz`) strictly on the *crushed bus* (or pull `-2 dB` @ `450 Hz` boxiness) so the parallel sustain layer feels warm, glossy, and expensive rather than mid-congested.

---

## Recommended Ultrarig Parallel NY Matrix

```
[Clean Guitar / Fingerstyle Acoustic / Bass Amp+Cab Output]
   │
   ├──► [PATH A: Dry Uncompressed Core (0 dB)] ──► (Match Plugin Latency / Sample Delay!) ──┐
   │                                                                                        ▼
   └──► [PATH B: Crushed "NY" Sustain Wing]                                          [Master Mix]
           ├─► Aggressive FET / VCA Smash (1176 All-Buttons / Ratio 12:1–20:1)              ▲
           │      Attack: 1–3 ms (squashes transients!) | Release: 60–110 ms | -15 dB GR    │
           ├─► Optional Analog Saturation (15 ips Tape / Neve 1073 Warmth)                  │
           ├─► NY Smile EQ: +2.5 dB @ 100 Hz | -2 dB @ 450 Hz | +2.5 dB @ 8 kHz             │
           └─► Parallel Return Fader (-12 dB to -5 dB below Path A) ────────────────────────┘
```

### Mandatory Latency & Phase Lock Check
If Path B uses a **zero-latency IIR compressor**, it sums safely in phase with Path A—verify **polarity (`0°`)** and watch out for **look-ahead (`>0 ms`)** or **oversampling (`2x/4x`)** toggles inside Path B! Even a `0.4 ms` latency mismatch between Path A and Path B creates instant metallic comb filtering when blended together. Keep look-ahead `OFF` or ensure DAW/Ultrarig Plugin Delay Compensation (`PDC`) aligns both legs down to the single sample.

---

## Parameter Specifications

| Stage / Parameter | Clean Funk / Nashville | Fingerstyle Acoustic | Rock / Pop Bass | Engineering Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Smash Comp Model** | `1176 Rev A` / `Dyna-Crush` | `1176` or Fast `VCA` | `1176 All-Buttons` / `Distressor` | Delivers dense harmonic sustain and fast transient clamping |
| **Ratio** | $12:1$ | $10:1$ | $12:1 - 20:1$ | Flattens peak dynamics heavily on the parallel bus only |
| **Attack Time** | $1.5\text{ ms} - 3.5\text{ ms}$ | $2.0\text{ ms} - 4.0\text{ ms}$ | $1.0\text{ ms} - 2.5\text{ ms}$ | Intentionally crushes pick transient on Path B so Path A owns snap |
| **Release Time** | $65\text{ ms} - 110\text{ ms}$ | $85\text{ ms} - 140\text{ ms}$ | $75\text{ ms} - 120\text{ ms}$ | Lets crushed sustain bounce back smoothly between notes |
| **Target Gain Reduction** | $-10\text{ dB}$ to $-15\text{ dB}$ | $-8\text{ dB}$ to $-12\text{ dB}$ | $-12\text{ dB}$ to $-18\text{ dB}$ | Heavy compression here sounds huge once blended gently below Dry |
| **NY Smile Low Boost** | $+2.0\text{ dB}$ @ $110\text{ Hz}$ | $+2.5\text{ dB}$ @ $120\text{ Hz}$ | $+3.0\text{ dB}$ @ $75\text{ Hz}$ | Adds chesty low-end weight behind dry plucks |
| **NY Boxy Mid Trim** | $-2.0\text{ dB}$ @ $450\text{ Hz}$ | $-2.5\text{ dB}$ @ $420\text{ Hz}$ | $-3.0\text{ dB}$ @ $360\text{ Hz}$ | Prevents mid-clutter when two dense tracks sum together |
| **NY Air Shelf** | $+2.5\text{ dB}$ @ $7.5\text{ kHz}$ | $+2.5\text{ dB}$ @ $8.5\text{ kHz}$ | LPF @ $4.5\text{ kHz}$ (no hiss!) | Adds studio sparkle to clean guitars while keeping bass smooth |
| **Crush Bus Blend Level** | $-10\text{ dB}$ to $-6\text{ dB}$ | $-12\text{ dB}$ to $-8\text{ dB}$ | $-9\text{ dB}$ to $-5\text{ dB}$ | Dial just until sustain thickens noticeably without audible pumping |

---

## Curated Ultrarig Scenes

### 1. Nile Rodgers / Cory Wong Funk Strat Glass (`All-Buttons Parallel`)
- **Target Use:** Ultra-crisp 16th-note disco/funk rhythms and clean double-stop chord stabs (`Strat 4th Position`).
- **Chain:** *Path A (0 dB):* `Fender Twin / DI Clean + 2x12 Jensen IR` | *Path B (-7 dB):* `1176 All-Buttons (12:1, Atk 2 ms, Rel 75 ms, -14 dB GR)` → `+2 dB @ 110 Hz, -2 dB @ 450 Hz, +2.5 dB @ 7.5 kHz` → `Short Tight Room (0.6 s)`.
- **Character:** Every muted *chick-a-chick* scratches explosively off the speakers while chord sustains ring rich and full.

### 2. Fingerstyle Acoustic Pop & Worship Weight
- **Target Use:** Steel-string dreadnought/OM fingerpicking that needs studio-record thickness without losing nail sparkle.
- **Chain:** *Path A (0 dB):* `U47 + KM184 Body IR (Uncompressed)` | *Path B (-10 dB):* `VCA Smash (10:1, Atk 2.5 ms, Rel 110 ms, -11 dB GR)` → `15 ips Tape Warmth` → `Warm Hall (2.2 s)`.
- **Character:** Intimate, shimmering acoustic transients floating above warm mahogany sustain.

### 3. Massive New York Rock & Pop Bass Foundation
- **Target Use:** Fingerpicked P-Bass or Jazz Bass needing even low-note sustain across dense drum and guitar choruses.
- **Chain:** *Path A (0 dB):* `Noble Tube DI + Light 3:1 Opto` | *Path B (-6 dB):* `1176 Rev A Smash (20:1, Atk 1.5 ms, Rel 90 ms, -16 dB GR)` → `Ampeg SVT + 8x10 IR (LPF 4.2 kHz)` → `Phase-Checked Sum`.
- **Character:** Unyielding, album-finished bass solidity that locks to every kick drum hit.

### 4. Clean Ambient Tapping & Math-Rock Sparkle
- **Target Use:** Two-hand clean guitar tapping (`Polyphia` / `CHON` / `Covey` style) where hammer-ons must match picked notes cleanly.
- **Chain:** *Path A (0 dB):* `AC30 / JC-120 Clean` | *Path B (-6 dB):* `Fast FET Smash (12:1, Atk 1.5 ms, Rel 80 ms)` → `Micro-Pitch (±5 cents)` → `Short Studio Plate (1.1 s)`.
- **Character:** Every left-hand hammer-on pops with glassy uniformity while picked notes keep natural snap.

---

## Hardware Controller & Preset Mapping

### M-VAVE Tank-G / Tank-B (Serial vs. Ultrarig Parallel Mix)
Because Tank-G/Tank-B run `Slot A COMP` purely in series without a dry/wet `BLEND` knob:
- **On Hardware Alone:** Keep `COMP` conservative (`28–38%`) so clean transients aren't dulled live.
- **With Ultrarig Parallel Bus:** Bypass Tank-G's `Slot A` compressor completely, feed clean amp+cab tone over USB into **Ultrarig**, and engage the **NY Parallel Smash Wing (`12:1`, `-8 dB` return)** inside Ultrarig for true studio parallel punch!

### M-VAVE Black Box (Blend-Equipped Bass & Acoustic Rig)
- **USB Studio Mode:** Keep Black Box clean amp/IR headroom high (`-6 dBFS`), then split post-Black Box inside Ultrarig into **Dry Core + 1176 NY Crush (`+100 Hz / +8 kHz Smile EQ`)** for instant radio-ready clean guitar and bass polish.
