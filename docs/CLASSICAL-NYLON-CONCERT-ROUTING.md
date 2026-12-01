# Classical Nylon Concert Guitar (Spruce / Cedar) Routing Guide

This guide details fan-braced classical acoustics, **piezo "plastic quack" elimination**, **Helmholtz top-resonance notching** ($92\text{ Hz} - 118\text{ Hz}$), **Schoeps / Neumann KM184** luthier IR convolution, and preset architecture for **6-String Nylon Classical & Flamenco Guitars** within UltraRig for M-VAVE hardware (Tank-G v1/v2, Tank-B, and Black Box).

---

## 1. Luthier Acoustic Profile & Articulation Physics

Traditional concert classical guitars rely on ultra-thin, fan-braced **European Spruce** (crisp fundamental attack, singing projection—Torres/Hauser tradition) or **Western Red Cedar** (warm, dark, immediate harmonic bloom—Ramirez/Smallman tradition) soundboards strung with nylon or fluorocarbon trebles and silver-plated wound basses.

```
Classical Guitar (6-String Standard): E2 (82.4 Hz) | A2 | D3 | G3 | B3 | E4
Articulations:
 ├── Apoyando (Rest Stroke) & Tirando (Free Stroke): Rounded fingernail warmth, expressive dynamic range
 └── Flamenco Rasgueado & Golpe (Soundboard Tap):   Sharp nail transients + sub-100 Hz wood thumps
```

### 1.1 Critical Electroacoustic Obstacles

1. **Piezo "Plastic Quack" & Nail Clack ($2.5\text{ kHz} - 4.2\text{ kHz}$):** Nylon strings move with wide, soft lateral excursion compared to stiff steel strings. Under-saddle piezo crystals (Fishman, B-Band, RMC) struggle to track this soft motion accurately, producing an artificial "rubbery/plastic" midrange honk alongside harsh fingernail click spikes.
2. **Helmholtz Cavity Feedback ($92\text{ Hz} - 118\text{ Hz}$):** Fan-braced classical bodies resonate deeply right around $G_2 / A_2$ ($98\text{ Hz} - 110\text{ Hz}$). Even slight wedge monitor bleed causes booming howl unless surgically notched.
3. **Dynamic Sensitivity Preservation:** Classical solo repertoire relies on dramatic *pianissimo* to *fortissimo* phrasing. Heavy, fast compression destroys expression—requiring gentle slow-attack optical leveling ($1.8:1 - 2.2:1$) reserved primarily for studio accompaniment or Bossa Nova grooves.

---

## 2. DSP Signal Chain & Processing Topology

```
Nylon Guitar In (Under-Saddle Piezo / Internal Condenser / Dual Blend)
   │
   ▼
[ High-Z 1MΩ Buffer & High-Pass Filter (60 Hz, 18 dB/oct) ] (Preserves E2 = 82.4 Hz cleanly)
   │
   ▼
[ Fast Golpe & Rasgueado Limiter (Optional / Flamenco Mode: Attack 0.6 ms) ]
   │
   ▼
[ Surgical Classical EQ ]
   ├── Band 1: Helmholtz Cavity Notch @ 104 Hz (Q = 6.5, -7.0 dB)
   ├── Band 2: Plastic Quack Dip @ 3.1 kHz (Q = 3.0, -4.5 dB)
   └── Band 3: Nylon Warmth Bloom (+2.0 dB @ 220 Hz for thin piezos)
   │
   ▼
[ Luthier Concert Body IR Convolution ] (Torres Spruce / Ramirez Cedar + Schoeps CMC64 Mic)
   │
   ▼
[ Gentle Optical Leveller (1.8:1, Attack: 35 ms) ] ──► [ Concert Hall / Studio Chamber Reverb ] ──► Out
```

---

## 3. Parameter Specifications

| Module | Parameter | Classical / Bossa | Flamenco Percussive | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Input Filter**| High-Pass Filter | `60 Hz` (18 dB/oct) | `72 Hz` (18 dB/oct) | Clears floor rumble and *golpe* thumps while anchoring $E_2$. |
| **Golpe Limiter**| Attack / Ceiling | Bypassed (Full Dynamic)| `0.6 ms` / `-3.5 dBFS`| Clamps sudden soundboard finger taps and rapid *rasgueados*. |
| **Cavity Notch**| Freq / Q / Gain | `104 Hz` / `Q=6.5` / `-7 dB`| `112 Hz` / `Q=6.0` / `-6 dB`| Eliminates stage monitor low-end resonance howl. |
| **Quack Dip** | Freq / Q / Gain | `3.1 kHz` / `Q=3.0` / `-4.5 dB`| `3.4 kHz` / `Q=2.5` / `-3.5 dB`| Removes synthetic under-saddle plastic piezo coloration. |
| **Body IR** | Impulse Response | `Torres_Spruce_Schoeps.wav`| `Conde_Cypress_Close.wav`| Restores authentic concert hall acoustic wood breath. |
| **Optical Comp**| Ratio / Attack | `1.8:1` / `35 ms` | `2.6:1` / `14 ms` | Preserves classical nuance (Solo) or tightens rhythm (Flamenco/Bossa). |
| **Air Shelf** | Freq / Gain | `9.5 kHz` / `+1.5 dB` | `8.5 kHz` / `+2.0 dB` | Adds delicate string shimmer without nail click harshness. |
| **Reverb** | Type / Decay / Mix| `Symphony Hall` / `2.4 s` / `26%`| `Wood Studio` / `1.1 s` / `14%`| Lush concert stage acoustics vs. crisp percussive articulation. |

---

## 4. Factory Scene Presets

### Scene A: Spanish Concert Hall Solo (Torres / Andrés Segovia)
- **Concept:** Pure, uncolored, high-headroom orchestral solo sound showcasing singing *apoyando* melody separation and authentic spruce concert resonance.
- **EQ & IR:** `Torres_Spruce_Schoeps.wav` IR, Helmholtz notch @ 104 Hz, plastic quack dip @ 3.1 kHz, minimal compression (`1.6:1`).
- **Space:** Golden Symphony Concert Hall Reverb (`2.4 s`, `26%` mix) with `32 ms` pre-delay.

### Scene B: Bossa Nova Intimate Studio (João Gilberto / Baden Powell)
- **Concept:** Warm, dark, velvety 1960s Rio studio aesthetic uniting smooth syncopated thumb basslines with soft chord voicings.
- **IR & EQ:** Warm Cedar body IR (`Ramirez_Cedar_KM184.wav`), gentle high roll-off above `7.5 kHz`, smooth optical compression (`2.4:1`, `18 ms` attack).
- **Space:** Intimate Wooden Studio Room (`1.1 s`, `15%` mix).

### Scene C: Flamenco Rasgueado Percussivo (Paco de Lucía Snap)
- **Concept:** Aggressive, fast-tracking projection designed for explosive *picado* scales, rapid *rasgueados*, and wood *golpe* percussion.
- **IR & Dynamics:** Cypress Flamenco body IR (`Conde_Cypress_Close.wav`), `0.6 ms` peak limiter taming soundboard taps, punchy midrange clarity (`+2.5 dB @ 1.4 kHz`).
- **Space:** Tight Studio Chamber (`1.2 s`, `14%` mix).

### Scene D: Contemporary Nylon Ambient Reverb (Ralph Towner / Pat Metheny)
- **Concept:** Expansive modern ECM jazz / fusion nylon-string tone featuring subtle stereo chorus width and atmospheric delay trails.
- **Modulation & Space:** Subtle Dimension stereo chorus (`Mode 1`) + Modulated Tape Delay (`dotted 8th`, `420 ms`, `26%` feedback) + Hall Reverb (`3.6 s`).

---

## 5. Hardware Setup & Mapping

### Tank-G (v1 / v2) Control Assignments
- **Footswitch A:** Scene A (Spanish Concert Hall) / Scene B (Bossa Nova Intimate Studio).
- **Footswitch B:** Scene C (Flamenco Percussivo).
- **Footswitch C:** Scene D (Contemporary Nylon Ambient) / Quick Chromatic Tuner.
- **Knob 1 (EQ):** Sweepable Helmholtz Cavity Notch (`85 Hz` to `145 Hz`) for quick stage monitor adjustments.
- **Knob 2 (COMP):** Optical Dynamics / Flamenco Limiter sensitivity.
- **Knob 3 (REVERB):** Concert Hall decay & wet balance.

### Tank-B Control Assignments
- Players performing bossa nova basslines on nylon guitars or nylon-strung acoustic bass guitars (such as Takamine TB10 / Godin A5 Nylon) gain crisp sub-100 Hz definition and zero feedback via Tank-B's precision notch EQ.

### Black Box Desktop Configuration
- **High-Z 1 MΩ Input:** Mandatory for passive under-saddle piezo bridges (B-Band / RMC / Fishman) to retain organic low-end fullness and warm treble rolloff.
- **Dual-Source Blending:** Blend internal soundboard condenser mic (Input R) with bridge piezo (Input L) cleanly via phase-aligned mixing straight to balanced XLR FOH outputs!
