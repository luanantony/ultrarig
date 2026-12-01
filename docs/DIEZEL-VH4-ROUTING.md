# Diezel VH4 & Herbert 4-Channel German High-Gain Routing Guide

This guide details the surgical 4-channel preamp cascade, **Channel 3 Drop-Tuning Tightness** (no front-end boost required), **Herbert Mid-Cut** parallel notch shaping, **KT77/EL34 high-headroom power dynamics**, and preset configuration for **Diezel VH4** and **Herbert** amplifiers within UltraRig for M-VAVE hardware (Tank-G v1/v2, Tank-B, and Black Box).

---

## 1. Circuit Architecture of German High-Gain Precision

Designed in Munich by Peter Diezel in 1994, the 4-channel **Diezel VH4** redefined high-gain precision. Unlike vintage British plexis or loose dual rectifiers that smear low strings when tuned down, the VH4 maintains surgical chord separation and effortless palm-mute punch—anchoring the signature sounds of **Adam Jones** (Tool), **Matt Bellamy** (Muse), and **James Hetfield** (Metallica).

```
Guitar In (Standard / Drop-D / 7 & 8-String Low Tunings)
   │
   ├──► [ Ch 1: Hi-Fi High-Headroom Clean ] ──────────────────────────┐
   ├──► [ Ch 2: Dynamic Woody British Crunch ] ───────────────────────┼──► [ Herbert Mid-Cut Notch ]
   ├──► [ Ch 3: Surgical Lower-Mid Tight Grind (Adam Jones Icon) ] ───┤             │
   └──► [ Ch 4: Saturated Liquid High-Gain Solo Lead ] ───────────────┘             ▼
                                                                      [ Passive 3-Band Tonestack ]
                                                                                    │
                                                                                    ▼
[ Diezel Front-Loaded 4x12 Cab IR (V30 / G12K-100) ] ◄── [ KT77 / EL34 Power Amp (High Headroom + Deep/Presence) ]
```

### 1.1 The Secret of VH4 Channel 3 & Herbert Mid-Cut

1. **Channel 3 (No Tube Screamer Needed):** Most metal heads need an OD808/TS9 boost out front to trim sub-100 Hz flub. The VH4 Channel 3 handles interstage bass-tightening *internally* across carefully calibrated RC high-pass networks while compressing the dense $400\text{ Hz} - 900\text{ Hz}$ midrange. The result is an authoritative, grinding, chainsaw-tight rhythm wall straight from guitar to input jack!
2. **Diezel Herbert "Mid-Cut" Circuit:** Instead of standard V-scoop graphic EQs that phase-smear tone, the Herbert uses a dedicated parallel phase-inverting notch circuit scooping lower-mid thickness ($380\text{ Hz} - 580\text{ Hz}$) while compensating master level automatically. Engaging **Mid-Cut** transforms thick British crunch into ultra-modern 7- and 8-string precision.
3. **High-Headroom KT77 / EL34 Power Section + Front-Loaded 4x12:** Power tubes run at elevated plate voltage with stiff negative feedback (**Deep** and **Presence**), firing directly into a rigid front-loaded Diezel 4x12 cabinet (Celestion V30 or G12K-100) for razor-fast transient delivery.

---

## 2. DSP Signal Chain & Processing Topology

```
Guitar In (Passive Humbuckers / Bare Knuckle / Active EMG)
   │
   ▼
[ Fast Downward Noise Gate ] (Silences high-gain idle hum on Channels 3 & 4)
   │
   ▼
[ VH4 / Herbert 4-Channel Preamp Matrix (Ch 1 Clean | Ch 2 Crunch | Ch 3 Rhythm | Ch 4 Lead) ]
   │
   ▼
[ Parallel Herbert Mid-Cut Filter (Selectable Frequency & Scoop Intensity + Auto Level Trim) ]
   │
   ▼
[ Passive 3-Band Tonestack (Bass / Middle / Treble) ]
   │
   ▼
[ High-Voltage 4x KT77 Power Stage + Deep (65-95 Hz Resonance) & Presence (>3.2 kHz) ]
   │
   ▼
[ Cabinet IR Convolution: Diezel Front-Loaded 4x12 (Celestion V30 + G12K-100) ] ──► FX Loop ──► Out
```

---

## 3. Parameter Specifications

| Parameter | Range | Default | Unit | Description |
| :--- | :--- | :--- | :--- | :--- |
| `VH4_CHANNEL` | `CH1_CLEAN` / `CH2_CRUNCH` / `CH3_GRIND` / `CH4_LEAD`| `CH3_GRIND` | mode | Selects one of the four independent Diezel preamp channels. |
| `PREAMP_GAIN` | `0` - `100` | `64` | % | Gain cascade density (Channel 3 excels at `55% - 72%`). |
| `HERBERT_MID_CUT`| `OFF` / `ON` | `OFF` | bool | Engages parallel Herbert notch scoop for modern metal clarity. |
| `MID_CUT_DEPTH` | `0` - `100` | `55` | % | Depth of the $450\text{ Hz}$ midrange scoop when Mid-Cut is active. |
| `BASS` | `0` - `100` | `56` | % | Tone stack low-end foundation. |
| `MIDDLE` | `0` - `100` | `62` | % | Lower-mid grind focus (push high on Ch 3 for Tool/Adam Jones bark). |
| `TREBLE` | `0` - `100` | `58` | % | Upper-harmonic attack and pick articulation. |
| `DEEP` | `0` - `100` | `68` | % | Power amp NFB sub-bass cabinet punch ($70\text{ Hz} - 95\text{ Hz}$). |
| `PRESENCE` | `0` - `100` | `60` | % | Power amp NFB upper-treble snap. |
| `POWER_TUBE` | `EL34` / `KT77` | `KT77` | tube | `EL34` = chewy British mids; `KT77` = massive high-headroom slam. |
| `CAB_IR` | `DIEZEL_V30` / `DIEZEL_K100` | `DIEZEL_V30`| file | Front-loaded 4x12 Diezel speaker cabinet impulse response. |

---

## 4. Factory Scene Presets

### Scene A: Tool Adam Jones Channel 3 Grind (Drop-D Tightness)
- **Concept:** Massive, percussive, woody lower-midrange grind heard on *Lateralus* and *10,000 Days*—tight, articulate chords with zero front-end overdrive mud.
- **Settings:** `VH4_CHANNEL = CH3_GRIND`, `HERBERT_MID_CUT = OFF`, `PREAMP_GAIN = 64%`, `POWER_TUBE = KT77`.
- **EQ & Power:** `BASS = 54%`, `MIDDLE = 74%`, `TREBLE = 56%`, `DEEP = 70%`, `PRESENCE = 58%`.
- **Cabinet IR & Space:** `DIEZEL_V30` front-loaded IR + subtle short analog delay (`320 ms`, `18%` mix for spacious solos).

### Scene B: Diezel Herbert Mid-Cut Modern Djent (7/8-String Precision)
- **Concept:** Ultra-tight, aggressive modern extended-range rhythm machine combining deep `KT77` chest slam with scooped `Herbert` clarity.
- **Settings:** `VH4_CHANNEL = CH3_GRIND`, `HERBERT_MID_CUT = ON`, `MID_CUT_DEPTH = 65%`, `PREAMP_GAIN = 68%`.
- **Cabinet IR & Gate:** `DIEZEL_K100` blended with `DIEZEL_V30`, Noise Gate at `-30 dBFS`.

### Scene C: VH4 Channel 1 Pristine Hi-Fi Clean (Matt Bellamy / Studio Clean)
- **Concept:** Uncompressed, crystal-clear, expansive clean channel capable of powering stereo choruses, shimmers, and complex jazz/prog chords cleanly.
- **Settings:** `VH4_CHANNEL = CH1_CLEAN`, `PREAMP_GAIN = 34%`, `BASS = 52%`, `MIDDLE = 54%`, `TREBLE = 64%`.
- **Space:** Eventide H3000 Micro-Pitch Detuner ($\pm 9\text{ cents}$) + Studio Hall Reverb (`2.4 s`).

### Scene D: Channel 4 Saturated Liquid Lead (Endless Singing Solo)
- **Concept:** Thick, violin-like saturated lead channel bursting with smooth upper harmonics and effortless sustain.
- **Settings:** `VH4_CHANNEL = CH4_LEAD`, `PREAMP_GAIN = 74%`, `MIDDLE = 72%`, `DEEP = 55%`, `POWER_TUBE = EL34`.
- **Space:** Dotted-8th Stereo Modulated Tape Delay (`415 ms`, `30%` feedback) + Plate Reverb.

---

## 5. Hardware Setup & Mapping

### Tank-G (v1 / v2) Control Assignments
- **Footswitch A:** Scene A (Adam Jones Ch 3 Grind) / Scene B (Herbert Mid-Cut Djent).
- **Footswitch B:** Scene C (VH4 Hi-Fi Clean).
- **Footswitch C:** Scene D (Ch 4 Singing Lead) / Mid-Cut Toggle.
- **Knob 1 (GAIN):** Channel Preamp Gain (`PREAMP_GAIN`).
- **Knob 2 (DEEP):** Power Section Cabinet `DEEP` Thump (`0%` to `100%`).
- **Knob 3 (FX / GATE):** Noise Gate tightness / Delay Loop mix.

### Tank-B Control Assignments
- **Paul D'Amour / Justin Chancellor Bass Overlap:** Bassists playing progressive metal or heavy rock can deploy `VH4_CHANNEL = CH3_GRIND` (`PREAMP_GAIN = 45%`, `POWER_TUBE = KT77`) strictly above a `150 Hz` clean crossover for surgical, pick-articulate Tool-inspired bass distortion!

### Black Box Desktop Configuration
- **Stereo Front-Loaded Dual-IR:** Pair `DIEZEL_V30` (Left) and `DIEZEL_K100` (Right) for colossal German studio wall-of-sound stereo weight.
- **MIDI CC #94:** Dedicated footswitch engagement of **Herbert Mid-Cut** instantaneously across Channels 2, 3, or 4!
