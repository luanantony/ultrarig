# Multi-Threshold Noise Gate & 4-Cable Sidechain Keying Guide

This guide details **4-Cable Sidechain Keying** (inspired by the **ISP Decimator G-String** and **Fortin Zuul**), **dual-threshold Schmitt hysteresis**, key-input hum filtering, and preset configuration for surgical noise gating within UltraRig for M-VAVE hardware (Tank-G v1/v2, Tank-B, and Black Box).

---

## 1. Why Standard Noise Gates Fail on High-Gain Rigs

Conventional single-block noise gates suffer an inescapable dilemma regardless of where they are placed in a high-gain signal chain:

```
Flaw 1 (Gate BEFORE Preamp): Silences pickup hum, BUT leaves loud 5-stage 12AX7 preamp hiss roaring!
Flaw 2 (Gate AFTER Preamp):  Heavy distortion compresses noise floor up to -25 dBFS; setting threshold
                             high enough to block hiss chokes clean guitar volume-knob rollbacks!
```

### 1.1 The 4-Cable Sidechain Keying Solution

**Sidechain Keyed Gating** solves both problems simultaneously by physically separating *where the gate listens* from *where the gate cuts*:

```
Guitar Input (Clean Raw Signal) ──┬──► [ Key Sidechain Filter (70 Hz - 3.5 kHz) ] ──► [ Hysteresis Detector ]
                                  │                                                            │ (Control CV)
                                  ▼                                                            ▼
                      [ Overdrive / 5150 / Recto Preamp ] ────────────► [ Post-Preamp VCA Gate ] ──► Delay/Reverb
```

1. **Pure Raw Pickup Keying:** UltraRig taps a clean sidechain copy directly at the **Instrument Input Jack** (prior to any boosts, fuzzes, or high-gain tube models). Because unamplified pickups preserve $> 60\text{ dB}$ of clean dynamic headroom, the detector distinguishes cleanly between muted strings and soft, rolled-back volume-pot chords!
2. **Post-Preamp / Pre-FX Attenuation:** The VCA gate executes its gain reduction **after** all noisy high-gain preamp stages (and strictly *before* Delay and Reverb blocks so ambient trails decay organically).
3. **Result:** Both 60 Hz single-coil hum *and* 5-stage tube hiss snap instantaneously to digital silence on palm mutes, while delicate volume-knob clean tones remain untouched!

### 1.2 Hysteresis & Sidechain Key Filtering

- **Dual-Threshold Hysteresis (`OPEN` vs. `CLOSE`):** Opening the gate $4\text{ dB} - 6\text{ dB}$ higher than the closing threshold eliminates rapid "chattering" or fluttering on decaying chord tails.
- **Sidechain Key Band-Pass (`70 Hz - 3.5 kHz`):** Blocks 60 Hz electrical hum and high-frequency static from accidentally falsely triggering the gate detector open!

---

## 2. DSP Signal Chain & Processing Topology

```
Instrument Input
   │
   ├──► [ Sidechain Key Tap (Clean Pre-Gain) ] ──► [ 70 Hz - 3.5 kHz Key Filter ]
   │                                                          │
   │                                                          ▼
   │                                              [ Dual-Threshold Hysteresis + Hold/Release ]
   │                                                          │ (VCA Gain Curve)
   ▼                                                          ▼
[ Boosts / Overdrive / High-Gain Preamp ] ───────► [ Post-Preamp VCA Gate / Expander ] ──► Cab IR / FX ──► Out
```

---

## 3. Parameter Specifications

| Parameter | Range | Default | Unit | Description |
| :--- | :--- | :--- | :--- | :--- |
| `GATE_TOPOLOGY` | `SIDECHAIN_KEY` / `STANDARD_INLINE` | `SIDECHAIN_KEY` | mode | Taps clean input key (`SIDECHAIN_KEY`) vs. local post-gain threshold. |
| `EXPANDER_MODE` | `HARD_GATE` / `DOWN_EXPANDER` | `HARD_GATE` | mode | Instant silence clamp (`HARD`) vs. gentle progressive fade (`EXPANDER`).|
| `THRESHOLD_DB` | `-70.0` to `-15.0` | `-42.0` | dBFS | Raw pickup closing threshold triggering gate attenuation. |
| `HYSTERESIS_DB` | `1.0` - `12.0` | `5.0` | dB | Margin between closing and opening thresholds preventing tail flutter. |
| `HOLD_MS` | `5` - `150` | `22` | ms | Minimum time gate stays open before beginning release decay. |
| `RELEASE_MS` | `8` - `500` | `28` | ms | Fade-out speed (`10-20 ms` = Djent staccato; `>120 ms` = smooth rock). |
| `RANGE_FLOOR` | `-80` to `-12` | `-80` | dB | Maximum attenuation depth (`-80 dB` silent; `-22 dB` vintage natural). |
| `KEY_FILTER_SW` | `OFF` / `ON` | `ON` | bool | Filters 60 Hz hum and hiss out of the raw sidechain key detector. |

---

## 4. Factory Scene Presets

### Scene A: 4-Cable Keyed Tight Metal Chug (Zuul / G-String Precision)
- **Concept:** Surgical, ultra-quiet modern metal silencing removing all 5150 / Rectifier / VH4 preamp hiss while letting solos sustain naturally!
- **Settings:** `GATE_TOPOLOGY = SIDECHAIN_KEY`, `EXPANDER_MODE = HARD_GATE`, `THRESHOLD_DB = -40 dBFS`, `HYSTERESIS_DB = 5.0 dB`, `HOLD_MS = 18 ms`, `RELEASE_MS = 22 ms`, `RANGE_FLOOR = -80 dB`.

### Scene B: Clean-Up Volume Rollback Sensitive Gate (Blues & Classic Rock)
- **Concept:** Preserves vintage Fender / Plexi touch dynamics and subtle volume-knob clean-ups without abrupt note cutoffs.
- **Settings:** `GATE_TOPOLOGY = SIDECHAIN_KEY`, `EXPANDER_MODE = DOWN_EXPANDER`, `THRESHOLD_DB = -52 dBFS`, `HYSTERESIS_DB = 6.0 dB`, `RELEASE_MS = 180 ms`, `RANGE_FLOOR = -24 dB`.

### Scene C: Studio Single-Coil 60Hz Hum Tamer (Strat / Tele)
- **Concept:** Eliminates noisy 60-cycle mains hum from vintage single-coil pickups between vocal phrases while keeping sparkling cleans silky smooth.
- **Settings:** `KEY_FILTER_SW = ON`, `THRESHOLD_DB = -48 dBFS`, `RELEASE_MS = 120 ms`, `RANGE_FLOOR = -36 dB`.

### Scene D: Staccato Breakdown Zero-Tail Clamp (Djent Machine)
- **Concept:** Hyper-aggressive djent and progressive metal breakdown gating chopping every silent gap between syncopated 8-string stops to absolute zero!
- **Settings:** `GATE_TOPOLOGY = SIDECHAIN_KEY`, `THRESHOLD_DB = -32 dBFS`, `HYSTERESIS_DB = 3.0 dB`, `HOLD_MS = 8 ms`, `RELEASE_MS = 12 ms`.

---

## 5. Hardware Setup & Mapping

### Tank-G (v1 / v2) Control Assignments
- **Internal Zero-Cable Sidechain:** UltraRig executes true sidechain keying *internally* across DSP blocks—requiring only a single standard instrument cable into Tank-G while routing clean pickup energy straight to the post-preamp VCA gate!
- **Footswitch A:** Scene A (Tight Metal Chug) / Scene D (Djent Breakdown Clamp).
- **Knob 1 (GATE):** Closing Threshold (`THRESHOLD_DB`).
- **Knob 2 (RELEASE):** Release Fade Speed (`10 ms` to `300 ms`).

### Tank-B Control Assignments
- Bassists pushing aggressive fuzzes (Woolly Mammoth / Green Russian) or high-gain Darkglass B7K drives benefit immensely from `SIDECHAIN_KEY` gating—eliminating loud overdrive hiss between funk ghost notes without chopping low-$B_0$ sustain!

### Black Box Desktop Configuration
- **External Hardware Amp 4-Cable Method (4CM):** Route physical guitar into Black Box Input L (Key Detection), send Pre-Loop Send to an external tube amp input, return amp FX Send back into Black Box Return, and engage `SIDECHAIN_KEY` Gate post-amp for true physical ISP Decimator G-String silence on real tube stacks!
