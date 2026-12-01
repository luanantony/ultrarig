# Carvin Legacy VL100 / Steve Vai Warm EL34 Lead Routing Guide

This guide covers Ultrarig signal-chain routing, dark-British EL34 tone-stack calibration, `Boss DS-1` / `Ibanez Jemini` pre-boost pairing, `Celestion V30` + `Greenback` cab IR matching, and dual stereo delay routing modeled after the **Carvin Legacy VL100 / Legacy II** (*Steve Vai* signature amplifier).

---

## Amplifier Topology & Singing Lead Voicing

Unlike bright high-gain shred amps (5150 / Engl Savage) or tight djent preamps, the **Carvin Legacy VL100** was deliberately voiced to deliver thick, vocal midrange compression and zero ear-piercing fizz even at concert volumes:

- **Warm, Darkened Passive Tone Stack (`Treble` / `Mid` / `Bass` + `Presence`):** The Legacy carries a steep upper-mid roll-off around $3.5\text{ kHz} - 5.5\text{ kHz}$ paired with lush $450\text{ Hz} - 1.1\text{ kHz}$ midrange thickness. Even with `Treble` and `Presence` pushed upward (`60–75%`), leads sound velvety and saxophone-like rather than brittle.
- **Channel 1 (High-Headroom Syrupy Clean):** Surprisingly pristine Fender-meets-British clean headroom with a bold low-end bloom—famous for wide chord arpeggios, Eventide harmonizer swells, and pedalboard platforms.
- **Channel 2 (Legacy Drive — Singing Liquid Sustain):** Features four cascaded 12AX7 stages feeding four **EL34** power tubes. Note transients round slightly (`compressed violin bow attack`), allowing wide 7-string legato runs and whammy-bar harmonics to bloom effortlessly.
- **The Pre-Boost Secret (`Boss DS-1` / `Jemini` Distortion Ahead of Clean/Drive):** Because the Legacy's Lead channel is warm and rounded, pushing **Channel 2 (`Drive 45–55%`)** or even **Channel 1 Clean** with a mid-focused `Keeley-Mod DS-1` or `Tube Screamer` injects crystalline pick articulation (`1.8 kHz - 3.2 kHz`) right before the dark preamp shapes the saturation.

---

## Recommended Ultrarig Signal Chain

```
[Basswood Superstrat (DiMarzio Evolution / Gravity Storm) OR 7-String Universe]
   │
   ▼
[Pre-Amp Dynamic & Boost Matrix]
   ├─► Morley / Bad Horsie Contour Wah (Optional Auto-Engage)
   └─► Keeley-Mod DS-1 / Jemini OD (Drive 20–35%, Tone 55%, Level 75%) ──► Tightens pick snap!
   │
   ▼
[Carvin Legacy VL100 Preamp] ──► Ch1 Clean (55% Vol) OR Ch2 Drive (50–65% Gain)
   │                             Treble 62–72% | Mid 55–66% | Bass 42–52% | Pres 64–74%
   ▼
[100W EL34 Power Stage] ──► Master 45–58% (Warm Phase-Inverter Sag)
   │
   ▼
[Carvin 4x12 Celestion Vintage 30 / G12M-25 Cab IR] ──► SM57 Cap + U47/KM184 Air (LPF 8.2 kHz)
   │
   ▼
[Post-Cab Dual Stereo Effects]
   ├─► Micro-Pitch Detune (±7 cents, 20% Mix)
   ├─► Dual Stereo Tape/Digital Delay (L: 360 ms / R: 520 ms, Ducking or 24% Mix)
   └─► Large Concert Hall / Plate Reverb (2.2 s - 3.2 s)
```

### Avoiding Dark Mud on the Legacy Drive Channel
Because both the Legacy preamp and mahogany/basswood neck pickups lean warm, avoid pairing the Legacy with dark ribbon-only cab IRs (`Royer R121` alone) or cranking `Bass` past `55%`. Instead, anchor the cab slot with a crisp **Celestion Vintage 30 (`SM57` on dustcap edge)** or **V30 + G12M Greenback** blend and keep `Presence` between **`62%` and `74%`**.

---

## Parameter Specifications

| Stage / Parameter | Ch 1 (Arpeggio Clean) | Ch 2 (Pure Legacy Lead) | Ch 2 + DS-1 Boost (Passion/Warfare) | Technical Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Pre-OD Boost** | OFF (or Opto Comp) | OFF | `DS-1` (`Dist 25%, Tone 55%, Level 75%`) | Restores crispy pick transient ahead of warm Legacy preamp |
| **Input Gate** | OFF | $-52\text{ dB}$ (Slow Release) | $-48\text{ dB}$ | Keeps delicate legato fadeouts alive without abrupt chop |
| **Preamp Drive** | $26\% - 36\%$ | $56\% - 68\%$ | $46\% - 56\%$ | Prevents wooly compression when external DS-1/OD pushes grid |
| **Bass** | $54\%$ | $44\% - 52\%$ | $40\% - 48\%$ | Keeps low 7th-string `B1` (`61.7 Hz`) tight under heavy lead gain |
| **Mid** | $52\%$ | $58\% - 68\%$ | $56\% - 64\%$ | Feeds vocal saxophone-like body into singing sustain |
| **Treble** | $62\%$ | $62\% - 70\%$ | $60\% - 68\%$ | Higher than modern amps to balance Legacy's dark upper roll-off |
| **Presence** | $58\%$ | $64\% - 74\%$ | $62\% - 70\%$ | Unlocks upper-harmonic shimmer and pinched harmonics |
| **Cab IR Blend** | `2x12` / `4x12` Clean V30 | `Carvin 4x12 V30` (`SM57 Cap`) | `V30 + Greenback` (`SM57 + U47`) | Provides assertive $2.2\text{ kHz}$ speaker cut against dark amp mids |
| **Post-Cab HPF / LPF** | $75\text{ Hz} / 9.8\text{ kHz}$ | $82\text{ Hz} / 8.2\text{ kHz}$ | $85\text{ Hz} / 8.0\text{ kHz}$ | Cleans low-end mud while keeping full pick-harmonic air |

---

## Curated Ultrarig Scenes

### 1. For the Love of God Singing Liquid Lead
- **Target Use:** Emotional sustained melodies, legato runs, and expressive whammy harmonics (`Superstrat Bridge/Neck`).
- **Chain:** `DS-1 Keeley Push (Dist 22%, Tone 54%, Level 76%)` → `Legacy Ch2 (Drive 52%, Bass 44%, Mid 64%, Treb 66%, Pres 68%)` → `4x12 V30 SM57 Cap IR` → `Eventide Micro-Pitch (±7 cents)` → `Dual Stereo Delay (370 ms / 540 ms, Mix 26%)` → `Lush Concert Hall (2.8 s)`.
- **Character:** Creamy, violin-like sustain where every finger vibrato and pinched harmonic blooms endlessly with zero harsh fizz.

### 2. Ultra Zone 7-String Legato & Harmonized Lead
- **Target Use:** Extended-range `B-E-A-D-G-B-E` melodic solos and complex clean-to-dirty phrases.
- **Chain:** `Legacy Ch2 (Drive 58%, Bass 40%, Mid 62%, Treb 68%, Pres 70%)` → `4x12 V30 + Greenback IR` → `Diatonic Harmonizer (+3rd / +5th Parallel -12 dB)` → `Stereo Tape Delay (390 ms)` → `Plate Reverb (1.8 s)`.
- **Character:** Tight low-B string definition combined with syrupy twin-guitar harmony sheen.

### 3. Whispering a Prayer Syrupy Clean Arpeggio
- **Target Use:** Wide clean fingerpicked chords, ambient volume swells, and cinematic clean soloing.
- **Chain:** `Opto Comp (2.5:1)` → `Legacy Ch1 Clean (Vol 32%, Bass 52%, Mid 54%, Treb 64%, Pres 60%)` → `2x12 / 4x12 Clean V30 IR` → `Analog Stereo Chorus (0.4 Hz, 28% Mix)` → `Ping-Pong Delay (350/525 ms)` → `Cathedral Hall (3.6 s)`.
- **Character:** Warm, piano-thick British clean headroom wrapped in panoramic 90s stereo ambience.

### 4. Raw Legacy Drive Rhythm (Dry Tightened)
- **Target Use:** Dynamic instrumental rock rhythms (`Bad Horsie` / modern fusion crunch) with crisp palm-mute bounce.
- **Chain:** `Precision Pre-Boost (Drive 0%, 95 Hz Tight Cut)` → `Legacy Ch2 (Drive 54%, Bass 46%, Mid 60%, Treb 68%, Pres 72%)` → `4x12 V30 + MD421 IR` → `Short Studio Room (1.0 s)`.
- **Character:** Punchy, woody EL34 midrange grind that leaps forward in instrumental rock mixes.

---

## Hardware Controller & Preset Mapping

### M-VAVE Tank-G / Tank-B (Warm EL34 Lead Rig)
- **Slot A (Overdrive/Boost):** Engage **DS-1 / Orange Distortion** (`DIST 20–25%`, `TONE 55%`, `VOL 78%`) or clean Tube Boost ahead of the amp for crisp pick attack.
- **Slot B (Amp):** Pick a warm British EL34 high-gain model (`GAIN 54%`, `BASS 44%`, `MID 64%`, `TREB 68%` to match the Legacy's dark EQ response).
- **Slot E (Cab IR):** Load a **bright `V30 SM57 Cap Edge` 4x12 IR** (`HPF 82 Hz`, `LPF 8.2 kHz`) rather than a dark ribbon IR.
- **Slot F (Delay/Reverb):** Stereo Delay (`375 ms`, `MIX 25%`) + `Hall Reverb` (`MIX 26%`) for effortless Vai-style solo sustain.

### M-VAVE Black Box (Stereo Lead & Dual Delay Setup)
- **NOISE GATE:** Keep moderate-to-low (`30–38`) with slow release so expressive legato decay tails never cut off mid-note.
- **USB Ultrarig Pairing:** Send Black Box `Legacy Ch2 + V30 IR` into Ultrarig's `Micro-Pitch (±7 cents)` + `Dual Delay (360/520 ms)` stereo rack loop for true 3D stadium lead depth.
