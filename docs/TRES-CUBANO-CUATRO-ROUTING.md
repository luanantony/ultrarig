# Tres Cubano & Cuatro (Venezuelan / Puerto Rican) Electroacoustic Routing Guide

This guide outlines Ultrarig signal-chain routing, octave-course chime preservation, rapid percussive *rasgueo / frenao* transient control, small-body cavity anti-feedback filtering, and hardware preset mappings for **Cuban Tres** (3 steel double-courses), **Venezuelan Cuatro** (4 nylon re-entrant strings), and **10-string Puerto Rican Cuatro**.

---

## Acoustic Physics & Course-Voicing Signatures

Latin American small-bodied chordophones sit right in the bustling percussion-and-horn midrange of salsa, *son cubano*, and *joropo* ensembles, creating unique electroacoustic requirements:

- **Cuban Tres (3 Paired Steel Courses `G4/G3 – C4/C4 – E4/E3`):** Unlike a nylon guitar, the *Tres* pairs unison `C4` middle strings with octave-split outer steel courses (`G` and `E`) plucked sharply with a stiff pick near the floating bridge. Direct undersaddle piezos exaggerate piercing `2.8 kHz - 5.2 kHz` metallic zing unless smoothed dynamically and routed through warm studio condenser/ribbon body IRs.
- **Venezuelan Cuatro (`A3–D4–F#4–B3` Re-Entrant Nylon *Cambur Pintón*):** Uses four single nylon strings in re-entrant tuning played with explosive right-hand *rasgueo* strums and choked *frenao* ("brake" palm-slap) hits. Those wrist-slaps inject sudden **`140 Hz - 240 Hz` box thuds** alongside crisp **`3.2 kHz - 4.8 kHz` fingernail brush** bursts.
- **Puerto Rican Cuatro (`B3–E4–A4–D5–G5` 5 Double Steel Courses):** Features a keyhole *violín* waist carved from solid tropical wood (`jagüey` / spruce) producing bright mandolin-like brilliance (`1.5 kHz - 4.5 kHz`) that shines above brass and congas when properly notched at `210–270 Hz`.
- **Small Soundbox Cavity Feedback ($185\text{ Hz} - 280\text{ Hz}$):** Shallow bodies concentrate internal air resonance higher up than dreadnought guitars; leaving `220–260 Hz` untamed turns crisp *tumbao* guajeos into boxy mud on live stage wedges.

---

## Recommended Ultrarig Signal Chain

```
[Undersaddle Piezo / Soundhole Magnetic (Tres) OR Internal Mic + Soundboard Blend]
   │
   ▼
[Sub-Rumble HPF & Small-Box Notch] ──► HPF 125 Hz (18 dB/oct) + Narrow Notch @ 210–265 Hz (-4 dB)
   │
   ▼
[Rasgueo / Plectrum Dynamic Tamer] ──► Fast Soft Limiter (3:1, Atk 6 ms) catches Frenao slaps
   │                                   + Dynamic De-Click @ 3.4–5.0 kHz (-3.5 dB max)
   ▼
[Piezo Nasal Dip & Cedar Body Warmth] ──► Bell -3.0 dB @ 1.15 kHz + +1.5 dB @ 420 Hz
   │
   ▼
[Latin Acoustic Body Mic IR Loader] ──► Neumann KM184 + U47 / Coles 4038 Blend (75–85% Wet)
   │
   ▼
[Tight Rhythmic Opto Leveler] ──► Ratio 2.4:1, Attack 18–26 ms preserves snappy montuno groove
   │
   ▼
[Short Warm Studio Plate / Wood Room] ──► 1.1 s - 1.8 s, Wet HPF 240 Hz (keeps syncopation dry!)
```

### Reverb Restraint Rule for *Montunos* & *Joropo*
Syncopated *Tres* montunos and 3/4-6/8 *Cuatro* strums depend on crisp rhythmic gaps between notes. Keep reverb decay short (**`1.0 s - 1.6 s`**), pre-delay snappy (**`18–25 ms`**), and roll off wet returns below `240 Hz` so percussive chops never blur into wash!

---

## Parameter Specifications

| Stage / Parameter | Cuban Tres (Steel Pairs) | Venezuelan Cuatro (Nylon) | Puerto Rican 10-Str Cuatro | Technical Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Input HPF** | $125\text{ Hz} - 145\text{ Hz}$ ($18\text{ dB}$) | $105\text{ Hz} - 125\text{ Hz}$ ($18\text{ dB}$) | $135\text{ Hz} - 160\text{ Hz}$ ($18\text{ dB}$) | Clears bass/conga/bongo sub zone and stops *frenao* palm thumps |
| **Small-Box Cavity Notch** | $215\text{ Hz} - 265\text{ Hz}$, $-4.0\text{ dB}$ | $190\text{ Hz} - 235\text{ Hz}$, $-4.5\text{ dB}$ | $230\text{ Hz} - 280\text{ Hz}$, $-3.8\text{ dB}$ | Tames shallow cedar/spruce cavity boom on live monitors |
| **Piezo Quack Dip** | $1.15\text{ kHz}$, $-3.2\text{ dB}$, $Q=2.6$ | $980\text{ Hz} - 1.2\text{ kHz}$, $-3.0\text{ dB}$ | $1.3\text{ kHz}$, $-3.0\text{ dB}$ | Eliminates rigid bridge-piezo nasality on steel & nylon courses |
| **Rasgueo / Pick De-Harsh** | Dynamic Cut @ $3.8\text{ kHz}$ ($-3.5\text{ dB}$) | Dynamic Cut @ $3.4\text{ kHz}$ ($-3.0\text{ dB}$) | Dynamic Cut @ $4.4\text{ kHz}$ ($-3.5\text{ dB}$) | Smooths stiff plectrum & acrylic-nail scrape peaks without dulling air |
| **Wood Body Warmth** | $+1.8\text{ dB}$ @ $420\text{ Hz}$ | $+2.0\text{ dB}$ @ $360\text{ Hz}$ | $+1.5\text{ dB}$ @ $480\text{ Hz}$ | Restores warm mahogany/cedar body behind bright treble chimes |
| **Studio Mic IR Mix** | `KM184 + Coles 4038` ($78\%$) | `U47 + KM184` ($82\%$) | `KM184 + U87` ($75\%$) | Replaces direct transducer flatness with studio room air |
| **Compressor** | Opto $2.5:1$, Atk $16\text{ ms}$ | FET/Opto $2.8:1$, Atk $12\text{ ms}$ | Opto $2.2:1$, Atk $20\text{ ms}$ | Catches *frenao* slaps cleanly while keeping *guajeo* picking punchy |
| **Noise Gate** | **OFF** | **OFF** | **OFF** | Preserves natural open-octave decay and subtle finger slides |
| **Reverb** | Tight Wood Room ($1.2\text{ s}$) | Warm Club Plate ($1.4\text{ s}$) | Concert Plate ($1.6\text{ s}$) | Adds subtle 3D warmth without smearing fast Latin rhythms |

---

## Curated Ultrarig Scenes

### 1. Buena Vista Social Club *Son Cubano* Tres (`Montuno` Cut)
- **Target Use:** Classic *guajeo* riffs (`Chan Chan`, *son* ensembles) cutting cleanly over upright *baby bass*, bongo, and trumpet.
- **Chain:** `135 Hz HPF` → `Notch @ 235 Hz (-4 dB)` → `Piezo Dip @ 1.15 kHz` → `Dynamic Pick Smooth @ 3.8 kHz` → `Coles 4038 + KM184 Stereo IR (78% Wet)` → `Opto Comp (2.5:1, 18 ms atk)` → `Short Wooden Studio Room (1.1 s, Wet HPF 240 Hz)`.
- **Character:** Dry, woody, vintage Havana punch with sparkling doubled-octave *Tres* chime.

### 2. Llanero Joropo Venezuelan Cuatro (*Rasgueo & Frenao*)
- **Target Use:** Explosive 3/4–6/8 Venezuelan *joropo* strumming alongside harp (*arpa llanera*) and maracas.
- **Chain:** `115 Hz HPF` → `Notch @ 210 Hz (-4.5 dB)` → `Fast Opto/FET Catcher (2.8:1, Atk 10 ms)` → `Dynamic Nail-Brush Trim @ 3.4 kHz` → `Neumann U47 + KM184 IR (82% Wet)` → `Warm Club Plate (1.4 s)`.
- **Character:** Snappy percussive wrist-chokes that punch aggressively without low-mid boom or harsh piezo snap.

### 3. San Juan Salsa & Jíbaro Puerto Rican Cuatro
- **Target Use:** Virtuosic 10-string *jíbaro* solos and sizzling salsa band breaks over timbales and brass sections.
- **Chain:** `145 Hz HPF` → `Presence Lift +2.0 dB @ 2.2 kHz` → `KM184 + U87 Tight Blend IR (74% Wet)` → `15 ips Tape Warmth (+1.5 dB VU)` → `Short Bright Plate (1.3 s)`.
- **Character:** Singing mandolin-meets-guitar brilliance that slices straight through dense percussion mixes.

### 4. Afro-Cuban Electric Tres / Jazz-Latin Fusion
- **Target Use:** Magnetic-pickup *Tres* run through vintage tube warmth (*Marc Ribot / Arsenio Rodríguez* modern hybrid).
- **Chain:** `Soundhole Mag Pickup` → `Fender Deluxe / Tweed Clean-Edge (Gain 38%)` → `1x12 Jensen P12Q IR (LPF 6.8 kHz)` → `Tube Bias Tremolo (Subtle 28%, 4.2 Hz)` → `Vintage Spring Tank (1.6 s)`.
- **Character:** Gritty, hypnotic analog tube character ideal for Latin-rock and experimental grooves.

---

## Hardware Controller & Preset Mapping

### M-VAVE Tank-G / Tank-B (Stage Latin Acoustic Rig)
- **Slot A (Comp):** Moderate optical leveling (`COMP 28%`, `TONE 46%`) — keeps *frenao* strums punchy without clipping PA inputs.
- **Slot B (Amp/Preamp):** Bypass heavy distortion on acoustic sets; pick **Acoustic Flat Preamp** (`GAIN 10%`, `BASS 40%` to curb small-box boom, `MID 45%` to tame piezo honk, `TREB 48%`).
- **Slot E (CAB / IR):** Load a warm **Acoustic KM184/U47 Body IR** (`MIX 80%`, `LPF 9.0 kHz`).
- **Slot F (Delay/Reverb):** Short Room/Plate Reverb (`DECAY 42%`, `MIX 22%`) with Delay **OFF** so fast syncopated *tumbaos* remain razor tight.

### M-VAVE Black Box (Acoustic Son & Electric-Tres Switching)
- **Noise Gate:** Keep **OFF (`0`)** on acoustic presets so natural octave-course ringouts never cut off mid-bar.
- **Preset Pair:** Save **Preset A** (`Acoustic Preamp + KM184 IR + Short Room 22%`) for traditional sets, and **Preset B** (`Tweed Edge Amp + 1x12 Jensen IR + Spring Reverb`) for gritty Afro-Cuban electric *Tres* solos.
