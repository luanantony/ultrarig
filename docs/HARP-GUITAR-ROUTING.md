# Harp Guitar & Sub-Bass Multi-Neck Electroacoustic Routing Guide

This guide details multi-neck acoustic resonance separation, **32 Hz sub-bass fundamental preservation**, anti-pumping **dual-channel crossover dynamics**, and preset architecture for **Harp Guitars** (standard 6-string neck + unfretted sub-bass harp arms) within UltraRig for M-VAVE hardware (Black Box, Tank-B, and Tank-G v1/v2).

---

## 1. Multi-Neck Architecture & Sub-Bass Physics

Championing orchestral solo acoustic music—forever defined by **Michael Hedges**, **Andy McKee**, **Stephen Bennett**, and **Muriel Anderson**—the **Harp Guitar** fuses a standard 6-string fretted guitar neck with a hollow upper arm housing 5 to 7 unfretted **sub-bass strings** extending down to $E_1$ ($41.2\text{ Hz}$), $D_1$ ($36.7\text{ Hz}$), or $C_1$ ($32.7\text{ Hz}$).

```
Harp Guitar Extended Range:
 ├── Standard 6-String Neck (DADGAD / Standard):  D2 / E2 (73.4 - 82.4 Hz) -> E4 (329.6 Hz)
 └── Free Sub-Bass Harp Arm (5-7 Strings):       C1 / D1 / E1 (32.7 - 41.2 Hz) -> B1 (61.7 Hz)
```

### 1.1 Critical Electroacoustic Obstacles

1. **Broadband Compressor "Ducking / Pumping":** When a single summed pickup signal hits a standard acoustic compressor, striking a massive $36\text{ Hz}$ sub-bass string triggers heavy gain reduction across the entire spectrum—causing delicate upper-fret melodies and two-handed tapping harmonics to dip unnaturally!
2. **Hollow Sub-Arm Stage Feedback ($55\text{ Hz} - 95\text{ Hz}$):** The elongated hollow wooden bass extension acts as a sensitive acoustic horn. Under wedge monitors or PA subwoofers, sympathetic drone vibration triggers booming sub-octave feedback.
3. **Stereo Reverb Mud on Open Sub-Basses:** Because sub-bass strings have no mechanical dampers and ring for 6+ seconds, feeding them straight into thick cathedral reverbs or stereo choruses creates an unintelligible sub-frequency wash.

---

## 2. DSP Signal Chain: Independent Sub-Bass & Main Neck Processing

```
Harp Guitar Inputs (Dual Stereo Mode: L = Main 6-Str Piezo/Mag | R = Sub-Bass Harp Pickup)
   │   [OR Single Summed Cable split internally via 150 Hz Linkwitz-Riley Crossover]
   │
   ├──► Path A (Main 6-String Neck > 150 Hz):
   │        ├── [ Fast Tapping & Slap Limiter (0.6 ms) ] ──► [ Piezo Dip @ 3.2 kHz ]
   │        └── [ Neumann U47 / KM184 Body IR ] ──► [ Stereo Spatial Delay & Shimmer Reverb ] ──┐
   │                                                                                            ├──► Stereo Out
   └──► Path B (Sub-Bass Harp Arm < 150 Hz):                                                    │
            ├── [ Subsonic HPF (32 Hz, 24 dB/oct) ] ──► [ Narrow Feedback Notch @ 74 Hz ]       │
            └── [ Independent Tight Optical Comp (3.5:1) ] ──► Strictly MONO Center Anchor ─────┘
```

---

## 3. Parameter Specifications

| Module | Parameter | Main 6-Str Channel | Sub-Bass Arm Channel | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Input Filter**| High-Pass Filter | `120 Hz` (or `75 Hz` Sum)| `32 Hz` (24 dB/oct) | Keeps $C_1 / D_1$ fundamentals solid while blocking subsonic handling noise. |
| **Sub Notch** | Freq / Q / Gain | Bypassed | `74 Hz` / `Q=7.0` / `-7 dB`| Suppresses hollow harp-arm sympathetic stage feedback. |
| **Tapping Limit**| Attack / Ceiling | `0.6 ms` / `-3.5 dBFS`| Soft `-4.5 dBFS` | Clamps aggressive wrist slaps and harp-body percussion spikes. |
| **Piezo Tamer**| Freq / Q / Gain | `3.2 kHz` / `Q=2.8` / `-4 dB`| High-Cut LPF `2.2 kHz`| Eliminates harsh neck piezo quack and reduces sub-bass finger noise. |
| **Body IR** | Impulse Response | `Dyer_HarpGuitar_U47.wav`| Bypassed (Pure Clean/Mag)| Restores warm studio condenser acoustic bloom to the upper neck. |
| **Dynamics** | Ratio / Attack | `2.2:1` / `20 ms` | `3.5:1` / `14 ms` | Tightens sub-bass sustain independently without pumping upper melodies! |
| **Reverb** | Type / Decay / Mix| `Concert Hall` / `2.6 s` / `26%`| `0%` Dry (Mono Center)| Keeps deep sub-bass crystal clear beneath lush upper space. |

---

## 4. Factory Scene Presets

### Scene A: Michael Hedges Sub-Bass Percussive Tap (*Because It's There*)
- **Concept:** Massive, commanding concert harp-guitar clarity uniting chest-thumping $36\text{ Hz}$ open sub-basses with sparkling harmonics and wrist-slap percussion.
- **Settings:** `SUB_HPF = 32 Hz`, tight `3.5:1` sub compression, `0.6 ms` upper tapping limiter, `Dyer_HarpGuitar_U47.wav` IR.
- **Space:** Golden Wooden Scoring Stage Reverb (`2.4 s`, `22%` mix strictly above `150 Hz`).

### Scene B: Andy McKee Open-Tuned Resonant Solo (*Into The Ocean*)
- **Concept:** Warm, emotional, modern fingerstyle soundscape designed for DADGAD/open tunings, balanced capo chords, and deep bass resonance.
- **Space:** Subtle Stereo Dotted-8th Analog Delay (`410 ms`, `24%` feedback strictly above `180 Hz`) + Warm Plate Reverb (`2.2 s`).

### Scene C: Classical Multi-Neck Acoustic Ensemble (Dyer / Larson Vintage)
- **Concept:** Intimate, uncolored traditional parlor and orchestral clarity tailored for nylon/steel hybrid harp guitars in acoustic halls.
- **Dynamics & EQ:** Gentle `1.8:1` leveling, `+2.0 dB` condenser air @ `10.5 kHz`, narrow `74 Hz` notch.
- **Space:** Intimate Wooden Chamber (`1.6 s`, `18%` mix).

### Scene D: Ambient Harp-Guitar Shimmer Swell (Orchestral Pad)
- **Concept:** Deep clean sub-bass notes hold down an authoritative anchor in the center while high melodies bloom into cascading $+12\text{ st}$ cathedral shimmer clouds!
- **Space:** Cascading Shimmer Hall (`5.5 s` decay, `35%` wet mix strictly $> 180\text{ Hz}$).

---

## 5. Hardware Setup & Mapping

### Black Box Desktop Configuration
- **True Dual-Input Instrument Platform:** Harp guitars with dual stereo outputs (e.g., LR Baggs Dual Source / K&K Trinity / dedicated sub-bass magnetic pickup) plug directly into **Input L (Neck)** and **Input R (Sub-Bass Arm)**—allowing completely independent EQ, compression, and stereo reverb routing straight to balanced XLR PA outputs!

### Tank-B Control Assignments
- **Built for 32 Hz Sub-Basses:** Single-output summed harp guitarists gain rock-solid $C_1$ ($32.7\text{ Hz}$) clean headroom, a `150 Hz` Linkwitz-Riley crossover preventing pumping, and tight sub-arm feedback notches on Tank-B!

### Tank-G (v1 / v2) Control Assignments
- Utilize the internal `150 Hz` High-Pass split option on Reverb/Delay effects so lush upper-register trails never muddy sub-bass drones.
- **Knob 1 (EQ):** Sweepable Sub-Arm Feedback Notch (`55 Hz` to `105 Hz`).
- **Knob 2 (COMP):** Percussive Tapping Peak Limiter threshold.
- **Knob 3 (REVERB):** Upper-Register Concert Hall mix.
