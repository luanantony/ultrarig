# Australian Didgeridoo & Formant Drone Microphone Routing Guide

This guide outlines Ultrarig dual-microphone signal routing, circular-breathing sub-fundamental conditioning ($55\text{ Hz} - 95\text{ Hz}$), vocal-cavity formant sculpting ($850\text{ Hz} - 3.2\text{ kHz}$), plosive pop control, and electronic dub/ambient effects mappings for eucalyptus **Didgeridoos** (*Yidaki*) and multi-key **Slide Didgeridoos**.

---

## Acoustic Physics & Formant Resonance Behavior

An acoustic Didgeridoo acts as a long conical wooden pipe excited by vibrating lips while the player's tongue, throat, and vocal cords continuously modulate the internal air column:

- **Sub-Bass Drone Fundamental (`55 Hz - 110 Hz`, keys `A1–G2`):** A classic `C` or `D` eucalyptus Yidaki outputs enormous sustained low-frequency acoustic pressure straight out of the flared bottom bell (`~65 Hz–73 Hz`). Without steep sub-45 Hz protection (`HPF 45–50 Hz`) and tight bell dynamic control, circular-breathing pulses overload small club subwoofers and cause massive monitor feedback.
- **Vocal-Tract Formant Sweeps (`850 Hz - 3.2 kHz`):** Unlike fixed brass horns, the player's tongue shape sweeps narrow vowel formants (`"wa-ya-yo"`) cleanly across $900\text{ Hz}-2.8\text{ kHz}$, alongside piercing **vocalized overblows / kookaburra "toots"** that spike $+10\text{ dB}$ to $+14\text{ dB}$ suddenly above the drone floor!
- **Air Blast & Plosive *Tu-Ka* Burst (`30 Hz - 90 Hz` & `4 kHz+`):** Percussive rhythmic tongue articulation (`"ta-ka-tu"`) sends sharp wind gusts straight onto close bell microphones (`Shure SM57` / `Beta 52A`). Always pair a **physical foam/pop-screen angled 30° off the bell rim** with a **fast safety limiter** inside Ultrarig.
- **Dual-Mic Contrast (Dynamic Bell Mic + Overhead/Room Condenser):** Using a close dynamic mic (`RE20 / MD421 / SM57` at the bell edge, zero proximity boom) captures huge percussive chest punch, while blending a subtle `U47` / `KM184` room condenser adds organic wood air.

---

## Recommended Ultrarig Signal Chain

```
[Bell Dynamic Mic (RE20 / SM57 @ 30° Off-Axis) + Optional Wood Body Condenser]
   │
   ▼
[Sub-Rumble & Wind-Blast Guard] ──► Steep HPF 46 Hz (24 dB/oct) + Fast Limiter (-2 dBFS)
   │
   ▼
[Bell Cavity Resonance Notch] ──► Narrow Bell -4.0 dB @ 120–160 Hz (prevents hollow box boom)
   │
   ▼
[Toot & Formant Dynamic Limiter] ──► 2-Band / Dynamic Comp catches sudden vocal overblow spikes!
   │                                  Low Band (<220 Hz): Opto 4:1 keeps drone rock solid
   │                                  High Band (>750 Hz): Soft Limit (-4 dB max on sharp toots)
   ▼
[Optional Analog Drive / Sub-Octaver] ──► Warm 15 ips Tape OR Clean Sub-1 (-14 dB parallel)
   │
   ▼
[Rhythmic Dub / Ambient Matrix] ──► Wet HPF 240 Hz (KEEP DRONE MONO DRY!)
   │                                  ├─► BPM-Synced Dotted-1/8 Tape Delay / Slicer (Trance/Dub)
   │                                  └─► Stone Cathedral / Shimmer Hall (3.5 s, High-Only!)
   ▼
[Master Acoustic / PA Output]
```

### Critical Rule: High-Pass Your Delay & Reverb at `240 Hz+`!
Never send a `68 Hz` continuous Didgeridoo drone into a lush cathedral reverb or dotted-eighth delay unfiltered! Repeating a continuous `68 Hz` fundamental in reverb builds up chaotic bass mud within 2 seconds. Placing a **`240 Hz - 300 Hz` HPF on the Delay & Reverb return** lets sharp vocal formants, tongue rhythms, and percussive *toots* echo ethereally across the stereo field while the fundamental drone stays razor-clean in the center!

---

## Parameter Specifications

| Stage / Parameter | Traditional Acoustic Yidaki | Electronic / Psy-Dub Didgeridoo | Acoustic / Mixing Purpose |
| :--- | :--- | :--- | :--- |
| **Input HPF** | $45\text{ Hz} - 55\text{ Hz}$ ($24\text{ dB/oct}$) | $48\text{ Hz} - 58\text{ Hz}$ ($24\text{ dB/oct}$) | Removes wind-blast pops below lowest `A1/C2` fundamental |
| **Low-End Cavity Notch** | $125\text{ Hz} - 165\text{ Hz}$, $-4.0\text{ dB}$, $Q=4.8$ | $135\text{ Hz}$, $-4.5\text{ dB}$ | Stops hollow eucalyptus tube boom and stage wedge feedback |
| **Multiband Low (<220 Hz)** | Opto `3.5:1`, Atk $18\text{ ms}$, Rel $180\text{ ms}$ | VCA `5.0:1`, Atk $10\text{ ms}$ | Nails continuous circular-breathing low-end consistency |
| **Multiband Formants (>750 Hz)** | Dynamic Limit `3:1` (catches sharp toots) | `+2.5 dB` @ `1.4–2.2 kHz` + Dynamic Cap | Keeps tongue vowel sweeps crystal clear without deafening overblow spikes |
| **Warmth / Saturation** | `15 ips` Tape Light (`+1.5 dB VU`) | `Overdrive / Envelope Filter` (Optional) | Thickens dry dynamic mic edges into woody vinyl presence |
| **Cab / Body IR** | **Bypass (Real Mic)** / `RE20/U47 Acoustic` | **FRFR** or `Bass 2x15` (if distorted) | Never pass clean acoustic didgeridoo through a dark $4\times12$ guitar cab! |
| **Noise Gate** | **OFF** | **OFF** (or **BPM Slicer Gate** for trance!) | Traditional drones never stop; rhythmic gates create psy-trance pulses |
| **Delay / Reverb HPF** | **$240\text{ Hz}$ Wet HPF** (`Short Room 1.2 s`) | **$280\text{ Hz}$ Wet HPF** (`Dotted-1/8 Dub`) | Keeps echoing upper tongue formants crisp while anchoring the sub drone |

---

## Curated Ultrarig Scenes

### 1. Arnhem Land Traditional Acoustic Yidaki (Pure & Organic)
- **Target Use:** Traditional solo storytelling, expressive vocal *toots*, and natural circular-breathing percussion.
- **Chain:** `RE20 / SM57 Off-Axis` → `48 Hz HPF` → `Notch @ 140 Hz (-4 dB)` → `2-Band Leveler (Low 3.5:1 / High Dynamic Toot Catcher)` → `15 ips Tape Warmth (+1 dB VU)` → `Short Natural Wood Room (1.1 s, Wet HPF 240 Hz)`.
- **Character:** Earthy, woody, chest-rattling realism with smooth, comfortable high-frequency overblows.

### 2. Psy-Dub & Tribal Electronic Slicer (Xavier Rudd / Hilight Tribe Style)
- **Target Use:** Live dance festivals, upbeat tribal techno/dub sets alongside kick drums and modular synths.
- **Chain:** `52 Hz HPF` → `Fast Bass Comp (5:1)` → `Formant Boost +3 dB @ 1.6 kHz` → `Parallel Auto-Wah Envelope (On >600 Hz Formants Only!)` → `BPM-Synced Dotted-1/8 Tape Echo (Wet HPF 280 Hz, 32% Mix)` → `Master Limiter (-1 dBFS)`.
- **Character:** Sends animated vowel sweeps bouncing rhythmically in stereo while the low drone locks tightly to the kick.

### 3. Cinematic Horror & Subterranean Film Drone
- **Target Use:** Dark movie trailers, sci-fi soundscapes, and ominous ambient beds (`Dune` / *Mad Max* style).
- **Chain:** `45 Hz HPF` → `Parallel Sub-Octave -1 (-12 dB @ <140 Hz)` → `Warm Tube Saturation (Drive 25%)` → `Reverse/Shimmer Cathedral Reverb (5.5 s, Wet HPF 260 Hz, LPF 4.5 kHz)`.
- **Character:** Turns subtle breath modulations into titanic, vibrating sub-harmonic cinema brass.

### 4. Stoner / Folk-Metal Heavy Fuzz Didgeridoo
- **Target Use:** Experimental metal intros and heavy world-metal breakdowns alongside downtuned guitars.
- **Chain:** `Split @ 200 Hz` → *Low:* `Clean Compressed Sub (5:1)` | *High:* `ProCo RAT / Big Muff Grit` → `Bass 4x10 Cab IR (LPF 5.5 kHz)` → `Phase-Aligned Sum`.
- **Character:** Roaring distorted midrange growl layered neatly over an un-muddied fundamental drone.

---

## Hardware Controller & Preset Mapping

### M-VAVE Tank-G / Tank-B (Live Tribal Stage DI)
- **Slot A (Comp):** Moderate-high (`COMP 45–55%`, `TONE 48%`) to tame continuous breath transitions and sharp vocal *toot* spikes.
- **Slot B (Amp/Preamp):** Bypass guitar overdrive; choose **Acoustic / Bass Flat Clean Preamp** (`GAIN 12%`, `BASS 48%`, `MID 55%` to spotlight tongue formants, `TREB 46%`).
- **Slot E (CAB / IR):** **Bypass Cab IR** (if feeding a clean dynamic mic directly into PA) OR load a **Full-Range Bass/Studio Mic IR (`HPF 48 Hz`, `LPF 10 kHz`)** — never use dark guitar `4x12` IRs!
- **Slot F (Delay/Reverb):** Short Tight Room (`MIX 18%`) for traditional sets, or `Dotted-1/8` Tape Echo (`MIX 26%`, darkened tone) for tribal dub solos.

### M-VAVE Black Box (Formant & Dub Looping Rig)
- **Noise Gate:** Keep **OFF (`0`)** so continuous circular-breathing drones never chop between breath cycles.
- **Ultrarig Hybrid Mode:** Feed your microphone preamp over USB into Ultrarig's **`240 Hz` Wet-HPF Dub Matrix**, keeping your fundamental `68 Hz` wood drone mono-clean while upper vocal formants fly into stereo tape echoes.
