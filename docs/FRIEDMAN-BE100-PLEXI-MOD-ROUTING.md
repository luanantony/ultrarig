# Friedman BE-100 / Hot-Rodded Plexi Routing Guide

This guide details Ultrarig signal-chain routing, switch-matrix voicing (`BE`, `HBE`, `SAT`, `C45`, `FAT`, `THUMP`), Greenback/V30 speaker IR blending, and hardware preset mappings modeled after the **Friedman BE-100 / BE-100 Deluxe** hot-rodded British EL34 platform.

---

## Amplifier Topology & Voicing Switches

Dave Friedman's hot-rodded Plexi architecture retains the dynamic pick touch, chewy midrange, and volume-knob cleanup of a vintage 1968 Marshall 100W while eliminating flubby sub-bass and ear-piercing upper treble:

- **Clean Channel (Buxom Betty / Plexi Clean):** Warm, 3D clean headroom with `Bright` toggle (`Off / Up / Down`) that pairs cleanly with fuzzes, compressors, and modulation without brittle ice-pick highs.
- **BE (Brown Eye) Channel:** Cascaded hot-rodded Plexi grind delivering articulate, open-chord separation at medium-high gain. Every note in complex suspended voicings stays distinct even with palm-muted bounce.
- **HBE (Hairy Brown Eye) Channel:** Inserts an extra 12AX7 gain stage ahead of the BE core for liquid solo sustain, tighter compression, and aggressive 80s-to-modern hard rock saturation.
- **Key Voicing Toggles:**
  - **C45 (450 pF Bright Cap):** Adds upper-mid harmonic sparkle ($2.2\text{ kHz} - 4.5\text{ kHz}$) and pick-attack snap; ideal with dark mahogany Les Paul humbuckers.
  - **SAT (Diode Saturation Switch):** Engages soft asymmetrical clipping diodes inside the gain chain for tighter compression and added harmonic sustain at lower master volumes (slight drop in output headroom).
  - **FAT Switch:** Shifts low-mid thickness ($200\text{ Hz} - 380\text{ Hz}$) upward for single-coils (`Strat/Tele`) or thin-sounding guitars.
  - **THUMP & RESPONSE (Power Amp):** `Thump` dials negative-feedback speaker resonance around $85\text{ Hz} - 120\text{ Hz}$, while `Response` sets power-tube sag/tightness across the EL34 quad.

---

## Recommended Ultrarig Signal Chain

```
[Guitar Pickup (PAF Humbucker / Hot Single-Coil)]
   │
   ▼
[Soft Noise Gate (HBE Only)] ──► Threshold -52 dB, Release 90 ms (preserves volume-knob cleanup)
   │
   ▼
[Pre-Amp Color / Boost] ──► Optional Klon-style clean push (Gain 15%, Level 75%) or Golden Pearl
   │                         Avoid cutting too much bass if FAT/THUMP are already low!
   ▼
[Friedman BE-100 Amp Model] ──► Clean / BE / HBE + Switches (C45 / SAT / FAT)
   │
   ▼
[EL34 Power Stage + Thump/Presence] ──► Master @ 42–55% for classic Plexi harmonic bloom
   │
   ▼
[Friedman 4x12 Hybrid Cab IR] ──► Top: Celestion G12M-25 Greenbacks (SM57) + Bottom: V30s (R121)
   │
   ▼
[Post-Cab Polishing EQ] ──► HPF 80 Hz (18 dB/oct) + LPF 8.2 kHz
   │
   ▼
[Ultra-Transparent Effects Loop] ──► Micro-Pitch (±6 cents) → Dual Tape/BBD Delay → Warm Plate
```

### Signature 4x12 Speaker Pairing (Greenback + V30 Split)
A stock Friedman 4x12 cabinet mixes **25W Celestion Greenbacks on top** (woody $600\text{ Hz}-1.2\text{ kHz}$ bite and creamy top-end breakup) with **Celestion Vintage 30s on the bottom** (tight low-end authority and forward $2.4\text{ kHz}$ punch). Blending a **Greenback SM57 IR (60%)** with a **V30 Royer 121 Ribbon IR (40%)** captures the exact studio-ready BE-100 signature without harshness.

---

## Parameter Specifications

| Stage / Parameter | Clean (Buxom) | BE (Brown Eye) | HBE (High-Gain Lead) | Technical Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Input Gate** | OFF | $-58\text{ dB}$ (Light) | $-48\text{ dB}$ | Keeps BE dynamic volume-knob cleanups intact; tames HBE hiss |
| **Pre-OD Boost** | OFF | Optional Klon (`Drive 10%`) | OFF (or mild mid push) | Enhances upper-mid vocal cut without squashing Plexi pick response |
| **Preamp Gain** | $28\% - 40\%$ | $52\% - 64\%$ | $58\% - 70\%$ | Sweet spot for rich EL34 harmonic grind with clear string separation |
| **Bass** | $50\%$ | $46\% - 54\%$ | $40\% - 48\%$ | Controls pre-clipping low-end thickness without flubbing palm mutes |
| **Mid** | $55\%$ | $58\% - 68\%$ | $55\% - 64\%$ | Drives signature British crunch vocal authority |
| **Treble** | $58\%$ | $54\% - 62\%$ | $52\% - 58\%$ | Balances upper-harmonic pick snap (lower slightly if `C45` is ON) |
| **C45 / SAT / FAT** | Bright `Up` | `C45 ON`, `SAT OFF` | `C45 ON`, `SAT ON` | Shapes chime, diode compression, and single-coil thickness |
| **Presence / Thump** | Pres $52\%$ / Thump $45\%$ | Pres $56\%$ / Thump $58\%$ | Pres $50\%$ / Thump $52\%$ | Sets $4\times12$ cabinet punch and top-end air in power section |
| **Cab IR Blend** | Greenback $2\times12$ / $4\times12$ | $60\%$ G12M + $40\%$ V30 | $50\%$ G12M + $50\%$ V30 | Delivers classic Friedman warm crunch without $4\text{ kHz}$ fizz |
| **Post-Cab HPF / LPF** | $75\text{ Hz} / 10\text{ kHz}$ | $80\text{ Hz} / 8.2\text{ kHz}$ | $85\text{ Hz} / 7.8\text{ kHz}$ | Carves space for bass guitar and cymbals in live/studio mixes |

---

## Curated Ultrarig Scenes

### 1. Brown Eye Classic Arena Crunch (BE Channel, Dynamic Touch)
- **Target Use:** Classic rock, 80s hard rock rhythms, and touch-sensitive blues-rock (`Les Paul / Superstrat`).
- **Chain:** `BE Channel (Gain 56%, Bass 50%, Mid 64%, Treb 56%, C45 ON, SAT OFF)` → `Thump 58%` → `G12M + V30 4x12 IR` → `Short Room Ambience (0.9 s)`.
- **Character:** Cleans up seamlessly when rolling guitar volume down to 6, and roars into muscular crunch at 10.

### 2. HBE Saturated 80s Sunset Strip Lead
- **Target Use:** Shredding solos, soaring sustain, and stadium lead lines.
- **Chain:** `Gate (-48 dB)` → `HBE Channel (Gain 64%, Bass 42%, Mid 60%, Treb 54%, SAT ON, C45 ON)` → `G12M/V30 Dual Mic IR` → `Micro-Pitch (±6 cents, 18% Mix)` → `Analog BBD Delay (395 ms, Fdbk 32%, Mix 24%)` → `Warm Plate (1.6 s)`.
- **Character:** Liquid, forgiving sustain under the fingers while keeping warm British EL34 midrange clarity.

### 3. Single-Coil Strat FAT Crunch (SRV-Meets-Plexi Hybrid)
- **Target Use:** Expressive neck/bridge Stratocaster or Telecaster rock rhythms and biting leads.
- **Chain:** `BE Channel (Gain 50%, Bass 54%, Mid 66%, Treb 50%, FAT ON, C45 OFF)` → `Klon Boost (Gain 15%, Level 75%)` → `4x12 Heritage Greenback IR` → `Spring/Plate Reverb (1.4 s)`.
- **Character:** Thickens single-coil bridge pickups so they sound massive and woody rather than thin.

### 4. Buxom Clean & Stereo Mod Pedal Platform
- **Target Use:** Arpeggiated ballad verses, clean funk rhythms, and lush stereo modulation passages.
- **Chain:** `Clean Channel (Gain 32%, Bright Middle, Bass 52%, Mid 54%, Treb 60%)` → `2x12 G12-65 / Greenback IR` → `Slow Analog Chorus (0.35 Hz, 26% Mix)` → `Dotted-1/8 Tape Delay (360 ms)` → `Hall Reverb (2.5 s)`.
- **Character:** Dimensional, warm British clean tone with zero harshness.

---

## Hardware Controller & Preset Mapping

### M-VAVE Tank-G / Tank-B (British Hot-Rod Rig)
- **Slot A (Comp/Boost):** For BE Crunch solo push, engage clean/warm overdrive (`DRIVE` 12%, `TONE` 55%, `VOL` 78%).
- **Slot B (Amp):** Select **UK Plexi / Friedman-style Crunch** (`GAIN` 55% for BE, `68%` for HBE, `BASS` 48%, `MID` 64%, `TREB` 56%).
- **Slot E (Cab IR):** Load a `Greenback_V30_Blend.wav` IR (`HPF 80 Hz`, `LPF 8.2 kHz`) to get authentic studio cabinet depth.
- **Slot F (Delay/Reverb):** Keep tight Room Reverb (`MIX 14%`) for rhythms, and engage Stereo Delay (`390 ms`, `MIX 24%`) for HBE solos.

### M-VAVE Black Box (Live Direct & Studio Tracking)
- **NOISE GATE:** Set around `35–42` only on HBE high-gain scenes; keep `0–15` on BE Crunch so guitar volume-knob dynamics remain intact.
- **AMP / CAB:** Pair British EL34 Hot-Rod model with `Friedman_4x12_SM57_R121.wav` IR (`LEVEL 85%`).
- **MOD / DLY:** Combine subtle `Chorus` (`DEPTH 16%`) or `Phaser` ahead of the amp for vintage EVH/Plexi flavor, plus `390 ms` Tape Echo post-cab for lead width.
