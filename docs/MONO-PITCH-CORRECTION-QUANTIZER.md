# Monophonic Pitch Correction & Scale Quantizer Modeling Guide

This guide details real-time **YIN Fundamental Estimation**, **PSOLA (Pitch-Synchronous Overlap-Add)** formant-preserving resynthesis, **Retune Speed** ballistics, and preset configuration for **Monophonic Pitch Correction & Intonation Quantizing** within UltraRig for M-VAVE hardware (Tank-G v1/v2, Tank-B, and Black Box).

---

## 1. Algorithmic Principles of Real-Time Pitch Correction

Whether polishing live vocal microphones, keeping a fretless bass or slide guitar locked on pitch in deafening stage mixes, or generating iconic `0 ms` robotic pop artifacts, real-time pitch correction relies on three tightly synchronized DSP stages:

```
Audio In (Vocal / Violin / Fretless Bass / Slide Guitar)
   │
   ├──► [ Unvoiced / Consonant / Scratch Detector ] (Passes breath & pick transients untouched)
   │
   ▼
[ YIN Pitch Estimator (f0) ] ──► [ Scale Quantizer Grid (Chromatic / Major / Minor) ]
   │                                           │ (Computes Target f_target & Cent Offset)
   ▼                                           ▼
[ Vibrato & Humanize Separator ] ──► [ Retune Slew Ramp (0 ms Hard-Tune -> 120 ms Polish) ]
   │                                           │
   ▼                                           ▼
[ Time-Domain PSOLA Resynthesis Engine ] ◄─────┘ (Preserves Natural Spectral Formants!)
   │
   ▼
[ Optional Formant Shifter & Studio Reverb ] ──► Output
```

### 1.1 Unvoiced Protection & Time-Domain PSOLA Formant Preservation

1. **Voiced vs. Unvoiced Discrimination:** Correcting the pitch of unvoiced vocal consonants (`s`, `t`, `ch`), acoustic bow rosin bursts, or pick scrapes introduces metallic phase buzz. UltraRig tracks periodicity via YIN aperiodicity thresholds and bypasses unvoiced transients cleanly.
2. **PSOLA (Pitch-Synchronous Overlap-Add):** Unlike naive pitch resampling—which turns a singer's voice into a "chipmunk" when shifted upward—PSOLA slices Hann-windowed pitch periods centered on glottal/fundamental peaks and repositions them at the new quantized period length $T_{\text{target}} = 1 / f_{\text{target}}$. Because individual waveform period shapes remain unchanged, **natural vocal and wooden body formants stay completely intact**.

### 1.2 Retune Speed & Vibrato Preservation

- **Retune Speed (`0 ms` – `120 ms`):** Governs how rapidly pitch snaps toward the nearest quantized scale degree. Setting `0 ms` yields immediate step transitions (famous *Cher / T-Pain* electronic pop vocal effect); setting `45 ms - 80 ms` smooths flat/sharp pitch drift transparently.
- **Humanize & Vibrato Guard:** Analyzes cyclical pitch modulation ($4\text{ Hz} - 7\text{ Hz}$). Instead of flattening expressive vibrato or fretless slides into dead flat tones, the quantizer corrects *only* the slow mean pitch center while allowing vibrato excursions to breathe naturally!

---

## 2. DSP Signal Chain & Processing Topology

```
Input (Mic Preamp / High-Z Fretless / Bowed Instrument)
   │
   ▼
[ High-Pass Filter (65 Hz) & Gentle Optical Input Limiter ]
   │
   ▼
[ YIN Fundamental Tracker + Voiced/Unvoiced Classifier ]
   │
   ▼
[ Scale Quantizer (Chromatic / Major / Minor / Pentatonic + A4 Reference Calibration) ]
   │
   ▼
[ Retune Slew Engine + Natural Vibrato Humanizer ]
   │
   ▼
[ PSOLA Time-Domain Resynthesis + Formant Shift (-12 to +12) ]
   │
   ▼
[ Optional Stereo Harmony Voice + Studio Vocal Plate Reverb ] ──► Balanced Output
```

---

## 3. Parameter Specifications

| Parameter | Range | Default | Unit | Description |
| :--- | :--- | :--- | :--- | :--- |
| `CORRECTION_MODE`| `NATURAL` / `HARD_TUNE` / `QUANT_CHORD` | `NATURAL` | mode | Selects transparent studio polish or robotic `0 ms` quantization. |
| `KEY_ROOT` | `C` to `B` | `C` | note | Musical tonic key when operating in Diatonic Scale mode. |
| `SCALE_TYPE` | `CHROMATIC` / `MAJOR` / `MINOR` / `PENTA` | `CHROMATIC`| scale | Allowed target notes (`CHROMATIC` corrects to nearest semitone). |
| `RETUNE_SPEED` | `0` - `120` | `45` | ms | Correction attack speed (`0 ms` = instant snap; `> 50 ms` = natural). |
| `HUMANIZE_VIB` | `0` - `100` | `75` | % | Preserves expressive vibrato and fretless slides without flattening. |
| `FORMANT_SHIFT` | `-12` to `+12` | `0` | st | Independently shifts vocal/instrument formant resonance character. |
| `REF_A4_HZ` | `432` - `448` | `440` | Hz | Master tuning reference (supports 432 Hz or Baroque 415/442 Hz). |
| `MIX_WET_DRY` | `0` - `100` | `100` | % | Typically 100% wet (lower slightly to create doubling chorus shimmer). |

---

## 4. Factory Scene Presets

### Scene A: Natural Studio Pitch Polish (Invisible Intonation)
- **Concept:** Transparent, studio-grade intonation control that gently guides sustained notes onto pitch without audible artifacts.
- **Settings:** `CORRECTION_MODE = NATURAL`, `SCALE_TYPE = CHROMATIC` (or Song Key), `RETUNE_SPEED = 58 ms`, `HUMANIZE_VIB = 82%`, `FORMANT_SHIFT = 0`.
- **Space:** Subtle Vocal/Acoustic Plate Reverb (`1.6 s`, `18%` mix).

### Scene B: Hard-Tune Robotic Pop Effect (`0 ms` Quantize Snap)
- **Concept:** Classic modern Pop / Hip-Hop / Electronic quantized vocal and synth-lead stepping effect.
- **Settings:** `CORRECTION_MODE = HARD_TUNE`, `KEY_ROOT = A`, `SCALE_TYPE = MINOR`, `RETUNE_SPEED = 0 ms`, `HUMANIZE_VIB = 0%`.
- **Space:** Bright Dotted-8th Stereo Delay (`375 ms`, `24%` feedback) + Studio Plate.

### Scene C: Fretless & Rabeca Intonation Assist (Stage Safety)
- **Concept:** Designed specifically for live fretless bass, slide guitar, electric violin, or rabeca players on noisy, poorly monitored stages—tightening pitch accuracy while keeping glissandos fluid.
- **Settings:** `SCALE_TYPE = CHROMATIC`, `RETUNE_SPEED = 42 ms`, `HUMANIZE_VIB = 90%`, `FORMANT_SHIFT = 0`.
- **Dynamics:** Smooth optical leveler (`2.4:1`).

### Scene D: Live Vocal & Formant-Shifted Harmony Stack
- **Concept:** Thickens corrected lead lines with a parallel formant-shifted harmony double (`+3` formant shift or `-12 st` octave shadow) and lush studio reverb.
- **Settings:** `RETUNE_SPEED = 25 ms`, parallel wet harmony mixed at `35%`, `FORMANT_SHIFT = +3 st` on double voice.
- **Space:** Lush Hall Reverb (`2.4 s`, `26%` mix).

---

## 5. Hardware Setup & Mapping

### Tank-G (v1 / v2) Control Assignments
- **Footswitch A:** Scene A (Natural Studio Polish) / Scene B (Hard-Tune `0 ms` Snap).
- **Footswitch B:** Scene C (Fretless / Slide Stage Assist).
- **Footswitch C:** Pitch Correction Bypass / Quick Reference Tuner.
- **Knob 1 (KEY):** Tonic Root Note selector (`C` through `B`).
- **Knob 2 (SPEED):** Retune Speed (`0 ms` robotic to `100 ms` invisible).
- **Knob 3 (REVERB):** Plate Reverb & Ambience blend.

### Tank-B Control Assignments
- Fretless bassists and upright players performing live in loud venues without clear wedge monitoring can run Scene C (`SCALE_TYPE = CHROMATIC`, `HUMANIZE_VIB = 90%`) as an invisible safety net protecting fast intonation shifts!

### Black Box Desktop Configuration
- **Low-Latency Mic / Line Routing:** Pair an external compact mic preamp straight into Black Box for live vocalists or horn players needing studio-grade zero-latency pitch correction and reverb on stage.
- **MIDI Clock / Key Track (`CC #92`):** Dynamically switches `KEY_ROOT` automatically alongside backing tracks or DAW song parts.
