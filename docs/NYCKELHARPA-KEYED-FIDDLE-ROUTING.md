# Nyckelharpa (Swedish Keyed Fiddle & Sympathetic Strings) Routing Guide

This guide outlines Ultrarig signal-chain topologies, sympathetic resonance balancing, wooden *tangent* key-click smoothing, bow-rosin de-harshing, and hardware preset mappings for modern 16-string **Chromatic Nyckelharpas** (4 bowed strings + 12 under-bridge sympathetic strings).

---

## Acoustic Physics & Multi-String Resonance

A traditional Swedish Nyckelharpa (*keyed fiddle*) uses a short bow across three melody/drone strings (`A3–C4–G3` plus low `C3` drone) stopped by sliding wooden keys (*nycklar* / tangents) while **12 unbowed chromatic steel sympathetic strings** run underneath through the bridge:

- **12 Sympathetic Resonance Strings ("Silver Halo"):** Because the sympathetic bank rings out naturally whenever a bowed pitch matches one of its harmonics ($400\text{ Hz} - 4.5\text{ kHz}$), an ordinary acoustic guitar noise gate or aggressive downward expander cuts off the Nyckelharpa's signature cathedral-like shimmer.
- **Wooden Tangent Key-Box Clatter ($950\text{ Hz} - 2.6\text{ kHz}$):** Rapid *slängpolska* ornamentation causes the wooden keys to strike strings percussively. Close bridge piezos (`Shadow` / `Barcus-Berry`) pick up hard mechanical thunks and woody nasal resonance unless softened via **Schoeps/Coles ribbon body IRs** and **dynamic midrange compression**.
- **Dual-Source Pickup Pairing (Bridge Piezo + Clip-On Condenser):** Pairing a direct bridge piezo (tight low `C3` drone clarity and zero stage bleed) with a miniature condenser (`DPA 4099` positioned over the soundboard holes for sympathetic air) yields maximum realism once phase-aligned by `0.2–0.6 ms` inside Ultrarig.
- **Spruce Cavity Resonance ($145\text{ Hz} - 220\text{ Hz}$):** The long, narrow spruce/alder soundbox blooms strongly around $165\text{ Hz} - 205\text{ Hz}$ on amplified stages, turning low `C3` drones boomy without a narrow notch filter.

---

## Recommended Ultrarig Signal Chain

```
[Bridge Piezo] ──► [Phase Alignment Trim (0.2–0.6 ms)] ──┐
                                                         ▼
[Clip-On Condenser (DPA 4099)] ───────────────────► [Dual Source Sum]
                                                         │
   ┌─────────────────────────────────────────────────────┘
   ▼
[Sub-Rumble HPF & Box Notch] ──► HPF 95 Hz (18 dB/oct) + Narrow Notch @ 175 Hz (-4 dB)
   │
   ▼
[Tangent Key-Click & Nasal Tamer] ──► Dynamic Bell -3.0 dB @ 1.35 kHz + Rosin De-Ess @ 4.4 kHz
   │
   ▼
[Nordic Spruce Body Mic IR] ──► Coles 4038 Ribbon + KM184 Matched Pair (75–85% Wet)
   │
   ▼
[Gentle Optical Leveler] ──► Ratio 2.0:1, Slow Attack (30 ms) lets sympathetic halo ring naturally!
   │
   ▼
[Nordic Wood Hall Reverb] ──► 2.4 s - 3.6 s, Pre-delay 26 ms, Wet HPF 210 Hz, Zero Noise Gate!
```

### Noise Gate Prohibition Rule
**Never engage a noise gate** on traditional Nyckelharpa scenes! Even after the bow leaves the `A3` string, the 12 sympathetic strings sustain softly for 3–5 seconds—a gate interrupts that organic shimmer tail and creates unnatural breathing artifacts.

---

## Parameter Specifications

| Stage / Parameter | Recommended Setting | Acoustic / Musical Purpose |
| :--- | :--- | :--- |
| **Input HPF** | $90\text{ Hz} - 110\text{ Hz}$ ($18\text{ dB/oct}$) | Stops body-strap & keybox handling thumps below low $C_3$ ($130.8\text{ Hz}$) |
| **Soundbox Cavity Notch** | $165\text{ Hz} - 205\text{ Hz}$, $-4.0\text{ dB}$, $Q=5.0$ | Prevents low `C3` drone boom and wedge monitor howl |
| **Piezo / Keybox Dip** | $1.2\text{ kHz} - 1.5\text{ kHz}$, $-3.2\text{ dB}$, $Q=2.6$ | Smooths boxy bridge-piezo midrange and hard wooden tangent clack |
| **Rosin & Bow De-Ess** | $4.0\text{ kHz} - 5.6\text{ kHz}$, Max $-3.5\text{ dB}$ | Softens bright steel-string bow friction during aggressive *polska* accents |
| **Sympathetic Air Shelf** | $+1.8\text{ dB}$ High Shelf @ $7.2\text{ kHz}$ | Lifts delicate overtones from the 12 unbowed resonance strings |
| **Studio Mic IR Mix** | $75\% - 85\%$ Wet (`Coles 4038 + KM184`) | Replaces sterile piezo snap with rich Swedish spruce room bloom |
| **Opto Compressor** | Ratio $2.0:1$, Atk $28 - 38\text{ ms}$, Rel $240\text{ ms}$ | Evens bowed string transitions while preserving *slängpolska* transient dance |
| **Noise Gate** | **OFF** | Protects quiet sympathetic string decay trails |
| **Stereo Delay (Ambient Only)** | Dotted $1/8$ or $380/540\text{ ms}$, LPF $3.0\text{ kHz}$ | Reserved for film scoring and experimental Nordic pads |
| **Reverb** | Nordic Timber Church / Studio Hall ($2.5\text{ s}$) | Pre-delay $28\text{ ms}$, Return HPF $210\text{ Hz}$ keeps `C3` drone tight |

---

## Curated Ultrarig Scenes

### 1. Uppsala Folk Recital (Pure Sympathetic Acoustic)
- **Target Use:** Traditional Swedish *polskor*, Väsen-style acoustic duos/trios, and solo concert pieces.
- **Chain:** `Dual Source Aligned` → `95 Hz HPF` → `Notch @ 180 Hz (-4 dB)` → `Dynamic Key-Box Smooth @ 1.35 kHz` → `Coles 4038 + KM184 Stereo IR (82% Wet)` → `Opto Comp (2:1)` → `Wooden Timber Hall (2.6 s, Pre-delay 28 ms, Wet HPF 210 Hz)`.
- **Character:** Intimate, shimmering wood and silver sympathetic sustain with natural tangent percussion.

### 2. Nordic Folk-Metal & Viking Ensemble Cut
- **Target Use:** High-energy live folk-metal bands alongside distorted guitars, drums, and heavy bass.
- **Chain:** `125 Hz HPF` → `Notch @ 185 Hz (-5 dB)` → `Presence Lift +2.5 dB @ 2.6 kHz` → `Close U87 + SM57 Warm Blend IR (72% Wet)` → `FET Peak Limiter (3:1, 18 ms atk)` → `Short Plate Reverb (1.2 s)`.
- **Character:** Crisp, feedback-proof melodic projection that cuts above double-kick drums without shrill bow fizz.

### 3. Dark Scandinavian Noir Film Score Pad
- **Target Use:** Cinematic soundtrack themes (*God of War* / *Vikings* mood), slow brooding *C3* bowed drones.
- **Chain:** `90 Hz HPF` → `Coles 4038 Ribbon IR (86% Wet)` → `Parallel Sub-Octave Touch (-16 dB @ <250 Hz)` → `Dotted-1/8 Warm Tape Delay (410 ms, 24% Mix)` → `Lush Shimmer/Hall (5.0 s, Hi-Damp 4.2 kHz)`.
- **Character:** Haunting, expansive bowed atmosphere powered by resonant low sympathetic clouds.

### 4. Electro-Nyckelharpa Overdriven Solo Lead
- **Target Use:** Modern progressive folk fusion, solo looping melodies, and expressive bowed synth-like solos.
- **Chain:** `110 Hz HPF` → `Rosin De-Harsh @ 4.6 kHz` → `Warm Smooth OD (Drive 28%, Tone 42%)` → `2x12 Greenback IR (LPF 5.4 kHz)` → `Stereo Delay (375 ms)` → `Plate (2.0 s)`.
- **Character:** Singing cello-meets-guitar solo voice while retaining wooden key-attack articulation.

---

## Hardware Controller & Preset Mapping

### M-VAVE Tank-G / Tank-B (Nordic Stage Acoustic Mode)
- **Slot A (Comp):** Very light optical smoothing (`COMP 20%`, `TONE 46%`) — keep compression subtle so tangent clicks don't jump in volume.
- **Slot B (Amp/Preamp):** Bypass amp distortion; pick **Acoustic Flat Preamp** (`GAIN 10%`, `BASS 42%` to avoid `C3` box boom, `MID 44%` to tame piezo honk, `TREB 48%`).
- **Slot E (CAB / IR):** Load a warm **Ribbon / Acoustic Condenser IR** (`MIX 80%`, `LPF 8.5 kHz`).
- **Slot F (Delay/Reverb):** Timber/Concert Hall Reverb (`DECAY 66%`, `MIX 34%`), keeping Delay OFF on traditional folk rhythms.

### M-VAVE Black Box (Recital DI & Folk-Metal Switching)
- **Noise Gate:** Keep **OFF (`0`)** on acoustic presets so the 12 sympathetic strings sustain cleanly after every phrase.
- **CAB / IR Slot:** Load `Nyckelharpa_Coles4038_KM184.wav` (`LEVEL 84%`, `HPF 95 Hz`), and save a companion solo preset toggling subtle `Tape Delay (22%)` + `+2 dB` boost for melodic breaks.
