# Uilleann Pipes & Scottish Highland Bagpipes Dual-Bus Routing Guide

This guide documents Ultrarig multi-microphone signal routing, double-reed *chanter* nasal-harmonic control ($1.1\text{ kHz} - 3.6\text{ kHz}$), continuous *bass/tenor drone* & *regulator* separation ($65\text{ Hz} - 220\text{ Hz}$), high-SPL dynamic leveling, and hardware preset mappings for bellows-blown **Irish Uilleann Pipes** and **Great Highland Bagpipes**.

---

## Acoustic Physics & Multi-Pipe Voice Separation

Whether playing sweet, two-octave indoor **Uilleann Pipes** (`D` concert set with chanter, 3 drones, and keyed wrist-chord regulators) or roaring **Great Highland Bagpipes** (`Bb` ~`108–112 dB SPL` outdoors), single-microphone captures fight two competing physics:

- **High-SPL Chanter Reed Formant (`1.1 kHz - 3.6 kHz`):** Double-cane reeds produce intense sawtooth-rich harmonic spikes in the presence region (`1.6 kHz - 3.2 kHz`). Close clip-on condensers (`DPA 4099` / `Shure Beta 98` / `Sennheiser e608` aimed 15–20 cm off the chanter) easily suffer capsule distortion unless padded (`-10 dB` or `-15 dB` mic pad) and smoothed via **dynamic midrange EQ (`-3.5 dB` max @ `1.9–2.8 kHz`)** + **warm ribbon/condenser smoothing**.
- **Continuous Drones (`D2 = 73.4 Hz`, `D3 = 146.8 Hz`, `A3 = 220 Hz`) & Regulators:** Unlike notes on the chanter that jump across rapid *cran* ornaments, the drones hum relentlessly at steady volume. Summing drones + chanter through a single compressor makes the drones **pump up and down ("ducking") every time the chanter plays high loud notes**!
- **Independent Dual-Bus Separation (`Chanter` vs. `Drones/Regulators`):** Routing a dedicated **Chanter mic** (`HPF 220 Hz`) separately from a **Drone/Regulator mic (`HPF 62 Hz, LPF 1.8 kHz`)** inside Ultrarig lets you compress and reverb the chanter cleanly while keeping the drones rock-steady and dry in the center!
- **Zero-Gate & Zero-Chorus Mandate:** Never engage a noise gate (drones and *popping* staccato chanter bottom-D notes break abruptly) and keep **chorus/detune OFF** on traditional tunes so pure *just-intonation* fifth drones stay locked cleanly with the chanter.

---

## Recommended Ultrarig Dual-Bus Pipe Chain

```
[1. Chanter Mic (Close Dynamic/Condenser w/ -10 dB Pad, 20 cm from Chanter)]
   │
   ├─► HPF 220 Hz (keeps drone bleed out!) + Dynamic Reed Smooth @ 1.9–2.8 kHz (-3.5 dB max)
   ├─► Ribbon/Tube Warmth (Coles 4038 IR or 15 ips Tape +1.5 dB VU rounds harsh cane buzz)
   └─► Gentle Opto Comp (2.2:1, Atk 20 ms) ──► Concert Hall / Stone Abbey (2.2 s, Wet HPF 260 Hz)
                                                                                  │
[2. Drone + Regulator Mic (Warm Cardioid/Dynamic near Drone Bells)]               ├──► [Master Mix]
   │                                                                              │
   ├─► HPF 62 Hz (Highland Bb: 90 Hz) + Box Boom Notch @ 145 Hz (-3 dB) ──────────┘
   ├─► High-Roll LPF @ 1.8 kHz (keeps chanter squeal out of drone mic!)
   └─► Opto Drone Stabilizer (3.5:1, Slow Atk 35 ms) ──► Center Mono, Mostly DRY (<10% Hall!)
```

### Single-Mic Live Fallback (`250 Hz` Crossover Split)
If your Uilleann set or Highland pipes only have **one** overhead/clip condenser on stage, insert a **2-Band Crossover Split at `260 Hz`** inside Ultrarig: treat `<260 Hz` as your steady **Drone Anchor** (compress `3.5:1`, **bypass reverb**) and `>260 Hz` as your **Chanter Voice** (dynamic `2.4 kHz` reed smooth + `2.2 s` Stone Hall reverb)!

---

## Parameter Specifications

| Stage / Parameter | Uilleann Pipes (`Chanter` / `Drones`) | Highland Bagpipes (`High-SPL`) | Acoustic / Mixing Purpose |
| :--- | :--- | :--- | :--- |
| **Input Pad / Headroom** | `-10 dB` Mic Pad (Close Mics) | **`-15 dB` to `-20 dB` Pad** | Prevents cane-reed SPL peaks from clipping mic capsules & preamps |
| **Chanter HPF** | $210\text{ Hz} - 250\text{ Hz}$ ($18\text{ dB/oct}$) | $320\text{ Hz} - 380\text{ Hz}$ ($18\text{ dB}$) | Isolates chanter melody cleanly away from drone bass bleed |
| **Drone HPF & LPF** | `HPF 62 Hz` / `LPF 1.8 kHz` | `HPF 90 Hz` / `LPF 1.6 kHz` | Locks low `D2` drone weight while blocking chanter shrillness |
| **Reed Nasal Tamer** | Dynamic `-3.5 dB` @ `2.1–2.8 kHz` | Dynamic `-5.0 dB` @ `1.8–2.6 kHz` | Smooths piercing double-reed peaks on high octave notes |
| **Warmth & Tape Rounding** | `15 ips Tape` (`+1.5 dB VU`) | `Coles 4038` / `15 ips Tape` (`LPF 6.8 kHz`) | Replaces dry close-mic cane buzz with woody studio air |
| **Opto Dynamics** | Chanter `2.2:1` / Drones `3.5:1` | Chanter `3.0:1` / Drones `4.0:1` | Keeps drones un-pumped and evens loud high-A vs. low-D chanter notes |
| **Noise Gate** | **OFF** | **OFF** | Prevents choppy drone cutoffs and broken chanter *popped* low-D notes |
| **Modulation** | **OFF** (Zero Pitch Chorus!) | **OFF** | Preserves pure just-intonation fifth lock between drones & chanter |
| **Reverb** | Stone Abbey / Timber Hall ($2.2\text{ s}$) | Open Highland Glen / Cathedral ($2.8\text{ s}$) | High-pass reverb at $260\text{ Hz}$ so continuous drones never muddy |

---

## Curated Ultrarig Scenes

### 1. Dublin Concert Uilleann Solo (Full Set + Regulators)
- **Target Use:** Traditional Irish airs (*The Coolin*), lively jigs/reels, and expressive rhythmic *regulator* chord accompaniment.
- **Chain:** `Chanter (220 Hz HPF, Dynamic -3 dB @ 2.3 kHz, Coles 4038 Warmth)` + `Drones/Regulators (62 Hz HPF, LPF 1.8 kHz, Opto 3.5:1)` → `Warm Timber Hall (2.2 s, Pre-delay 26 ms, Wet HPF 260 Hz)`.
- **Character:** Rich, warm boxwood-and-ebony intimacy with singing reed expression and rock-solid drone balance.

### 2. Celtic Punk / Folk-Metal Stage Cut (Highland Pipes vs. Marshall Stacks)
- **Target Use:** High-energy live bands (*Dropkick Murphys*, *Nightwish*, *Korpiklaani*) competing with loud drums and distorted guitars.
- **Chain:** `Highland Chanter (-20 dB Pad, 340 Hz HPF, Dynamic -4.5 dB @ 2.1 kHz, Presence +2 dB @ 1.4 kHz)` + `Drones (Muted or -10 dB Tight 95 Hz HPF)` → `15 ips Tape Saturation (+2 dB VU)` → `Short Plate (1.1 s, Wet HPF 320 Hz)`.
- **Character:** Focused, ear-safe midrange punch that cuts straight through walls of guitar without screeching at `3 kHz`.

### 3. Braveheart / Cinematic Highland Glen Score
- **Target Use:** Sweeping orchestral film cues, slow emotional *piobaireachd* themes, and wide ambient layers.
- **Chain:** `Uilleann / Highland Chanter (Coles 4038 + U47 Stereo Room Blend)` + `Warm Drones (-4 dB)` → `Dotted-1/8 Dark Tape Delay (390 ms, LPF 2.4 kHz, 16% Mix)` → `Lush Stone Cathedral Hall (4.2 s, Wet HPF 280 Hz)`.
- **Character:** Grand, misty acoustic scale surrounding crystalline double-reed melodies.

### 4. Driven Electro-Celtic Bagpipe Solo (`Chanter Synth-Lead`)
- **Target Use:** Experimental Celtic rock/electronic fusion running *only* the isolated **Chanter** mic through warm overdrive.
- **Chain:** `Chanter Only (Drones Muted, 280 Hz HPF)` → `Dynamic Reed Smooth` → `Warm Tube Overdrive (Gain 32%)` → `2x12 Greenback IR (LPF 5.6 kHz!)` → `Stereo Ping-Pong Delay (360 ms)`.
- **Character:** Turns fast *grace-note* ornaments into a screaming violin-meets-guitar solo lead!

---

## Hardware Controller & Preset Mapping

### M-VAVE Tank-G / Tank-B (Live Acoustic Pipe Conditioning)
- **Gain Staging Alert:** Because bagpipes (especially Highland pipes) output massive SPL, keep your mic preamp trim conservative and set Tank-G `AMP/PREAMP` gain to **`0–8%`** (flat Acoustic Preamp).
- **Slot A (Comp):** Gentle optical leveling (`COMP 24%`, `TONE 40%` rolled warm to tame bright double-reed buzz).
- **Slot B (Amp/Preamp):** Acoustic Flat Preamp (`BASS 46%`, `MID 38%` to pull nasal `1.8–2.5 kHz` honk back, `TREB 42%`).
- **Slot E (CAB / IR):** Load a warm **Ribbon (`Coles 4038`) / Acoustic Wood Room IR (`LPF 7.2 kHz`)** if using close piezo/clip capsules (or **Bypass IR** when using pro studio mics cleanly).
- **Slot F (Delay/Reverb):** Warm Wood Hall (`DECAY 60%`, `MIX 28%`).

### M-VAVE Black Box (Celtic Ensemble & Direct FOH Setup)
- **Noise Gate:** Keep **OFF (`0`)** so continuous drones and crisp bottom-D *popping* notes never chop abruptly.
- **Ultrarig Hybrid Mode:** Send clean padded mic input over USB into **Ultrarig's `260 Hz` Drone/Chanter Split** to achieve studio-grade drone stability + stone-hall chanter ambience live.
