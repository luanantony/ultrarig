# Victory VX100 Super Kraken (Gain I British vs. Gain II American) Routing Guide

This guide documents Ultrarig signal-chain routing, dual-voice **Gain I (`Hot-Rodded British`) vs. Gain II (`Modern US High-Gain`)** staging, `Bass Focus` low-end tightening, `6L6` vs. `EL34` power voicing, and hardware preset mappings modeled after the **Victory VX100 The Super Kraken** (*Rabea Massaad*, modern progressive metal & studio rock).

---

## Amplifier Topology & Dual-Heritage Architecture

Co-designed by Martin Kidd and Rabea Massaad, the **Victory Super Kraken (`VX100`)** bridges the classic gap between tight British Marshall grind and crushing American 5150/Recto sub-authority inside one compact 100W head:

- **Channel 1 — Clean + Gain I (`Hot-Rodded JCM800 / British Crunch`):** Features a dedicated sparkling `Clean` mode plus **`Gain I`**, which stacks classic British EL34-flavored midrange bark and open chord separation without excessive compression. Ideal for classic rock, punk, and expressive touch-sensitive rhythm playing.
- **Channel 2 — Gain II (`Modern American High-Gain`):** Adds an extra cascaded gain stage biased heavily toward tight, modern progressive metal (`5150 III` / `Rectifier` clarity) with huge sustain for legato leads and downtuned 7/8-string palm mutes.
- **`Bass Focus` Switch (Sub-120 Hz Pre-Tightener & Resonant Shift):** Engaging **`Bass Focus`** tightens sub-100 Hz input excursion *before* distortion while subtly shifting low-mid thump forward into the punchy `110 Hz–160 Hz` chest zone — eliminating the need for an external overdrive boost on standard-to-Drop-C guitars!
- **Power-Amp `Focus / Presence` & `6L6` vs. `EL34` Bias:** Choosing `6L6` power tubes delivers faster sub-bass tracking and glassy top-end punch for djent/baritone riffs; choosing `EL34` injects chewy `800 Hz` British grind for Gain I rock crunch and singing leads.

---

## Recommended Ultrarig Signal Chain

```
[Baritone / 7-String (Bare Knuckle Silo/Juggernaut) OR Passive/Active Humbucker]
   │
   ▼
[Fast Sidechain Noise Gate (Gain II Only)] ──► Keyed from Dry DI, Thresh -46 dB, Hold 14 ms
   │
   ▼
[Optional Pre-OD Boost (Drop F# / 8-String Only)] ──► Precision OD (Drive 0%, Level 82%)
   │                                                   (Bypass on 6-strings when Bass Focus is ON!)
   ▼
[Victory VX100 Preamp Model] ──► Clean / Gain I (British) / Gain II (US High-Gain)
   │                              + Bass Focus ON (Tight) / OFF (Thick Lead/Rock)
   ▼
[100W 6L6 or EL34 Power Stage] ──► Master 40–52% + Power Presence 52–62%
   │
   ▼
[Victory / Celestion 2x12 or 4x12 Cab IR] ──► V30 + G12M-65 Creamback (SM57 + R121 Blend)
   │
   ▼
[Post-Cab Surgical EQ] ──► HPF 82 Hz (18 dB/oct) + LPF 7.8 kHz
   │
   ▼
[Post-Loop Stereo Time Effects] ──► Micro-Pitch (±6 cents) + Dotted-1/8 Tape Delay (Leads)
```

### Gain I vs. Gain II Lead Strategy
If playing **melodic rock or expressive soloing**, try boosting **`Gain I` (`Gain 62%`, `Bass Focus OFF`)** with a transparent Klon/TS pedal instead of always defaulting to `Gain II` — `Gain I` keeps raw pick string-snap intact while `Gain II` delivers effortless, compressed legato saturation for modern shred and drop-tuned metal.

---

## Parameter Specifications

| Stage / Parameter | Clean Mode | Gain I (British Crunch) | Gain II (US Modern High-Gain) | Technical Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Input Gate Thresh** | Bypass | $-56\text{ dB}$ (Light) | $-46\text{ dB}$ to $-40\text{ dB}$ | Locks silence on downtuned stops without cutting Gain I dynamics |
| **Bass Focus Switch** | `OFF` (Full Clean) | `OFF` (Rock) / `ON` (Tight) | **`ON`** (Drop Tunings) / `OFF` (Lead) | Tightens sub-120 Hz excursion pre-clip on heavy riffs |
| **Preamp Gain** | $24\% - 36\%$ | $52\% - 64\%$ | $54\% - 66\%$ | Keeps complex extended-range intervals distinct under gain |
| **Bass** | $54\%$ | $50\% - 58\%$ | $44\% - 52\%$ | Prevents low-B/low-C power chords from choking the power stage |
| **Middle** | $52\%$ | $60\% - 68\%$ | $54\% - 62\%$ | Controls British growl (`Gain I`) vs. modern mix cut (`Gain II`) |
| **Treble** | $58\%$ | $54\% - 62\%$ | $52\% - 60\%$ | Sets pick-attack crispness without harsh upper fizz |
| **Presence** | $54\%$ | $56\% - 64\%$ | $50\% - 58\%$ | Opens upper-harmonic sparkle in power-amp feedback loop |
| **Cab IR Blend** | `2x12 Creamback H-75` | `4x12 V30 + Creamback` | `4x12 Oversized V30 (57+121)` | Pairs Victory's punchy mids with classic Celestion warmth |
| **Post-Cab HPF / LPF** | $75\text{ Hz} / 9.8\text{ kHz}$ | $80\text{ Hz} / 8.2\text{ kHz}$ | $85\text{ Hz} / 7.8\text{ kHz}$ | Keeps mix tight alongside bass guitar and cymbals |

---

## Curated Ultrarig Scenes

### 1. Gain II `Bass Focus ON` Progressive Baritone Rhythm
- **Target Use:** Drop-A / Drop-C# progressive metal (*Toska*, *Periphery*, modern metalcore), syncopated palm mutes, and heavy octaves.
- **Chain:** `Gate (-45 dB)` → `VX100 Gain II (Gain 58%, Bass 46%, Mid 58%, Treb 56%, Bass Focus ON, 6L6 Mode)` → `4x12 V30 + G12M-65 Creamback IR (SM57 + R121)` → `HPF 84 Hz / LPF 7.8 kHz`.
- **Character:** Massive, modern chest slam with instant pick recovery and zero mud even without an external OD boost.

### 2. Gain I Hot-Rodded British Crunch (Rabea Rock Mode)
- **Target Use:** Classic-to-modern hard rock, expressive thumb/finger hybrid picking, and volume-knob dynamic cleanup.
- **Chain:** `Gain I (Gain 58%, Bass 54%, Mid 64%, Treb 58%, Bass Focus OFF, EL34 Mode)` → `2x12 / 4x12 Creamback + V30 Hybrid IR` → `Short Studio Room (1.0 s)`.
- **Character:** Organic, chewy midrange growl that breathes dynamically like a modified JCM800.

### 3. Gain II Fluid Legato Lead & Atmospheric Echo
- **Target Use:** Wide-interval tapping, singing melodic solos, and soaring ambient rock climaxes.
- **Chain:** `Gate (-46 dB)` → `VX100 Gain II (Gain 64%, Mid 64%, Treb 54%, Bass Focus OFF for thicker lead body)` → `V30 + R121 Ribbon IR` → `Micro-Pitch (±6 cents, 18% Mix)` → `Dotted-1/8 Tape Delay (385 ms, Mix 24%)` → `Warm Plate (1.7 s)`.
- **Character:** Thick, sustaining vocal lead tone that never turns thin on high frets.

### 4. Super Kraken Clean & Stereo Shimmer Ambient Bed
- **Target Use:** Clean baritone chord arpeggios and ambient post-metal clean sections.
- **Chain:** `Clean Mode (Gain 30%, Bass 52%, Mid 50%, Treb 60%, 6L6 Headroom)` → `2x12 Creamback Clean IR` → `Analog Chorus (0.35 Hz, 24%)` → `Ping-Pong Delay (360/540 ms)` → `Lush Hall (3.2 s)`.
- **Character:** Punchy, warm clean headroom ready for heavy modulation pedals.

---

## Hardware Controller & Preset Mapping

### M-VAVE Tank-G / Tank-B (British/US Dual-Voice Rig)
- **Preset 1 (Clean Ambient):** Clean US/UK headroom (`GAIN 24%`) + `CHORUS` (`DEPTH 24%`) + `HALL REV` (`MIX 30%`).
- **Preset 2 (Gain I British Rock):** `AMP` British Hot-Rod (`GAIN 56%`, `MID 64%`, `BASS 52%`) → `IR` `Creamback_V30_2x12.wav` (`HPF 80 Hz`, `LPF 8.2 kHz`).
- **Preset 3 (Gain II Modern Metal):** `GATE` fast (`58%`) + `PRE-BOOST` (`DRIVE 0%, VOL 80%` to emulate `Bass Focus ON`) → `AMP` Modern US/UK High-Gain (`GAIN 60%`, `MID 58%`) → `IR` `V30_4x12_SM57_R121.wav` (`LPF 7.8 kHz`).

### M-VAVE Black Box (Baritone & Live Switching)
- **NOISE GATE:** Set around `46–54` on Gain II high-gain rhythms; drop to `0–15` on Clean and Gain I scenes for expressive touch dynamics.
- **CAB / IR Slot:** Load `Victory_V30_Creamback_Blend.wav` (`LEVEL 85%`, `HPF 82 Hz`, `LPF 7.8 kHz`) for balanced British warmth plus American punch.
