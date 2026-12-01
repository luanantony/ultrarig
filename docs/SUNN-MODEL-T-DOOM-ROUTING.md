# Sunn Model T (1st Gen Red Knob) & Parallel `6550` Doom Wall Routing Guide

This guide outlines Ultrarig signal-chain routing, linked **`Brite` + `Normal` Channel Blending**, high-headroom **`4x 6550`** power-tube saturation, **Life Pedal / ProCo RAT / Green Russian Big Muff** fuzz stacking, `4x12` + `2x15` dual-cabinet IR mixing, and hardware preset mappings modeled after the **1973–1975 1st-Gen Sunn Model T** (*Sunn O)))*, *Boris*, *Earth*, *Sleep / High on Fire*).

---

## Amplifier Topology & `6550` Sub-Earthquake Architecture

Before Sunn released the solid-state Beta Lead or 90s Red-Fender reissue, the **1st-Generation "Red Knob" Model T** combined a Fender-derived tone stack with a massive, ultra-linear **150W `4x 6550` Hi-Fi power section** originally built for arena bass and guitar alike:

- **Linked `Brite` & `Normal` Channels (`Both` Input Blending):** Just like a Plexi or Hiwatt, the Model T has two parallel input voices:
  - **`Normal` Channel:** Thick, cavernous low-mid weight ($80\text{ Hz} - 420\text{ Hz}$) with round, dark high-end response.
  - **`Brite` Channel:** Sharp, glassy upper-mid bite ($1.8\text{ kHz} - 5.2\text{ kHz}$) that keeps downtuned `Drop-A / B-Standard` chords from collapsing into pure mud.
  - **Blended (`Normal 60% + Brite 45%`):** Balances seismic sub-bass heft against slicing pick definition before hitting the **phase-inverter breakup**!
- **Preamp Cleanliness vs. `6550` Power-Stage Saturation:** Because the Model T's preamp has huge clean headroom, turning `Master` low (`25%`) sounds surprisingly clean and neutral. Cranking **`Master` past `60–80%`** (or slamming the front end with a **RAT / Life Pedal Octave-Distortion**) drives the `12AU7` cathode-follower phase inverter and **`6550` quad** into slow, roaring, tectonic overload.
- **`4x12` Guitar Cab + `2x15` Bass/Sub Cab Parallel IR Stack:** Classic doom rigs pair a **`4x12` Celestion G12T-75 / V30** (upper crunch and midrange roar) with a **`2x15` Electro-Voice EVM15L / JBL D140** (subterranean `55 Hz–120 Hz` air movement)—requiring careful sub-millisecond phase alignment inside Ultrarig!

---

## Recommended Ultrarig Doom & Fuzz Chain

```
[Les Paul / SG / Baritone in Drop-A or C-Standard (Heavy Gauge .013–.068)]
   │
   ▼
[Analog Octave + RAT Stack (EarthQuaker Life Pedal / Green Russian Big Muff)]
   │  Stage 1: Optional Analog Upper-Octave (+1 Oct Parallel 35–55%)
   │  Stage 2: ProCo RAT LM308 (Dist 65–85%, Filter 55–70%) OR Green Russian Muff
   │  (Keep Noise Gate OFF or Ultra-Low -60 dB so endless feedback blooms!)
   ▼
[Sunn Model T (1st-Gen Linked Input)]
   │  Normal Vol: 58–75% | Brite Vol: 42–62%
   │  Bass: 48–62% | Mid: 55–70% | Treble: 52–65% | Master: 65–85% (Cranked 6550 Sag!)
   ▼
[Dual-Cabinet Phase-Aligned IR Matrix]
   ├─► IR Slot A (Upper Bite): 4x12 V30 / Greenback (SM57 + R121, HPF 80 Hz)
   └─► IR Slot B (Sub Wall):   2x15 Sunn / JBL D140 (U47 FET, HPF 48 Hz, LPF 3.8 kHz!)
   │     (Verify 0.1–0.4 ms align between Slot A and Slot B for max 90 Hz chest weight!)
   ▼
[Post-Cab Sub Guard & Hall] ──► Brickwall Sub Guard HPF 48 Hz + Dark Cathedral/Plate (Optional)
```

### Controlling `2x15` + Fuzz Mud (`HPF 48 Hz` & `4x12` Crossover)
Do **not** run a Green Russian Big Muff + dimed Model T `Bass` (`90%+`) straight into an unfiltered full-range `2x15` IR without a **`45–55 Hz` HPF** and moderate `Amp Bass` (`48–58%`) — sub-40 Hz DC-like oscillations choke master buses and mud out the rhythm section. Rolling `LPF 3.8 kHz` on the `2x15` sub cab IR while leaving the `4x12` at `7.2 kHz` creates massive, focused doom power!

---

## Parameter Specifications

| Stage / Parameter | Earth / Clean-Edge Drone | Life Pedal / Sunn O))) Drone | High on Fire / Sleep Sludge | Technical Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Pre-Amp Pedals** | `Analog Delay / Tremolo` | `Octave + RAT` (`Filter 62%`) | `Green Russian Muff` / `Boost` | Drives clean-headroom Model T into roaring `6550` saturation |
| **Normal Volume** | $55\% - 65\%$ | $62\% - 75\%$ | $68\% - 80\%$ | Supplies dark, thunderous `80–400 Hz` low-mid foundation |
| **Brite Volume** | $45\% - 55\%$ | $48\% - 62\%$ | $52\% - 65\%$ | Restores upper pick articulation (`1.8–4.5 kHz`) for riff cut |
| **Master Volume** | $55\% - 68\%$ | $72\% - 88\%$ | $75\% - 90\%$ | Pushes `6550` output tubes into elastic power compression |
| **Bass** | $58\%$ | $48\% - 58\%$ | $52\% - 62\%$ | Balances low-string earthquake without turning fuzzy |
| **Middle** | $62\%$ | $64\% - 74\%$ | $60\% - 70\%$ | Keeps Big Muff / RAT chords towering over bass and cymbals |
| **Treble** | $56\%$ | $52\% - 62\%$ | $54\% - 64\%$ | Controls fuzz harshness alongside `Brite` volume |
| **Cab IR A (`4x12`)** | `Greenback 4x12` (`U47`) | `V30 + G12T-75` (`57+121`) | `Orange / Marshall V30` | Carries ferocious midrange grit and upper harmonic sizzle |
| **Cab IR B (`2x15`)** | `2x15 JBL D140` (`-4 dB`) | `2x15 Sunn` (`-2 dB, LPF 3.8 kHz`) | `2x15 EV15L` (`-3 dB`) | Injects subterranean `55–120 Hz` speaker air cleanly |

---

## Curated Ultrarig Scenes

### 1. Monoliths & Dimensions Sub-Earthquake (`Life Pedal` + Model T)
- **Target Use:** Slow drone-doom sustain (*Sunn O)))*, *Boris*), sustained octave power chords, and feedback meditation.
- **Chain:** `Octave-Up (+1 Oct 45%)` → `ProCo RAT LM308 (Dist 78%, Filter 64%)` → `Model T Linked (Normal 72%, Brite 52%, Master 82%, Mid 68%)` → `Phase-Aligned 4x12 V30 + 2x15 Sunn IR (LPF 6.8 kHz)` → `Dark Hall (3.8 s, Wet HPF 220 Hz)`.
- **Character:** Tectonic, harmonically rich wall of sound that vibrates infinitely like a bowed pipe organ.

### 2. Sleep / High on Fire Heavy `Drop-C` Riff Machine
- **Target Use:** Driving stoner-doom riffs (`Dragonaut`, `Snakes for the Divine`), heavy groove bends, and thick solos.
- **Chain:** `Green Russian Big Muff (Sust 65%, Tone 52%)` → `Model T Linked (Normal 66%, Brite 60%, Bass 52%, Mid 70%, Master 74%)` → `4x12 Greenback/V30 + 2x15 EVM15L IR` → `Short Room (0.9 s)`.
- **Character:** Massive, warm midrange authority with crisp pick-attack snap even under double-fuzz saturation.

### 3. Earth 2 / Post-Rock Twangy Clean-Edge Drone (`Telecaster`)
- **Target Use:** Sparse, hypnotic clean-to-edge Western-noir drones (*Dylan Carlson / Earth*) and ambient post-metal.
- **Chain:** `Telecaster` → `Model T Clean-Edge (Normal 56%, Brite 48%, Master 58%)` → `Tube Bias Tremolo (Depth 42%, Rate 3.6 Hz)` → `2x15 JBL D140 + 4x12 Clean IR` → `Vintage Spring Tank (2.2 s)` → `BBD Echo (420 ms)`.
- **Character:** Huge, clear, woody `6550` low-end resonance with glassy Telecaster overtones.

### 4. Bi-Amp Sludge Bass (`Clean Sub <140 Hz` + `Model T Grit >140 Hz`)
- **Target Use:** Doom/sludge bass guitar needing both subterranean PA weight and roaring tube fuzz.
- **Chain:** `140 Hz Crossover` → *Low:* `5:1 Comp + Noble Clean DI` | *High:* `RAT / Muff` → `Model T Cranked` → `4x12 + 8x10 Bass IR (LPF 5.2 kHz)`.
- **Character:** Shakes walls while preserving crisp string growl inside heavy dual-guitar mixes.

---

## Hardware Controller & Preset Mapping

### M-VAVE Tank-G / Tank-B (Doom & Fuzz Stack Rig)
- **Slot A (Fuzz/Distortion):** Engage **Big Muff / RAT fuzz** (`DRIVE 65–75%`, `TONE 48–54%`) ahead of a high-headroom clean/crunch amp slot.
- **Slot B (Amp):** Pick a clean-to-edge **Fender Bassman / Clean UK 100W** model (`GAIN 42–52%`, `BASS 58%`, `MID 66%` so fuzz chords stay thick).
- **Slot E (Cab IR):** Bake or load a **`Sunn_4x12_2x15_PhaseAligned.wav` IR (`HPF 52 Hz`, `LPF 6.8 kHz`)** to get that massive `15"+12"` hybrid doom wall in a single slot!

### M-VAVE Black Box (Fuzz Pedal + Direct Sub-Weight Rig)
- **Noise Gate:** Keep **OFF (`0`)** on sustained drone scenes, or very mild (`20–28`) for staccato stoner riffs.
- **External Fuzz Pairing:** Plug an external `Life Pedal / Big Muff` straight into Black Box (`Clean/Bassman` amp + `2x15/4x12` dual IR) with post-cab `HPF 50 Hz` so subs hit huge without flubbing PA speakers.
