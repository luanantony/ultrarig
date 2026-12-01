# Intelligent 2-Voice Diatonic Harmonizer & Dual Delay Guide

This guide details real-time fundamental pitch tracking, scale quantization matrices (**Major, Natural/Harmonic Minor, Dorian, Mixolydian, Phrygian Dominant**), humanize micro-delay separation, and preset configuration for **2-Voice Intelligent Diatonic Harmonization** within UltraRig for M-VAVE hardware (Tank-G v1/v2, Tank-B, and Black Box).

---

## 1. Algorithmic Principles of Intelligent Diatonic Harmonization

While fixed chromatic pitch shifters transpose every note by an unchanging number of semitones (e.g., always $+4\text{ st}$), diatonic melodies naturally alternate between major and minor intervals. An **Intelligent Diatonic Harmonizer** continuously detects the played note and dynamically calculates the exact semitone shift required to stay musically locked inside the chosen key and scale.

```
Guitar / Bass Input ──► [ Hybrid YIN / Autocorrelation Pitch Tracker ] (Latency <= 6 ms)
                              │ (Detected MIDI Note m = 69 + 12*log2(f0/440))
                              ▼
                    [ Scale Quantizer Lookup Matrix ] (Key Root + Scale Mode)
                              │
              ┌───────────────┴───────────────┐
              ▼                               ▼
   [ Voice 1 Pitch Shifter ]       [ Voice 2 Pitch Shifter ]
   (e.g. +3rd Diatonic)            (e.g. +5th / -6th Diatonic)
              │                               │
              ▼                               ▼
   [ Formant Smooth + Humanize ]   [ Formant Smooth + Humanize ]
   (Pan Left | Delay: 11 ms)       (Pan Right | Delay: 19 ms)
              │                               │
              └───────────────┬───────────────┘
                              ▼
               [ Dual Stereo Delay & Plate Reverb ] ──► Stereo Out
```

### 1.1 Scale Quantization Matrix & Chromatic Drift Compensation

1. **Continuous Note-to-Scale Mapping:** Upon detecting a stable fundamental frequency $f_0$, the pitch engine maps the closest tempered scale degree inside the target mode (`IONIAN`, `AEOLIAN`, `DORIAN`, `MIXOLYDIAN`, `HARMONIC_MINOR`, `PHRYGIAN_DOM`).
   - *Example (Key of E Minor, +3rd Diatonic):* Playing **E** outputs **G** ($+3\text{ st}$); moving up to **F#** outputs **A** ($+3\text{ st}$); moving to **G** automatically switches to **B** ($+4\text{ st}$)!
2. **Bend & Vibrato Tracking:** Unlike naive quantizers that step abruptly from pitch to pitch when a player bends strings, UltraRig locks the harmonic interval ratio upon note onset and preserves smooth continuous vibrato/bend excursions until the next note transient triggers.
3. **Humanize Micro-Delay & Formant Smoothing:** Playing a digital harmony strictly in sample-sync ($0\text{ ms}$ offset) causes acoustic comb-filtering with the dry guitar, making it sound organ-like. Introducing an $8\text{ ms} - 20\text{ ms}$ **Humanize Offset** plus $\pm 5\text{ cents}$ pitch drift turns digital harmonies into two separate twin-lead guitarists!

### 1.2 Pre-Gain vs. Post-Gain Routing

- **Post-Distortion (Standard Twin-Lead Placement):** Placing the harmonizer *after* high-gain amp distortion produces pristine, clear, non-intermodulated harmony lines (Thin Lizzy, Iron Maiden, Queen).
- **Pre-Distortion (Unified Grit):** Running only $+5\text{ths}$ or $-4\text{ths}$ *before* amp distortion makes single-note riffs sound like crushing dual-tracked power chords.

---

## 2. DSP Signal Chain & Processing Topology

```
Instrument Input ──► [ Preamp & Distortion Stage (JCM800 / AC30 / Tweed) ]
                           │
                           ├───► [ Direct Center Anchor ] ─────────────────────────────┐
                           │                                                           │
                           ▼                                                           │
               [ Low-Latency Fundamental Tracker (YIN) ]                               │
                           │                                                           │
                           ▼                                                           │
         [ Diatonic Lookup Engine (Key Root + Scale Mode) ]                            │
               │                                   │                                   │
               ▼                                   ▼                                   │
 [ Voice 1 Shifter + Humanize L ]      [ Voice 2 Shifter + Humanize R ]                │
               │                                   │                                   │
               ▼                                   ▼                                   │
 [ Formant EQ & Pan Left ]             [ Formant EQ & Pan Right ]                      │
               │                                   │                                   │
               └───────────────────┬───────────────┘                                   │
                                   ▼                                                   │
               [ Post-Harmony Stereo Dual Delay & Hall Reverb ] ◄──────────────────────┘
```

---

## 3. Parameter Specifications

| Parameter | Range | Default | Unit | Description |
| :--- | :--- | :--- | :--- | :--- |
| `KEY_ROOT` | `C` to `B` | `E` | note | Musical key center governing harmonic interval quantization. |
| `SCALE_MODE` | `MAJ` / `MIN` / `HARM_MIN` / `DOR` / `MIX` / `PHRYG_DOM`| `MIN` | scale | Musical mode mapping scale degrees accurately. |
| `VOICE1_INT` | `-2 Oct` to `+2 Oct` | `+3rd` | int | Diatonic interval for Harmony Voice 1 (e.g. `+3rd`, `+5th`, `-6th`). |
| `VOICE2_INT` | `OFF` / `-2 Oct` to `+2 Oct`| `OFF` | int | Optional second harmony voice creating 3-part guitar choirs. |
| `VOICE1_PAN` | `L100` to `R100` | `L65` | pan | Stereo pan placement of Harmony Voice 1. |
| `VOICE2_PAN` | `L100` to `R100` | `R65` | pan | Stereo pan placement of Harmony Voice 2. |
| `HUMANIZE_MS` | `0` - `30` | `14` | ms | Natural timing lag & $\pm 4\text{ cent}$ drift preventing static comb phasing. |
| `FORMANT_COMP`| `0` - `100` | `65` | % | Smooths artificial "chipmunk" brightness on upward 4th/5th/6th shifts. |
| `DUAL_DELAY` | `OFF` / `ON` | `ON` | bool | Independent rhythmic delay taps softening harmony entrances. |
| `MIX_WET_DRY` | `0` - `100` | `45` | % | Parallel level between dry lead guitar and dual harmony voices. |

---

## 4. Factory Scene Presets

### Scene A: Twin-Lead 3rds Harmony (Thin Lizzy / Iron Maiden)
- **Concept:** The unmistakable 1970s/80s twin-guitar stadium anthem lead voice (*The Boys Are Back in Town*, *The Trooper*).
- **Harmony:** `KEY_ROOT = E`, `SCALE_MODE = MIN`, `VOICE1_INT = +3rd`, `VOICE2_INT = OFF`, `HUMANIZE_MS = 14 ms`.
- **Placement:** Post-Marshall JCM800 overdrive stage, Voice 1 panned `R60`, Dry panned `L40`.
- **Space:** Subtle Studio Room Reverb (`1.4 s`) + Stereo Tape Delay (`360 ms`).

### Scene B: Brian May 3-Part Guitar Choir (Queen Bohemian Lead)
- **Concept:** Orchestral three-part harmonized lead tone inspired by Queen's layered Vox AC30 studio solos (*Killer Queen*, *Bohemian Rhapsody*).
- **Harmony:** `KEY_ROOT = Bb` (or `G`), `SCALE_MODE = MAJ`, `VOICE1_INT = +3rd` (`Pan L75`), `VOICE2_INT = -4th` (`Pan R75`), `FORMANT_COMP = 75%`.
- **Space:** Warm Studio Plate Reverb (`2.1 s`, `22%` mix).

### Scene C: Harmonic Minor Shred Arpeggio (Yngwie / Neoclassical)
- **Concept:** Ultra-fast tracking neoclassical sweep-arpeggio harmonies featuring the exotic raised 7th scale degree.
- **Harmony:** `KEY_ROOT = E`, `SCALE_MODE = HARM_MIN` (or `PHRYG_DOM`), `VOICE1_INT = +3rd`, `VOICE2_INT = +5th` (subtle low blend), `HUMANIZE_MS = 10 ms`.
- **Space:** Dotted-8th Dual Ping-Pong Delay (`375 ms`, `28%` feedback).

### Scene D: Southern Twin-Lead Mixolydian (Allman Brothers Style)
- **Concept:** Warm, soulful Southern rock harmony lines riding over edge-of-breakup Fender Tweed / Dumble amps (*Jessica* / *Blue Sky*).
- **Harmony:** `KEY_ROOT = A`, `SCALE_MODE = MIX`, `VOICE1_INT = +3rd`, `VOICE2_INT = -6th` (blended softly), `HUMANIZE_MS = 18 ms`.
- **Space:** Vintage 6G15 Spring Tank (`1.8 s`, `20%` mix).

---

## 5. Hardware Setup & Mapping

### Tank-G (v1 / v2) Control Assignments
- **Footswitch A:** Scene A (Twin-Lead 3rds) / Scene B (3-Part Guitar Choir).
- **Footswitch B:** Scene C (Neoclassical Harmonic Minor).
- **Footswitch C:** Harmony Voice Engage Toggle (instant solo chorus boost without changing amp tone!).
- **Knob 1 (MOD / KEY):** Song Key Root selector (`C` through `B`) for rapid setlist tuning between songs.
- **Knob 2 (SCALE / INT):** Harmony Interval preset (`+3rd`, `+5th`, `-3rd`, `3-Part`).
- **Knob 3 (BLEND):** Harmony Wet/Dry mix balance.

### Tank-B Control Assignments
- Melodic bass soloists (fusion / progressive rock) can set `KEY_ROOT` + `SCALE_MODE` with `+3rd` or `+6th` intervals applied strictly above `160 Hz` (`HPF` enabled) for breathtaking harmonized upper-neck solos while low grooves remain pure mono!

### Black Box Desktop Configuration
- **MIDI Program / CC Key Control:** Map external keyboard or MIDI controller messages directly to `KEY_ROOT` (`CC #92`) so your harmonizer modulates cleanly alongside bridge key-changes in live songs!
- **True Stereo Out:** Required to separate Voice 1 Left and Voice 2 Right across dual studio monitors or PA mains.
