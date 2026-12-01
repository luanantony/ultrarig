# DigiTech Whammy / Polyphonic Pitch-Bend & Drop-Tune Routing Guide

This guide documents Ultrarig pitch-shifter signal placement, **Classic Monophonic (WH-1)** vs. **Polyphonic Chord-Mode (Whammy V / Drop)** tracking stabilization, formant/latency compensation, expression calibration, and hardware preset mappings for **Tom Morello**, **Matt Bellamy (Muse)**, **Dimebag Darrell**, and **Gojira** pitch-shift riffs.

---

## Pitch-Shifter Placement Physics & Glitch Control

Placing a real-time pitch shifter or drop-tuner in the wrong slot inside a high-gain or modulation chain introduces immediate tracking warble, muddy phase artifacts, and acoustic-to-amplified pitch clashes:

- **Always First (Clean Dry Input, BEFORE Distortion, Chorus & Delay):** Pitch detectors need pure dry string fundamentals. Placing a Whammy or Drop pedal *after* fuzz, overdrive, chorus, or amp distortion forces the shifter to process dense intermodulated harmonics, causing glitchy burbling and latency lag.
- **Classic Monophonic (`WH-1` Glitch Mode) vs. Polyphonic (`Chords` Mode):**
  - **Classic Mono Mode:** Tracks single-note leads fast with minimal latency (`~4–8 ms`) while intentionally glitching/fluttering if two strings ring together (*Rage Against the Machine / Radiohead / Jack White* signature mechanical stutter!).
  - **Polyphonic (`Drop` / `Chords` Mode):** Uses FFT phase-vocoder / granular multi-windowing to shift entire complex barre chords (`-1 to -7 semitones` or `+1/+2 Octaves`) cleanly without harmonic warble, adding a slight `10–18 ms` processing buffer.
- **Sidechain Gate Ordering Rule (`Key Before Drop, Gate After Drop`? Or `Pre-Condition First`?):**
  - Put your **Noise Gate key tap BEFORE or AFTER**? Keying a sidechain gate from the **raw pre-shifter dry guitar** triggers fastest with zero FFT latency, whereas putting a **gentle pre-compressor** (light `2.5:1`, clean only!) ahead of `Whammy +1/+2 Oct` sustains high shrieks cleanly without dropping out mid-bend.
- **High-Register Formant Rescue (`+1 / +2 Octave` Pre-EQ):** Pitching guitar notes up `+24 semitones` shifts $1.5\text{ kHz}$ string transients straight up to piercing $6\text{ kHz}$ territory. Placing the Whammy **before** a high-gain amp + `4x12 Cab IR (LPF 7.5 kHz)` lets the speaker cabinet roll off harsh digital aliasing organically!

---

## Recommended Ultrarig Pitch & Drop-Tune Chain

```
[Clean Guitar Output (Neck/Bridge Pickup — Zero Chorus/Dirt Yet!)]
   │
   ├──► (Sidechain Gate Key Tap — Zero Pitch-Shifter Latency!) ───────────┐
   │                                                                      │
   ▼                                                                      ▼
[Pre-Pitch Condition (Optional)] ──► Mild Clean Sustain (2.5:1) OR Bypass [Fast Noise Gate]
   │                                                                      ▲
   ▼                                                                      │
[Whammy / Poly Drop-Tune Block (FIRST ACTIVE DSP EFFECT!)]                │
   │  Classic Mono (+1/+2 Oct Glitches) OR Poly Chords (-2 to -7 Semi)    │
   │  Expression Pedal CC#11 (Toe = Target Pitch | Heel = Dry 0 Semi)     │
   ▼                                                                      │
[Noise Gate Clamped] ─────────────────────────────────────────────────────┘
   │
   ▼
[Pre-OD Boost -> High-Gain Amp Model -> 4x12 Cab IR (LPF 7.4–7.8 kHz)]
   │  (Cab IR smooths +2 Oct digital aliasing naturally!)
   ▼
[Post-Cab Stereo Delay / Reverb] ──► (Always AFTER Pitch Shifter!)
```

### Acoustic-Bleed Warning on Low-Volume Home Practice (`Drop -2/-5`)
When practicing with a **`Drop -3` or `-5` semitone** polyphonic shifter at bedroom monitor/headphone volume, **you still hear your unplugged electric guitar strings acoustically in the room** tuned at Standard `E`! That acoustic `E` clashing with `C` from your speakers sounds horribly out of tune to the player—always use **closed-back studio headphones** or turn studio monitors up enough to mask unplugged string ping.

---

## Parameter Specifications

| Stage / Parameter | Classic WH-1 Lead (`Morello/Gojira`) | Polyphonic Drop-Tune (`-2` to `-7`) | Harmony (`+4th/+5th` / `Detune`) | Technical Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Algorithm Mode** | `Classic` (Mono Fast) | `Polyphonic` (Chords Smooth) | `Poly / Intelligent` | Mono = intentional glitch & lowest latency; Poly = clean chords |
| **Chain Position** | **Pre-Amp / Pre-Distortion** | **First Block** (Pre-Gate/OD) | **Pre-Amp** (Oct) or **Post-Cab** (Clean) | Gives tracker pure string fundamentals prior to clipping |
| **Mix (Dry/Wet)** | `100% Wet` (`Octave Shift`) | `100% Wet` (Zero Standard Bleed!) | `50/50` (`Harmony`) or `30%` (`±8¢`) | Any dry bleed during Drop-Tune causes brutal chord dissonance |
| **Pitch Target (`Toe`)** | `+1 Oct` / `+2 Oct` / `-1 Oct Dive` | `-1` to `-7 Semitones` (Static) | `+1 Oct` + `Dry` (`Octave Fuzz`) | Matches exact interval jump (`Gojira +1 Oct`, `Dimebag -2 Oct`) |
| **Expression Slew / Curve** | `0–8 ms` Instant Snap (Scream!) | Static Latch | `25 ms` Smooth Pedal-Steel Bend | Fast snap for rhythmic *Stranded* riffs; smooth for pedal-steel swells |
| **Downstream Amp EQ** | Roll `Presence` down $-10\%$ | Boost `+1.5 dB` @ `1.4 kHz` (Focus) | Normal | Polyphonic drop-tuning darkens highs slightly; `+2 Oct` brightens them |
| **Post-Cab HPF / LPF** | `82 Hz / 7.2 kHz` (Tames `+2 Oct`) | `78 Hz / 8.0 kHz` (Restores Bite) | `80 Hz / 7.8 kHz` | Prevents ear fatigue on `+24` shrieks and mud on `-7` drops |

---

## Curated Ultrarig Scenes

### 1. Rage Against the Machine `+2 Octave` Killswitch Scream (Morello)
- **Target Use:** Explosive DJ-scratch solos (*Killing in the Name*, *Bulls on Parade*), whammy-chirp rhythms, and toggle-switch stutters.
- **Chain:** `Classic Mono Whammy (+2 Oct, Heel = 0, Toe = +24, Instant Exp Curve)` → `Marshall JCM800 Crunch (Gain 58%)` → `4x12 Greenback/V30 IR (LPF 7.4 kHz)` → `Short Tape Delay (360 ms, 18% Mix)` → `Tight Room (0.8 s)`.
- **Character:** Ferocious, raw, screaming synthesizer-like octave climbs with zero harsh digital hiss.

### 2. Gojira `Stranded` / `Silvera` Snap-Pitch Riff (`+1 Octave`)
- **Target Use:** Heavy downtuned groove-metal riffs snapping cleanly up one octave on rhythmic accents (`Drop C`).
- **Chain:** `Dry-Keyed Gate (-44 dB)` → `Fast Mono/Poly Whammy (Heel = 0, Toe = +12, 100% Wet)` → `EVH 5150 III Blue / Gojira High-Gain` → `4x12 V30 IR (HPF 82 Hz, LPF 7.6 kHz)`.
- **Character:** Surgical, mechanical octave snap synced tightly to heavy palm-muted rhythm punches.

### 3. Polyphonic Drop-C / Drop-A Instant Downtuner (`100% Wet`)
- **Target Use:** Playing `E-Standard` guitars seamlessly in `D-Standard`, `C#-Standard`, or `B-Standard` live without swapping guitars.
- **Chain:** `Polyphonic Drop Block (-2 to -5 Semi, 100% Wet, Zero Dry Bleed)` → `Precision Pre-Boost (+1.5 dB @ 1.6 kHz)` → `High-Gain Amp + V30 Cab IR` → `Closed-Back Headphones / Live Wedge`.
- **Character:** Tight, glitch-free power chords and arpeggios with recovered pick presence (`1.6 kHz`) compensating for pitch-down darkening.

### 4. Muse / Royal Blood Octave-Up + Sub-Octave Split Wall
- **Target Use:** Filling out a bass-and-drums duo or massive arena synth-rock riffs (*Plug In Baby*, *Fury*).
- **Chain:** `Clean Guitar/Bass` → `Poly Whammy Harmony Mode (+1 Oct Wet 50% + Dry 100% + Sub -1 Oct Parallel)` → `Big Muff / Fuzz Factory` → `Dual Cab Blend (4x12 V30 + 1x15 Sub)`.
- **Character:** Towering multi-octave organ/synth wall of fuzz driven straight from single strings.

---

## Hardware Controller & Preset Mapping

### M-VAVE Tank-G / Tank-B + External Pitch Pedal
Compact hardware multi-FX units (`Tank-G`, `Tank-B`, `Black Box`) generally lack an onboard polyphonic real-time Whammy expression block:
- **External Whammy / Drop Placement:** Always plug a physical **DigiTech Whammy / Drop** pedal **directly between your guitar and the Tank-G / Black Box input (`Guitar -> Whammy -> Tank-G`)** so it receives pure dry fundamentals ahead of internal compression, gating, and amp distortion.
- **Ultrarig DSP Mode:** Send dry USB guitar directly into **Ultrarig's first Pitch/Whammy slot** mapped to your MIDI expression pedal (`CC#11`), running downstream into your favorite Tank/Black Box or Ultrarig amp + `4x12` cab IR.
