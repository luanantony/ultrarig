# Theremin, Continuous Wave & Multi-Parameter Expression Swell Guide

This guide covers Ultrarig signal-chain routing, continuous sine/sawtooth harmonic sculpting, formant vocal filtering, slew-rate expression smoothing, and hardware controller mappings for **Moog Etherwave Theremins**, **continuous-pitch instruments**, and **guitar/bass volume-swell ambient expression rigs**.

---

## Continuous-Wave Physics & Expression Challenges

Unlike fretted instruments with rhythmic pick spikes, a Theremin (heterodyne RF oscillator) or continuous volume-swell guitar rig delivers smoothly evolving sinusoidal and rich harmonic sweeps across a massive dynamic and pitch range ($65\text{ Hz}$ up to $3.5\text{ kHz}+$):

- **Pure Sine-Wave Thinness vs. Harsh Heterodyne Buzz:** A classic Etherwave Theremin waveform control ranges from flute-like fundamental sine waves (which vanish easily in live mixes without gentle analog harmonic saturation) to bright brassy pulse waveforms rich in upper harmonics ($2.5\text{ kHz} - 7\text{ kHz}$) that turn ear-piercing through bright tweeters unless shaped by a warm formant/ladder low-pass filter.
- **Zero-Attack Volume Antenna Dynamics:** Because left-hand proximity controls amplitude continuously from `-inf` silence to sudden `0 dBFS` peaks in milliseconds, placing a **brickwall safety limiter** plus **gentle optical leveling** at the front end protects PA tweeters and headphones from accidental volume-antenna spikes without squashing delicate crescendos.
- **No Guitar Cab Speaker Strangling (Full-Range + Warm Tube Preamp):** Never force a Theremin through an aggressive $4\times12$ V30 guitar IR if chasing classic sci-fi or soprano vocal purity — a V30 chops off everything above $5\text{ kHz}$ and exaggerates $2.4\text{ kHz}$ nasality. Instead, pair a **warm tape/tube preamp** with either **FRFR full-range output** or a gentle **formant/resonant low-pass filter** (`LPF 4.8–7.5 kHz`).
- **Multi-Destination Expression Mapping & Slew Limiting:** Mapping a single foot expression pedal (`CC#11` / `CC#1`) simultaneously to **Input Swell Gain**, **Filter Cutoff**, and **Reverb Shimmer Send** (with $40\text{ ms}-120\text{ ms}$ slew smoothing) turns ordinary clean chords into organic Theremin-like orchestral swells.

---

## Recommended Ultrarig Signal Chain

```
[Theremin Audio Output (Line/Mic) OR Guitar -> Volume/Auto-Swell Block]
   │
   ▼
[Safety Sub-Rumble HPF & Spike Guard] ──► HPF 45 Hz (24 dB/oct) + Soft Brickwall Limiter (-2 dBFS)
   │
   ▼
[Harmonic Warmth & Wave Shaper] ──► Neve 1073 Tube/Tape Saturation (+2 dB VU even-order bloom)
   │                                  OR Fuzz / Octaver (for Clara Rockmore / Jimmy Page grit)
   ▼
[Resonant Formant / Ladder Filter] ◄── [Expression Pedal (Slew-Smoothed 80 ms): Cutoff 380 Hz -> 4.2 kHz]
   │
   ▼
[Optical Dynamics Leveler] ──► Ratio 2.4:1, Slow Attack (30 ms) evens extreme high-register loudness
   │
   ▼
[Full-Range Studio Tape + Spatial Matrix]
   ├─► Analog BBD Chorus / Micro-Pitch (±8 cents)
   ├─► Dual Ping-Pong Tape Delay (360 ms / 540 ms, LPF 3.2 kHz)
   └─► Cathedral / Shimmer Hall (4.0 s - 6.5 s, Pre-delay 30 ms)
```

### Protecting Tweeters on High Theremin Registers
In extreme upper-register melodies ($C_6 - G_7$, $1\text{ kHz} - 3.2\text{ kHz}$ fundamentals), human hearing sensitivity peaks sharply around $2.5\text{ kHz} - 4\text{ kHz}$. Add a **Dynamic EQ / De-Harsh Band** centered at **$2.8\text{ kHz}$ (`Max -4.5 dB`)** so soaring soprano notes stay velvet-smooth like a solo cello or operatic voice instead of whistling harshly.

---

## Parameter Specifications

| Stage / Parameter | Theremin Setup | Guitar Swell Setup | Technical Purpose |
| :--- | :--- | :--- | :--- |
| **Input HPF** | $45\text{ Hz} - 55\text{ Hz}$ ($24\text{ dB/oct}$) | $75\text{ Hz}$ ($18\text{ dB/oct}$) | Stops accidental low-antenna sub-oscillator rumble from clipping speakers |
| **Safety Output/Input Limiter** | Ceiling $-2.0\text{ dBFS}$, Fast Atk | Soft Knee $-1.5\text{ dBFS}$ | Protects ears and studio monitors from sudden left-hand volume spikes |
| **Tube / Tape Saturation** | $15\text{ ips}$ Tape (`+2.5 dB VU`) | Clean Twin / Dumble Preamp | Thickens thin sine-wave fundamentals with warm $2^{\text{nd}}/3^{\text{rd}}$ harmonics |
| **Resonant Filter Cutoff** | $420\text{ Hz} - 4.8\text{ kHz}$ (`12 dB/oct`) | Exp Pedal: $320\text{ Hz} \to 3.8\text{ kHz}$ | Shapes brassy waveform edge into singing vowel-like tones |
| **Dynamic High-Register Smooth** | $2.6\text{ kHz} - 3.8\text{ kHz}$ (`-4 dB max`) | $3.2\text{ kHz}$ (`-2.5 dB`) | Prevents piercing upper-octave whistles at high volume |
| **Opto Compressor** | Ratio $2.4:1$, Atk $28\text{ ms}$, Rel $220\text{ ms}$ | Ratio $3.0:1$, Atk $18\text{ ms}$ | Balances delicate low vibrato against loud high register |
| **Expression Macro Curve** | Slew $80\text{ ms}$ (Zero Zipper Noise) | Log Taper (`Vol 0–100%` + `Cutoff` + `Wet`) | Ensures buttery smooth transitions with zero digital stepping |
| **Cab IR Setting** | **BYPASS (FRFR)** or `1073 Console` | `2x12 Alnico` (for guitar) / **FRFR** | Keeps pure sine and vocal formant harmonics unmuffled |
| **Delay & Reverb** | Tape Delay $390\text{ ms}$ + Hall $4.5\text{ s}$ | Reverse/Dual Delay + Shimmer $5.8\text{ s}$ | Turns monophonic sweeps into lush multidimensional film textures |

---

## Curated Ultrarig Scenes

### 1. Clara Rockmore Classical Vocal Soprano (Pure & Warm)
- **Target Use:** Lyrical classical melodies (*The Swan*, *Vocalise*), slow vibrato, and intimate chamber recordings.
- **Chain:** `Theremin Brightness ~35%` → `48 Hz HPF` → `Neve 1073 Console Warmth (+1.5 dB @ 220 Hz)` → `Dynamic Soprano Smooth @ 2.9 kHz (-4 dB max)` → `FRFR (No Cab IR)` → `Opto Comp (2.2:1)` → `Warm Wooden Concert Hall (3.2 s, Pre-delay 30 ms, Hi-Damp 4.8 kHz)`.
- **Character:** Expressive, violin-meets-mezzo-soprano warmth with zero electronic harshness.

### 2. 1950s Forbidden Planet & Hitchcock Sci-Fi BBD
- **Target Use:** Classic eerie sci-fi glissandi, retro cinema suspense, and spooky analog textures.
- **Chain:** `Theremin Waveform Bright 65%` → `Tape Preamp Drive (+3.5 dB VU)` → `Deluxe Memory Man BBD Delay (420 ms, Fdbk 48%, Vibrato Mode 1.6 Hz)` → `Vintage Spring Reverb Tank (2.4 s, Dwell 65%)`.
- **Character:** Dripping vintage spring bounce and pitch-warbled analog echoes straight out of 1956 Hollywood.

### 3. Led Zeppelin "Whole Lotta Love" Arena Fuzz Theremin
- **Target Use:** Aggressive live rock improvisation, psychedelic solos, and heavy space-rock noise jams.
- **Chain:** `Theremin / Expression Oscillator` → `Tone Bender / Fuzz Face Drive (65%)` → `100W Marshall Plexi Preamp` → `4x12 Greenback IR (LPF 6.2 kHz — cab IR tames fuzz buzz!)` → `Tape Echo (360 ms, Fdbk 52%)` → `Arena Hall (3.6 s)`.
- **Character:** Massive, roaring wall-of-sound harmonic saturation safe for live rock PAs.

### 4. Guitar-to-Theremin Multi-Parametric Expression Pad
- **Target Use:** Playing slow guitar melodies or volume-pedal swells that morph seamlessly into bowed synth-theremin pads.
- **Chain:** `Guitar Neck Pickup` → `Auto-Swell OR Expression Pedal Macro (0%: Vol 0%, Cutoff 300 Hz -> 100%: Vol 100%, Cutoff 4.2 kHz, Shimmer Mix 45%)` → `Subtle Pitch Detune (±7 cents)` → `Ping-Pong Delay (380/570 ms)` → `Cathedral Hall (5.5 s)`.
- **Character:** Erases guitar pick transients completely, allowing single notes and triads to bloom like an orchestral Theremin section.

---

## Hardware Controller & Preset Mapping

### M-VAVE Tank-G / Tank-B (Expression Swell & Ambient Theremin DI)
- **Slot A (Comp):** Moderate optical sustain (`COMP 38%`) for guitar swells, or gentle (`COMP 18%`) for real Theremin leveling.
- **Slot B / E (Amp & Cab):** On a real **Theremin**, turn **AMP/CAB IR OFF** (or pick flat Acoustic Preamp) so high-register sine waves aren't choked by a guitar speaker IR. For **heavy rock fuzz Theremin**, engage `Plexi + Greenback IR` to smooth harsh square-wave buzz.
- **Slot F (Delay/Reverb):** Pair warm `Analog Delay` (`380 ms`, `FDBK 45%`, `MIX 30%`) with `Cathedral Hall` (`DECAY 78%`, `MIX 45%`).

### M-VAVE Black Box & Expression Macro Workflow
- **Noise Gate:** Keep **OFF (`0`)** — Theremin fade-ins start softly from silence and a gate creates unnatural abrupt pops.
- **Expression / MIDI CC Mapping in Ultrarig:** Map your hardware expression pedal (`CC#11`) with **80 ms smoothing** simultaneously to **Volume Swell**, **Filter Cutoff (`400 Hz -> 4 kHz`)**, and **Reverb Send** for fluid, breath-like solo expression.
