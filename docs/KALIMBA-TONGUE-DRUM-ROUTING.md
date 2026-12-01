# Kalimba & Steel Tongue Drum Electroacoustic Routing Guide

This guide details cantilevered beam **inharmonic overtone taming**, contact piezo **thumbnail/mallet transient limiting**, hollow shell resonance notching ($150\text{ Hz} - 280\text{ Hz}$), and spatial preset configuration for **Kalimbas / Mbiras**, **Steel Tongue Drums**, and **Handpans** within UltraRig for M-VAVE hardware (Tank-G v1/v2, Tank-B, and Black Box).

---

## 1. Acoustic Physics of Tuned Metallic Idiophones

Unlike taut strings that vibrate in clean integer harmonic multiples ($2f_1, 3f_1, 4f_1$), tuned metallic lamellophones (**Kalimba**, **Mbira**) and slotted steel **Tongue Drums / Handpans** rely on cantilevered bars and resonant metal plates whose overtones follow non-integer ratios:

```
17-Key Kalimba (C Major):      C4 (261.6 Hz) -> E6 (1318.5 Hz)
  └── Cantilevered Steel Tines: Extreme inharmonic clang peaks (f2 ≈ 6.27 * f1 -> 4.5 - 8.5 kHz)

Steel Tongue Drum / Handpan:   D3 (146.8 Hz) -> D5 (587.3 Hz)
  └── Slotted Steel Shell: Deep Helmholtz cavity boom (150 - 280 Hz) + delicate mallet/knuckle clicks
```

### 1.1 Critical Electroacoustic Obstacles

1. **Inharmonic Metallic Clang & Thumbnail Scratch ($4.5\text{ kHz} - 8.5\text{ kHz}$):** Contact piezo pickups mounted directly inside wooden kalimba boxes capture harsh fingernail scraping and bright inharmonic tine modes ($6.27\times$ fundamental frequency) that quickly clip audio converters and sound glassy or brittle.
2. **Hollow Cavity Boom & Mud Accumulation ($150\text{ Hz} - 280\text{ Hz}$):** Steel tongue drums and large handpans have substantial internal air cavities. Playing rapid rhythmic patterns excites persistent low-mid ringing around $180\text{ Hz} - 245\text{ Hz}$, blurring melodic clarity and causing monitor feedback.
3. **Short Kalimba Tine Decay:** High kalimba tines ($C_5 - E_6$) naturally decay very rapidly unless gently lifted by transparent slow-attack **Optical Sustain Compression** (`2.6:1`).

---

## 2. DSP Signal Chain & Processing Topology

```
Kalimba / Tongue Drum In (Internal Contact Piezo / Soundhole Condenser)
   │
   ▼
[ High-Z 1MΩ Buffer & High-Pass Filter (Kalimba: 135 Hz | Tongue Drum/Handpan: 75 Hz) ]
   │
   ▼
[ Fast FET Peak Limiter (Attack: 0.4 ms) ] (Clamps violent thumbnail & felt mallet clicks)
   │
   ▼
[ Surgical Idiophone EQ ]
   ├── Shell Boom Notch: -7.0 dB @ 205 Hz (Q = 6.0 - Clears hollow chamber mud & stage feedback)
   ├── Inharmonic Clang De-Harsher: Dynamic dip -4.5 dB @ 5.6 kHz (Smooths metallic ring)
   └── Warm Body Polish: +2.0 dB @ 340 Hz (Adds natural wood/steel warmth)
   │
   ▼
[ Optical Sustainer Compressor (2.5:1, Attack: 22 ms) ] (Extends delicate high kalimba tine sustain)
   │
   ▼
[ Studio Distance Mic IR Convolution ] (Coles 4038 Ribbon / Neumann KM184 Acoustic Space)
   │
   ▼
[ Stereo Ping-Pong Delay + Shimmer / Infinite Freeze Cathedral Reverb ] ──► Stereo Output
```

---

## 3. Parameter Specifications

| Module | Parameter | Kalimba / Mbira | Handpan / Tongue Drum | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Input Filter**| High-Pass Filter | `135 Hz` (18 dB/oct)| `75 Hz` (18 dB/oct) | Rejects thumb box-handling thumps while keeping low handpan $D_3$. |
| **Peak Limiter**| Attack / Ceiling | `0.4 ms` / `-4.0 dBFS`| `0.6 ms` / `-3.5 dBFS`| Eliminates sharp nail/mallet transient distortion. |
| **Shell Notch** | Freq / Q / Gain | `225 Hz` / `Q=5.5` / `-6 dB`| `195 Hz` / `Q=6.5` / `-7.5 dB`| Tames hollow resonant steel/mahogany cavity boom. |
| **Clang Tamer** | Dynamic EQ Dip | `5.8 kHz` (`-4.5 dB`)| `4.4 kHz` (`-3.5 dB`) | Smooths harsh inharmonic metallic overtones and nail scrape. |
| **Warmth Shelf**| Low-Mid Boost | `360 Hz` / `+2.0 dB` | `290 Hz` / `+2.5 dB` | Restores organic acoustic resonance missing from bare piezos. |
| **Optical Comp**| Ratio / Attack | `2.6:1` / `20 ms` | `2.2:1` / `28 ms` | Balances soft high kalimba tines effortlessly with loud basses. |
| **Mic IR** | Impulse Response | `Coles_4038_Wood.wav`| `KM184_Studio_Pair.wav`| Converts dry contact transducers into natural ambient air. |
| **Reverb** | Type / Decay / Mix| `Wood Chamber` / `2.2 s` / `28%`| `Sanctuary Hall` / `3.8 s` / `34%`| Envelops notes in serene meditation or cinematic atmosphere. |

---

## 4. Factory Scene Presets

### Scene A: African Mbira / Kalimba Intimate Acoustic (Mahogany Warmth)
- **Concept:** Pure, woody, non-fatiguing solo tone turning internal contact piezos into a warm studio ribbon-miked instrument.
- **EQ & IR:** `HPF = 135 Hz`, `Coles_4038_Wood.wav` IR, dynamic clang tamer @ `5.8 kHz`, smooth optical sustain (`2.6:1`).
- **Space:** Intimate Wooden Studio Room (`2.0 s`, `24%` mix).

### Scene B: Handpan & Steel Tongue Drum Meditation Hall (D-Kurd Warmth)
- **Concept:** Deep, expansive, enveloping acoustic sustain tailored for sound-healing sessions, meditation recordings, and solo concerts.
- **EQ & Dynamics:** `HPF = 75 Hz`, tight shell boom notch @ `195 Hz (-7.5 dB)`, `KM184_Studio_Pair.wav` IR.
- **Space:** Golden Sanctuary Hall Reverb (`4.2 s`, `36%` mix) with `38 ms` pre-delay keeping note attacks crystal clear.

### Scene C: Cinematic Percussive Kalimba Delay (Dotted-8th Rhythmic Pulse)
- **Concept:** Turns simple thumb-plucked pentatonic melodies into lush, interlocking polyrhythmic soundtrack textures (inspired by film scores and Steve Reich minimalism).
- **Delay & Space:** Tempo-synced Dotted-8th Stereo Ping-Pong Delay (`375 ms`, `35%` feedback, HF damped at `4.2 kHz`) + Warm Plate Reverb (`2.4 s`).

### Scene D: Ethereal Shimmer Freeze Idiophone (Ambient Pad)
- **Concept:** Transforms single kalimba plucks or tongue-drum strikes into infinite celestial pads via $+12\text{ st}$ Shimmer Reverb and Footswitch Buffer Freeze!
- **Space & Freeze:** Cascading Octave Shimmer (`+12 st` damped at `4.8 kHz`, `7.5 s` decay) + Latchable Buffer Freeze hold for ambient drone beds.

---

## 5. Hardware Setup & Mapping

### Tank-G (v1 / v2) Control Assignments
- **Footswitch A:** Scene A (Kalimba Intimate Acoustic) / Scene B (Handpan Meditation Hall).
- **Footswitch B (Hold / Tap):** Engaging **Buffer Freeze** in Scene D (holds an infinite shimmering pad while playing melodies over top!) or **Tap Tempo** in Scene C.
- **Knob 1 (EQ / TAMER):** Sweeps Clang De-Harsher & High-Pass filter warmth.
- **Knob 2 (DELAY):** Dotted-8th Echo Feedback & Ping-Pong Depth.
- **Knob 3 (REVERB):** Sanctuary Hall & Shimmer blend.

### Tank-B Control Assignments
- Deep bass handpans, rav drums, and large low-tuned tongue drums ($C_3 / A_2$) benefit enormously from Tank-B's transparent sub-100 Hz compression and narrow shell cavity notch filtration.

### Black Box Desktop Configuration
- **High-Z 1 MΩ Input:** Critical for passive stick-on contact piezo discs (e.g., Myers, Schertler, generic 27 mm brass piezos) to eliminate harsh, thin impedance mismatch.
- **Stereo Direct XLR:** Feeds pristine, noise-free binaural meditation reverb and ping-pong kalimba delays directly to live PA soundboards or studio interfaces.
