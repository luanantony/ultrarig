# Dynamic Spectral Resonance Suppressor & Auto-EQ Guide

This guide details adaptive **dynamic parametric equalization**, **spectral-excess resonance detection** (inspired by **Soothe2** and dynamic mastering EQs), anti-feedback tracking, and preset configuration within UltraRig for M-VAVE hardware (Tank-G v1/v2, Tank-B, and Black Box).

---

## 1. Principles of Adaptive Spectral Resonance Suppression

Traditional static EQs force a painful compromise: cutting $-6\text{ dB}$ at $3.8\text{ kHz}$ to tame harsh single-coil pick spikes or acoustic piezo glare permanently dulls soft, warm chord passages where no harshness exists. A **Dynamic Spectral Suppressor** resolves this by applying EQ cuts *only when and where* harsh resonances emerge.

```
Audio In ──┬──► [ Dynamic Band-Pass Analyzer Bank ] (Monitors excess narrowband energy vs. average floor)
           │           │
           │           ▼ (Generates negative Gain ΔG ONLY when peak > Threshold)
           ▼           │
[ Cascaded Parametric Biquad Filter Array ] ◄── [ Attack (1-10 ms) & Release (30-250 ms) ]
   (Low-Mid Mud: 120-320 Hz | High Harshness: 2.2-6.5 kHz | Narrow Feedback Guard)
           │
           ▼
    Transparent Output (0 dB Flat when signal is smooth; Surgical Attenuation on spikes!)
```

### 1.1 How Real-Time Spectral Excess Detection Works

1. **Band-Limited Envelope Comparison:** Rather than compressing the whole signal uniformly, multiple parallel bandpass detectors track localized energy peaks (such as a ringing $4.1\text{ kHz}$ metal amp "whistle" or a booming $220\text{ Hz}$ acoustic chord).
2. **Proportional Depth & Q Scaling:** When a spike crosses the **Sensitivity** margin, the matching parametric notch dips downward proportionally up to `-12 dB`. The instant you transition back to clean phrasing, the filter returns cleanly to **`0.0 dB`** flat unity!
3. **Resonance Targets:**
   - **Low-Mid Boom Band ($110\text{ Hz} - 320\text{ Hz}$):** Tames mud during heavy palm mutes or booming acoustic chords while leaving open melodies fat.
   - **Harsh Fizz & Glare Band ($2.2\text{ kHz} - 6.5\text{ kHz}$):** Smoothes painful high-gain distortion fizz, shrill piezo strings, and brass horn spikes at concert PA volume.
   - **Live Stage Feedback Guard (`Q = 10.0`):** Identifies sustained, narrow sinusoidal feedback buildup before it explodes in stage wedges.

---

## 2. DSP Signal Chain & Processing Topology

```
Input Signal (Guitar Post-Cab IR / Acoustic Piezo / Bass / Live Mic)
   │
   ├───► [ Sidechain Spectral Peak Analyzers (Band 1: Low-Mid | Band 2: High-Mid | Band 3: Air/Fizz) ]
   │           │ (Computes dynamic attenuation curves ΔG_1, ΔG_2, ΔG_3)
   │           ▼
   ▼     [ Attack/Release Envelope Ballistics ]
[ 3-Band Adaptive Parametric Biquad Equalizer ]
   │ (Dynamic Q: 2.5 Broad Musical Taming <-> 10.0 Surgical Feedback Notch)
   │
   └───► [ Optional Delta Monitor Switch (Listen ONLY to removed harshness!) ] ──► Output
```

---

## 3. Parameter Specifications

| Parameter | Range | Default | Unit | Description |
| :--- | :--- | :--- | :--- | :--- |
| `SUPPRESS_MODE` | `ACOUSTIC_TAMER` / `AMP_FIZZ` / `FEEDBACK_GUARD` | `AMP_FIZZ` | mode | Optimizes Q-width and tracking speed for instrument type. |
| `SENS_DEPTH` | `0` - `100` | `55` | % | Sensitivity threshold and maximum attenuation depth (`0` to `-12 dB`). |
| `LOW_TARGET_HZ` | `90` - `360` | `190` | Hz | Dynamic low-mid mud / palm-mute boom center frequency. |
| `HIGH_TARGET_HZ`| `2000` - `7000`| `4100` | Hz | Dynamic upper glare / amp fizz / piezo clack target frequency. |
| `DYNAMIC_Q` | `1.8` - `12.0` | `4.5` | Q | Bandwidth sharpness (`2.5` = broad warmth; `10.0` = anti-feedback notch).|
| `ATTACK_MS` | `0.5` - `30.0` | `2.0` | ms | Reaction speed catching sharp transient glare vs. sustained resonance. |
| `RELEASE_MS` | `25` - `400` | `95` | ms | Recovery speed returning filters smoothly back to 0 dB flat unity. |
| `DELTA_LISTEN` | `OFF` / `ON` | `OFF` | bool | Solos *only* the suppressed harsh frequencies for surgical dialing! |

---

## 4. Factory Scene Presets

### Scene A: Acoustic Piezo Harshness Tamer (Zero Static Scoop)
- **Concept:** Keeps delicate acoustic fingerpicking sparkling and airy while instantly clamping down on brittle under-saddle piezo quack ($3.2\text{ kHz} - 5.2\text{ kHz}$) during energetic strums!
- **Settings:** `SUPPRESS_MODE = ACOUSTIC_TAMER`, `LOW_TARGET_HZ = 220 Hz`, `HIGH_TARGET_HZ = 3600 Hz`, `DYNAMIC_Q = 3.5`, `SENS_DEPTH = 60%`.

### Scene B: High-Gain Amp Fizz Smoother (`4 kHz` Cab Polish)
- **Concept:** Placed *after* high-gain 4x12 Cabinet IRs (5150, Rectifier, JCM800) to polish ear-fatiguing $3.8\text{ kHz} - 5.5\text{ kHz}$ digital/speaker fizz—making live stage tones feel like professionally mastered studio records!
- **Settings:** `SUPPRESS_MODE = AMP_FIZZ`, `LOW_TARGET_HZ = 165 Hz`, `HIGH_TARGET_HZ = 4200 Hz`, `DYNAMIC_Q = 4.2`, `SENS_DEPTH = 50%`.

### Scene C: Live Stage Vocal & Horn Anti-Feedback Guard
- **Concept:** Rapid, narrow surgical notch defender scanning acoustic monitors, horns, and clip-on mics to stamp out howling stage feedback automatically.
- **Settings:** `SUPPRESS_MODE = FEEDBACK_GUARD`, `DYNAMIC_Q = 10.5`, `ATTACK_MS = 1.0 ms`, `RELEASE_MS = 220 ms`, `SENS_DEPTH = 75%`.

### Scene D: Bass Finger-Clank Dynamic De-Harsher
- **Concept:** Lets fresh stainless-steel roundwound bass harmonics sing during mellow lines while smoothing harsh fret-buzz clanks ($> 2.4\text{ kHz}$) when digging in aggressively!
- **Settings:** `LOW_TARGET_HZ = 140 Hz`, `HIGH_TARGET_HZ = 2600 Hz`, `DYNAMIC_Q = 3.2`, `ATTACK_MS = 1.5 ms`, `SENS_DEPTH = 65%`.

---

## 5. Hardware Setup & Mapping

### Tank-G (v1 / v2) Control Assignments
- **Footswitch A:** Scene A (Acoustic Piezo Tamer) / Scene B (High-Gain Amp Fizz Polish).
- **Footswitch B:** Scene C (Stage Anti-Feedback Guard).
- **Knob 1 (DEPTH):** Overall Dynamic Suppression Sensitivity (`0%` bypass to `100%` silky smooth).
- **Knob 2 (HIGH FREQ):** Sweeps the primary harshness target (`2.2 kHz` to `6.5 kHz`).
- **Knob 3 (LOW MUD):** Controls low-mid palm-mute & cavity boom clamping (`90 Hz` to `340 Hz`).

### Tank-B Control Assignments
- Slap and aggressive pick bassists gain remarkable studio polish from Scene D—preserving crispy harmonic presence on quiet passages while keeping loud live FOH fret strikes warm and never piercing.

### Black Box Desktop Configuration
- **Delta Audition Workflow:** Toggle `DELTA_LISTEN` ON temporarily in the Black Box editor while strumming or playing leads, sweep `HIGH_TARGET_HZ` until you hear *only* the offensive fizz or piezo squeak, then toggle `DELTA_LISTEN` OFF for instantaneous studio mastery!
