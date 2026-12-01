# Deluxe Memory Man BBD Analog Delay & Modulation Guide

This guide outlines Ultrarig signal-chain routing, compander gain-staging, Bucket-Brigade Device (BBD) bandwidth degradation, chorus/vibrato modulation tuning, and hardware mappings modeled after the vintage **Electro-Harmonix Deluxe Memory Man (Panasonic MN3005 / MN3008)**.

---

## BBD Hardware Architecture & Sonic Behavior

Unlike sterile digital PCM delays or crisp studio tape echoes, a classic MN3005 BBD circuit processes audio through discrete analog charge-coupled capacitors driven by an ultrasonic clock:

- **Compander (NE570/NE571) Pre-Emphasis & Soft Saturation:** An analog compressor/expander pair squeezes input dynamics by $2:1$ before the BBD chips and expands $1:2$ afterward to suppress clock noise. Driving the input `Level` hot saturates the compander and early op-amp stages into warm, slightly chewy harmonic grit that glues repeats beneath the dry guitar.
- **Anti-Aliasing & Reconstruction Low-Pass Filtering ($2.6\text{ kHz} - 3.8\text{ kHz}$):** Steep analog low-pass filters strip out BBD clock whine, causing each subsequent `Feedback` pass to darken and round off in the upper mids while subtle midrange density builds around $450\text{ Hz} - 900\text{ Hz}$.
- **Dual-Mode Clock LFO (Chorus vs. Vibrato):** Modulating the BBD clock frequency stretches and compresses sample time continuously:
  - **Chorus Mode** applies slow ($0.25\text{ Hz} - 0.75\text{ Hz}$), gentle pitch drift so delayed repeats bloom smoothly around dry chords (*U2 / The Edge*, *Andy Summers*, *Radiohead*).
  - **Vibrato Mode** pushes deeper, faster LFO swing ($1.2\text{ Hz} - 4.5\text{ Hz}$) for seasick warble, lo-fi cassette flutter, or organ-like rotary textures.
- **550 ms Analog Ceiling & Controlled Self-Oscillation:** Pushing delay times near the $450\text{ ms} - 550\text{ ms}$ boundary lowers the BBD clock rate, introducing subtle aliasing haze and warm rhythmic bloom. Above ~70% `Feedback`, the loop enters musical runaway self-oscillation without harsh digital clipping.

---

## Recommended Ultrarig Signal Chain

```
[Guitar / Preamp Send]
   │
   ├──► (Dry Path) ───────────────────────────────────────────────────────┐
   │                                                                      │
   ▼                                                                      ▼
[BBD Input Preamp / Level Stage] ──► +2 to +6 dB soft compander saturation [Stereo Mixer]
   │                                                                      ▲
   ▼                                                                      │
[NE570 Compander Simulation] ──► 2:1 Pre-Compression before delay line    │
   │                                                                      │
   ▼                                                                      │
[MN3005 BBD Delay Core (30–550 ms)] ◄── [Clock LFO: Chorus / Vibrato]     │
   │                                                                      │
   ├──► (Feedback Loop) ──► [LPF 3.0 kHz + HPF 130 Hz + Soft Clip] ──┐    │
   │                                                                 │    │
   └─────────────────────────────────────────────────────────────────┴────┘
```

### Pre-Amp vs. Post-Cab Placement
- **Front of Clean/Edge-of-Breakup Amp (Vox AC30 / Fender Twin):** Placing the BBD delay **before** a lightly breaking-up amp lets delayed tails push the preamp slightly differently than the dry pick attack, creating signature chiming U2-style dotted-eighth rhythmic swells.
- **Post-Cab Stereo Loop (High-Gain / Wet-Dry-Wet):** Placing the BBD **after** high-gain amp+cab IR prevents distorted intermodulation on overlapping notes while retaining dark $3\text{ kHz}$ analog cushion behind dry solos.

---

## Parameter Specifications

| Parameter | Recommended Range | Sonic & Circuit Effect |
| :--- | :--- | :--- |
| **Input Level / Drive** | $45\% - 68\%$ | Sets compander headroom; $60\%+$ adds warm op-amp edge on strong pick attacks |
| **Delay Time** | $90\text{ ms} - 550\text{ ms}$ | Slapback ($90-130\text{ ms}$), dotted $1/8$ ($310-420\text{ ms}$), max haze ($480-550\text{ ms}$) |
| **Feedback** | $18\% - 68\%$ ($75\%+$ runaway) | Sets repeat count; each pass loses upper air via $2.8\text{ kHz}-3.4\text{ kHz}$ analog roll-off |
| **Blend (Dry/Wet)** | $22\% - 45\%$ ($100\%$ Wet parallel) | Mixes repeats smoothly behind dry signal without masking pick transient |
| **Mod Mode (Chorus / Vibrato)** | Chorus ($0.3-0.7\text{ Hz}$) / Vibrato ($1.5-3.8\text{ Hz}$) | Selects subtle detuned shimmer vs. pronounced pitch-warble modulation |
| **Mod Depth** | $15\% - 35\%$ (Chorus) / $45\% - 75\%$ (Vibrato) | Controls clock deviation sweep on delayed repeats |
| **Feedback HPF** | $110\text{ Hz} - 160\text{ Hz}$ | Prevents sub-bass buildup during long ambient feedback loops |
| **Feedback LPF** | $2.6\text{ kHz} - 3.6\text{ kHz}$ | Emulates MN3005 anti-aliasing smoothing on repeated echoes |
| **Compander Slew / Grit** | Medium ($20\% - 35\%$) | Models organic analog noise-floor breath and smooth transient rounding |

---

## Curated Ultrarig Scenes

### 1. Joshua Tree Dotted-Eighth Chime (Pre-AC30 Edge Style)
- **Target Use:** Percussive palm-muted arpeggios and wide arena rhythms synced to $110-130\text{ BPM}$.
- **Chain:** `Strat/Tele Bridge+Middle` → `DMM Model (Dotted 1/8 ~346 ms, Fdbk 34%, Blend 40%, Level 58%, Chorus Depth 24% @ 0.45 Hz)` → `Vox AC30 Top Boost (Edge-of-Breakup)` → `Alnico Blue 2x12 IR`.
- **Character:** Syncopated, shimmering clock-modulated repeats that push the Top Boost chime naturally.

### 2. Warm BBD Lead Cushion (Post-Cab Solo Pad)
- **Target Use:** Smooth, non-cluttered sustaining echoes behind blues-rock and fusion leads.
- **Chain:** `Dumble / Marshall Lead Amp + Cab IR` → `DMM Model (Time 440 ms, Fdbk 38%, Blend 28%, LPF 2.7 kHz, Chorus Depth 18% @ 0.32 Hz)` → `Short Studio Plate (1.3 s)`.
- **Character:** Dark, velvety echoes sit cleanly underneath dry fretboard phrasing without bright digital clatter.

### 3. Lo-Fi Memory Vibrato Tape-Warble
- **Target Use:** Indie, shoegaze, dream-pop chords, and nostalgic synth-like guitar pads.
- **Chain:** `Jazzmaster / Hollowbody Clean` → `DMM Model (Time 510 ms, Fdbk 54%, Blend 48%, Level 65%, Vibrato Mode @ 1.8 Hz, Depth 62%)` → `Twin Reverb Blackface` → `Spring/Hall Reverb (3.4 s)`.
- **Character:** Saturated compander grit paired with liquid, slightly detuned pitch-bend trails.

### 4. Analog Slapback & Space Oscillation Pad (Dub / Ambient)
- **Target Use:** Country/rockabilly slapback (`105 ms`) or foot-controllable self-oscillating ambient swells.
- **Chain:** `Parallel Aux Send` → `DMM Model (Time 390 ms, Fdbk 74% Expression-Mapped, LPF 2.9 kHz, HPF 140 Hz, Chorus 20%)` → `Stereo Limiter (-3 dBFS ceiling)`.
- **Character:** Safe, warm feedback runaway that blooms musically when riding an expression pedal on `Feedback` and `Delay Time`.

---

## Hardware Controller & Preset Mapping

### M-VAVE Tank-G / Tank-B (Analog Delay & Mod Rig)
- **Slot A (Comp/Boost):** Light drive/boost (`VOL` 62%, `DRIVE` 10%) if placing BBD warmth ahead of a clean amp.
- **Slot B (Amp):** Clean Top Boost or Blackface Clean (`GAIN` 32%, `TREB` 60%, `MID` 54%) to let modulated repeats sparkle.
- **Slot D (Modulation):** If using a single non-modulated delay block on hardware, pair **Chorus** (`RATE` 20%, `DEPTH` 28%, `MIX` 25%) right before `DELAY` to recreate DMM Chorus character.
- **Slot F (Delay):** Select **Analog / Tape Delay** (`TIME` 346 ms or 430 ms, `FDBK` 36%, `MIX` 34%, Tone/Warmth darkened to ~35–40%).

### M-VAVE Black Box (Stereo Ambient & Pre-Amp Setup)
- **DLY Module:** Select `Analog` / `BBD` mode (`TIME` 380–450 ms, `FDBK` 40%, `MIX` 32%).
- **MOD Sync:** Engage subtle `Vibrato` or `Chorus` (`DEPTH` 22%, `SPEED` 18%) to simulate clock pitch drift across repeats.
- **EQ/Cab Tip:** Set global `Cab LPF` around `7.5 kHz` so compander saturation and analog repeats retain vintage mid-focused warmth in direct FOH or headphones.
