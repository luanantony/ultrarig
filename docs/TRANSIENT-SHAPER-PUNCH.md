# Transient Shaper & Level-Independent Parallel Punch Guide

This guide details **level-independent differential envelope tracking** (inspired by the **SPL Transient Designer**), threshold-free **Attack vs. Sustain separation**, soft-clip transient ceiling protection, and practical preset configuration within UltraRig for M-VAVE hardware (Tank-G v1/v2, Tank-B, and Black Box).

---

## 1. Algorithmic Principles of Differential Transient Shaping

Traditional compressors react exclusively to absolute volume crossing a fixed **Threshold** (e.g. `-18 dBFS`), meaning soft fingerpicked notes pass untouched while loud chords are squashed. A **Transient Shaper** solves this through **Threshold-Free Differential Envelope Detection**:

```
Instrument In ──┬──► [ Fast Attack Envelope (0.5 ms) ] ───┐
                │                                         ├─► Δ_Attack = E_fast - E_med ──► [ Attack Gain (-15 to +15 dB) ]
                ├──► [ Medium RMS Envelope (25 ms) ] ─────┤                                           │
                │                                         ├─► Δ_Sustain = E_med - E_slow ─► [ Sustain Gain (-15 to +15 dB) ]
                └──► [ Slow Decay Envelope (280 ms) ] ────┘                                           │
                                                                                                      ▼
Instrument In ────────────────────────────────────────────► [ VCA Gain Stage + Soft Ceiling Limiter ] ──► Out
```

### 1.1 Independent Attack & Sustain Sculpting

1. **Level-Independent Attack ($\Delta_{\text{att}} = E_{\text{fast}} - E_{\text{med}}$):** Because the fast follower rises instantaneously on pick strikes while the medium follower lags slightly behind, their positive difference isolates *only* the initial percussive transient regardless of input level!
   - **Boosting Attack ($+3\text{ dB}$ to $+12\text{ dB}$):** Injects razor-sharp pick articulation, funk scratch snap, and slap-bass pop without compressing chord sustain.
   - **Cutting Attack ($-3\text{ dB}$ to $-12\text{ dB}$):** Gently shaves away harsh acoustic piezo clack, *dedeira* clicks, and metallic string scrape—producing smooth, velvety attacks.
2. **Independent Sustain ($\Delta_{\text{sus}} = E_{\text{med}} - E_{\text{slow}}$):** Compares medium RMS energy against a long slow-release envelope to isolate note decay!
   - **Boosting Sustain ($+4\text{ dB}$ to $+10\text{ dB}$):** Extends ringing clean melodies and acoustic chords organically without raising background idle hum!
   - **Cutting Sustain ($-4\text{ dB}$ to $-12\text{ dB}$):** Tightens muddy room boom and clamps palm-muted rhythm trails into razor-sharp staccato punches.

### 1.2 Soft-Clip Ceiling Protection

Because pushing Attack by $+8\text{ dB}$ creates brief instantaneous voltage peaks, UltraRig inserts a transparent **soft-knee analog saturation ceiling** immediately after the VCA stage—ensuring boosted pick attacks punch cleanly instead of clipping AD/DA converters.

---

## 2. DSP Signal Chain & Processing Topology

```
Input Audio (Guitar / Bass / Acoustic Piezo / Percussion)
   │
   ├───► [ Parallel Unprocessed Clean Bus ] ────────────────────────────────────────────┐
   │                                                                                    │
   ▼                                                                                    │
[ Optional Crossover Focus: Full-Band / High Snap (> 1.2 kHz) / Low Punch (< 220 Hz) ]  │
   │                                                                                    │
   ▼                                                                                    │
[ Triple-Envelope Differential Computer (Fast / Medium / Slow) ]                        │
   │                                                                                    │
   ▼                                                                                    │
[ Dynamic VCA Shaper (Attack Gain + Sustain Gain) ]                                     │
   │                                                                                    │
   ▼                                                                                    │
[ Soft Analog Saturation Ceiling (-1.5 dBFS Safe Limiting) ] ──► [ Wet Blend Mix ] ─────┴──► Out
```

---

## 3. Parameter Specifications

| Parameter | Range | Default | Unit | Description |
| :--- | :--- | :--- | :--- | :--- |
| `SHAPER_MODE` | `FULL_BAND` / `HIGH_SNAP` / `LOW_PUNCH` | `FULL_BAND` | mode | Targets whole signal, high pick snap (> 1.2 kHz), or low punch (< 220 Hz).|
| `ATTACK_DB` | `-15.0` to `+15.0` | `+4.5` | dB | Amplifies pick/slap transient snap (`+`) or softens harsh piezo click (`-`).|
| `SUSTAIN_DB` | `-15.0` to `+15.0` | `0.0` | dB | Extends ringing harmonic tail (`+`) or tightens staccato damping (`-`). |
| `ATTACK_TIME` | `0.5` - `25.0` | `3.5` | ms | Length of transient window shaped by `ATTACK_DB`. |
| `SUSTAIN_REL` | `80` - `800` | `260` | ms | Release time constant governing decay tail boost/clamp speed. |
| `SOFT_CEILING` | `OFF` / `SOFT_TAPE` | `SOFT_TAPE` | mode | Rounds extreme positive attack boosts naturally without digital harshness. |
| `PARALLEL_MIX` | `0` - `100` | `100` | % | New-York style parallel blend between raw signal and shaped transients. |

---

## 4. Factory Scene Presets

### Scene A: Funk Slap Attack Snap Booster (Nile Rodgers / Marcus Miller)
- **Concept:** Crisp, snappy 16th-note funk guitar strums and explosive slap-bass pops with zero muddy tail clutter.
- **Settings:** `SHAPER_MODE = FULL_BAND` (or `HIGH_SNAP`), `ATTACK_DB = +7.5 dB`, `SUSTAIN_DB = -3.5 dB`, `ATTACK_TIME = 2.5 ms`.
- **Mix:** `PARALLEL_MIX = 90%`.

### Scene B: Softened Piezo Attack (Zero Quack Acoustic Smooth)
- **Concept:** Transforms harsh, clicky acoustic piezo transducers (steel strings, cavaquinho, or mandolin) into smooth, rounded condenser-mic realism!
- **Settings:** `SHAPER_MODE = HIGH_SNAP` (`> 1.2 kHz`), `ATTACK_DB = -6.5 dB`, `SUSTAIN_DB = +4.5 dB`, `ATTACK_TIME = 4.0 ms`.
- **Mix:** `PARALLEL_MIX = 100%`.

### Scene C: Extended Guitar Sustain Without Noise (Clean Solo Bloom)
- **Concept:** Endless singing clean sustain for jazz-fusion chords and ambient leads without the pumping or noise-floor hiss of heavy compressors.
- **Settings:** `SHAPER_MODE = FULL_BAND`, `ATTACK_DB = +1.5 dB`, `SUSTAIN_DB = +8.5 dB`, `SUSTAIN_REL = 450 ms`.
- **Space:** Subtle Studio Hall Reverb (`2.0 s`, `20%` mix).

### Scene D: Tight Staccato Djent Gate-Shaper (High-Speed Palm Mutes)
- **Concept:** Placed *before* a high-gain preamp (5150 / VH4), cutting sustain sharply transforms loose pickups into machine-tight staccato metal punches!
- **Settings:** `SHAPER_MODE = FULL_BAND`, `ATTACK_DB = +5.5 dB`, `SUSTAIN_DB = -9.5 dB`, `SUSTAIN_REL = 110 ms`.

---

## 5. Hardware Setup & Mapping

### Tank-G (v1 / v2) Control Assignments
- **Footswitch A:** Scene A (Funk Attack Snap) / Scene B (Softened Piezo Acoustic).
- **Footswitch B:** Scene C (Clean Solo Sustain).
- **Footswitch C:** Scene D (Pre-Gain Tight Djent Shaper) / Bypass.
- **Knob 1 (ATTACK):** Transient Attack (`-15 dB` soft to `+15 dB` punch).
- **Knob 2 (SUSTAIN):** Tail Sustain (`-15 dB` staccato to `+15 dB` infinite bloom).
- **Knob 3 (BLEND):** Parallel New-York Punch mix.

### Tank-B Control Assignments
- A secret weapon for fingerstyle and slap bassists: engage `SHAPER_MODE = LOW_PUNCH` with `ATTACK_DB = +6.0 dB` to make bass notes hit chest-thumping FOH subwoofers like a studio kick drum without altering overall RMS mix balance!

### Black Box Desktop Configuration
- **Pre-Amp vs. Post-IR Switching:** Place Transient Shaper *before* amp modeling to tighten high-gain metal tracking (Scene D), or *after* cabinet IRs as a final mastering bus enhancer (Scenes A & C).
