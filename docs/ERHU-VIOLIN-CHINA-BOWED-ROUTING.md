# Erhu, Zhonghu & Two-String Chinese Bowed Instrument Routing Guide

This guide documents Ultrarig signal-chain routing, python-skin hexagonal resonator equalization, dynamic bow-rosin smoothing, fingerboardless *huar* glissando preservation, and hardware preset mappings for **Erhu**, **Zhonghu**, **Gaohu**, and other *Huqin* two-string bowed fiddles.

---

## Acoustic Physics & Resonator Behavior

Unlike Western violins with carved spruce plates and an ebony fingerboard, an Erhu uses two steel/silk strings (`D4` and `A4` in standard tuning) tensioned over a small wooden bridge resting directly on a **stretched python-skin membrane** over a hexagonal/octagonal hardwood (*zitan* / rosewood) soundbox (*qin tong*):

- **Python-Skin Nasal Formant ($950\text{ Hz} - 1.85\text{ kHz}$):** The membrane acts like a taut drumhead resonator. Under close clip-on mics or bridge transducers, this band spikes harshly ("honky telephone" resonance), especially when bowing loudly on the outer `A4` string.
- **High-Register Rosin & Bow Scrape ($3.5\text{ kHz} - 6.8\text{ kHz}$):** Because the horsehair bow runs *between* the two strings permanently, aggressive spiccato bowing and rapid position shifts produce sharp metallic sheen above $3.5\text{ kHz}$ that causes ear fatigue on PA horns unless dynamically controlled.
- **Zero-Fingerboard Glissando & Microtonal Pitch (*Huar* / *Roujian*):** Without a solid wooden fretboard, players press strings in mid-air to slide smoothly across microtones and crying *huar* bends. Heavy noise gates or excessive compression obliterate delicate bow-start whispers and expressive downward *glissandi*.
- **Rear Lattice Soundbox Projection:** An Erhu projects most of its warm low-mid body ($220\text{ Hz} - 450\text{ Hz}$) out the open/latticed *back* of the resonator while bright upper harmonics radiate from the *front* skin membrane. Body IRs capture that front-plus-rear room equilibrium seamlessly.

---

## Recommended Ultrarig Signal Chain

```
[Bridge Piezo / Clip-On Condenser (DPA 4099 / Audio-Technica ATM350)]
   │
   ▼
[Sub-Rumble & Stand Thump HPF] ──► 180 Hz (Erhu) / 110 Hz (Zhonghu), 18 dB/oct
   │
   ▼
[Hexagonal Resonator Nasal Tamer] ──► Dynamic Bell (-3.5 to -5.5 dB @ 1.25–1.55 kHz, Q 2.6)
   │                                   Only dips harder when bow hits nasal formant peaks!
   ▼
[Warm Rosewood/Zitan Body Restore] ──► Broad +2.0 dB @ 320–420 Hz (replaces thin clip-on low mids)
   │
   ▼
[Rosin Scratch De-Harsher] ──► Dynamic High-Shelf / De-Ess (-3.5 dB max @ 4.2–5.8 kHz)
   │
   ▼
[Orchestral Mic Body IR Loader] ──► Neumann U47 / Coles 4038 Ribbon + KM184 Room (75–85% Wet)
   │
   ▼
[Gentle Optical Dynamics] ──► Ratio 2.0:1, Slow Attack (30–42 ms) preserves delicate bow swells
   │
   ▼
[Lush Concert Hall / Silk Plate Reverb] ──► 2.4 s - 4.0 s, Pre-delay 28 ms, Hi-Damp 4.8 kHz
```

### Clip-On Mic Placement vs. Piezo Tip
Never place an electric guitar overdrive or bright `$4\times12$` cab IR behind a clip-on Erhu pickup without rolling off `4.5 kHz+` — steel strings + python membrane turn brittle rapidly. Use **Coles 4038 Ribbon** or **Neumann U47** acoustic body IRs to replace harsh direct transducer peaks with smooth wooden depth.

---

## Parameter Specifications

| Stage / Parameter | Erhu (`D4–A4`) | Zhonghu (`G3–D4`) | Acoustic / Musical Purpose |
| :--- | :--- | :--- | :--- |
| **Input HPF** | $170\text{ Hz} - 200\text{ Hz}$ ($18\text{ dB/oct}$) | $105\text{ Hz} - 130\text{ Hz}$ ($18\text{ dB/oct}$) | Eliminates knee/lap handling thumps without touching lowest fundamental ($293\text{ Hz}$ / $196\text{ Hz}$) |
| **Membrane Nasal Dip** | $1.25\text{ kHz} - 1.55\text{ kHz}$, $-4.5\text{ dB}$, $Q=2.6$ | $920\text{ Hz} - 1.15\text{ kHz}$, $-3.8\text{ dB}$ | Smooths resonant python-skin honk while keeping human-voice expressiveness |
| **Zitan Body Warmth** | $340\text{ Hz} - 440\text{ Hz}$, $+2.0\text{ dB}$, $Q=1.0$ | $240\text{ Hz} - 310\text{ Hz}$, $+2.0\text{ dB}$ | Compensates for rear-resonator warmth missed by front-facing clip mics |
| **Dynamic Bow De-Ess** | $4.2\text{ kHz} - 6.0\text{ kHz}$, Max $-4.0\text{ dB}$ | $3.5\text{ kHz} - 5.0\text{ kHz}$, Max $-3.0\text{ dB}$ | Catches bow-hair grit on fortissimo shifts without dulling quiet passages |
| **Opto Compressor** | Ratio $2.0:1$, Atk $32\text{ ms}$, Rel $240\text{ ms}$ | Ratio $2.4:1$, Atk $28\text{ ms}$, Rel $220\text{ ms}$ | Evens inner `D4` vs. outer `A4` string volume while retaining expressive swells |
| **Body IR Mix** | $75\% - 85\%$ (U47 + Coles 4038) | $72\% - 82\%$ (U47 + KM184) | Simulates $50\text{ cm}$ front+rear studio mic blend inside a hardwood hall |
| **Noise Gate** | **OFF** | **OFF** | Never chop whisper-quiet *pianissimo* bow-starts or fading *vibrato* tails |
| **Stereo Chorus / Mod** | **OFF** (or $\pm 4\text{ cents}$ subtle) | **OFF** | Keeps traditional solo pitch pure (save detune for ambient soundtrack layering) |
| **Reverb** | Silk Hall $2.6\text{ s} - 3.8\text{ s}$, Pre-dly $28\text{ ms}$ | Warm Studio Hall $2.2\text{ s} - 3.2\text{ s}$ | Adds singing acoustic halo around crying *glissandi* |

---

## Curated Ultrarig Scenes

### 1. Beijing Conservatory Solo Recital (Natural Silk & Wood)
- **Target Use:** Classical solo repertoire (*Erquan Yingyue*, *Horse Racing*), expressive slow vibrato, and traditional folk.
- **Chain:** `180 Hz HPF` → `Dynamic Nasal Tamer @ 1.35 kHz (-4.5 dB)` → `Body Restore +2 dB @ 380 Hz` → `Coles 4038 + U47 Stereo Blend IR (82% Wet)` → `Opto Comp (2:1, 35 ms atk)` → `Grand Wooden Recital Hall (2.8 s, Pre-delay 30 ms, Hi-Damp 4.8 kHz)`.
- **Character:** Intimate, singing, tearful voice-like phrasing with zero clip-mic honk.

### 2. Cinematic Film Score & World Fusion Pad
- **Target Use:** Dramatic movie themes, contemplative ambient scores, and wide orchestral layers.
- **Chain:** `175 Hz HPF` → `Coles 4038 Ribbon IR (85% Wet)` → `Opto Leveler (2.5:1)` → `Dotted-1/8 Warm Tape Delay (390 ms, LPF 2.8 kHz, 22% Mix)` → `Lush Shimmer/Hall Reverb (4.8 s, Hi-Damp 4.2 kHz)`.
- **Character:** Enveloping, emotional solo lines that float smoothly across dark orchestral backdrops.

### 3. Live World-Rock / Folk-Metal Cut (Stage Ensemble)
- **Target Use:** High-SPL rock bands, electronic DJs, or folk-metal setups alongside drums and distorted guitars.
- **Chain:** `200 Hz HPF` → `Notch @ 1.45 kHz (-4 dB)` → `Presence Lift +2.5 dB @ 2.8 kHz` → `Close U87 + SM57 Warm Blend IR (70% Wet)` → `Fast Peak Limiter (3:1, 18 ms atk)` → `Short Studio Plate (1.3 s)`.
- **Character:** Focused, feedback-resistant projection that cuts clearly through drums and electric bass without nasal shrillness.

### 4. Driven "Cello-Synth" Post-Rock Hybrid (Overdriven Zhonghu / Erhu)
- **Target Use:** Experimental solo looping, progressive rock solos, and atmospheric distortion swells.
- **Chain:** `180 Hz HPF` → `Rosin De-Ess @ 4.8 kHz` → `Warm Smooth Tube Overdrive (Gain 32%, Tone 40%)` → `2x12 Greenback Warm IR (LPF 5.2 kHz!)` → `Stereo Ping-Pong Delay (380 ms)` → `Plate Reverb (2.2 s)`.
- **Character:** Transforms bowed string vibrato into a vocal, singing violin-synth lead.

---

## Hardware Controller & Preset Mapping

### M-VAVE Tank-G / Tank-B (Stage Acoustic & Solo Mode)
- **Slot A (Comp):** Very light optical smoothing (`COMP 20%`, `TONE 42%`) so delicate bow dynamics breathe freely.
- **Slot B (Amp/Preamp):** Bypass distortion; pick **Acoustic Flat Preamp** (`GAIN 10%`, `BASS 52%` for zitan body warmth, `MID 38%` to tame nasal membrane honk, `TREB 42%` to avoid rosin hiss).
- **Slot E (CAB / IR):** Load a warm **Ribbon / Acoustic Condenser IR** (`MIX 82%`, `LPF 8.0 kHz`).
- **Slot F (Delay/Reverb):** Warm Hall Reverb (`DECAY 68%`, `MIX 34%`) plus optional low-mix tape delay (`16%`) for solo concerts.

### M-VAVE Black Box (Recital DI & Folk-Rock Switching)
- **Noise Gate:** Keep **OFF (`0`)** on all bowed scenes so quiet bow touches and fading glissandi never stutter.
- **CAB / IR Slot:** Load `Erhu_Coles4038_U47.wav` (`LEVEL 85%`, `HPF 160 Hz`, `LPF 8.5 kHz`) for natural wood/skin balance straight to FOH.
- **Preset Pair:** Keep **Preset A** pure acoustic (`Acoustic Preamp + Hall 35%`) and **Preset B** subtle tape-echo solo boost (`+2 dB Level`, `DLY 22%`) for lyrical climaxes.
