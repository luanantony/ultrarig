# Uni-Vibe Photocell & Asymmetric Rotary Modulation Guide

This guide covers Ultrarig signal-chain routing, 4-stage cadmium-sulfide (CdS) photocell modeling, pre-fuzz vs. post-amp placement, expression speed control, and hardware preset mappings modeled after the **Shin-ei / Univox Uni-Vibe** and **Leslie 147 Rotary** textures.

---

## Photocell Physics & Asymmetric Throb

Unlike standard linear BBD chorus pedals or symmetrical optical phasers, the classic Uni-Vibe creates its signature chewy "heartbeat throb" through non-linear optoelectronics:

- **Incandescent Bulb Thermal Lag & Asymmetry:** A pulsing incandescent lamp illuminates four separate CdS photoresistors (`LDRs`) housed inside a light-tight aluminum cap. Because a filament heats up faster than it cools down (and each LDR responds unevenly), the phase-shift sweep moves in a **lopsided, heart-like wave** rather than a sterile sine triangle.
- **Uneven 4-Stage All-Pass Network:** The four cascaded all-pass filters do not sit at uniform octaves (`~100 Hz`, `~350 Hz`, `~900 Hz`, `~2.4 kHz` staggered spacing), producing a deep, syrupy **low-mid pulse** (`220 Hz - 650 Hz`) instead of thin high-end phase swoosh.
- **Chorus vs. Vibrato Mode:**
  - **Chorus (50/50 Dry + Phase-Shifted Blend):** Mixes the phase-shifted signal with dry guitar to create sweeping notches and classic *Bridge of Sighs* / *Machine Gun* psychedelic throb.
  - **Vibrato (100% Wet Phase-Shifted):** Removes the dry path completely, exposing pure asymmetric Doppler pitch-bend wobble ideal for dark organ-like rotary pads.
- **Discrete Class-A Preamp Buffer Coloration:** Even when bypassed or pushed, the original 18V/24V discrete transistor buffer imparts slight low-end weight and warm upper-mid rounding that tames brittle Stratocaster bridge pickups.

---

## Recommended Ultrarig Signal Chain

### Classic Psychedelic Chain (Pre-Fuzz / Pre-Amp)
```
[Stratocaster / Single-Coil (Neck or Bridge)]
   │
   ▼
[Vintage Fuzz Face / Octavia (High-Z Sensitive)]
   │  (Or place Uni-Vibe BEFORE Fuzz if wanting smoother vocal sweep without fuzzy roar)
   ▼
[Uni-Vibe 4-Stage Photocell Model] ◄── [Expression Pedal -> Bulb Speed (0.4 Hz to 6.5 Hz)]
   │  (Chorus 50/50 or Vibrato 100% Wet + Bulb Bias / Throb Symmetry)
   ▼
[Marshall Plexi / JTM45 Edge-of-Breakup] ──► Gain 45–58% (lets pulse breathe dynamically)
   │
   ▼
[4x12 G12M-25 Greenback Cab IR] ──► Warm 7.8 kHz LPF + Analog Spring/Room Reverb (1.6 s)
```

### Pre-Dirt vs. Post-Amp Routing Rule
- **Before Overdrive/Amp (Hendrix / Robin Trower Classic):** Placing the Uni-Vibe **ahead** of a breaking-up Plexi or Fuzz Face causes the phase notches to alter *which frequencies clip* on every LFO cycle. This produces organic, bubbling tube compression that sounds alive under the fingers.
- **After Cab / Parallel Stereo Loop (Gilmour / Modern Fusion):** Placing it **after** a Hiwatt or clean amp preserves crisp high-gain articulation and opens the door for stereo Leslie-style left/right cross-panning.

---

## Parameter Specifications

| Parameter | Recommended Setting | Sonic & Circuit Purpose |
| :--- | :--- | :--- |
| **Mode** | `Chorus` (50/50) / `Vibrato` (100% Wet) | Selects deep notch sweep (`Chorus`) vs. pure pitch wobble (`Vibrato`) |
| **Speed (Bulb Rate)** | Slow $0.5\text{ Hz} - 1.4\text{ Hz}$ / Fast $4.2\text{ Hz} - 6.8\text{ Hz}$ | Slow = breathing psychedelic throb; Fast = Leslie horn shimmer |
| **Intensity (Depth)** | $55\% - 85\%$ (Chorus) / $40\% - 65\%$ (Vibrato) | Sets filament brightness swing and notch sweep range across the 4 LDRs |
| **Bulb Bias / Symmetry** | Asymmetric $60/40$ ($+15\%$ low dwell) | Lengthens the warm low-mid dwell at the bottom of the sweep ("heartbeat") |
| **Low-End Throb Trim** | $120\text{ Hz} - 160\text{ Hz}$ Soft HPF | Prevents neck-pickup humbuckers from overloading amp bass during peak sweep |
| **Preamp Input Boost** | $+1.5\text{ dB}$ to $+3.0\text{ dB}$ Clean Gain | Emulates the vintage discrete 2SC828 transistor stage warmth |
| **Feedback / Resonance** | $15\% - 35\%$ (Low-Q) | Keeps sweeps vocal and woody instead of sci-fi jet-plane phaser territory |
| **Expression Heel/Toe** | Heel: $0.6\text{ Hz}$ / Toe: $5.8\text{ Hz}$ | Allows seamless slow-to-rotary speed swells mid-phrase like a Leslie brake |

---

## Curated Ultrarig Scenes

### 1. Woodstock Machine Gun Throb (Pre-Plexi Strat)
- **Target Use:** Hendrix-style chordal swells, dramatic whammy bends, and slow blues-rock leads.
- **Chain:** `Strat Neck Pickup` → `Germanium Fuzz Face (Guitar Vol 8.5/10)` → `Uni-Vibe Chorus Mode (Speed 0.9 Hz, Intensity 78%, Asymmetric 60/40)` → `JTM45 / Plexi Crunch (Gain 52%)` → `4x12 Greenback IR` → `Short Studio Room (1.2 s)`.
- **Character:** Thick, pulsing low-mid swirl where every single-note bend blooms through the breaking-up Plexi tubes.

### 2. Bridge of Sighs Deep Lush Swirl (Trower Slow Pulse)
- **Target Use:** Half-tempo brooding minor blues, wide vibrato sustain, and expressive power-trio riffs.
- **Chain:** `Uni-Vibe Chorus (Speed 0.65 Hz, Intensity 84%, Preamp Warmth +2 dB)` → `Edge-of-Breakup Tweed/Marshall Amp` → `2x12 Alnico Gold + G12M Blend IR` → `Tape Delay (340 ms, Mix 20%)` → `Spring Reverb (1.8 s)`.
- **Character:** Massive, liquid vocal heartbeat that fills a trio arrangement effortlessly.

### 3. Dark Side of the Moon Organ Rotary (Vibrato & Leslie Mode)
- **Target Use:** Gilmour-style shimmering clean chords, ambient swells, and organ-like chord pads.
- **Chain:** `Hiwatt DR103 High-Headroom Clean` → `4x12 Fane Crescendo IR` → `Uni-Vibe Vibrato Mode (100% Wet OR Stereo 70% Mix, Speed 4.8 Hz Exp-Controllable, Intensity 52%)` → `Analog BBD Delay (380 ms, Fdbk 35%)` → `Lush Hall (3.2 s)`.
- **Character:** Translucent spinning horn-and-drum rotary movement with zero mud on extended triads.

### 4. Stoner / Heavy Doom Swell Riff (Pre-High-Gain Fuzz)
- **Target Use:** Drop-C/C-Standard sludge riffs, Kyuss-style desert rock solos, and thick octave textures.
- **Chain:** `Uni-Vibe Chorus (Speed 1.3 Hz, Intensity 70%, 140 Hz Input HPF)` → `Big Muff / Orange OR120 Fuzzy Crunch` → `4x12 V30 + G12T-75 IR` → `Dark Analog Slap (115 ms)`.
- **Character:** Hypnotic filter movement carved straight through towering wall-of-fuzz distortion.

---

## Hardware Controller & Preset Mapping

### M-VAVE Tank-G / Tank-B (Vibe & Plexi Rig)
- **Slot A (Comp/Boost):** Light optical sustain (`COMP 25%`) if running clean rotary chords; **OFF** when pairing with vintage fuzz.
- **Slot D (Modulation):** Select **Univibe / Vibe** (or **Phaser** set to slow asymmetric sweep: `RATE` 18–25%, `DEPTH` 75%, `MIX` 50% for Chorus / 100% for Vibrato).
- **Slot B (Amp):** Pair ahead of a **Plexi / JTM45 / Clean Hiwatt** model (`GAIN` 45–55%) so modulation sweeps drive the preamp tubes organically.
- **Slot F (Delay/Reverb):** Spring or Plate Reverb (`MIX 25%`) + warm analog delay (`350 ms`, `MIX 22%`).

### M-VAVE Black Box (Stereo Rotary & Live Expression Rig)
- **MOD Module:** Select `Vibe` or `Rotary` (`SPEED` 22% slow throb or 65% fast Leslie, `DEPTH` 72%).
- **AMP / CAB Ordering:** Place `MOD` **pre-amp** for classic 60s/70s Hendrix/Trower throb, or **post-cab** inside Ultrarig for clean Pink Floyd-style stereo rotary shimmer.
- **Foot/Expression Mapping:** Assign expression pedal to `MOD SPEED` (`0.5 Hz -> 6.0 Hz`) for live ramp-up/ramp-down rotary swells.
