# Tenor Guitar & Baritone Ukulele Electroacoustic Routing Guide

This guide details medium-scale 4-string acoustics (**CGDA fifths**, **GDAE Irish**, and **DGBE Baritone** tunings), compact parlor cavity resonance control ($180\text{ Hz} - 255\text{ Hz}$), steel-vs-nylon transducer shaping, and preset architecture for **Tenor Guitars** and **Baritone Ukuleles** within UltraRig for M-VAVE hardware (Tank-G v1/v2, Tank-B, and Black Box).

---

## 1. Acoustic Profile & Tuning Heritage

Bridging the tonal world between mandolin/ukulele brightness and full-sized guitar warmth, **4-String Tenor Guitars** and **Baritone Ukuleles** share compact ~51 cm to 58 cm scale lengths and streamlined chord voicings.

```
Tenor Guitar (CGDA Standard Fifths):  C3 (130.8 Hz) | G3 | D4 | A4   [ Tiny Grimes Jazz / Folk ]
Tenor Guitar (GDAE Irish / Octave):   G2 (98.0 Hz)  | D3 | A3 | E4   [ Celtic / Bouzouki Chime ]
Baritone Ukulele (DGBE Fourths):      D3 (146.8 Hz) | G3 | B3 | E4   [ Top 4 Strings of Guitar ]
```

### 1.1 Critical Electroacoustic Obstacles

1. **Compact Parlor Boxiness ($180\text{ Hz} - 255\text{ Hz}$):** Small mahogany, koa, and spruce soundboxes exhibit strong resonant peaks centered between $190\text{ Hz}$ and $245\text{ Hz}$. Under-saddle piezos amplify this hollow "cardboard" resonance heavily, causing stage monitor feedback and muddy chord transitions.
2. **Steel Pick Clack vs. Nylon Plastic Quack:**
   - **Steel-String Tenor Guitars:** Rapid flatpicking on taut steel fifths creates sharp transient spikes ($3.6\text{ kHz} - 5.8\text{ kHz}$).
   - **Nylon/Fluorocarbon Baritone Ukuleles:** Wide-excursion nylon trebles and silver-wound $D_3/G_3$ basses emit nasal synthetic piezo coloration around $2.9\text{ kHz} - 3.4\text{ kHz}$.
3. **Electric Tenor Open-Fifths Advantage:** When played through vintage amps (like an **Eastwood Warren Ellis** or **Fender Electric Tenor**), tuning in fifths eliminates dissonant muddy thirds in power-chord shapes—making overdrive saturation remarkably clear and orchestral!

---

## 2. DSP Signal Chain & Processing Topology

```
Tenor Guitar / Baritone Uke In (Piezo / Internal Mic / Magnetic Single-Coil)
   │
   ▼
[ High-Z 1MΩ Buffer & High-Pass Filter (CGDA/DGBE: 100 Hz | Irish GDAE: 72 Hz) ]
   │
   ▼
[ Fast Transient Limiter (Attack: 0.9 ms) ] (Tames bright steel plectrum strums)
   │
   ▼
[ Surgical Parlor & Piezo EQ ]
   ├── Band 1: Cavity Boom Notch @ 215 Hz (Q = 5.5, -6.5 dB - Eliminates hollow boxiness)
   ├── Band 2: Piezo Quack Dip @ 3.1 kHz (Q = 2.8, -4.0 dB - Softens plastic/metallic harshness)
   └── Band 3: Acoustic Air Polish (+2.0 dB @ 10 kHz)
   │
   ▼
[ Parlor Mahogany / Koa Concert Body IR Convolution ] (Martin 0-18T / Baritone Koa Uke IR)
   │
   ▼
[ Optional Electric Tenor Preamp (Tweed / Vox AC15 Edge) ] ──► [ Wood Room / Spring Reverb ] ──► Out
```

---

## 3. Parameter Specifications

| Module | Parameter | Tenor Guitar (Steel) | Baritone Uke (Nylon) | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Input Filter**| High-Pass Filter | `72 Hz` (GDAE) / `100 Hz`| `110 Hz` (18 dB/oct)| Clears stage thump while preserving low $G_2$ or $C_3/D_3$. |
| **Peak Limiter**| Attack / Ceiling | `0.8 ms` / `-4.0 dBFS`| Bypass / Soft `-5 dB`| Clamps energetic flatpick strums cleanly. |
| **Box Notch** | Freq / Q / Gain | `215 Hz` / `Q=5.5` / `-6.5 dB`| `235 Hz` / `Q=6.0` / `-6 dB`| Removes hollow small-body cavity boom and feedback. |
| **Piezo Tamer**| Freq / Q / Gain | `3.6 kHz` / `Q=2.8` / `-3.5 dB`| `2.9 kHz` / `Q=3.0` / `-4.5 dB`| Softens steel pick glare or nylon piezo quack. |
| **Body IR** | Impulse Response | `Martin_018T_Parlor.wav` | `Baritone_Koa_KM184.wav`| Restores warm acoustic wood timber to direct pickups. |
| **Optical Comp**| Ratio / Attack | `2.5:1` / `16 ms` | `2.0:1` / `28 ms` | Balances syncopated bass plucks against crisp treble lines. |
| **Reverb** | Type / Decay / Mix| `Wood Studio` / `1.4 s` / `18%`| `Golden Room` / `1.7 s` / `22%`| Intimate acoustic room bloom. |

---

## 4. Factory Scene Presets

### Scene A: Jazz Tenor Chord Melody (Tiny Grimes Archtop Warmth)
- **Concept:** Round, smoky, vocal 1940s jazz chord-melody voice designed for CGDA swing comping and single-note bebop runs.
- **EQ & IR:** Smooth high roll-off above `6.2 kHz`, warm low-mid focus (`+2.5 dB @ 280 Hz`), subtle tube preamp warmth (`22%` drive).
- **Space:** Intimate Jazz Club Room (`1.1 s`, `15%` mix).

### Scene B: Celtic Irish Bouzouki / GDAE Tenor Strumming
- **Concept:** Punchy, open-tuned acoustic energy engineered for driving Celtic jigs, reels, and driving octave-mandolin strumming.
- **EQ & Dynamics:** `HPF = 72 Hz` (retains deep $G_2 = 98\text{ Hz}$ authority), fast `0.8 ms` strum peak limiter, subtle stereo micro-detuning (`+4/-4 cents`).
- **Space:** Stone Abbey Room (`1.9 s`, `22%` mix).

### Scene C: Baritone Ukulele Warm Acoustic Fingerstyle (Koa Parlor IR)
- **Concept:** Silk-smooth, intimate, fingerpicked warmth highlighting nylon/fluorocarbon sweetness without piezo click or boxiness.
- **EQ & IR:** `Baritone_Koa_KM184.wav` IR, `HPF = 110 Hz`, notch @ 235 Hz, plastic dip @ 2.9 kHz, gentle optical leveling (`2.0:1`).
- **Space:** Warm Studio Chamber (`1.6 s`, `20%` mix).

### Scene D: Indie Folk Overdriven Tenor Electric (Neko Case / Warren Ellis)
- **Concept:** Gritty, atmospheric electric tenor texture combining sparkling open fifths with Vox AC15 / Tweed tube breakup, bias tremolo, and tape echo!
- **Amp & Mod:** Vox AC15 Top Boost (`GAIN = 58%`) + Brownface Harmonic Tremolo (`3.2 Hz`) + Echoplex Slapback (`140 ms`) + 6G15 Spring Reverb.

---

## 5. Hardware Setup & Mapping

### Tank-G (v1 / v2) Control Assignments
- **Footswitch A:** Scene A (Jazz Tenor) / Scene B (Irish GDAE Strumming).
- **Footswitch B:** Scene C (Baritone Ukulele Fingerstyle).
- **Footswitch C:** Scene D (Overdriven Indie Electric Tenor) / Chromatic Tuner.
- **Knob 1 (EQ):** Sweepable Parlor Cavity Notch (`175 Hz` to `275 Hz`) for live stage feedback removal.
- **Knob 2 (COMP):** Optical Fingerstyle & Strum Limiter depth.
- **Knob 3 (REVERB):** Acoustic Room & Spring Tank mix.

### Tank-B Control Assignments
- Players running low-tuned baritone Irish `GDAE` ($G_2 = 98\text{ Hz}$) or octave-down tenors gain clean, uncolored low-mid headroom and tight compression from Tank-B.

### Black Box Desktop Configuration
- **High-Z 1 MΩ Input:** Essential for passive under-saddle transducers inside small-bodied tenor guitars and ukuleles so upper harmonics don't roll off prematurely.
- **Balanced Direct XLR:** Sends studio-ready parlor acoustic warmth directly to live FOH mixing boards.
