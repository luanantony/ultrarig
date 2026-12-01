# Vox AC30 Top Boost / 6-Input `EL84` Class-A Routing Guide

This guide covers Ultrarig signal-chain routing, **Normal vs. Top Boost** channel linking, **`Tone Cut` (`High-Cut`)** post-phase-inverter calibration, **Dallas Rangemaster Treble Booster** & **Korg SDD-3000** pairing, `2x12 Celestion Alnico Blue` IR selection, and hardware preset mappings modeled after the **1964 Vox AC30/6 Top Boost** (*Brian May*, *The Edge*, *Tom Petty*, *Rory Gallagher*).

---

## Amplifier Topology & Cathode-Biased `EL84` Chime

Unlike negative-feedback American/Marshall amplifiers (`Presence` loops that brighten highs), a **non-master-volume Vox AC30/6** runs **zero negative feedback** across four cathode-biased **`EL84`** power tubes with a `GZ34` rectifier — creating an immediate, harmonic-rich bloom:

- **Linked `Normal` + `Top Boost` Channels (`6-Input` Patching):**
  - **`Normal` Channel (Dark & Woody):** Bypassed of bright-cap fizz (`Volume` only, or `Brilliant` switch), carrying thick, warm midrange punch (`380 Hz–1.1 kHz`). Running a **Dallas Rangemaster Treble Booster** into the **`Normal` Channel** (*Brian May / Rory Gallagher* style) prevents brittle treble screech while driving the `EL84` quad into singing Queen-style violin sustain!
  - **`Top Boost` Channel (`Treble` + `Bass` Interactive Tone Stack):** Adds an extra gain stage with an unusual cut-only/interactive EQ (`Treble` up cuts mids slightly; turning `Bass` up adds bottom bloom). Favorite channel for sparkling *The Edge* (`U2`) dotted-eighth chimes and *Tom Petty* jangle.
- **Reverse **`Tone Cut`** Control (`Post-Phase-Inverter High Cut`):** Located *after* the phase inverter right before the power tubes, turning **`Tone Cut` UP rolls OFF upper treble** (`like a ProCo RAT Filter`!). Leaving `Tone Cut` near `0–25%` unleashes sparkling acoustic chime on cleans, whereas raising `Tone Cut` (`45–65%`) tames gritty `EL84` fizz on cranked Brian May leads and bright Telecasters.
- **`2x12 Celestion Alnico Blue` vs. `G12M Greenback` Speakers:** Authentic `15W` **Alnico Blue** speakers compress softly on transients while projecting a glittering `2.8 kHz–5.2 kHz` "vox halo" that sits cleanly in mixes without needing heavy post-EQ.

---

## Recommended Ultrarig Vox AC30 Chain

```
[Stratocaster / Telecaster / Red Special (Tri-Sonic) / Rickenbacker 360/12]
   │
   ▼
[Pre-Amp Pedal Color (Choose by Style)]
   ├─► U2 Chime: Korg SDD-3000 Preamp (+3 dB) -> Deluxe Memory Man / Dotted-1/8 BBD Delay
   ├─► Queen / Rory Lead: Dallas Rangemaster Treble Booster (Normal Channel!)
   └─► Country/Indie Edge: Hotcake / Crowther Drive OR Timmy / Klon Clean Push
   │
   ▼
[Vox AC30/6 Preamp Model] ──► Normal (Dark Boost) OR Top Boost (Bass 42%, Treb 58–68%)
   │                           (Or Linked Normal 55% + Top Boost 45% Blend!)
   ▼
[Zero-Feedback 4x EL84 Power Stage] ──► Tone Cut: 15–35% (Chime) | 50–65% (Smooth Cranked Lead)
   │                                    GZ34 Rectifier Sag (Organic Cathode-Bias Bloom!)
   ▼
[Vox 2x12 Open-Back Celestion Alnico Blue Cab IR] ──► SM57 + Coles 4038 / U47 Blend (LPF 8.5 kHz)
   │
   ▼
[Post-Cab Spatial Effects] ──► Stereo Hall / Plate Reverb (1.6 s) + Dual Delay (Leads Only)
```

### Hotcake vs. Tube Screamer on a Vox AC30!
Classic **Tube Screamers (`TS-808`)** boost `720 Hz` mids while cutting bass — which often sounds nasally and honky into an already mid-forward `AC30 + Alnico Blue`! Instead, pair the AC30 with a **Crowther Hotcake**, **Timmy / Bluesbreaker**, **Klon**, or **Rangemaster into the Normal channel** for transparent, chime-preserving crunch.

---

## Parameter Specifications

| Stage / Parameter | U2 *Joshua Tree* Chime | Brian May `Treble Boost` Lead | Indie / Petty Jangle Crunch | Technical Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Channel Selection** | `Top Boost` (or Linked) | **`Normal` Channel** (`Dark`) | `Top Boost` (or `Hot` Switch) | `Normal` smooths Treble Booster fizz; `Top Boost` sparkles clean |
| **Pre-Amp Pedals** | `SDD-3000` + `DMM` (`1/8.` Delay) | `Rangemaster` (`Sixpence Pick`) | `Hotcake` / `Timmy` (`Drive 35%`) | Drives `EL84` grid cleanly without nasal `TS` mid-hump |
| **Channel Volume (`Gain`)** | $42\% - 54\%$ (Edge) | $68\% - 85\%$ (Cranked!) | $52\% - 64\%$ | Hits sweet cathode-biased `EL84` singing compression |
| **Bass** | $46\% - 54\%$ | — (Normal `Cut` via Boost) | $44\% - 52\%$ | Prevents open-back low-E boom during bright arpeggios |
| **Treble** | $58\% - 68\%$ | — (`Normal` Ch) | $56\% - 64\%$ | Adjusts interactive `Top Boost` chime and mid-scoop balance |
| **`Tone Cut` (Reverse LPF)** | $20\% - 35\%$ (Bright Chime) | **$50\% - 68\%$** (Smooth Violin) | $35\% - 48\%$ | Higher `Tone Cut` strips harsh upper-mid grit on cranked leads |
| **Cab IR Blend** | `2x12 Alnico Blue` (`U47+57`) | `2x12 Alnico Blue` (`R121+57`) | `Alnico Blue + Greenback` | Delivers unmistakable shimmering British upper-mid compression |
| **Post-Cab HPF / LPF** | $80\text{ Hz} / 9.2\text{ kHz}$ | $82\text{ Hz} / 7.8\text{ kHz}$ | $78\text{ Hz} / 8.5\text{ kHz}$ | Keeps low strings tight and upper chime musical in full mixes |

---

## Curated Ultrarig Scenes

### 1. Where the Streets Have No Name Dotted-Eighth Chime (The Edge)
- **Target Use:** Syncopated muted Strat/Explorer arpeggios (`Dotted 1/8`), arena rock rhythms, and crystalline clean riffs.
- **Chain:** `Korg SDD-3000 Preamp (+3 dB)` → `Deluxe Memory Man BBD Delay (346 ms, Fdbk 36%, Chorus 22% — PRE-AMP!)` → `AC30 Top Boost (Gain 48%, Bass 46%, Treb 64%, Tone Cut 28%)` → `2x12 Alnico Blue IR (SM57 + U47)` → `Short Studio Plate (1.3 s)`.
- **Character:** Percussive, shimmering bell-like repeats pushing the `EL84` chime cleanly right at edge-of-breakup.

### 2. Bohemian Rhapsody Harmonized Violin Lead (Brian May)
- **Target Use:** Singing harmonic guitar harmonies (`Red Special` / out-of-phase pickups), soaring rock solos, and massive stadium sustain.
- **Chain:** `Dallas Rangemaster Treble Booster (Full +14 dB)` → `AC30 Normal Channel Cranked (Vol 78%, Tone Cut 58%, Zero Negative Feedback!)` → `2x12 Alnico Blue IR (SM57 + Coles 4038, LPF 7.8 kHz)` → `Optional Dual 350/700 ms Harmony Delay` → `Tight Room (1.0 s)`.
- **Character:** Creamy, vocal, flute-like `EL84` distortion without harshness on top frets.

### 3. Refugee / Tom Petty Open-Chord Rickenbacker Jangle
- **Target Use:** Classic American-meets-British heartland rock (`Tele` / `Rickenbacker 12-string` / `Gretsch`), energetic strumming, and open-string riffs.
- **Chain:** `Opto Comp (2.5:1)` → `AC30 Top Boost Linked (Normal 45% + Top Boost 55%, Gain 56%, Tone Cut 38%)` → `2x12 Alnico Blue + Silver Bell IR` → `Spring Reverb (1.6 s)`.
- **Character:** Punchy, lively midrange bounce that snaps through drums and organ without crowding vocals.

### 4. Worship & Indie Ambient Swell Canvas
- **Target Use:** Wide volume-pedal swells, lush stereo delays, and rich harmonic clean beds.
- **Chain:** `Timmy / Klon Clean Push` → `AC30 Top Boost Clean (Gain 38%, Tone Cut 32%)` → `2x12 Alnico Blue IR` → `Analog Stereo Chorus (0.35 Hz, 24%)` → `Ping-Pong Delay (380/570 ms)` → `Cathedral Hall (4.2 s)`.
- **Character:** Three-dimensional harmonic sweetness that wraps softly around chord extensions.

---

## Hardware Controller & Preset Mapping

### M-VAVE Tank-G / Tank-B (British Class-A `EL84` Rig)
- **Slot A (Booster/OD):** Use a transparent **Bluesbreaker / Klon / Treble Boost** (`DRIVE 25%`, `TONE 62%`) instead of a honky mid-humped Tube Screamer.
- **Slot B (Amp):** Select **UK Class-A / AC30 Top Boost** (`GAIN 48%` for chime, `70%` for Queen leads; roll `TREBLE/PRESENCE` down slightly on cranked leads to emulate `Tone Cut`).
- **Slot E (Cab IR):** Load a dedicated **`Vox_AC30_2x12_AlnicoBlue.wav` IR (`HPF 80 Hz`, `LPF 8.5 kHz`)** — Alnico Blue speakers are essential for authentic AC30 bloom!
- **Slot F (Delay/Reverb):** Dotted-1/8 Analog Delay (`350 ms`, `MIX 28%`) + `Spring/Plate Reverb` (`MIX 24%`).

### M-VAVE Black Box (Pre-Amp Echo & Harmonic Lead Setup)
- **Noise Gate:** Keep **OFF (`0`)** on chime and clean scenes; set very light (`24–32`) on cranked Treble-Boosted leads so feedback sustains smoothly.
- **Ultrarig Hybrid Mode:** Place Ultrarig's `Deluxe Memory Man` or `Treble Booster` ahead of Black Box's `AC30 + Alnico Blue` slot over USB for authentic 1964 British Class-A interaction.
