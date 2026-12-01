# Orange Rockerverb & OR120 British High-Gain Routing Guide

This guide details the iconic **6-position FAC coupling switch**, **active Baxandall EQ** (OR120), **4-stage Dirty cascade** (Rockerverb MkIII), **PPC412 Baltic birch cabinet** acoustics, and preset configuration for **Orange** amplifiers within UltraRig for M-VAVE hardware (Tank-G v1/v2, Tank-B, and Black Box).

---

## 1. Circuit Architecture of Classic vs. Modern Orange Amplifiers

British Orange amplifiers occupy a distinctive sonic space between Marshall's upper-mid bark and Mesa's scooped saturation—delivering massive, dense lower-midrange wool, fuzzy harmonic sustain, and commanding speaker-cabinet authority.

```
--- VINTAGE ORANGE OR120 (1972 "Pics Only" Non-Master-Volume) ---
Guitar In ──► [ 6-Position FAC Coupling Capacitor Switch ] ──► [ V1B Gain ]
                                                                     │
[ PPC412 V30 Cab IR ] ◄── [ 4x EL34 Power Amp (Low NFB) ] ◄── [ Active Baxandall Bass/Treble EQ ]

--- MODERN ORANGE ROCKERVERB 100 MkIII (Dual-Channel High Gain) ---
Guitar In
   ├──► [ Clean Channel: Warm 2-Band Non-Master Clean-to-Crunch ] ─────────┐
   └──► [ Dirty Channel: 4-Stage 12AX7 Cascade + Passive Bass/Mid/Treble ] ┼──► [ 12AT7 Tube Spring ] ──► [ 4x EL34 + Attenuator Sag ]
```

### 1.1 The OR120 6-Position FAC & Baxandall Tonestack

1. **FAC Switch (Frequency Attenuation Control):** Unlike normal Bright switches, the OR120 uses a 6-way rotary selector changing the series coupling capacitance between the input and second tube stage:
   - **Position 1 (Maximum Sub-Weight):** Passes extreme low-end fundamentals straight into power distortion—forging the wooly, rumbling Stoner and Doom Metal wall of sound (Sleep, Kyuss, Electric Wizard).
   - **Position 3–4 (Balanced Classic Rock):** Trims excess sub-flub while keeping thick British crunch.
   - **Position 6 (Tight Cutting Bite):** Cuts bottom end heavily for crisp funk/indie rhythms and tight metal lead definition.
2. **Active Baxandall EQ:** Instead of passive lossy tone pots, the OR120 filters Bass and Treble inside an active feedback network. Setting both Bass and Treble past noon creates a wide midrange scoop; pulling them back focuses thick, singing midrange punch.

### 1.2 Rockerverb MkIII Dirty Cascade & Baltic Birch PPC412

- **4-Stage Dirty Channel:** Cascades four 12AX7 stages into a passive 3-band EQ, yielding tight, saturated modern rock and metal distortion (Jim Root, Mastodon, Deftones) without losing the characteristic Orange fuzzy lower-mid grain.
- **Orange PPC412 Cabinet IR:** Built from extra-thick 18 mm 13-ply high-density Baltic birch with skid feet that couple directly to stage floors, projecting huge low-end thump through four Celestion Vintage 30 drivers.

---

## 2. DSP Signal Chain & Processing Topology

```
Guitar In (Humbuckers / P90s / Drop-C Stoner Rigs)
   │
   ▼
[ Optional Front-End Fuzz / Mid-Overdrive: Green Russian Muff OR Boss SD-1 ]
   │
   ▼
[ Amp Model Selector: Vintage OR120 (FAC + Baxandall) OR Rockerverb MkIII (Clean / Dirty) ]
   │
   ▼
[ 4x EL34 Output Stage + Power Attenuator / Half-Power Tube Compression ]
   │
   ▼
[ Integrated 12AT7-Driven Spring Reverb Tank ]
   │
   ▼
[ Orange PPC412 (Celestion V30) OR PPC212 Open-Back IR Convolution ] ──► Stereo Out
```

---

## 3. Parameter Specifications

| Parameter | Range | Default | Unit | Description |
| :--- | :--- | :--- | :--- | :--- |
| `AMP_MODEL` | `OR120_VINTAGE` / `RV_CLEAN` / `RV_DIRTY`| `RV_DIRTY` | mode | Vintage FAC Baxandall (`OR120`) vs. Rockerverb Clean/Dirty. |
| `FAC_POSITION` | `1` to `6` | `3` | pos | OR120 coupling capacitor selector (`1` = max doom sub; `6` = tight mid). |
| `PREAMP_GAIN` | `0` - `100` | `68` | % | Input gain feeding V1/V2 saturation stages. |
| `BASS` | `0` - `100` | `58` | % | Active Baxandall low shelf (`OR120`) or passive bass (`Rockerverb`). |
| `MIDDLE` | `0` - `100` | `64` | % | Midrange bark (`Rockerverb` channel only). |
| `TREBLE` | `0` - `100` | `54` | % | Upper-harmonic bite and fuzz-sizzle control. |
| `ATTEN_DRIVE` | `0` - `100` | `60` | % | Power amp EL34 output saturation simulating cranked attenuator sag. |
| `SPRING_REVERB`| `0` - `100` | `20` | % | Built-in 12AT7 tube-driven spring reverb wet level. |
| `CAB_IR` | `PPC412_V30` / `PPC212_G12H` | `PPC412_V30`| file | Heavy Baltic birch 4x12 or 2x12 cabinet impulse response. |

---

## 4. Factory Scene Presets

### Scene A: OR120 Vintage FAC Crunch (Classic 70s Stoner & Hard Rock)
- **Concept:** Raw, wooly, dynamic 1972 British crunch that blooms with thick lower-mid sustain and organic power-tube compression.
- **Settings:** `AMP_MODEL = OR120_VINTAGE`, `FAC_POSITION = 3`, `PREAMP_GAIN = 66%`, `ATTEN_DRIVE = 72%`.
- **EQ & IR:** `BASS = 52%`, `TREBLE = 58%`, `CAB_IR = PPC212_G12H` (or `PPC412_V30`).
- **Space:** Subtle 12AT7 Spring Reverb (`14%` mix).

### Scene B: Rockerverb MkIII Heavy Modern Dirt (Mastodon / Jim Root)
- **Concept:** Massive, saturated, modern heavy rock and metal rhythm wall retaining tight pick attack and thick British midrange punch.
- **Settings:** `AMP_MODEL = RV_DIRTY`, `PREAMP_GAIN = 74%`, `BASS = 54%`, `MIDDLE = 68%`, `TREBLE = 56%`, `ATTEN_DRIVE = 55%`.
- **Tightening Option:** Engage Noise Gate (`-32 dBFS`) + optional light TS9 boost for Drop-B metal chugs.
- **Cabinet IR:** `PPC412_V30`.

### Scene C: Sleep / Kyuss Fuzz-Infused Riff Wall (FAC Position 1 Doom)
- **Concept:** Earth-shaking, tectonic C-standard / Drop-B doom and desert-rock sustain pushing a Green Russian Muff straight into a roaring OR120!
- **Settings:** Upstream Green Russian Fuzz (`DRIVE = 65%`) $\to$ `AMP_MODEL = OR120_VINTAGE`, `FAC_POSITION = 1`, `PREAMP_GAIN = 78%`, `BASS = 68%`, `TREBLE = 44%`.
- **Cabinet IR:** `PPC412_V30` blended with `4x15 Sludge` low-end IR.

### Scene D: Orange Clean Headroom & Tube Spring (Warm British Jangle)
- **Concept:** Fat, warm, three-dimensional clean channel tone with glassy high-mid chime and lush 12AT7 tube spring ambiance.
- **Settings:** `AMP_MODEL = RV_CLEAN`, `PREAMP_GAIN = 38%`, `BASS = 56%`, `TREBLE = 64%`, `SPRING_REVERB = 32%`.
- **Space:** Warm Stereo Tape Delay (`410 ms`, `24%` feedback).

---

## 5. Hardware Setup & Mapping

### Tank-G (v1 / v2) Control Assignments
- **Footswitch A:** Scene A (OR120 Vintage FAC 3) / Scene B (Rockerverb MkIII Heavy Dirt).
- **Footswitch B:** Scene C (Sleep / Kyuss Doom Riff Wall).
- **Footswitch C:** Scene D (Orange Clean + Tube Spring) / Fuzz Push Toggle.
- **Knob 1 (GAIN):** Preamp Saturation Gain (`PREAMP_GAIN`).
- **Knob 2 (EQ / FAC):** Sweeps OR120 `FAC_POSITION` (`1` doom bottom to `6` tight mid cut)!
- **Knob 3 (REVERB):** 12AT7 Internal Spring Reverb blend.

### Tank-B Control Assignments
- **Famous Orange Bass Heritage (AD200B / OB1 Vibe):** Bassists seeking massive thick stoner/indie rock tube bass grind can run `AMP_MODEL = OR120_VINTAGE`, `FAC_POSITION = 2`, `PREAMP_GAIN = 48%` strictly above a `140 Hz` parallel clean sub crossover!

### Black Box Desktop Configuration
- **Stereo Cabinet Blend:** Combine `Orange PPC412 V30` (tight punch) on Left Output with `Matamp 4x15` or `G12M Greenback` (loose low-end fuzz wool) on Right Output for colossal studio doom walls!
