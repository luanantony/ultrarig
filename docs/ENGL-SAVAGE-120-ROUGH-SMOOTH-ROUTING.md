# Engl Savage 120 MkII (Ch1–Ch4 + Rough/Smooth & Contour) Routing Guide

This guide outlines Ultrarig signal-chain routing, 4-channel switching architecture, `Rough / Smooth` voicing, `Contour` mid-shift behavior, KT88/6550 power-section `Depth Boost`, and hardware preset mappings modeled after the **Engl Savage 120 MkII (E610/2)** German high-gain amplifier.

---

## Amplifier Topology & Surgical Attack Voicing

Unlike saturated spongy American high-gain heads or mid-dark British amps, the **Engl Savage 120** pairs fast-transient 12AX7 gain stages with a stiff **6550 / KT88 power section** — making it a benchmark for technical thrash, melodic death metal, symphonic metal, and ultra-tight alternate picking:

- **Channel 1 (Clean) & Channel 2 (Crunch I):** Share a dynamic clean-to-grit topology with a `Bright` toggle. Channel 1 stays crystalline under humbuckers; Channel 2 delivers snappy classic-rock bark and tight punk edge-of-breakup.
- **Channel 3 (Crunch II — Signature Rhythm Tightness):** The secret weapon for modern heavy rhythms. Delivers dry, immediate pick attack with fast low-end recovery so rapid palm-muted 16th-note gallops never smear together.
- **Channel 4 (Lead — High-Gain Sustain):** Stacks an additional gain stage with thicker harmonic saturation and singing upper-mid sustain for sweeping arpeggios and shred solos.
- **Key Voicing Switches (`Rough / Smooth`, `Contour`, `Depth Boost`):**
  - **Rough / Smooth (`Presence` Voicing):** `Rough` leaves gritty $2.8\text{ kHz} - 5.2\text{ kHz}$ upper harmonics raw and aggressive (unbeatable for thrash and black/death metal cut); `Smooth` subtly rounds the upper-mid presence shelf ($-2.5\text{ dB}$ around $3.6\text{ kHz}$) for liquid leads without harshness.
  - **Contour Switch:** Shifts the midrange focus between dry classic midrange punch (`OFF`) and a forward modern upper-mid/low-end push (`ON`: slight $450\text{ Hz}$ dip + $1.6\text{ kHz}$ bite boost).
  - **Depth Boost:** Adds $75\text{ Hz} - 95\text{ Hz}$ power-amp speaker excursion without loosening preamp pick tracking.

---

## Recommended Ultrarig Signal Chain

```
[Passive High-Output (Seymour Duncan JB/Nazgûl) or Active Humbucker]
   │
   ▼
[Ultra-Fast Sidechain Noise Gate] ──► Keyed from Dry DI, Threshold -45 dB, Hold 12 ms, Rel 28 ms
   │
   ▼
[Optional Pre-EQ Tightener] ──► Usually NOT needed on Ch3/Ch4! Keep Pre-OD Gain 0% if used for 7/8-string
   │
   ▼
[Engl Savage 120 Amp Model] ──► Ch1/Ch2 (Clean/Crunch) | Ch3 (Rhythm) | Ch4 (Lead)
   │                              + Contour + Rough/Smooth + Depth Boost
   ▼
[6550 / KT88 Power Stage] ──► Master 35–45% (stiff, percussive headroom without sag)
   │
   ▼
[Engl Pro 4x12 V30 / V60 Cab IR] ──► SM57 Cap Edge + Optional MD421 / R121 (-3.5 dB Blend)
   │
   ▼
[Post-Cab Surgical EQ] ──► HPF 85 Hz (18 dB/oct), LPF 7.6 kHz, Smooth 4.2 kHz dip (-2 dB if Rough)
   │
   ▼
[Post-Cab Time Effects (Leads Only)] ──► Micro-Pitch (±5 cents) → Stereo 370 ms Delay → Tight Plate
```

### Gain-Staging Tip for Ch3 & Ch4
Because the Savage's preamp tracks very quickly, pushing **Channel 3 Gain past 58–62%** rarely adds useful heaviness and only increases hiss. Keep `Ch3 Gain` around **48–56%** with `Contour ON` and `Rough` mode for surgical, chainsaw-tight articulation that tracks every pick stroke cleanly.

---

## Parameter Specifications

| Stage / Parameter | Ch 1 (Clean) | Ch 3 (Tight Rhythm) | Ch 4 (Lead) | Technical Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Input Gate Thresh** | Bypass | $-46\text{ dB}$ to $-40\text{ dB}$ | $-44\text{ dB}$ | Locks dead-silent rests between rapid staccato palm mutes |
| **Pre-OD Boost** | OFF | OFF (or clean $90\text{ Hz}$ trim) | Optional Klon/TS (`Drive 0%`) | Savage is naturally tight; reserve boost only for downtuned 7/8-strings |
| **Preamp Gain** | $22\% - 32\%$ | $46\% - 56\%$ | $56\% - 66\%$ | Balances fast pick snap with saturated harmonic sustain |
| **Bass** | $50\%$ | $44\% - 52\%$ | $42\% - 48\%$ | Controls pre-clipping weight without muddying KT88 lows |
| **Mid** | $54\%$ | $54\% - 62\%$ | $60\% - 68\%$ | Drives German midrange bark and solo cut |
| **Treble** | $58\%$ | $52\% - 60\%$ | $48\% - 55\%$ | Shapes upper attack (dial down slightly when `Rough` is active) |
| **Rough / Smooth** | `Smooth` | `Rough` (Aggressive Cut) | `Smooth` (Liquid Lead) | Toggles gritty rhythm bite vs. rounded vocal solo presence |
| **Contour / Depth** | Contour OFF / Depth $45\%$ | Contour `ON` / Depth `ON` ($55\%$) | Contour `OFF` / Depth $50\%$ | Sculpts modern rhythm bite (`Ch3`) and forward lead mids (`Ch4`) |
| **Cab IR Blend** | $4\times12$ Clean / V60 | Engl Pro $4\times12$ V30 (`57+421`) | Engl V30 (`57+R121` Ribbon) | Captures stiff oversized Engl birch enclosure punch |
| **Post-Cab HPF / LPF** | $75\text{ Hz} / 10\text{ kHz}$ | $85\text{ Hz} / 7.6\text{ kHz}$ | $90\text{ Hz} / 7.4\text{ kHz}$ | Keeps mix crisp alongside fast double-kick drums and cymbals |

---

## Curated Ultrarig Scenes

### 1. Ch3 "Rough + Contour" Technical Thrash Rhythm
- **Target Use:** Rapid alternate-picked riffs, Exodus/Kreator/Dimmu Borgir-style rhythms, and tight Drop-C metal.
- **Chain:** `Fast Gate (-44 dB)` → `Ch3 (Gain 52%, Bass 48%, Mid 58%, Treb 56%, Contour ON, Rough Mode, Depth Boost ON)` → `Engl Pro 4x12 V30 IR (SM57 + MD421)` → `HPF 85 Hz / LPF 7.6 kHz`.
- **Character:** Dry, razor-sharp, relentless pick percussion with zero low-end smear.

### 2. Ch4 "Smooth" Symphonic & Shred Lead
- **Target Use:** Sweep-picked arpeggios, harmonized dual-guitar solos, and expressive high-fret sustain.
- **Chain:** `Gate (-45 dB)` → `Ch4 Lead (Gain 62%, Bass 44%, Mid 64%, Treb 52%, Contour OFF, Smooth Mode)` → `V30 + Royer R121 Ribbon IR` → `Micro-Pitch (±5 cents, 16% Mix)` → `Stereo Tape Delay (375 ms, Mix 24%)` → `Warm Plate (1.5 s)`.
- **Character:** Liquid, forgiving sustain while preserving German midrange cut over orchestral keyboards and drums.

### 3. Ch2 Crunch I Classic Euro-Rock Punch
- **Target Use:** Dynamic hard-rock chord work, gritty punk riffs, and volume-knob blues-rock.
- **Chain:** `Ch2 Crunch (Gain 48%, Bass 52%, Mid 62%, Treb 56%, Smooth Mode)` → `4x12 Greenback/V30 Hybrid IR` → `Short Studio Room (1.0 s)`.
- **Character:** Barky, elastic rock crunch with crisp note separation.

### 4. Ch1 KT88 High-Headroom Acoustic-Like Clean
- **Target Use:** Symphonic metal clean intros, arpeggios with heavy chorus, and clean tapping breakdowns.
- **Chain:** `Ch1 Clean (Gain 24%, Bright ON, Bass 52%, Mid 50%, Treb 60%)` → `Clean 4x12 V60 IR` → `Stereo Chorus (0.4 Hz, 26%)` → `Lush Concert Hall (2.8 s)`.
- **Character:** Ultra-fast, stiff clean attack that stays glassy even under high-output bridge humbuckers.

---

## Hardware Controller & Preset Mapping

### M-VAVE Tank-G / Tank-B (German Metal 3-Preset Rig)
- **Preset 1 (Ch1 Clean):** High-headroom US/Euro clean (`GAIN 20%`) + `CHORUS` (`DEPTH 24%`) + `HALL REV` (`MIX 30%`).
- **Preset 2 (Ch3 Rough Rhythm):** `GATE` fast (`60%`) → `AMP` Tight High-Gain (`GAIN 52%`, `BASS 48%`, `MID 58%`, `TREB 60%`) → `IR` `Engl_Pro_V30_57_421.wav` (`HPF 85 Hz`, `LPF 7.6 kHz`).
- **Preset 3 (Ch4 Smooth Lead):** `AMP` High-Gain (`GAIN 64%`, `MID 66%`, `TREB 52%`) → `IR` V30 + R121 Warm Blend → `DLY` Stereo `375 ms` (`MIX 25%`) + `REV` Plate (`MIX 20%`).

### M-VAVE Black Box (Technical Rhythm & Lead Rig)
- **NOISE GATE:** Engage aggressively (`48–56`) for Ch3 staccato muting; lower slightly (`35–42`) on Ch4 Smooth Leads so sustained vibrato notes don't cut early.
- **CAB / IR Slot:** Load `Engl_4x12_V30_SM57_R121.wav` (`LEVEL 85%`, `HPF 85 Hz`, `LPF 7.6 kHz`) — keeping `Rough` presence punchy without $4\text{ kHz}$ fizz.
