# Revv Generator 120 MkIII (`Purple` & `Red` Aggression) Routing Guide

This guide outlines Ultrarig signal-chain routing, **4-channel Blue/Green/Purple/Red** gain staging, **3-stage `Aggression`** switching (`0 / 1 / 2`), **`Wide / Bright / Fat`** tone-shaping toggles, `Two Notes DynIR` / `V30 + G12H-75 Creamback` speaker blending, and hardware preset mappings modeled after the **Revv Generator 120 MkIII** Canadian modern high-gain head.

---

## Amplifier Topology: `Purple` Precision vs. `Red` High-Gain Density

Designed in Canada for ultra-clear studio tracking and modern progressive/death metal without mandatory external overdrive pedals, the **Generator 120 MkIII** splits its primary heavy voices across two famous channels:

- **Channel 1 (`Blue` Clean) & Channel 2 (`Green` Crunch):** Clean stays punchy and pedal-friendly (`Wide` switch adds rich low-end harmonic fullness); `Green` spans vintage edge-of-breakup through hot-rodded hard-rock crunch (`Drive` toggle).
- **Channel 3 (`Purple` — Signature Tight Progressive Metal):** The benchmark voice for modern 7- and 8-string rhythm tracking. Delivers surgical midrange clarity (`750 Hz–1.8 kHz`), snappy pick-attack tracking, and zero low-end bloom even on Drop-F# chords!
- **Channel 4 (`Red` — Thick Saturated Lead & Modern Wall):** Adds massive low-mid density (`250 Hz–650 Hz`) and singing upper-harmonic compression—built for blistering legato leads, huge melodic death metal choruses, and thick American metal saturation.
- **3-Position `Aggression` Switch (`Off / Mode 1 / Mode 2`):** Alters gain structure and upper-mid clipping hardness independently on Channels 3 and 4:
  - **`Off` (`Stock`):** Open, organic rock/fusion saturation with dynamic pick touch.
  - **`Mode 1` (`Blue/Purple Tight`):** Focused modern metal saturation with crisp string separation (favored for complex progressive chords).
  - **`Mode 2` (`Red Saturation`):** Maximum harmonic compression and sustain (favored for singing leads and raw extreme metal).
- **`Bright`, `Cut`, and `Fat` Voicing Switches:** `Cut` acts as a high-pass filter tightening sub-100 Hz input rumble *before* distortion; `Fat` injects chewy low-mid body for thinner single-coils/passive guitars; `Bright` lifts upper pick snap (`>2.8 kHz`).

---

## Recommended Ultrarig Revv Generator Chain

```
[Active/Passive 7- or 8-String Guitar (Fishman Fluence / Bare Knuckle)]
   │
   ▼
[Fast Sidechain Noise Gate] ──► Keyed from Dry DI, Threshold -45 dB, Hold 12 ms, Rel 30 ms
   │
   ▼
[Optional Pre-OD Boost] ──► Usually OFF on Purple Mode 1 (use Cut switch instead!)
   │                        Engage Precision OD (Drive 0%) ONLY on Red Ch4 downtuned rhythms!
   ▼
[Revv Generator 120 MkIII Preamp Model]
   ├─► Ch3 Purple (Gain 48–60%, Aggression 1, Cut ON, Fat OFF) ──► Tight Prog Rhythm!
   └─► Ch4 Red (Gain 54–66%, Aggression 1/2, Fat ON for Solos) ──► Liquid Saturated Lead!
   │
   ▼
[120W 6L6GC Power Stage] ──► Depth 52–60% | Presence 54–62% (Zero Power-Tube Sag)
   │
   ▼
[Revv 4x12 / 2x12 V30 + G12H-75 Creamback Cab IR] ──► SM57 Cap + R121 Ribbon Blend
   │
   ▼
[Post-Cab Surgical EQ] ──► HPF 82 Hz (18 dB/oct) + LPF 7.8 kHz
```

### `Purple` Gain Rule (`Don't Over-Saturate Mode 1/2`)
When `Aggression` is set to **`Mode 1` or `Mode 2`**, keeping `Channel Gain` around **`45–56%`** delivers far heavier perceived punch than diming Gain at `85%`. Over-gaining `Purple` compresses away the crisp pick transient that makes Revv riffs cut cleanly through double-kick drums!

---

## Parameter Specifications

| Stage / Parameter | Ch 1/2 (`Blue/Green`) | Ch 3 (`Purple` Rhythm) | Ch 4 (`Red` Lead / Thick Metal) | Technical Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Input Gate Thresh** | Bypass (`Blue`) / `-54 dB` | `-45 dB` to `-40 dB` | `-44 dB` | Locks silent gaps on rapid staccato riffs |
| **Pre-OD Boost** | OFF (`Blue`) / Klon (`Green`) | **OFF** (`Cut` handles tightness) | Optional TS (`Drive 0%`) | Preserves organic dynamic pick response on `Purple` |
| **Aggression Switch** | `Drive` toggle (`Green`) | `Mode 1` (Tight Prog) / `Mode 2` | `Mode 1` (Lead) / `Mode 2` (Heavy) | Selects open vs. focused modern clipping density |
| **Preamp Gain** | $24\% - 48\%$ | $46\% - 58\%$ | $54\% - 66\%$ | Keeps extended chords clear while packing maximum sustain |
| **Bass** | $52\%$ | $46\% - 54\%$ | $42\% - 50\%$ | Balances sub-slam without muddying low-F# power chords |
| **Middle** | $54\%$ | $56\% - 66\%$ | $60\% - 70\%$ | Drives vocal midrange focus (`Red` leads) and djent snap |
| **Treble** | $58\%$ | $54\% - 62\%$ | $50\% - 58\%$ | Sets upper pick edge (`lower slightly if Bright ON`) |
| **Voicing Switches** | `Wide ON` (`Blue`) | `Cut ON` / `Fat OFF` | `Fat ON` (Leads) / `Cut ON` (Drop) | Sculpts low-end tightness vs. thick harmonic warmth |
| **Depth / Presence** | `48% / 54%` | `56% / 58%` | `50% / 52%` | Shapes `4x12` negative-feedback thump and air |
| **Cab IR Blend** | `2x12 Creamback` | `Revv 4x12 V30 + H-75` (`57+421`) | `V30 + R121 Ribbon` | Pairs tight British/US punch without `4 kHz` digital fizz |

---

## Curated Ultrarig Scenes

### 1. Ch3 `Purple` Mode 1 Modern Djent & Prog Rhythm
- **Target Use:** Drop-G# / Drop-C# progressive metal, syncopated staccatos, and crisp polyrhythmic palm mutes.
- **Chain:** `Fast Gate (-44 dB)` → `Revv Ch3 Purple (Gain 50%, Aggression 1, Cut ON, Fat OFF, Bass 48%, Mid 60%, Treb 58%, Depth 56%, Pres 58%)` → `Revv 4x12 V30 + G12H-75 Creamback IR` → `HPF 82 Hz / LPF 7.8 kHz`.
- **Character:** Surgical, mix-ready Canadian clarity where every pick stroke cuts cleanly through dense mixes.

### 2. Ch4 `Red` Mode 2 Liquid Metal Lead & Solo
- **Target Use:** Soaring shred solos, sweep arpeggios, and expressive high-register bends over heavy rhythms.
- **Chain:** `Gate (-45 dB)` → `Revv Ch4 Red (Gain 60%, Aggression 2, Fat ON, Bass 44%, Mid 66%, Treb 54%, Pres 52%)` → `V30 + Royer R121 Ribbon IR` → `Micro-Pitch (±6 cents, 16% Mix)` → `Stereo Tape Delay (380 ms, Mix 24%)` → `Warm Plate (1.6 s)`.
- **Character:** Thick, sustaining violin-like harmonic density with warm, fatigue-free upper mids.

### 3. Ch2 `Green` Hot-Rodded Rock Crunch (`Drive ON`)
- **Target Use:** Classic-to-modern hard rock power chords, dynamic blues-rock riffs, and open chord anthems.
- **Chain:** `Revv Ch2 Green (Gain 52%, Drive ON, Bass 52%, Mid 62%, Treb 58%)` → `2x12 Creamback H-75 IR (U47 + SM57)` → `Short Studio Room (0.9 s)`.
- **Character:** Elastic, chewy rock overdrive that cleans up gracefully with lighter picking.

### 4. Ch1 `Blue` Wide Clean & Ambient Shimmer
- **Target Use:** Glassy clean tapping passages (`Wide ON`), chorus-washed intros, and pedal-platform clean beds.
- **Chain:** `Revv Ch1 Blue (Gain 28%, Wide ON, Bass 54%, Mid 50%, Treb 60%)` → `2x12 Creamback Clean IR` → `Analog Stereo Chorus (0.35 Hz, 26%)` → `Dotted-1/8 Delay (365 ms)` → `Lush Hall (3.2 s)`.
- **Character:** Big, rich clean headroom with wide low-mid fullness.

---

## Hardware Controller & Preset Mapping

### M-VAVE Tank-G / Tank-B (Modern 3-Channel Canadian High-Gain Rig)
- **Preset 1 (Blue Clean):** High-headroom clean (`GAIN 24%`) + `CHORUS` (`25%`) + `HALL REV` (`30%`).
- **Preset 2 (Purple Tight Rhythm):** `GATE` fast (`58%`) + `PRE-OD` (`DRIVE 0%, VOL 80%` mimicking `Cut ON`) → `AMP` Modern High-Gain (`GAIN 50%`, `MID 62%`, `BASS 48%`) → `IR` `Revv_V30_Creamback_H75.wav` (`HPF 82 Hz`, `LPF 7.8 kHz`).
- **Preset 3 (Red Saturated Lead):** `AMP` High-Gain (`GAIN 62%`, `MID 66%`, `TREB 54%`) → `IR` `V30_R121_Warm.wav` → `DLY` `380 ms` (`MIX 24%`) + `REV` Plate (`MIX 20%`).

### M-VAVE Black Box (Extended-Range Direct & Two Notes DynIR Setup)
- **NOISE GATE:** Engage tightly (`45–54`) on Ch3 `Purple` staccatos; lower slightly (`30–38`) on Ch4 `Red` solos to preserve note sustain.
- **CAB / IR Slot:** Pair Black Box's modern high-gain model with `Revv_4x12_V30_H75_SM57_R121.wav` (`LEVEL 85%`, `HPF 82 Hz`, `LPF 7.8 kHz`) for studio-ready modern prog clarity.
