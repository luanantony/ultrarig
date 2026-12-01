# Rosewood Marimba & Jazz Vibraphone Mallet Percussion Routing Guide

This guide documents Ultrarig stereo/quad microphone conditioning, bar-to-resonator phase balancing, mallet-impact click smoothing, Vibraphone motor-fan tremolo emulation, and hardware preset mappings for **5-Octave Concert Marimbas** (`Honduran Rosewood` / `Padauk`) and **3-Octave Jazz Vibraphones** (*Gary Burton*, *Bobby Hutcherson*, *Milt Jackson* style).

---

## Acoustic Physics: Bar-to-Resonator Coupling & Mallet Transients

Tuned mallet percussion spans up to 2.5 meters horizontally, splitting acoustic radiation cleanly between the **struck top bars** and the **bottom tuned aluminum resonator tubes**:

- **5-Octave Rosewood Marimba (`C2 = 65.4 Hz` to `C7 = 2,093 Hz`):**
  - **Bottom Resonator Warmth (`65 Hz - 280 Hz`):** Resonator tubes amplify the fundamental low notes cleanly, whereas close overhead mics (`35–50 cm`) hear mostly the wooden bar attack (`400 Hz - 3.2 kHz`) unless blended carefully with under-bar mics or gentle low-shelf warmth (`+2 dB @ 110 Hz`).
  - **Hard Yarn / Rubber Mallet Knock (`2.2 kHz - 4.8 kHz`):** Playing staccato four-mallet chord voicings with medium-hard cord/yarn mallets creates sharp percussive wood-knock transients (`+8 dB` above ringout) that sound harsh through bright condensers unless rounded softly via **optical/ribbon smoothing** or **Coles 4038 IRs**.
- **Aluminum Jazz Vibraphone (`F3 = 174.6 Hz` to `F6 = 1,397 Hz`):**
  - **Motorized Butterfly-Valve Tremolo (`1.8 Hz - 5.5 Hz`):** Rotating metal discs inside each resonator tube modulate **both amplitude and subtle upper-harmonic filter phase**, creating a hypnotic, organ-like shimmer (`Milt Jackson` slow `2.2 Hz` vs. `Lionel Hampton` fast `5.0 Hz`). On dry piezo-bar setups or motor-off studio vibes, Ultrarig's **sine/optical harmonic tremolo** recreates that liquid resonator spin cleanly.
  - **Mallet-Clack & Pedal-Damp Mechanical Noise:** Direct piezoelectric bar pickups (`K&K` / `Barcus-Berry` strip pickups) eliminate stage bleed completely but exaggerate hard mallet ticks (`3.8–6.0 kHz`) and sustain-pedal bar-thumps (`<90 Hz`).

---

## Recommended Ultrarig Stereo/Hybrid Mallet Chain

```
[Stereo Overhead Pair (KM184 / Coles 4038 ORTF) + Optional Under-Bass Mic (U47)]
   │  (Or Piezo-Equipped Vibraphone/Marimba Bar Strips)
   ▼
[Sub-Rumble & Pedal-Thump HPF] ──► HPF 58 Hz (Marimba C2) / 115 Hz (Vibraphone F3), 18 dB/oct
   │
   ▼
[Phase Check & Proximity Trim] ──► Invert Polarity (180°) on Under-Bass Mic if opposing Overheads!
   │                                + Narrow Box Notch @ 140–185 Hz (-3.0 dB if close-miked boom)
   ▼
[Mallet Attack & Piezo De-Harsh] ──► Soft Peak Catcher (2.8:1, Atk 8 ms) + Dynamic Cut @ 3.6 kHz
   │
   ▼
[Studio Ribbon / Condenser Body IR (Piezo Only)] ──► Coles 4038 + KM184 Stereo Pair (75% Wet)
   │                                                   (Bypass Body IR when using real stereo mics!)
   ▼
[Vibraphone Optical Tremolo (Optional)] ──► Sine/Harmonic LFO (2.2–4.5 Hz, Depth 40–65%)
   │
   ▼
[Transparent Jazz Studio Hall] ──► 2.0 s - 3.4 s, Wet HPF 190 Hz (keeps C2 Marimba punch clean!)
```

### Stereo Panning Width Warning on Wide 5-Octave Marimbas
When panning an overhead stereo pair (`KM184 XY/AB` over low-end Left vs. high-end Right) on a 5-octave Marimba, keep stereo width natural (**`±55% to ±75%`** instead of extreme `±100%`). Extreme hard panning disconnects `C2` bass notes completely to the far left ear while `C6` jumps far right — distracting listeners on headphones!

---

## Parameter Specifications

| Stage / Parameter | Concert Rosewood Marimba | Jazz Aluminum Vibraphone | Acoustic / Mixing Purpose |
| :--- | :--- | :--- | :--- |
| **Input HPF** | $55\text{ Hz} - 65\text{ Hz}$ ($24\text{ dB/oct}$) | $115\text{ Hz} - 140\text{ Hz}$ ($18\text{ dB/oct}$) | Stops sustain-pedal & stand thumps without thinning low `C2`/`F3` bars |
| **Under-Bar Polarity** | `180° Invert` (if opposed to tops) | `180° Invert` (if opposed to tops) | Prevents top-vs-resonator phase cancellation below $250\text{ Hz}$ |
| **Mallet Impact Trim** | Dynamic `-3 dB` @ `2.6–3.8 kHz` | Dynamic `-3.5 dB` @ `3.8–5.4 kHz` | Smooths hard cord/rubber mallet tick on close piezos and condensers |
| **Body / Tube Warmth** | $+2.0\text{ dB}$ @ $130\text{ Hz}$ ($Q=1.0$) | $+1.5\text{ dB}$ @ $320\text{ Hz}$ ($Q=1.1$) | Restores aluminum resonator depth missed by close overhead condensers |
| **Studio Mic IR Mix** | `Coles 4038 + U47` (`75%` Piezo / Bypass Mic) | `KM184 + U47` (`72%` Piezo / Bypass Mic) | Warms sterile contact-strip pickups into rich concert-hall air |
| **Compressor** | Opto `2.2:1`, Atk $14\text{ ms}$, Rel $180\text{ ms}$ | Opto `2.0:1`, Atk $22\text{ ms}$, Rel $220\text{ ms}$ | Lets wooden mallet snap hit cleanly while lifting quiet sustain tails |
| **Tremolo / Motor Sim** | **OFF** | Harmonic/Sine `2.2–4.5 Hz`, `Depth 45–65%` | Emulates rotating resonator disc vibrato seamlessly in Ultrarig |
| **Noise Gate** | **OFF** | **OFF** | Never chop 6-second ringing vibraphone bars or subtle pedal decays |
| **Reverb** | Warm Wood Hall ($2.2\text{ s}$, HPF $190\text{ Hz}$) | Lush Jazz Plate/Hall ($2.8\text{ s}$, HPF $210\text{ Hz}$) | Wraps dry rosewood bars or shimmering aluminum chords in studio depth |

---

## Curated Ultrarig Scenes

### 1. Blue Note Jazz Club Vibraphone (`Milt Jackson` Slow Motor)
- **Target Use:** Classic quartet ballads (*Bags' Groove*), 4-mallet chord voicings, and smoky jazz-club vibraphone solos.
- **Chain:** `125 Hz HPF` → `Dynamic Mallet Trim @ 4.2 kHz (-3 dB)` → `U47 + Coles 4038 Room IR (if Piezo)` → `Opto Comp (2:1, Atk 24 ms)` → `Sine Harmonic Tremolo (Rate 2.3 Hz, Depth 58%)` → `Warm Studio Plate (2.4 s, Pre-delay 24 ms)`.
- **Character:** Liquid, glowing metallic shimmer floating smoothly beside upright bass and brushed snare drums.

### 2. Gary Burton Quartet Modern Fusion Vibes (`Motor OFF + Stereo Delay`)
- **Target Use:** Fast, intricate 4-mallet jazz-fusion lines (`Keith Jarrett` / `Pat Metheny` collaborations) needing crisp note clarity.
- **Chain:** `130 Hz HPF` → `KM184 Matched Stereo Pair (Pan ±60%)` → `Opto Leveler (2.4:1, Atk 18 ms)` → `Subtle Micro-Pitch (±5 cents, 14% Mix)` → `Warm BBD Delay (340 ms, LPF 3.0 kHz, 18% Mix)` → `Clean Wood Hall (1.8 s)`.
- **Character:** Crystal-clear transient articulation across fast scalar runs without tremolo pitch wobble.

### 3. 5-Octave Concert Marimba Recital & Film Score
- **Target Use:** Solo contemporary marimba repertoire (*Keiko Abe*, *Ney Rosauro*), expressive wooden rolls, and cinema percussion.
- **Chain:** `58 Hz HPF` → `Under-Bar Warmth +2 dB @ 125 Hz` → `Coles 4038 Ribbon Stereo IR (80% Wet if Piezo)` → `Opto Leveler (2.2:1, Atk 14 ms)` → `15 ips Tape Saturation (+1.5 dB VU)` → `Concert Timber Hall (2.6 s, Wet HPF 190 Hz)`.
- **Character:** Deep, velvety mahogany/rosewood warmth where rolling low-`C2` octaves sound lush and thunderous without boxy boom.

### 4. Minimalist Steve Reich / Ambient Mallet Delay Matrix
- **Target Use:** Repeating rhythmic marimba/vibe arpeggios, cinematic ambient electronica, and live looping sets.
- **Chain:** `115 Hz HPF` → `Close KM184 / Piezo Clean` → `BPM-Synced Ping-Pong Dotted-1/8 Delay (LPF 3.4 kHz, 28% Mix)` → `Parallel Shimmer Hall (4.5 s, Wet HPF 240 Hz)`.
- **Character:** Interlocking rhythmic pulse that multiplies single-player mallet patterns into orchestral stereo clouds.

---

## Hardware Controller & Preset Mapping

### M-VAVE Tank-G / Tank-B (Stage Mallet Strip DI)
- **Slot A (Comp):** Gentle optical leveling (`COMP 24%`, `TONE 44%` slightly dark to smooth hard bar-piezo clicks).
- **Slot B (Amp/Preamp):** Bypass amp distortion; pick **Acoustic Flat Preamp** (`GAIN 8%`, `BASS 52%`, `MID 46%`, `TREB 46%`).
- **Slot D (Modulation):** On **Vibraphone**, engage **Sine / Optical Tremolo** (`RATE 25–42%`, `DEPTH 52%`) to simulate slow resonator fan spin; keep **OFF** on Marimba!
- **Slot E (CAB / IR):** Load a warm **Coles 4038 / U47 Studio Mic IR** (`MIX 78%`, `LPF 8.8 kHz`).
- **Slot F (Delay/Reverb):** Jazz Hall / Plate Reverb (`DECAY 62%`, `MIX 30%`).

### M-VAVE Black Box (Piezo-Bar Concert & Studio Rig)
- **Noise Gate:** Keep **OFF (`0`)** so 6-second ringing aluminum vibraphone chords decay seamlessly to zero.
- **CAB / IR Swap:** Store `Marimba_Coles4038_Warm.wav` (`HPF 58 Hz`) and `Vibraphone_KM184_Plate.wav` (`HPF 120 Hz`) side by side for instant switching between wooden and metallic mallet setups.
