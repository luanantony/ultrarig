# Frippertronics & Sound-on-Sound Ambient Feedback Looping Guide

This guide outlines Ultrarig long-delay **Sound-on-Sound (`S-O-S`)** tape-loop routing, **E-Bow / Sustainer / Volume-Swell** seamless note entry, feedback-loop saturation and band-limiting (`150 Hz HPF / 3.8 kHz LPF`), shimmer pitch regeneration, and hardware mappings modeled after **Robert Fripp & Brian Eno's Dual-Revox Frippertronics** and **David Torn / Torn-Looping** ambient setups.

---

## Tape-Loop Feedback Physics: Evolving Soundscapes Without Static Overdub Mud

Unlike a modern digital phrase looper (`100%` locked bar quantization where mistakes repeat forever at constant volume), classic **1977 Frippertronics** feeds audio through two open-reel `Revox B77` tape decks separated physically across a room (`~4 to 10 seconds` travel time):

- **Long Asynchronous Delay (`4.5 s - 12.0 s`) + Gradual Decay (`72% - 88%` Feedback):** Every phrase you play repeats 4–10 seconds later slightly softer (`-1.5 dB` to `-3 dB` per pass), gracefully fading away as new melodies take its place—allowing organic harmonic key modulations (`F#m -> Dmaj7 -> Bm9`) without hitting "Undo" or "Stop".
- **Why In-Loop Filtering (`HPF 160 Hz` + `LPF 3.6 kHz`) Prevents Mud Buildup:** If an uncompressed loop repeats full-range guitar 6–10 times, low-mid mud (`120–280 Hz`) accumulates rapidly until chords turn into indistinct brown fog. Placing an **`HPF (140–220 Hz)` + `LPF (3.2–4.5 kHz)` + subtle `15 ips Tape Saturation` *inside the feedback return path*** makes old layers thin out smoothly into warm background mist while fresh incoming notes sit clear in front!
- **Seamless Note Entry (Volume Pedal / Auto-Swell / E-Bow):** Because Frippertronics runs continuously with zero click-track start/stop markers, harsh pick attacks turn into distracting rhythmic metronome clicks inside the loop. Using a **passive volume pedal**, **Auto-Swell (`Atk 280 ms`)**, or an **E-Bow / Fernandes Sustainer** erases pick clicks completely so layers melt together like string ensembles.
- **Optional Shimmer / Pitch-Shift Inside the Loop:** Inserting a low-level **`+1 Octave` (`15–25%` mix)** *inside* the feedback return shifts each consecutive loop pass subtly higher (`C4 -> C5 -> C6`), creating celestial cathedral clouds out of single bass notes!

---

## Recommended Ultrarig Frippertronics Matrix

```
[Les Paul / Sustainiac Guitar -> Volume Pedal OR Auto-Swell (Atk 260 ms)]
   │
   ▼
[Warm Clean/Singing Lead Amp + Cab IR] ──► Hiwatt / Twin Clean OR Singing Big Muff/RAT Sustain
   │
   ├──► [DRY SOLO LAYER (Center / Front)] ──► Bypasses S-O-S Loop via Expression Mute/Send!
   │                                           (Lets you solo cleanly OVER the fading loop!)
   │
   └──► [PARALLEL S-O-S FEEDBACK LOOP (Send Keyed by Volume Pedal or Swell)]
           ├─► Long Stereo Tape Delay (5,000 ms – 10,000 ms, Kill-Dry ON)
           │
           └──► [IN-LOOP CONDITIONING (Feedback Path Only!)]
                   ├─► Loop HPF 165 Hz (18 dB/oct) + Loop LPF 3.8 kHz
                   ├─► Subtle Tape Saturation (15 ips) + Soft Limiter (-3 dBFS safety!)
                   ├─► Optional +1 Oct Shimmer (18% Mix) OR ±6¢ Micro-Detune
                   └─► Feedback Gain: 75–88% (Exp-Mapped for Infinite Hold vs. Fade!)
   │
   ▼
[Post-Loop Stereo Diffusion Hall] ──► 3.5 s - 5.5 s Hall Reverb glues all layers into stereo mist
```

### Expression Pedal Roles (`Send Level` vs. `Feedback Regeneration`)
Map **Expression Pedal 1** to **Loop Input Send (`0% -> 100%`)** (or use a Volume Pedal before the loop input) so you can *park* a chord cloud in the background and immediately play dry, non-looping staccato solos *over top* of it without contaminating the drone!

---

## Parameter Specifications

| Stage / Parameter | Classic Fripp/Eno Tape Loop | Shimmer Cathedral Cloud | Asymmetric Stereo Polyrhythm | Technical Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Loop Delay Time** | $5.0\text{ s} - 8.5\text{ s}$ | $6.0\text{ s} - 11.0\text{ s}$ | L: $4.2\text{ s}$ / R: $6.7\text{ s}$ (Prime Ratio) | Asymmetric L/R times prevent predictable rhythmic bounce |
| **Feedback Regeneration** | $78\% - 86\%$ (Fade $\sim 45\text{ s}$) | $82\% - 90\%$ (Long Mist) | $76\% - 84\%$ | Governs how many passes layers remain before vanishing |
| **In-Loop HPF** | $150\text{ Hz} - 200\text{ Hz}$ | $180\text{ Hz} - 240\text{ Hz}$ | $160\text{ Hz}$ | Strips cumulative low-mid bass congestion per repeat pass |
| **In-Loop LPF** | $3.2\text{ kHz} - 4.2\text{ kHz}$ | $4.5\text{ kHz}$ | $3.6\text{ kHz}$ | Ages older passes gracefully behind fresh dry notes |
| **In-Loop Pitch / Shimmer** | OFF (or $\pm 4\text{ cents}$ Tape Drift) | **`+1 Oct` (`16–22%` Mix)** | `-5th / +1 Oct` Subtle | Causes harmonic clouds to bloom upward across generations |
| **Note Entry Envelope** | Volume Pedal / `Swell 280 ms` | `E-Bow` / `Volume Swell` | Light Pick + `Opto 3:1` | Eliminates distracting pick transients inside long tape loops |
| **In-Loop Safety Limiter** | Soft Limiter (`-3 dBFS`) | Brickwall (`-2 dBFS`) | Soft Limiter (`-3 dBFS`) | Essential guard so octave shimmer or `95%` feedback never clips DAC |
| **Post-Loop Reverb** | Warm Plate / Wood Hall ($3.0\text{ s}$) | Lush Hall ($5.5\text{ s}$) | Stereo Hall ($3.8\text{ s}$) | Smears loop seams into continuous orchestral pad texture |

---

## Curated Ultrarig Scenes

### 1. Evening Star 1975 Dual-Revox Frippertronics (`Fripp & Eno`)
- **Target Use:** Meditative long-form guitar pads, E-bow/volume swells, and singing *Big Muff + Hiwatt* lead lines soaring over the loop.
- **Chain:** `Volume Pedal` → `Loop Send (Long Tape Delay 6,500 ms, Feedback 82%, In-Loop HPF 165 Hz / LPF 3.5 kHz, 15 ips Tape Wobble)` → `Warm Hall (3.2 s)`; *Solo Path:* `Big Muff + Hiwatt DR103` (dry-routed around the loop via Send Mute!).
- **Character:** Pure, evolving analog tape warmth where chords slowly dissolve into nostalgic haze as you play melodic solos on top.

### 2. Celestial Ascending Shimmer Cloud (`+1 Octave` In-Loop)
- **Target Use:** Film scoring, ambient yoga/soundscapes, and ethereal single-note guitar orchestration.
- **Chain:** `Auto-Swell (320 ms)` → `Twin Clean + U47 Air` → `Stereo Loop (L 5.2 s / R 7.8 s, Feedback 84%, In-Loop +1 Oct 18%, HPF 210 Hz, Limiter -2 dBFS)` → `Cathedral Hall (5.0 s)`.
- **Character:** Every gently swelled fifth or triad drifts gradually upward into glowing angel-choir harmonics.

### 3. David Torn Asymmetric Polyrhythmic Glitch Loop
- **Target Use:** Avant-garde jazz, rhythmic textural loops, and micro-percussive harmonic arpeggios.
- **Chain:** `Clean Tele / Strat + Comp` → `Asymmetric Dual Loop (L 3,700 ms / R 5,300 ms, Feedback 78%, In-Loop Ring/Bit-Lo-Fi 15% + HPF 190 Hz)` → `Stereo Plate (2.2 s)`.
- **Character:** Because `3.7 s` and `5.3 s` never align on the same downbeat twice, two simple phrases weave endless shifting rhythmic patterns.

### 4. Infinite Freeze Drone + Dry Riff Contrast (`CC#11` Hold)
- **Target Use:** Holding a frozen harmonic drone chord underneath clean or distorted rhythm/solo parts.
- **Chain:** `Parallel Loop (Feedback Expression-Mapped: Heel 0% -> Toe 99% Freeze, In-Loop HPF 180 Hz / LPF 4.0 kHz)` → `Post-Loop Hall`.
- **Character:** Toe-down locks your last sustained chord into an infinite ambient drone while you switch to another scene cleanly!

---

## Hardware Controller & Preset Mapping

### M-VAVE Tank-G / Tank-B (Ambient Swell & Delay Frippertronics)
Compact pedals top out around `1.5–2.0 s` on standard `Slot F` delays:
- **Hardware Workaround:** Max out Tank-G's `DLY TIME` (`~1,000–2,000 ms`), set **`FDBK` high (`72–82%`)** with `TONE` darkened (`35%`), push `REV DECAY` high (`85%`), and play with your **guitar Volume Knob or external Volume Pedal** to swell chords smoothly into an ambient wash.
- **True 8-Second Frippertronics via Black Box + Ultrarig:** Send Black Box's clean/fuzz tone dry over USB into **Ultrarig's `5–10 s` In-Loop Filtered Tape Matrix**, mapping your MIDI expression pedal to **Loop Input Send** so you can build multi-layered pads and solo freely over them!
