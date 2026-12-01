# Koto & Guzheng Electroacoustic Multi-Pickup Routing Guide

This guide covers Ultrarig signal-chain routing, multi-transducer phase alignment, movable-bridge (*ji* / *zhengma*) soundboard resonance control, plectrum (*tsume* / acrylic fingerpick) transient smoothing, and hardware mappings for **13/17-string Japanese Koto** and **21-string Chinese Guzheng** board zithers.

---

## Acoustic Physics & Multi-Transducer Challenges

Unlike short-scale guitars with a fixed saddle, a Koto (approx. $1.8\text{ m}$ hollowed paulownia/*kiri* soundboard) or Guzheng ($1.6\text{ m}$ paulownia top with steel-nylon wound strings) radiates energy unevenly across the entire length of its curved deck:

- **Movable Bridge (*Ji* / *Zhengma*) Distributed Excitation:** Each string rests on an independent ivory/wood/resin bridge positioned diagonally along the soundboard. A single contact piezo captures local strings loudly while leaving far-end bass or treble strings thin and distant — making **dual or triple balanced contact transducers** (Bass Zone + Mid/Treble Zone) paired with clean phase/EQ matching essential.
- **Paulownia Soundboard Box Boom ($110\text{ Hz} - 220\text{ Hz}$):** The long, shallow air cavity coupled through two underside soundholes produces strong low-mid room bloom that easily turns into feedback on live stages.
- **Plectrum & Tremolo (*Yaozhi* / *Kake*) Pick Snap ($3.2\text{ kHz} - 6.8\text{ kHz}$):** Playing with square ivory *tsume* (Koto) or taped tortoise/celluloid *daijiao* (Guzheng) creates razor-sharp initial attacks followed by long, pure harp-like harmonic decay. Direct contact piezos exaggerate this snap into metallic harshness unless tamed via dynamic EQ and condenser/ribbon body IRs.
- **Left-Hand Pitch Bending (*Oshide* / *Rou* / *Hua*) Sustain:** Pressing down behind the movable bridges bends notes cleanly up to a major third and introduces expressive vibrato. Heavy noise gates or overly fast compression cut off delicate *oshide* tail bends.

---

## Recommended Ultrarig Signal Chain

```
[Bass-Zone Piezo / Pickup] ──► [Phase & Polarity Check + Delay Alignment (0.2–0.6 ms)] ──┐
                                                                                         ▼
[Treble-Zone Piezo / Condenser Mic] ────────────────────────────────────────────► [Stereo / Dual Bus Sum]
                                                                                         │
   ┌─────────────────────────────────────────────────────────────────────────────────────┘
   ▼
[Sub-Rumble HPF & Box-Resonance Notch] ──► HPF 70 Hz (18 dB/oct) + Notch @ 140–185 Hz (-4 dB)
   │
   ▼
[Plectrum Transient Softener / Dynamic EQ] ──► Soft band-compress @ 3.6–5.2 kHz (Max -3.5 dB)
   │
   ▼
[Paulownia Body Mic IR Blend] ──► Matched Pair Schoeps CMC64 / Neumann KM184 + Coles 4038 (75–85% Wet)
   │
   ▼
[Optical Dynamics Leveler] ──► Ratio 2.0:1, Slow Attack (28–40 ms) preserves tsume pluck & oshide vibrato
   │
   ▼
[Stereo Widener + Modulated Plate / Temple Hall] ──► Sub-160 Hz centered, wide spatial tail > 300 Hz
```

### Multi-Pickup Time & Phase Alignment Tip
Because Guzheng/Koto pickups sit $40\text{ cm} - 80\text{ cm}$ apart along a fast-conducting paulownia deck (or combine a bridge-zone contact piezo with an overhead small-diaphragm condenser), inspect phase between channels in Ultrarig. Adding **$0.3\text{ ms} - 0.8\text{ ms}$ micro-delay** on the closer contact piezo aligns it acoustically with an overhead mic $25\text{ cm}$ above the board, eliminating hollow comb filtering around $700\text{ Hz} - 1.4\text{ kHz}$.

---

## Parameter Specifications

| Stage / Parameter | Recommended Setting | Acoustic / Musical Purpose |
| :--- | :--- | :--- |
| **Input HPF** | $65\text{ Hz} - 80\text{ Hz}$ ($18\text{ dB/oct}$) | Removes stand vibrations and stage floor thuds below lowest string fundamental |
| **Soundboard Cavity Notch** | $145\text{ Hz} - 185\text{ Hz}$, $-4.0\text{ dB}$, $Q = 4.8$ | Suppresses shallow paulownia cavity feedback on live wedge monitors |
| **Piezo Bridge Quack Cut** | $1.1\text{ kHz} - 1.4\text{ kHz}$, $-3.0\text{ dB}$, $Q = 2.4$ | Smooths woody/nasal transducer peaks without dulling delicate string timbre |
| **Dynamic Plectrum De-Click** | $3.6\text{ kHz} - 5.2\text{ kHz}$, Max $-3.5\text{ dB}$ | Tames aggressive *tsume* / *yaozhi* tremolo peaks while keeping quiet decay bright |
| **Kiri Wood Body Presence** | $380\text{ Hz} - 460\text{ Hz}$, $+1.5\text{ dB}$, $Q = 1.0$ | Restores chesty acoustic warmth lost in thin direct contact pickups |
| **Studio Mic IR Mix** | $72\% - 85\%$ Wet (Schoeps/KM184 + Ribbon) | Replaces flat contact piezo tone with natural 3D concert-room air |
| **Opto Compressor** | Ratio $2.0:1$, Attack $30 - 40\text{ ms}$, Rel $220\text{ ms}$ | Evens dynamic range between sweeping *glissandi* and quiet *oshide* bends |
| **Noise Gate** | **OFF** (or $-75\text{ dB}$ ultra-low) | Prevents chopping long behind-the-bridge decays and subtle fingernail scrapes |
| **Stereo Delay (Optional)** | Dotted $1/8$ or Dual $320 / 480\text{ ms}$, LPF $3.2\text{ kHz}$ | Adds hypnotic rhythmic echoes for contemporary/ambient crossover arrangements |
| **Reverb** | Silk Hall or Warm EMT Plate, $2.4\text{ s} - 4.2\text{ s}$ | Surrounds harp-like pentatonic glissandi in transparent acoustic space |

---

## Curated Ultrarig Scenes

### 1. Traditional Kyoto Recital Hall (Natural Acoustic Transparency)
- **Target Use:** Classical *Soukyoku* (Koto) and traditional Guzheng solo repertoire (`D Major` / `G Major` pentatonic).
- **Chain:** `Dual Zone Piezos (Phase-Aligned)` → `70 Hz HPF` → `Cavity Notch @ 160 Hz (-4 dB)` → `Dynamic Plectrum Smooth @ 4.2 kHz` → `Schoeps CMC64 Stereo Pair IR (82% Wet)` → `Concert Wood Hall (2.6 s, Pre-delay 28 ms, Hi-Damp 5.5 kHz)`.
- **Character:** Authentic, breathing wood resonance and crystalline string overtones faithful to a $40\text{ cm}$ stereo condenser pair.

### 2. Silk Road Contemporary Ensemble (Live Band & Mix Cut)
- **Target Use:** Guzheng/Koto layered alongside drums, bass, electric guitars, or world percussion.
- **Chain:** `85 Hz HPF` → `Piezo Dip @ 1.25 kHz (-3.5 dB)` → `Presence Lift +2.5 dB @ 2.6 kHz` → `KM184 + U87 Tight Close IR (75% Wet)` → `Opto Comp (2.8:1, 22 ms atk)` → `Short Studio Plate (1.3 s)`.
- **Character:** Focused attack and midrange projection that cuts cleanly through dense modern rhythm sections without low-mid boom.

### 3. Cinematic East-Asian Film Score Pad (Guzheng & Ambient Synth)
- **Target Use:** Trailer scoring, meditative ambient drones, and wide reverse/glissando sweeps.
- **Chain:** `70 Hz HPF` → `Ribbon Coles 4038 Warm IR (85% Wet)` → `Soft Tape Saturation (10%)` → `Dual Modulated BBD Delay (340 ms / 510 ms, 26% Mix)` → `Large Shimmer Hall Reverb (5.2 s, Octave Blend 22%, LPF 4.8 kHz)`.
- **Character:** Turns sweeping *gua-zou* arpeggios and tremolo passages into lush, shimmering orchestral clouds.

### 4. Electro-Koto Groove & Dub Delay Hybrid
- **Target Use:** Electronic, lo-fi chillhop, or experimental progressive fusion with bass-string ostinatos.
- **Chain:** `Bass Zone Split (<220 Hz)` → `Gentle Tube DI + Tight Sub Comp (3.5:1)`; `Treble Zone` → `Clean Twin Preamp` → `Auto-Pan / Ping-Pong Dotted-1/8 Delay (375 ms, Fdbk 42%)` → `Spring/Plate Blend (1.8 s)`.
- **Character:** Grounds hypnotic pentatonic bass plucks center-tight while trebles bounce rhythmically across the stereo field.

---

## Hardware Controller & Preset Mapping

### M-VAVE Tank-G / Tank-B (Portable Stage DI Mode)
- **Slot A (Comp):** Very gentle optical smoothing (`COMP` 20–25%, `TONE` slightly warm at 45%) — avoid high compression that amplifies string noise.
- **Slot B (Amp/Preamp):** Bypass overdrive completely; use **Acoustic / Flat Clean Preamp** (`GAIN` 10%, `BASS` 42%, `MID` 46% to trim piezo honk, `TREB` 52%).
- **Slot D (Modulation):** Keep **OFF** for classical accuracy, or apply micro-chorus (`DEPTH` 14%, `RATE` 12%) for wide contemporary pop textures.
- **Slot E (CAB / IR):** Load a dedicated **Acoustic Soundboard / KM184 Mic IR** (`MIX` 80%) — never engage electric guitar speaker IRs.
- **Slot F (Delay/Reverb):** Warm Hall Reverb (`DECAY` 62%, `MIX` 34%) plus subtle tape echo (`MIX` 18%) on cinematic scenes.

### M-VAVE Black Box (Multi-Transducer Pre-Conditioning & FOH)
- **Noise Gate:** Set **OFF** (`0`) so soft *oshide* pitch bends and long overtone decays never cut prematurely.
- **EQ / IR Slot:** Load `Koto_Schoeps_Hall.wav` or `Guzheng_KM184_Warm.wav` IR, engage `HPF 75 Hz`, and roll `LPF` gently around `11 kHz` to eliminate piezo fizz.
- **DLY / REV Toggle:** Map footswitch to toggle ambient `Shimmer / Hall` (`REV 45%`) between dry solo passages and sweeping tremolo climaxes.
