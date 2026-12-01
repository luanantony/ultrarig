# Hindustani Tabla (*Bayan* Bass + *Dayan* Treble) Dual-Mic Routing Guide

This guide outlines Ultrarig dual-microphone signal routing, *Bayan* sub-bass glissando (*meend*) containment ($55\text{ Hz} - 150\text{ Hz}$), *Dayan* harmonic rim-ring (*na / tin*) clarity ($450\text{ Hz} - 2.8\text{ kHz}$), phase-coherent crosstalk management, and hardware preset mappings for **Indian Classical & World-Fusion Tabla** pairs (*Zakir Hussain*, *Trilok Gurtu* style).

---

## Acoustic Physics & Paired-Drum Crosstalk

A Tabla pair consists of two contrasting hand drums positioned side-by-side (`10–20 cm` apart), meaning each drum's microphone always picks up substantial **crosstalk** from the neighbor unless isolated via directional positioning and complementary band-limiting:

- **Bayan (Left-Hand Metal/Clay Bass Kettle, `55 Hz - 380 Hz`):** Struck with the fingertips and modulated continuously by pressing the heel of the palm across the black *syahi* iron-paste circle—bending fundamental bass notes dramatically upward (`60 Hz -> 165 Hz`). Close cardioid/kick mics (`D112` / `MD421` / `Beta 52A` / `SM57`) capture massive sub-boom and wrist-heel friction thuds (`<45 Hz`) alongside harsh upper-mid *Dayan* bleed unless rolled off above **`1.8 kHz - 2.6 kHz`**.
- **Dayan (Right-Hand Wooden Sheesham Treble Drum, `240 Hz - 4.5 kHz`):** Tuned strictly to the raga's tonic (`Sa` — typically `C#3` to `E3`, `~277–330 Hz`) with pure bell-like overtones (`na`, `tin`, `tun`) singing at `1x`, `2x`, and `3x` harmonic ratios (`550 Hz – 2.2 kHz`). High-passing the `Dayan` mic cleanly at **`175–210 Hz`** strips out booming *Bayan* crosstalk without touching `Dayan` tonic pitch!
- **Sharp Rim Slap & *Syahi* Skin Transient (`3.2 kHz - 6.0 kHz`):** Percussive `ke` / `te` finger-slaps produce lightning-fast `1–3 ms` spikes `10 dB` hotter than sustained `tin` rings. Slow-to-medium attack compression (`Atk 14–22 ms`) lets hand-slap speed pop cleanly while lifting sustained *Dayan* pitch tails.
- **Zero-Gate Decay & Complementary Panning:** Heavy noise gates chop off delicate resonant *tin* decays and subtle *Bayan* sweeps. Keep panning subtle (**`Bayan` Center or `-12%`** / **`Dayan` `+12% to +20%`**) with careful polarity checking so overlapping frequencies sum thick rather than hollow!

---

## Recommended Ultrarig Dual-Bus Tabla Chain

```
[1. Bayan Mic (MD421 / SM57 / Beta 57 @ 45° Off-Center)]
   │
   ├─► Sub-Thump HPF @ 48 Hz (24 dB/oct) + Hollow Kettle Notch @ 125–155 Hz (-3.5 dB)
   ├─► Bleed Control: LPF @ 2.2 kHz (strips sharp Dayan bleed cleanly!)
   └─► Opto/VCA Bass Leveler (3.0:1, Atk 18 ms, Rel 140 ms) ──► Pan Center / -10% (DRY Reverb!)
                                                                                  │
[2. Dayan Mic (KM184 / DPA 4099 / SM57 Aimed Across Chanti Rim)]                  ├──► [Master Mix]
   │                                                                              │
   ├─► Bleed & Thump Guard: HPF @ 185 Hz (18 dB/oct keeps Bayan sub out!) ────────┘
   ├─► Syahi Nasal Dip (-2.5 dB @ 1.35 kHz) + Slap Smooth (-3 dB Dynamic @ 4.2 kHz)
   ├─► Gentle Opto Leveler (2.2:1, Atk 20 ms) ──► Pan +15%
   └─► Warm Wood Hall / Plate Reverb (1.4 s - 2.2 s, Wet HPF 280 Hz)
```

### Polarity & Phase Check Between *Bayan* and *Dayan* Mics
Because the `Dayan` and `Bayan` sit right next to each other (`~25 cm` capsule-to-capsule), inspect **polarity (`0° / 180°`)** on the `Dayan` mic while playing *Bayan* bass strokes (`ge` / `dha`)—pick whichever polarity delivers fuller `180–350 Hz` joint punch when both faders are up!

---

## Parameter Specifications

| Stage / Parameter | *Bayan* (Left Bass Drum) | *Dayan* (Right Tuned Drum) | Acoustic / Mixing Purpose |
| :--- | :--- | :--- | :--- |
| **Input HPF** | $46\text{ Hz} - 55\text{ Hz}$ ($24\text{ dB/oct}$) | **$175\text{ Hz} - 220\text{ Hz}$** ($18\text{ dB/oct}$) | Protects PA subs on `Bayan` and removes `Bayan` bleed from `Dayan` |
| **Kettle / Rim Notch** | $120\text{ Hz} - 155\text{ Hz}$, $-3.5\text{ dB}$, $Q=4.5$ | $1.25\text{ kHz} - 1.5\text{ kHz}$, $-2.5\text{ dB}$ | Controls brass-kettle room boom and harsh close-mic rim honk |
| **Bleed LPF / Click Control** | **LPF @ `2.0–2.6 kHz`** ($12\text{ dB/oct}$) | Dynamic `-3 dB` @ `4.2 kHz` | Prevents `Dayan` bleed in `Bayan` mic and smooths finger *ke/te* snaps |
| **Harmonic Body Boost** | $+2.0\text{ dB}$ @ $75\text{ Hz} - 90\text{ Hz}$ | $+2.0\text{ dB}$ @ $550\text{ Hz} - 900\text{ Hz}$ | Emphasizes singing *meend* bass sweeps and `Dayan` *tin* pitch clarity |
| **Compressor** | VCA/Opto `3.0:1`, Atk $18\text{ ms}$, Rel $140\text{ ms}$ | Opto `2.2:1`, Atk $20\text{ ms}$, Rel $160\text{ ms}$ | Preserves finger transient snap while evening rapid *rela* rolls |
| **Studio Saturation (Optional)** | `15 ips Tape` (`+1.5 dB VU`) | `Neve 1073` / `15 ips Tape` | Adds organic skin-head warmth and tames close-mic transients |
| **Stereo Panning** | Center (or $-10\%$) | $+12\%$ to $+20\%$ | Natural acoustic audience perspective without phase weirdness |
| **Noise Gate** | **OFF** | **OFF** | Never chop delicate *tin* sustain rings or *Bayan* pitch tails |
| **Reverb** | **DRY** (or $<6\%$ Room) | Studio Wood Room / Plate ($1.4\text{ s}$) | Keeps sub-bass sweeps tight while giving `Dayan` singing depth |

---

## Curated Ultrarig Scenes

### 1. Hindustani Classical Recital (Natural Concert Balance)
- **Target Use:** Traditional *teentaal* solos, rapid *kaida* variations, and accompanying sitar, sarod, or bansuri flute.
- **Chain:** `Bayan (50 Hz HPF, LPF 2.2 kHz, 3:1 Comp)` + `Dayan (190 Hz HPF, Syahi Smooth @ 4.2 kHz, 2.2:1 Opto)` → `15 ips Tape Glue (+1 dB VU)` → `Wooden Chamber Hall (1.6 s, Pre-delay 24 ms, Wet HPF 280 Hz)`.
- **Character:** Intimate, singing tuned skin resonance paired with warm, chesty *Bayan* glides.

### 2. Shakti / World-Fusion Live Ensemble (`Zakir Hussain` Cut)
- **Target Use:** High-energy Indo-jazz fusion alongside electric guitar, bass guitar, and violin/mandolin.
- **Chain:** `Bayan (60 Hz HPF, Notch 135 Hz -4 dB, Punch +2.5 dB @ 85 Hz)` + `Dayan (210 Hz HPF, Presence +2.5 dB @ 1.4 kHz)` → `Fast Bus Glue (2.5:1)` → `Short Club Plate (1.0 s, Wet HPF 320 Hz)`.
- **Character:** Hyper-articulate finger rolls that slice clearly above bass guitar and electric solos without losing low-end weight.

### 3. Tabla Dub & Electronic Breakbeat (`State of Bengal` / Asian Underground)
- **Target Use:** Modern downtempo, electronic ambient, and live looping grooves alongside synth sub-bass.
- **Chain:** `Bayan (Tight 65 Hz HPF, 4:1 Punch)` + `Dayan (220 Hz HPF)` → `Dayan Aux Send to Dotted-1/8 Ping-Pong Tape Delay (360 ms, LPF 3.2 kHz, 24% Mix)` → `Dark Spring Tank (1.5 s)`.
- **Character:** Crisp *na/tin* rim strokes bouncing ethereally in stereo while the *Bayan* stays mono-locked on the downbeat.

### 4. Single-Overhead Condenser Fallback (`250 Hz` Split)
- **Target Use:** Portable rehearsals or small clubs using just **one** shared `KM184` / `SM57` centered `30 cm` above the pair.
- **Chain:** `52 Hz HPF` → `250 Hz Crossover Split` (*Low `<250 Hz`*: `3.2:1 Comp, Dry Reverb` | *High `>250 Hz`*: `2:1 Opto + 1.5 s Wood Room`).
- **Character:** Prevents booming *Bayan* sweeps from triggering reverb fog over fast right-hand solos.

---

## Hardware Controller & Preset Mapping

### M-VAVE Tank-G / Tank-B (Single-Mix Percussion Conditioning)
- **Slot A (Comp):** Moderate-light optical leveling (`COMP 26–32%`, `TONE 46%`) so sharp *ke* slaps don't clip while *tin* rings stay present.
- **Slot B (Amp/Preamp):** Bypass amp distortion; pick **Acoustic Flat Preamp** (`GAIN 8%`, `BASS 46%`, `MID 52%`, `TREB 46%`).
- **Slot E (CAB / IR):** **Bypass Electric Cab IR** (or load a neutral `Neumann_U47_Room.wav` acoustic mic IR, `HPF 55 Hz`, `LPF 10 kHz`).
- **Slot F (Delay/Reverb):** Short Wooden Room (`DECAY 42%`, `MIX 20%`) with Delay OFF for clear classical percussion timing.

### M-VAVE Black Box (Dual-Mic USB Crossover Mode)
- **Noise Gate:** Keep **OFF (`0`)** so natural tuned *Dayan* decays never stutter out between fast phrases.
- **Ultrarig Hybrid Mode:** Feed a summed clean preamp over USB into **Ultrarig's `250 Hz` Crossover Split** to separate dry *Bayan* bass sweeps cleanly from spacious *Dayan* hall tails live!
