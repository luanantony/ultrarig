# Mesa/Boogie Dual Rectifier & Oversized 4x12 Routing Guide

This guide details the **Orange Vintage vs. Red Modern (Zero-NFB)** channel architecture, **Tube (5U4G) vs. Silicon Diode** rectification switching, **Bold/Spongy Variac** dynamics, **TS9 tightening**, and preset configuration for the **Mesa/Boogie Dual Rectifier** within UltraRig for M-VAVE hardware (Tank-G v1/v2, Tank-B, and Black Box).

---

## 1. Circuit Architecture of the 1992 Dual Rectifier

Released in 1992, the **Mesa/Boogie Dual Rectifier** inverted the traditional Mark IIC+ formula by placing its passive tonestack **after** a roaring 4-stage 12AX7 cascade—unleashing the massive, room-shaking low-end wall heard across 1990s Grunge, Pop-Punk, Nu-Metal, and Modern Metal (**Soundgarden**, **Foo Fighters**, **Blink-182**, **Metallica**, **Dream Theater**).

```
Guitar In ──► [ Optional TS9 / OD808 Tightening Boost (Drive: 5%, Level: 100%) ]
                    │
                    ▼
[ 4-Stage 12AX7 Cascade (Large Low-End Coupling Caps) ] ──► [ Post-Distortion Tonestack (B / M / T) ]
                                                                     │
                                                                     ▼
[ Recto Oversized 4x12 V30 Cab IR ] ◄── [ 4x 6L6GC Power Amp (Orange NFB ON vs. Red Zero-NFB!) ]
                                               ▲
               [ Dual Rectifier Switch: 2x 5U4G Tube Sag OR Silicon Diode Snap + Bold/Spongy Variac ]
```

### 1.1 Orange Vintage vs. Red Modern (The Zero-NFB Secret)

1. **Channel 2 (Orange Vintage Mode):** Keeps Negative Feedback (NFB) active across the 6L6 power tubes. This yields smooth, warm, thick classic-rock/grunge compression and singing solo sustain with controlled upper frequencies.
2. **Channel 3 (Red Modern Mode):** Physically **disconnects the global Negative Feedback loop**! Removing NFB causes the power section's low-frequency resonance ($60\text{ Hz} - 120\text{ Hz}$) and raw upper presence ($> 2.5\text{ kHz}$) to jump dramatically outward, producing the signature gargantuan, chest-pounding "wall of sound."

### 1.2 Dual Rectification & Bold / Spongy Power Scaling

- **Silicon Diodes:** Delivers stiff, instantaneous voltage rails for lightning-fast pick attack and crushing Drop-C palm-mute snap.
- **Vacuum Tube Rectifiers (`2x 5U4G`):** Introduces natural supply voltage sag under heavy transients—rounding brittle highs and adding creamy bloom on solos.
- **Bold vs. Spongy Switch:** `Spongy` drops internal AC mains voltage (emulating a 95V Variac brownout) for spongy, forgiving harmonic warmth; `Bold` provides tight 117V studio stiffness.

### 1.3 Why Modern Players Boost the Red Channel with a TS9 / OD808

Unlike the Mark series or Diezel VH4, a stock Dual Rectifier passes substantial low-frequency sub-bass through its early gain tubes. On fast, downtuned metal riffs, this can sound slightly loose or "boomy." Engaging an **Ibanez TS9 / Maxon OD808** (`DRIVE = 0 - 10%`, `LEVEL = 100%`) ahead of the input filters out flubby sub-$100\text{ Hz}$ mud before clipping, turning the Oversized 4x12 **Celestion Vintage 30** cabinet into a razor-tight metal sledgehammer!

---

## 2. DSP Signal Chain & Processing Topology

```
Guitar In (Passive Humbuckers / Active EMG 81 / 7-String)
   │
   ▼
[ Fast Downward Noise Gate ] (Silences Red Modern idle hiss between breakdowns)
   │
   ├──► [ Optional Front-End TS9 / OD808 Boost ] (Drive 10%, Level 100%, Trims <100 Hz Mud)
   │
   ▼
[ Channel Selector: Ch 1 (Clean/Pushed) | Ch 2 (Orange Vintage) | Ch 3 (Red Modern Zero-NFB) ]
   │
   ▼
[ Post-Distortion 3-Band Tonestack (Bass / Mid / Treble) + Presence ]
   │
   ▼
[ 4x 6L6GC Power Amp + Rectifier Switch (5U4G Tube Sag / Silicon Diodes) + Bold/Spongy ]
   │
   ▼
[ Cabinet IR Convolution: Mesa Oversized 4x12 Rectifier (Celestion V30 Dual-Mic) ] ──► Out
```

---

## 3. Parameter Specifications

| Parameter | Range | Default | Unit | Description |
| :--- | :--- | :--- | :--- | :--- |
| `RECTO_CHANNEL` | `CH1_CLEAN` / `CH2_ORANGE` / `CH3_RED`| `CH3_RED` | mode | Clean, Orange Vintage (NFB ON), or Red Modern (Zero-NFB Explosion). |
| `RECTIFIER_SW` | `SILICON` / `TUBE_5U4G` | `SILICON` | rect | Rigid fast Silicon snap vs. spongy sagging 5U4G vacuum rectifiers. |
| `POWER_VARIAC` | `BOLD` / `SPONGY` | `BOLD` | mode | Full 117V stiffness (`BOLD`) vs. 95V brownout compression (`SPONGY`). |
| `TS9_BOOST` | `OFF` / `ON` | `ON` | bool | Front-end zero-drive TS9 trimming sub-100 Hz flub for metal tracking. |
| `PREAMP_GAIN` | `0` - `100` | `66` | % | Input saturation level feeding 4-stage 12AX7 cascade. |
| `BASS` | `0` - `100` | `48` | % | Post-distortion low shelf (keep `< 55%` on Red Modern + Oversized Cab). |
| `MIDDLE` | `0` - `100` | `44` | % | Classic scooped/barking midrange focus. |
| `TREBLE` | `0` - `100` | `62` | % | High-end bite and upper harmonic grind (feeds Presence control). |
| `PRESENCE` | `0` - `100` | `54` | % | Crucial aggressive upper-treble sweep (aggressive above 50% on Red!). |
| `CAB_IR` | `RECTO_OS_V30` / `TRAD_412`| `RECTO_OS_V30`| file | Oversized Rectifier 4x12 (huge sub-boom) vs. Traditional 4x12 V30. |

---

## 4. Factory Scene Presets

### Scene A: 90s Grunge / Foo Fighters Orange Vintage (5U4G Sag)
- **Concept:** Big, raw, organic 1990s alternative rock wall (*Everlong*, *Superunknown*) blending chewy midrange saturation with warm tube sag.
- **Settings:** `RECTO_CHANNEL = CH2_ORANGE`, `RECTIFIER_SW = TUBE_5U4G`, `POWER_VARIAC = SPONGY`, `TS9_BOOST = OFF`, `PREAMP_GAIN = 68%`.
- **EQ & IR:** `BASS = 52%`, `MIDDLE = 56%`, `TREBLE = 58%`, `PRESENCE = 48%`, `CAB_IR = RECTO_OS_V30`.

### Scene B: Nu-Metal / Pop-Punk Red Modern Wall (Silicon Bold)
- **Concept:** Explosive, massive wide-spectrum rhythm tone capturing early-2000s pop-punk (Blink-182) and nu-metal thunder without front-end boosts.
- **Settings:** `RECTO_CHANNEL = CH3_RED`, `RECTIFIER_SW = SILICON`, `POWER_VARIAC = BOLD`, `TS9_BOOST = OFF`, `PREAMP_GAIN = 72%`.
- **EQ & IR:** `BASS = 54%`, `MIDDLE = 38%` (wide scoop), `TREBLE = 64%`, `PRESENCE = 58%`, `CAB_IR = RECTO_OS_V30`.

### Scene C: Metalcore TS9-Tightened Red (Surgical Breakdown Chugs)
- **Concept:** Razor-tight modern metal rhythm machine using an upstream TS9 boost to tighten the Red channel's massive zero-NFB sub-bass into machine-gun precision!
- **Settings:** `RECTO_CHANNEL = CH3_RED`, `RECTIFIER_SW = SILICON`, `POWER_VARIAC = BOLD`, `TS9_BOOST = ON`, `PREAMP_GAIN = 58%`.
- **EQ & Gate:** `BASS = 42%`, `MIDDLE = 48%`, `TREBLE = 62%`, `PRESENCE = 54%`, Noise Gate at `-28 dBFS`.

### Scene D: Clean Channel Spongy Chime (Channel 1 Warmth)
- **Concept:** Sparkling, warm, dynamic clean tone softened gently by 5U4G tube sag—perfect for clean intros ahead of sudden distortion drops.
- **Settings:** `RECTO_CHANNEL = CH1_CLEAN`, `RECTIFIER_SW = TUBE_5U4G`, `POWER_VARIAC = SPONGY`, `PREAMP_GAIN = 36%`.
- **Space:** Dimension Stereo Chorus (`Mode 2`) + Studio Hall Reverb (`2.4 s`).

---

## 5. Hardware Setup & Mapping

### Tank-G (v1 / v2) Control Assignments
- **Footswitch A:** Scene A (90s Grunge Orange Vintage) / Scene B (Red Modern Wall).
- **Footswitch B:** Scene C (TS9-Tightened Metalcore Breakdown).
- **Footswitch C:** Scene D (Spongy Clean) / TS9 Front-End Boost Toggle.
- **Knob 1 (GAIN):** Preamp Saturation Gain (`PREAMP_GAIN`).
- **Knob 2 (PRESENCE / EQ):** Red Modern Presence Bite / Midrange scoop sweep.
- **Knob 3 (GATE / REVERB):** Noise Gate Tightness / Solo Ambience balance.

### Tank-B Control Assignments
- Heavy rock and metal bassists can run `RECTO_CHANNEL = CH2_ORANGE` (`RECTIFIER_SW = SILICON`, `PREAMP_GAIN = 42%`) strictly above a `150 Hz` clean crossover into `8x10 SVT` IRs for colossal modern grinding distortion with zero sub-bass flub!

### Black Box Desktop Configuration
- **Stereo Dual-4x12 Tracking:** Load `Mesa Oversized 4x12 V30` (Left) and `Mesa Traditional 4x12 V30` (Right) simultaneously for a crushing studio-doubled wall of guitars straight out of XLR outputs!
- **MIDI CC #96:** Instant live toggling between **5U4G Tube Sag** (for expressive lead sustain) and **Silicon Diodes** (for surgical rhythm chugs).
