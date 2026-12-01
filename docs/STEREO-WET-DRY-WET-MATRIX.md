# Stereo Wet/Dry/Wet (3-Way Matrix) Routing Guide

This guide documents Ultrarig **Wet/Dry/Wet (`W/D/W`)** three-bus routing architecture, true stereo modulation/delay separation, mono-compatibility safeguarding, and hardware preset mappings inspired by classic Bob Bradshaw / 80s LA studio rack rigs (*Steve Lukather*, *Michael Landau*, *Eddie Van Halen 1991* rigs).

---

## Why Wet/Dry/Wet Outperforms Inline Stereo Chains

In a traditional inline stereo rig (`Amp -> Chorus -> Delay -> Reverb`), every modulation sweep, delay tap, and reverb reflection alters the core dry guitar signal — narrowing pick punch and causing phase cancellation when a club PA folds stereo channels into mono:

- **Dedicated Center Dry Core (`100% Dry`):** The center bus carries *only* your raw guitar → preamp → power amp → primary cab IR (`SM57 + R121`), with **zero** chorus, pitch, delay, or reverb mixed in. Every pick transient hits dead center with uncompressed dynamic slam.
- **Pure `100% Wet` Left & Right Effect Wings:** Two parallel side channels tap a post-amp/post-cab send (usually pre-cab tap or post-cab tap depending on clean vs. high-gain voicing) through `100% Wet` stereo detune, ping-pong/dual-time delays, and lush halls panned hard **Left (`-100%`)** and **Right (`+100%`)**.
- **Haas / Dual-Pitch Stereo Illusion Without Phase Muddiness:** Shifting Left up `+7 to +9 cents` and Right down `-7 to -9 cents` (plus a slight `6 ms / 14 ms` Haas spread on delays) creates massive panoramic width around an uncolored central guitar core.
- **High-Pass & Low-Pass Conditioning on Wet Wings:** Rolling off everything below $180\text{ Hz} - 250\text{ Hz}$ and above $6.5\text{ kHz}$ on the `L/R` wet buses prevents low-end palm-mute buildup and harsh cymbal-clashing sizzle while keeping the center dry cab full-bodied.

---

## Recommended Ultrarig 3-Way Wet/Dry/Wet Matrix

```
[Guitar -> Pre-Effects (Wah/Comp/Fuzz) -> Amp Model + Center Cab IR]
   │
   ├──► [CENTER BUS: Dry Core] ──► Pan 0 (Dead Center), Full-Body 80 Hz HPF / 8.2 kHz LPF
   │                                (Zero Chorus, Zero Delay, Zero Reverb!)
   │
   └──► [POST-CAB PARALLEL SEND] ──► Wet Bus EQ: HPF 210 Hz (18 dB/oct), LPF 6.8 kHz
           │
           ├──► [Stereo Micro-Pitch / Bi-Chorus (100% Wet)]
           │       ├─► Left Wing: +8 cents, +6 ms offset
           │       └─► Right Wing: -8 cents, +14 ms offset
           │
           ├──► [Dual-Time Stereo Delay (100% Wet, Kill-Dry ON)]
           │       ├─► Left Tap: 360 ms (30% Fdbk)
           │       └─► Right Tap: 520 ms (35% Fdbk)
           │
           └──► [Stereo Studio Plate / Concert Hall (100% Wet)] ──► Pan Hard L / R
```

### Kill-Dry Mandate on Lateral Wings
Every effect block on the **Left and Right Wet buses** must run at **`100% Wet` (`Kill-Dry ON`)**. If dry signal leaks onto the Left and Right wings alongside pitch-shifted or micro-delayed taps, summing in headphones or mono PA speakers creates severe comb filtering.

---

## Parameter Specifications

| Bus / Parameter | Center Bus (Dry) | Left & Right Wings (`100% Wet`) | Engineering Purpose |
| :--- | :--- | :--- | :--- |
| **Dry Signal Level** | $0\text{ dB}$ (Anchor) | **Kill-Dry ($0\%$ dry bleed)** | Keeps dry attack locked dead-center with zero phase smearing |
| **HPF Cutoff** | $75\text{ Hz} - 85\text{ Hz}$ | $190\text{ Hz} - 260\text{ Hz}$ | Center carries chest weight; wings float freely above bass mud |
| **LPF Cutoff** | $7.8\text{ kHz} - 8.5\text{ kHz}$ | $5.8\text{ kHz} - 7.0\text{ kHz}$ | Smooths wet tails so center cab bite always sits in front |
| **Detune / Pitch Shift** | Bypass | L: $+7\text{ to }+10\text{ cents}$ / R: $-7\text{ to }-10\text{ cents}$ | Creates signature 80s Eventide stereo halo without LFO warble |
| **Micro-Delay Offset** | $0\text{ ms}$ | L: $4\text{–}8\text{ ms}$ / R: $11\text{–}16\text{ ms}$ | Enhances wide stereo separation on sustained power chords |
| **Dual Delay Times** | Bypass | L: $340\text{–}380\text{ ms}$ / R: $480\text{–}540\text{ ms}$ | Asymmetric stereo echoes wrap around the center amp smoothly |
| **Wet Wing Return Level** | — | $-12\text{ dB}$ to $-6\text{ dB}$ below Center | Preserves mix clarity; raise wings cleanly on ballads/solos |
| **Wet Bus Cab IR Option** | Primary $4\times12$ `V30/G12M` | Optional `Full-Range Studio` or neutral `2x12` | Running wings full-range (LPF $6.8\text{ kHz}$) yields hi-fi studio clarity |
| **Mono Sum Check** | $100\%$ Intact | Polarity-checked (`-10 dB` safe blend) | Ensures live club mono PAs don't hollow out when L+R fold down |

---

## Curated Ultrarig Scenes

### 1. 1991 Stadium Bradshaw W/D/W Crunch (EVH / Lukather Style)
- **Target Use:** Massive arena rock power chords, harmonic tapping, and articulate lead riffs.
- **Chain:**
  - *Center:* `Friedman BE / 5150 Blue` → `4x12 Greenback/V30 IR` (Dry Punch).
  - *Wings (100% Wet):* `210 Hz HPF` → `Eventide H3000 Micro-Pitch (L +9 cents / 7 ms, R -9 cents / 14 ms)` → `Dual Delay (360 ms / 510 ms, -9 dB Return)` → `Warm Plate (1.8 s)`.
- **Character:** Unbelievable breadth and sheen around chords while palm mutes stay rock-solid in the middle.

### 2. Clean Jazz/Pop Tri-Stereo Chorus & Dual Tap (Landau Studio Clean)
- **Target Use:** Sparkling arpeggiated ballads, session pop rhythms, and rich clean chord voicings.
- **Chain:**
  - *Center:* `Fender Twin / Bradshaw Clean + 1176 Comp (4:1)` → `2x12 Alnico IR`.
  - *Wings (100% Wet):* `Tri-Stereo Analog Chorus (3-phase LFO)` → `Stereo 1/4 + Dotted-1/8 Delay` → `Lexicon 224 Concert Hall (2.8 s, Wet Return -7 dB)`.
- **Character:** 3D liquid glass soundstage where dry pick transient still snaps sharply in front.

### 3. Progressive Metal Tight-Center & Ambient Shimmer Wings
- **Target Use:** Modern prog-metal sections combining djent rhythm articulation with wide atmospheric pads.
- **Chain:**
  - *Center:* `Diezel / Savage Ch3 Tight Rhythm` → `V30 Cab IR (HPF 85 Hz)`.
  - *Wings (100% Wet):* `250 Hz HPF` → `Sidechain Ducking (-8 dB while playing)` → `Shimmer Octave-Up Reverb (4.8 s) + Ping-Pong Delay`.
- **Character:** Keeps aggressive picking dry and razor-sharp in the center while ambient textures bloom around the edges.

### 4. Dual-Cab Live W/D/W (Dry Amp Center + Stereo FRFR Side Wings)
- **Target Use:** Guitarists running a real tube amp/cab on stage (`Center`) alongside stereo PA feeds (`Left/Right` wet returns).
- **Chain:** `Loadbox / Line-Out Tap` → `Ultrarig Stereo Wet-Only Bus (Kill-Dry ON, 220 Hz HPF, Cab IR + Pitch/Delay/Reverb)` → `FOH Stereo L/R`.
- **Character:** Lets your real cabinet deliver physical stage punch while FOH receives pristine studio stereo ambience.

---

## Hardware Controller & Preset Mapping

### M-VAVE Tank-G / Tank-B + Ultrarig Hybrid W/D/W
Compact pedals like Tank-G/Tank-B output a summed inline stereo/mono signal, making true 3-way routing ideal inside **Ultrarig** (or DAW):
- **Hardware Role (Dry Center Core):** Run your Tank-G / Black Box with **MOD, DLY, and REV turned OFF** (`Dry Amp + Cab IR` only) feeding Ultrarig's `Center Bus`.
- **Ultrarig Role (Stereo Wet Wings):** Split the incoming USB signal inside Ultrarig to a **Kill-Dry Stereo Wing Bus** (`HPF 210 Hz` → `±8 cents Micro-Pitch` → `Dual 360/520 ms Delay` → `Stereo Hall`, panned hard L/R at `-8 dB`).
- **Expression Control:** Map one expression pedal to the **Wet Wing Master Return Fader (`-inf` to `-5 dB`)** to swell seamlessly from dry dry-center rhythm into panoramic Bradshaw arena leads.
