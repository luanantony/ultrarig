# Electroacoustic Harp Guitar (Main Neck + Sub-Bass & Super-Treble) Routing Guide

This guide outlines Ultrarig dual-input and spectral split routing, dual-cavity Helmholtz feedback control, sympathetic overtone leveling, and hardware preset mappings for **18/20-string hollow-arm Harp Guitars** (*Dyer*, *Holloway*, *Tipton*, *Sandén* style with 6 main fretted strings, 6–8 open sub-bass strings, and optional super-treble strings).

---

## Acoustic Physics & Multi-Zone Coupling

An electroacoustic Harp Guitar spans nearly the full piano bass-to-treble spectrum ($36\text{ Hz}$ low $D_1$ sub-bass down to sparkling $5\text{ kHz}+$ trebles) inside an oversized hollow spruce/rosewood or mahogany body:

- **Main Neck vs. Open Sub-Bass Arm ($36\text{ Hz} - 110\text{ Hz}$):** The open sub-bass strings (`F#1/G1/A1/B1/C2/D2/E2` or low `D1`) vibrate continuously via sympathetic resonance even while only the main 6 strings are fingerpicked. Without dedicated **sub-bass HPF ($32\text{ Hz}$)** and **dynamic low-mid separation**, the unmuted sub strings flood the upper chord voicings with boom and live stage feedback.
- **Dual Body Cavity Resonance ($95\text{ Hz} - 140\text{ Hz}$ & $170\text{ Hz} - 220\text{ Hz}$):** Because the hollow bass arm shares internal air volume with the main soundbox, Harp Guitars exhibit **two** distinct Helmholtz feedback peaks rather than one. Single-notch acoustic preamps always leave the second resonance howling on monitors.
- **Dual-Pickup / Dual-Source Architecture (Sub Piezo + Main Soundboard / Mag):** Professional stage setups install a dedicated saddle/soundboard transducer under the sub-bass bridge (often paired with an internal mic or Sunrise/Rare Earth magnetic pickup on the main soundhole). Routing both independently in Ultrarig prevents phase comb-filtering and lets reverb sit strictly above $200\text{ Hz}$.
- **Dynamic Balance Between Fingerpicked Melody & Thumb-Plucked Sub-Bass:** Thumb strikes on heavy bronze sub strings carry $6\text{ dB}-10\text{ dB}$ more transient energy than delicate fingerpicked harmonics on the main neck. Multiband or dual-path compression keeps bass roots authoritative without burying high melodies.

---

## Recommended Ultrarig Dual-Path Signal Chain

```
[1. Main Neck Pickup (Undersaddle / Soundhole Mag + Soundboard Blend)]
   │
   ├─► HPF 90 Hz (18 dB/oct) ──► Main Cavity Notch @ 185 Hz (-3.5 dB)
   ├─► Piezo Quack Dip @ 1.15 kHz (-3 dB) + Air Shelf @ 6.5 kHz (+2 dB)
   ├─► Studio Condenser IR (Neumann U47 + KM184 Pair, 78% Wet)
   └─► Gentle Opto Comp (2.2:1, Atk 25 ms) ──► Stereo Delay / Hall Reverb (Dry Below 200 Hz)
                                                                                  │
[2. Open Sub-Bass Arm Pickup (Bridge Transducer / Bass Mag)]                      ├──► [Master Mix]
   │                                                                              │
   ├─► Sub-Protect HPF 32 Hz (24 dB/oct) ──► Sub-Arm Notch @ 112 Hz (-4.5 dB) ────┘
   ├─► String-Noise LPF @ 2.8 kHz (keeps sympathetic rattle quiet)
   ├─► Fast Opto/VCA Bass Leveler (3.5:1, Atk 10 ms, Rel 180 ms) ──► Center Pan (100% Dry!)
   └─► Subtle Large Wood Ribbon IR (Coles 4038, 45% Wet)
```

### Single-Mono Output Fallback (Multiband Acoustic Split)
If your Harp Guitar outputs a **single summed mono jack**, insert a **2-Band Crossover Split at $175\text{ Hz}$** inside Ultrarig:
- **Low Band ($32\text{ Hz} - 175\text{ Hz}$):** Mono center, `3.5:1` bass leveling, dual cavity notches (`112 Hz` and `185 Hz`), **zero reverb/chorus**.
- **High Band ($175\text{ Hz} - 12\text{ kHz}$):** Acoustic U47/KM184 Body IR, `2.2:1` slow optical leveling, and stereo concert-hall reverb.

---

## Parameter Specifications

| Stage / Parameter | Main 6-String Neck | Sub-Bass Open Strings | Acoustic / Mixing Purpose |
| :--- | :--- | :--- | :--- |
| **Input HPF** | $85\text{ Hz} - 105\text{ Hz}$ ($18\text{ dB/oct}$) | $30\text{ Hz} - 36\text{ Hz}$ ($24\text{ dB/oct}$) | Stops neck low-E mud from colliding with true $C_1/D_1$ sub-bass roots |
| **Cavity Feedback Notches** | $175\text{ Hz} - 205\text{ Hz}$, $-4.0\text{ dB}$, $Q=5.0$ | $105\text{ Hz} - 128\text{ Hz}$, $-4.5\text{ dB}$, $Q=5.5$ | Controls both main-body and hollow-arm Helmholtz resonances live |
| **Mid / Piezo Trim** | $1.15\text{ kHz}$, $-3.2\text{ dB}$, $Q=2.5$ | $280\text{ Hz} - 400\text{ Hz}$, $-2.5\text{ dB}$ | Removes nasal piezo chirp and clears boxy bass-arm overhang |
| **Treble / Air Shaping** | $+2.0\text{ dB}$ High Shelf @ $6.8\text{ kHz}$ | LPF @ $2.6\text{ kHz} - 3.2\text{ kHz}$ | Enhances fingerstyle shimmer while hiding bronze sub-string wind rattle |
| **Compressor Ratio / Atk** | Opto $2.2:1$, Atk $24 - 32\text{ ms}$ | VCA/Opto $3.5:1$, Atk $8 - 14\text{ ms}$ | Lets main-neck plucks breathe while anchoring sub-bass sustain evenly |
| **Acoustic Body IR** | Schoeps CMC64 / KM184 ($78\%$ Wet) | Coles 4038 / U47 ($45\%$ Wet) | Gives main strings airy concert realism and subs thick orchestral cello weight |
| **Stereo Imaging & Pan** | Subtle Stereo Width / Micro-Chorus | Strictly **Center Mono** | Guarantees rock-solid PA/subwoofer phase stability |
| **Noise Gate** | **OFF** | **OFF** | Preserves natural harp-like sympathetic open-string harmonic bloom |
| **Time Effects** | Warm Concert Hall ($2.5\text{ s} - 3.8\text{ s}$) | **DRY** (or $<5\%$ tight room) | Wraps arpeggios in cathedral space without smearing sub-bass pitch |

---

## Curated Ultrarig Scenes

### 1. Fingerstyle Concert Solo (Michael Hedges / Andy McKee Spirit)
- **Target Use:** Percussive harp-guitar fingerstyle, open DADGAD/Orkney tunings, and harmonic tapping.
- **Chain:**
  - *Main Neck:* `90 Hz HPF` → `Notch @ 185 Hz` → `KM184 + U47 Stereo IR (80% Wet)` → `Opto Comp (2.2:1)` → `Warm Wood Hall (2.4 s, Pre-delay 26 ms)`.
  - *Sub-Bass:* `34 Hz HPF` → `Notch @ 112 Hz` → `Fast Bass Comp (3.5:1)` → `Coles 4038 IR (45% Wet, Dry Reverb)`.
- **Character:** Orchestral piano-like separation from subterranean bass roots to crystal-clear artificial harmonics.

### 2. Celtic / Ambient Cathedral Harp Cloud
- **Target Use:** Slow ballad arrangements, meditative fingerpicked ostinatos, and film scoring.
- **Chain:** `Main Neck` → `Micro-Detune (±6 cents)` → `Dotted-1/8 Warm Tape Delay (390 ms, LPF 3.0 kHz)` → `Lush Cathedral Hall (4.6 s, Hi-Damp 4.8 kHz)`; `Sub-Bass` → `Clean Warm Tube DI + Sub-Octave Harmonic Touch (-18 dB)`.
- **Character:** Floating, ethereal main-neck echoes grounded cleanly by clean acoustic bass notes.

### 3. Live Acoustic Ensemble Punch (Stage Anti-Feedback)
- **Target Use:** Performing live alongside percussion, bass, or acoustic duo vocals on resonant stages.
- **Chain:** `Main Neck (105 Hz HPF, Notch 190 Hz -5 dB, Close U87 IR 70% Wet)` + `Sub-Bass (38 Hz HPF, Notch 115 Hz -6 dB, Sub-Shelf -2 dB @ 65 Hz)` → `Short Club Plate (1.1 s, HPF 240 Hz)`.
- **Character:** Feedback-resistant, mix-ready projection that sits cleanly in wedge monitors and FOH subs.

### 4. Super-Treble & Bowed-Pad Experimental Hybrid
- **Target Use:** 20-string Harp Guitars with super-treble harp banks played with e-bow, volume swells, or glass slide.
- **Chain:** `Super-Treble + Main High Split (>400 Hz)` → `Parallel Shimmer Hall (5.5 s, Octave Up 24%)`; `Sub-Bass` → `Clean Compressed Center Anchor`.
- **Character:** Turns the unfretted harp-treble bank into an angelic celestial choir over deep acoustic pedal tones.

---

## Hardware Controller & Preset Mapping

### M-VAVE Tank-G / Tank-B (Single-Jack Stage Mode)
- **Slot A (Comp):** Gentle optical leveling (`COMP 26%`, `TONE 48%`) so heavy thumb sub-plucks stay even without crushing high fingerpicking.
- **Slot B (Amp/Preamp):** Bypass guitar distortion; select **Acoustic Flat Preamp** (`GAIN 10%`, `BASS 38%` to tame dual-cavity boom, `MID 45%`, `TREB 56%`).
- **Slot E (CAB / IR):** Load a studio **Acoustic U47/KM184 Body IR** (`MIX 80%`, `HPF 40 Hz` if sub-strings are plugged directly, `LPF 10 kHz`).
- **Slot F (Delay/Reverb):** Keep Delay low/warm (`MIX 16%`) and engage **Hall Reverb** (`DECAY 65%`, `MIX 32%`) for open-string decay depth.

### M-VAVE Black Box (Full-Range DI & Dual-Split Bridge)
- **NOISE GATE:** Set **OFF (`0`)** to avoid cutting delicate sympathetic string resonance across unfretted sub/treble banks.
- **CAB / IR Slot:** Load `HarpGuitar_U47_KM184_Blend.wav` (`LEVEL 82%`) with `HPF 35 Hz` (to protect PA subs while preserving $D_1/E_1$ bass strings).
- **USB Ultrarig Mode:** Send dry/IR-prepped signal over USB into Ultrarig's `175 Hz` stereo crossover so reverb and delay remain strictly above the sub-bass fundamental band.
