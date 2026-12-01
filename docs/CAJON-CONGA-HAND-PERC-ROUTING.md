# Cajón, Congas & Bongos (Dual-Mic Kick/Snare & Skin Slap) Routing Guide

This guide documents Ultrarig dual-microphone signal routing, **Cajón Rear-Port (`Kick`) + Front-Tapa (`Snare`) polarity inversion**, wooden box-boom notches ($130\text{ Hz} - 220\text{ Hz}$), sharp hand-slap transient limiting on Congas/Bongos, and hardware preset mappings for acoustic and amplified **Peruvian/Flamenco Cajóns** and **Latin Congas / Quinto / Bongos**.

---

## Acoustic Physics & Opposing-Face Phase Cancellation

Hand drums and box percussion behave very differently from acoustic guitars because sound projects from opposing surfaces (`front tapa` vs. `rear sound port`) with massive transient crest factors:

- **Flamenco / Peruvian Cajón (`Rear Port` vs. `Front Tapa`):**
  - **Rear Soundhole Port (`55 Hz - 125 Hz`):** Radiates deep Helmholtz kick-drum thump cleanly—yet placing a kick mic (`Beta 52A / D112 / Beta 91A`) *inside* or right in the port boosts boxy **`140 Hz - 220 Hz`** overhang unless notched narrowly (`-4.5 dB`).
  - **Front Striking Face (*Tapa* @ `1.8 kHz - 5.5 kHz`):** Captures crisp wire/guitar-string snare buzz and fingertip *ghost notes* via an angled condenser or dynamic (`SM57` / `KM184` @ 25 cm).
  - **Mandatory `180°` Polarity Invert on Front vs. Rear Mic!** Because pushing the front *tapa* inward sends a positive compression wave *out* the rear port while creating a negative rarefaction wave *away* from the front mic, summing un-inverted Front + Rear mics causes severe **`80–180 Hz` phase cancellation**! Flipping polarity (`180°`) on the Front mic (plus matching `0.8–1.4 ms` box-depth time offset) locks massive kick punch instantaneously!
- **Congas (`Quinto` / `Conga` / `Tumbadora`) & Bongos (`Macho` / `Hembra`):**
  - **Open Tone (`140 Hz - 380 Hz`) vs. Sharp Hand Slap (`1.6 kHz - 4.8 kHz`):** A stinging conga *slap* peaks `+10 to +14 dB` louder than warm *open tones* while radiating annoying **`450 Hz - 750 Hz` "cardboard box" honk** on close clip mics (`Beta 98 / e604 / SM57`). Pairing a **`-3.5 dB` boxy-skin dip @ `580 Hz`** with a **medium-attack FET/Opto compressor (`Atk 8–14 ms`, `3.5:1`)** keeps slaps crisp without clipping PA converters!

---

## Recommended Ultrarig Dual-Mic Percussion Chain

```
[1. Cajón Rear-Port Mic (Beta 52A / D112 / Boundary Mic) OR Tumbadora Low Mic]
   │
   ├─► Sub-Guard HPF @ 48 Hz (24 dB/oct) + Box Resonance Notch @ 145–195 Hz (-4.5 dB)
   ├─► Bleed Roll-Off: LPF @ 1.6 kHz (keeps harsh room bleed out of kick mic!)
   └─► Fast VCA/FET Punch Comp (3.5:1, Atk 14 ms, Rel 110 ms) ──► Pan Center (DRY!)
                                                                                │
[2. Cajón Front Tapa / Snare Mic (KM184 / SM57) OR Quinto/Bongo Mic]            ├──► [Master Mix]
   │                                                                            │
   ├─► POLARITY INVERT (180°) + Micro-Delay Check (0.6–1.4 ms depth align!) ────┘
   ├─► HPF @ 180 Hz (strips Rear Port sub-boom!) + Boxy Skin Dip (-3 dB @ 550 Hz)
   └─► Snare/Slap Limiter (3:1, Atk 8 ms) ──► Optional Tight Studio Room (0.8 s, Wet HPF 320 Hz!)
```

### Checking Front-to-Rear Cajón Alignment in 10 Seconds
Hit a deep center-bass *bombo* thump on the Cajón with **both mics at equal fader level**: toggle `180° Polarity` on the Front mic first (pick whichever setting hits *heavier* in the chest), then nudge the **Front Mic Micro-Delay (`0.5 ms -> 1.5 ms`)** until the low-end knock sounds tightest and deepest.

---

## Parameter Specifications

| Stage / Parameter | Cajón Rear (`Kick`) | Cajón Front (`Snare`) | Congas / Bongos (Single/Pair) | Technical Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Input HPF** | $45\text{ Hz} - 55\text{ Hz}$ ($24\text{ dB}$) | **$170\text{ Hz} - 220\text{ Hz}$** ($18\text{ dB}$) | $85\text{ Hz}$ (Tumba) / $160\text{ Hz}$ (Bongo) | Removes sub-stage rumble and isolates snare/slap transients |
| **Polarity & Time Align** | `0°` (Reference) | **`180° Inverted`** (`+0.9 ms`) | Check `0°/180°` across stereo pairs | Locks opposing front/rear waves cleanly in phase |
| **Boxy / Hollow Notch** | $145\text{ Hz} - 195\text{ Hz}$, $-4.5\text{ dB}$ | $-3\text{ dB}$ @ `480 Hz` (Boxiness) | **`-3.5 dB` @ `520–680 Hz`** | Eliminates hollow wooden-box and plastic-skin honk |
| **Snare / Slap Presence** | LPF @ `1.6 kHz` (Clean Sub!) | `+2.5 dB` @ `3.2 kHz` (Wire Sizzle) | Dynamic `-2.5 dB` @ `4.0 kHz` (Slap) | Accentuates snare wire crispness while taming sharp conga slaps |
| **Compressor Ratio / Atk** | `3.5:1`, Atk `14 ms`, Rel `110 ms` | `3.0:1`, Atk `8 ms`, Rel `90 ms` | `3.5:1`, Atk `10 ms`, Rel `120 ms` | Lets initial hand-transient hit hard while controlling peak spikes |
| **Noise Gate (Live Stage)** | Optional Soft `-48 dB` (`Atk 2 ms`) | **OFF** (Preserve ghost notes!) | **OFF** (or `-52 dB` tight drums) | Avoids chopping quiet finger rolls on the front *tapa* |
| **Saturation / Glue** | `15 ips Tape` (`+1.5 dB VU`) | `API 312 / Tape` (`Snap`) | `15 ips Tape` (`Warm Skin`) | Adds thick analog drum-bus glue without digital limiting |
| **Reverb** | **DRY** (`0%`) | Tight Wood Room ($0.7\text{ s}$, $<14\%$) | Short Club Plate ($1.0\text{ s}$, HPF $320\text{ Hz}$) | Keeps rhythmic percussion tight and punchy in live mixes |

---

## Curated Ultrarig Scenes

### 1. Acoustic Duo Coffeehouse Cajón (`Kick + Snare` Punch)
- **Target Use:** Accompanying acoustic guitars and vocals live where the Cajón acts as a full acoustic drum kit.
- **Chain:** `Rear Port Mic (50 Hz HPF, Notch 165 Hz -4.5 dB, LPF 1.5 kHz, 3.5:1)` + `Front Snare Mic (180° Inverted, +0.9 ms Align, 190 Hz HPF, +2.5 dB @ 3.2 kHz)` → `15 ips Tape Glue (+1.5 dB VU)` → `Tiny Wood Room (0.6 s on Front Mic Only)`.
- **Character:** Deep, kick-drum-like chest thump locked tightly underneath crisp wire snare sizzle and sensitive finger ghost notes.

### 2. Salsa & Timba High-Energy Congas + Bongos
- **Target Use:** Cutting cleanly through brass sections, piano *montunos*, and bass guitar in Latin ensembles.
- **Chain:** `Conga/Tumba (95 Hz HPF, Boxy Cut -4 dB @ 580 Hz, Open-Tone Lift +2 dB @ 220 Hz, Comp 3.5:1 Atk 12 ms)` + `Bongos (180 Hz HPF, Slap Smooth @ 4.0 kHz, Pan ±22%)` → `API 312 Bus Punch` → `Short Bright Plate (0.9 s, Wet HPF 350 Hz)`.
- **Character:** Singing, tuned open-skin fundamentals alongside biting *slap* cracks that never sound boxy or piercing.

### 3. Flamenco *Tablao* Cajón (*Paco de Lucía* Acoustic Set)
- **Target Use:** Authentic Spanish flamenco *bulerías* and *rumba* alongside cypress *Blanca* guitar and *palmas*.
- **Chain:** `Rear (55 Hz HPF, Notch 175 Hz)` + `Front (180° Inv, 220 Hz HPF, +2 dB @ 4.2 kHz)` → `Opto Leveler (2.5:1, Slow Atk 18 ms)` → `Dry Andalusian Wood Room (0.9 s)`.
- **Character:** Dry, organic, wooden snap with zero over-compressed synthetic drum processing.

### 4. Dub / Lo-Fi Beatmaker Electronic Cajón
- **Target Use:** Experimental solo looping, chillhop, and electronic grooves using an acoustic Cajón as a drum synthesizer.
- **Chain:** `Rear Sub (Heavy 5:1 Comp + Subtle Sub-Octave -14 dB @ <100 Hz)` | `Front Snare (Aux Send -> Band-Pass Filter 1–4 kHz -> Synced Dotted-1/8 Tape Delay, 26% Mix)`.
- **Character:** Huge sub-808 low-end thump paired with hypnotic dub-echoed snare cracks.

---

## Hardware Controller & Preset Mapping

### M-VAVE Tank-G / Tank-B (Single-Mic Acoustic Cajón / Conga DI)
- **Slot A (Comp):** Set `COMP` moderate (`32–40%`, `TONE 48%`) to catch sudden slap spikes while keeping quiet finger rolls audible.
- **Slot B (Amp/Preamp):** Bypass guitar overdrive; choose **Acoustic / Bass Flat Clean Preamp** (`GAIN 10%`, `BASS 52%`, `MID 38%` to scoop out `550 Hz` boxy wood/skin resonance!, `TREB 54%` for snare crispness).
- **Slot E (CAB / IR):** **Bypass Guitar Cab IR** completely (or load a transparent `Studio_Mic_Room.wav` IR, `HPF 55 Hz`, `LPF 10 kHz`).
- **Slot F (Delay/Reverb):** Tiny Tight Room (`DECAY 30%`, `MIX 14%`) so percussion transients hit right in front of the mix.

### M-VAVE Black Box (Cajón Polarity & USB Studio Mixing)
- **Noise Gate:** Keep **OFF (`0`)** on Front *Tapa* / Bongo presets so delicate fingertip ghost notes aren't gated out.
- **Ultrarig Dual-Mic Mode:** Route your Rear and Front mics through Ultrarig's **`180° Polarity Invert + 0.9 ms Alignment`** bus for instant studio-grade kick-and-snare separation on stage.
