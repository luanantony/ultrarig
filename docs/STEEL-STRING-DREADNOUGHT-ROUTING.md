# Steel-String Dreadnought & Jumbo Acoustic Routing Guide

This guide details large-body acoustic resonance management, **Neumann KM184 / Royer R-121** microphone IR convolution, magnetic-vs-piezo transducer compensation, and preset architecture for **Dreadnought**, **Super Jumbo**, and **Grand Auditorium** steel-string guitars within UltraRig for M-VAVE hardware (Tank-G v1/v2, Tank-B, and Black Box).

---

## 1. Acoustic Geometry & Transducer Profiles

Large-bodied steel-string acoustics form the harmonic backbone of folk, bluegrass, country, and arena rock. However, their wide soundboards and deep internal air cavities behave unpredictably when amplified at stage volume:

```
Martin D-28 (Dreadnought):      Deep low-end punch (95-135 Hz) | Crisp flatpicking cut | Bluegrass power
Gibson SJ-200 (Super Jumbo):    Cavernous 17" lower bout bloom | Lush chord warmth | Ideal for vocal backing
Taylor 814ce (Grand Auditorium): Tight pinched waist | Scooped boxy mids (240 Hz) | Modern fingerstyle
```

### 1.1 Critical Electroacoustic Obstacles

1. **Helmholtz Soundboard Feedback (95 Hz – 145 Hz):** Large spruce tops act as efficient low-frequency diaphragms. On live stages with wedge monitors or subwoofers, low $E_2$ ($82.4\text{ Hz}$) and $A_2$ ($110\text{ Hz}$) fundamentals trigger uncontrollable howling feedback.
2. **Piezo Nasal Quack vs. Soundhole Magnetic Darkness:**
   - **Under-Saddle Piezos (Fishman, LR Baggs Element, Taylor ES2):** Deliver crystalline high-end shimmer but accentuate harsh string attack and plastic "quack" between $2.8\text{ kHz}$ and $4.2\text{ kHz}$.
   - **Soundhole Magnetic Pickups (Sunrise, Rare Earth, Baggs M1):** Reject stage feedback heroically, yet sound electric and boxy unless restored with acoustic body IR convolution and $+3\text{ dB}$ air shelving above $9\text{ kHz}$.
3. **Percussive Fingerstyle Wrist Thumps (DADGAD / Open Tunings):** Slapping the bridge or upper bout with the palm sends sudden sub-80 Hz shockwaves that overload digital converters unless tamed by fast peak limiting.

---

## 2. DSP Signal Chain & Processing Topology

```
Steel-String Guitar In (Piezo / Soundhole Mag / Dual Blend)
   │
   ▼
[ High-Z 1MΩ Buffer & High-Pass Filter (Strumming: 75 Hz | DADGAD Percussive: 55 Hz) ]
   │
   ▼
[ Fast FET Peak Limiter (Attack: 0.9 ms) ] (Clamps violent pick strums & palm thumps)
   │
   ▼
[ 4-Band Parametric Surgical EQ ]
   ├── Band 1: Feedback Notch @ 112 Hz (Q = 6.5, -7.5 dB - Tames Helmholtz cavity howl)
   ├── Band 2: Mud Scoop @ 245 Hz (Q = 2.2, -3.5 dB - Eliminates cardboard boxiness)
   ├── Band 3: Piezo Quack Dip @ 3.4 kHz (Q = 3.0, -4.0 dB - Softens harsh undersaddle bite)
   └── Band 4: Condenser Air Shelf @ 10.5 kHz (+2.5 dB - Restores glossy acoustic shimmer)
   │
   ▼
[ Studio Microphone & Acoustic Body IR Convolution ]
   └── Models Neumann KM184 Small-Diaphragm Condenser OR Royer R-121 Ribbon on Martin D-28 / J-200
   │
   ▼
[ Smooth Optical Compressor (2.6:1) ] ──► [ Micro-Stereo Width & Acoustic Hall Reverb ] ──► Out
```

---

## 3. Parameter Specifications

| Module | Parameter | Dreadnought / Jumbo | Percussive Fingerstyle | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Input Filter**| High-Pass Filter | `75 Hz` (18 dB/oct) | `55 Hz` (18 dB/oct) | Cuts rumble while retaining low $D_2$ / $C_2$ percussive drop tunings. |
| **Peak Limiter**| Attack / Ceiling | `0.9 ms` / `-4.0 dBFS`| `0.6 ms` / `-3.0 dBFS`| Protects headroom during heavy strumming or body slaps. |
| **Body Notch** | Freq / Q / Gain | `112 Hz` / `Q=6.5` / `-7.5 dB`| `104 Hz` / `Q=6.0` / `-6.0 dB`| Stops stage monitor feedback dead in its tracks. |
| **Boxy Cut** | Freq / Q / Gain | `245 Hz` / `Q=2.2` / `-3.5 dB`| `260 Hz` / `Q=2.0` / `-3.0 dB`| Clears low-mid congestion so vocals shine cleanly. |
| **Piezo Tamer**| Freq / Q / Gain | `3.4 kHz` / `Q=3.0` / `-4.0 dB`| `3.6 kHz` / `Q=2.8` / `-3.0 dB`| Eliminates harsh synthetic piezo "quack". |
| **Mic / Body IR**| Impulse Response | `D28_KM184_Pair.wav` | `OM28_U47_Close.wav` | Imparts true studio microphone wood bloom onto direct pickups. |
| **Optical Comp**| Ratio / Attack | `2.8:1` / `16 ms` | `2.4:1` / `22 ms` | Levels delicate arpeggios seamlessly with loud chords. |
| **Reverb** | Type / Decay / Mix| `Wood Studio` / `1.4 s` / `18%`| `Concert Hall` / `2.4 s` / `25%`| Natural studio space (rhythm) vs. cinematic solo bloom. |

---

## 4. Factory Scene Presets

### Scene A: Martin D-28 Bluegrass Flatpicking (Neumann KM184 Clarity)
- **Concept:** Fast, articulate, crisp acoustic projection engineered for rapid bluegrass runs and energetic flatpicked rhythm.
- **IR & EQ:** `D28_KM184_Pair.wav` IR, `HPF = 78 Hz`, notch @ 114 Hz, piezo dip @ 3.4 kHz, `+2.5 dB` air @ 10.5 kHz.
- **Space:** Dry Intimate Wood Room (`1.0 s`, `12%` mix) keeping every flatpicked note punchy.

### Scene B: Gibson J-200 Warm Strumming (Royer R-121 Ribbon Warmth)
- **Concept:** Big, lush, velvety singer-songwriter strummed bed that cradles lead vocals without competing in the $2\text{ kHz} - 4\text{ kHz}$ vocal zone.
- **IR & EQ:** `J200_Royer_R121.wav` ribbon mic IR, subtle mid-scoop (`-3.5 dB @ 2.4 kHz`), warm low-end bloom (`+2.0 dB @ 150 Hz`).
- **Space:** Warm Studio Plate Reverb (`1.9 s`, `22%` mix).

### Scene C: Modern Percussive Fingerstyle (Andy McKee / DADGAD Open)
- **Concept:** Full-range acoustic soundscape balancing crisp harmonic taps, singing fingerpicked melodies, and deep wrist body-slaps.
- **Dynamics & EQ:** `HPF = 55 Hz` (preserves DADGAD / Drop-C resonance), fast palm-thump limiter (`0.6 ms`), `OM28_U47_Close.wav` IR.
- **Space:** Stereo Modulated Tape Delay (`dotted 8th`, `410 ms`, `24%` feedback) + Rich Chamber Hall (`2.5 s`).

### Scene D: Arena Acoustic Stadium Stereo (Dual Mag/Piezo Mix)
- **Concept:** Bulletproof high-SPL live stage preset designed to cut through roaring drums and electric guitars with zero feedback.
- **Filtering & Mod:** Aggressive `HPF = 95 Hz`, tight dual notch (`112 Hz` and `230 Hz`), subtle stereo micro-detuning (`+5/-5 cents`) expanding acoustic width.
- **Space:** Tight Studio Hall (`1.6 s`, `20%` mix).

---

## 5. Hardware Setup & Mapping

### Tank-G (v1 / v2) Control Assignments
- **Footswitch A:** Scene A (Martin D-28 Flatpicking) / Scene B (J-200 Warm Strumming).
- **Footswitch B:** Scene C (Percussive Fingerstyle).
- **Footswitch C:** Scene D (Arena Acoustic Stereo) / Quick Chromatic Tuner.
- **Knob 1 (EQ):** Sweepable Feedback Notch (`90 Hz` to `160 Hz`) for live stage monitor dialing.
- **Knob 2 (COMP):** Peak Limiter & Fingerstyle Sustain balance.
- **Knob 3 (REVERB):** Acoustic Room / Hall mix.

### Tank-B Control Assignments
- Percussive fingerstyle players utilizing ultra-low alternate tunings ($B_1$ or $C_2$ drop bass) benefit from Tank-B's exceptional sub-100 Hz clean headroom and surgical notch filters.

### Black Box Desktop Configuration
- **Dual-Source Blending:** Connect your soundhole magnetic pickup (e.g., Sunrise / Baggs M1) to Input L and your under-saddle piezo/internal mic to Input R (1 MΩ High-Z), blending warm wood punch with sparkling treble shimmer!
- **Balanced XLR Direct Out:** Delivers studio-grade acoustic tone straight to front-of-house consoles cleanly.
