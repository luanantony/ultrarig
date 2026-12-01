# Chapman Stick & 10/12-String Touchboard Dual-Path Routing Guide

This guide details Ultrarig stereo split routing, two-hand tapping transient leveling, independent bass/melody amp architectures, and hardware preset mappings for **10-string / 12-string Chapman Stick**, **Stick Bass**, and **Warr Guitar** touchstyle instruments.

---

## Dual-Output Physics & Touchstyle Dynamics

Because notes on a touchboard are fretted strictly by hammering fingers perpendicular to the fretboard (`two-hand tapping`) rather than plucked with a plectrum, the raw pickup signal differs fundamentally from standard bass or guitar:

- **Split Stereo TRS Output (Bass vs. Melody Side):** Traditional Stick/ACTV/PASV pickups deliver two isolated channels over a TRS stereo cable:
  - **Tip (Bass Side, Strings 6–10/12, tuned in 5ths `C2–G2–D3–A3–E4` or inverse 5ths):** Requires full-range sub stability ($32\text{ Hz} - 400\text{ Hz}$), fast attack compression to stabilize left-hand hammer velocity, and clean low-end punch without muddying chords.
  - **Ring (Melody Side, Strings 1–5/6, tuned in 4ths `B2–E3–A3–D4–G4` / `F#–B–E–A–D–G`):** Spans baritone-to-guitar fundamentals with delicate right-hand hammer transients and subtle harmonic overtones above $2.2\text{ kHz}$.
- **Hammer-On Dynamic Compression Needs:** Finger taps produce a sharp initial fret click ($1.8\text{ kHz} - 4.2\text{ kHz}$) followed by a steep initial drop before string sustain settles. Without gentle dual-mono limiting (`Ratio 3:1–4:1`, fast-to-medium attack), bass roots collapse underneath dense melody voicings.
- **Zero-Crosstalk Separation:** Running both pickup halves into a single mono guitar amp causes immediate bass intermodulation distortion whenever right-hand chords ring simultaneously. True dual-channel splitting in Ultrarig preserves piano-like separation.

---

## Recommended Ultrarig Dual-Path Signal Chain

```
[Stereo TRS Stick Output]
   │
   ├──► [Channel A: Bass Side (Tip)]
   │       ├─► HPF 32 Hz (24 dB/oct) + Fret-Clack Soft Trim @ 3.2 kHz (-2.5 dB)
   │       ├─► Fast Opto / VCA Bass Comp (4:1, Attack 8 ms, Release 120 ms)
   │       ├─► SVT / Eden / Clean DI Bass Preamp (Bi-Amp Crossover @ 220 Hz)
   │       ├─► 4x10 + 1x15 Ampeg Bass Cab IR (Sub blend + Tight Mid 650 Hz)
   │       └─► Subtle Chorus (Only above 180 Hz, 12% Mix) ──► Pan Center / Left 15%
   │
   └──► [Channel B: Melody Side (Ring)]
           ├─► HPF 95 Hz (Keeps bass register clean) + Noise Gate (-62 dB soft)
           ├─► Dual-Stage Compressor (3:1, Attack 15 ms, Release 160 ms)
           ├─► JC-120 / Fender Twin / Boutique Drive Preamp
           ├─► 2x12 Open-Back Cab IR (Clean) or Stereo V30 IR (Fusion Lead)
           └─► Micro-Pitch Detune (±7 cents) → Stereo Ping-Pong Delay → Hall Reverb ──► Pan Stereo Wide
```

### Parallel Mono-Summing Safeguard
If sending a combined mono DI to live stage wedges while recording stereo to FOH/DAW, keep **Bass** dead center and roll off **Melody Delay/Reverb** below $160\text{ Hz}$ so mono summing never blurs bass fifth intervals.

---

## Parameter Specifications

| Stage / Parameter | Bass Channel (Tip) | Melody Channel (Ring) | Technical Purpose |
| :--- | :--- | :--- | :--- |
| **Input HPF** | $30\text{ Hz} - 35\text{ Hz}$ ($24\text{ dB/oct}$) | $90\text{ Hz} - 110\text{ Hz}$ ($18\text{ dB/oct}$) | Protects PA subs on low $C_1/F_1$ while keeping melody out of bass territory |
| **Fret-Click De-Click** | $3.0\text{ kHz} - 3.8\text{ kHz}$, $-3.0\text{ dB}$ | $3.8\text{ kHz} - 4.6\text{ kHz}$, $-2.0\text{ dB}$ | Tames aggressive metal-fret hammer transients on stainless frets |
| **Compressor Ratio / Atk** | $4.0:1$, Attack $6 - 10\text{ ms}$ | $3.0:1$, Attack $14 - 22\text{ ms}$ | Evens out tap velocity between pinky and index fingers without squashing bloom |
| **Preamp / Amp Model** | Clean Solid-State / SVT Light Grit | JC-120 / Matchless Clean / Smooth OD | Gives bass piano weight and melody expressive upper-mid chime |
| **Midrange Separation** | $+2.0\text{ dB}$ @ $600\text{ Hz}$, Dip @ $240\text{ Hz}$ | $+2.5\text{ dB}$ @ $1.8\text{ kHz}$ | Carves clear acoustic hierarchy so fifths and melody counterpoint never clash |
| **Cab / IR** | $4\times10$ Aluminum + $1\times15$ Blend | $2\times12$ Alnico / Open-Back Studio | Keeps low strings tight and top strings airy |
| **Modulation** | Crossover Chorus ($>180\text{ Hz}$ only) | Micro-Pitch $\pm 7\text{ cents}$ or Bi-Chorus | Adds spaciousness to chords while keeping sub fundamentals mono-tight |
| **Time Effects** | Dry (or $<8\%$ tight room) | Dotted-$1/8$ Stereo Delay + $2.2\text{ s}$ Plate | Surrounds right-hand tapping lines with ambient halo without smearing groove |

---

## Curated Ultrarig Scenes

### 1. Classic Prog Stereo Clean (Tony Levin / Emmett Chapman Style)
- **Target Use:** Polyphonic jazz-rock, King Crimson-style ostinatos, and wide counterpoint arrangements.
- **Chain:**
  - *Bass:* `32 Hz HPF` → `VCA Comp (4.5:1)` → `Ampeg SVT Clean + 8x10/DI Blend` → `Center Pan`.
  - *Melody:* `100 Hz HPF` → `Opto Leveler (3:1)` → `Roland JC-120 Clean` → `Analog Stereo Chorus (0.4 Hz, 30%)` → `Warm Plate (2.0 s)`.
- **Character:** Crystal-clear, three-dimensional touchboard separation where every tapped bass and treble note reads like two independent musicians.

### 2. Fusion Soloist Overdrive & Sub Foundation
- **Target Use:** Expressive right-hand legato leads over walking left-hand basslines.
- **Chain:**
  - *Bass:* `Fast FET Comp (4:1)` → `Eden Solid-State DI + 4x10 IR` → `Gentle Tube Saturation (Drive 12%)`.
  - *Melody:* `110 Hz HPF` → `Klon / Tube Screamer Push` → `Dumble ODS Smooth Lead` → `2x12 G12-65 IR` → `Stereo Tape Delay (370 ms, Mix 24%)`.
- **Character:** Violin-like singing sustain on the melody strings anchored by an unyielding clean bass groove.

### 3. Cinematic Ambient Chapman Pad
- **Target Use:** Slow bowed-like swell arpeggios, E-bow/volume-pedal soundscapes, and solo ambient sets.
- **Chain:**
  - *Bass:* `Sub-Octave Parallel Blend (-14 dB)` → `Warm Tube DI` → `Large Dark Room (1.5 s)`.
  - *Melody:* `Volume Swell Gate` → `Clean Fender Twin` → `Dual BBD Delay (340 ms / 510 ms)` → `Shimmer Hall Reverb (5.0 s, LPF 4.8 kHz)`.
- **Character:** Huge atmospheric wash on the melody side resting solidly on clean, un-muddied low fundamentals.

### 4. Heavy Djent / Prog-Metal 12-String Warr Split
- **Target Use:** Drop-tuned tapped chugs, unison two-hand octave runs, and aggressive syncopation.
- **Chain:**
  - *Bass:* `Parallel Split: Sub (<150 Hz Clean Compressed) + Grit (>150 Hz Darkglass B7K Drive)` → `4x10 Tight Cab IR`.
  - *Melody:* `Gate (-46 dB)` → `Pre-OD Boost` → `5150 III Blue Crunch` → `V30 4x12 IR` → `HPF 110 Hz / LPF 7.5 kHz`.
- **Character:** Modern distorted wall of sound without losing pitch definition across 12 strings.

---

## Hardware Controller & Preset Mapping

### Dual-Unit or TRS Split Hardware Workflow (Tank-G / Tank-B + Black Box)
Because single compact units process mono input, the cleanest portable hardware setup uses a **TRS-to-Dual-TS Y-splitter** sending **Tip (Bass)** to one rig/channel and **Ring (Melody)** to the other (or directly into Ultrarig's dual inputs):

- **Unit 1 — Bass Channel (M-VAVE Tank-B / Bass Slot):**
  - `COMP`: High (`60%`) to equalize hammer-on velocity.
  - `AMP/PRE`: Clean SVT / Modern Bass Preamp (`GAIN 25%`, `BASS 58%`, `MID 56%`, `TREB 45%` to tame fret click).
  - `CAB/IR`: `Ampeg_4x10_Tight.wav` (`HPF 35 Hz`, `LPF 4.5 kHz`).
  - `MOD/DLY/REV`: OFF (keep sub anchor clean).
- **Unit 2 — Melody Channel (M-VAVE Tank-G / Black Box):**
  - `COMP`: Moderate (`38%`) for right-hand chord sustain.
  - `AMP/PRE`: Clean JC/Twin or Warm Dumble (`GAIN 30%`, `MID 58%`, `TREB 62%`).
  - `CAB/IR`: `2x12_OpenBack_Clean.wav` (`HPF 100 Hz`).
  - `MOD/DLY/REV`: Stereo Chorus (`DEPTH 25%`) + Dotted-$1/8$ Delay (`MIX 26%`) + Plate Reverb (`MIX 30%`).
