# Handpan & Trinidadian Steel Pan Electroacoustic Routing Guide

This guide outlines Ultrarig signal-chain routing, dual-shell top/bottom microphone blending (*Ding* vs. *Gu* Helmholtz port), metallic overtone resonance control ($2.4\text{ kHz} - 5.4\text{ kHz}$), transient-preserving optical dynamics, and hardware preset mappings for **Nitrided/Stainless Handpans (Hang / Pantam)** and **Trinidadian Tenor/Double-Second Steel Pans**.

---

## Acoustic Physics & Metallic Shell Coupling

Unlike wooden string instruments, a Handpan or Steel Pan vibrates across hammered steel tone fields tuned internally to **Fundamental + Octave + Compound Fifth (`1 : 2 : 3` harmonic ratios)** coupled to an enclosed spherical air chamber:

- **Top Shell (*Ding* & Tone Fields) vs. Bottom Resonator (*Gu* Port):**
  - **Top Shell:** Projects bright pitch fundamentals ($147\text{ Hz} - 1.2\text{ kHz}$), subtle finger-slap transients, and long harmonic decay.
  - **Bottom *Gu* Cavity (`85 Hz - 155 Hz`):** Acts as a Helmholtz bass port tuned roughly to the `Ding` sub-octave. Placing a contact piezo or mic *too close* underneath creates boomy `115 Hz` runaway resonance and muddy stage bleed, whereas blending a phase-aligned condenser/dynamic bottom mic (`-8 dB`) adds gorgeous low-end warmth.
- **Metallic Ping & Upper-Harmonic Fatigue ($2.6\text{ kHz} - 5.6\text{ kHz}$):** When played aggressively with bare knuckles (Handpan) or rubber-tipped mallets (Steel Pan), hammered steel radiates narrow, ringing inharmonic partials between `2.6 kHz` and `5.5 kHz`. Using **Dynamic EQ** or **Coles 4038 Ribbon mic IRs** smooths piercing peaks on hard strikes while leaving quiet ambient resonance wide open.
- **Piezo Contact Pickups vs. Stereo Condensers (`XY` / `ORTF`):** Direct magnetic/piezo shell pickups mounted inside the bottom bowl resist stage feedback brilliantly, yet sound thin and metallic until blended with a **flat acoustic/ribbon studio mic IR** (`U47 + KM184`) and gentle **`85–145 Hz`** body warmth.
- **Zero-Gate Decay Integrity:** A stainless-steel Handpan tone field can ring purely for 5–8 seconds; any noise gate chops off delicate cross-harmonic sustain tails abruptly.

---

## Recommended Ultrarig Dual-Mic / Hybrid Signal Chain

```
[Top Stereo Condensers (KM184 Pair) OR Contact Piezo] ──► Phase Check!
   │                                                          │
[Bottom Gu-Port Dynamic/Condenser (U47 FET / RE20)] ──────────┼──► [Dual Bus Mixer]
   │  (Flip Polarity 180° when opposing Top Mic across shell!) │
                                                              ▼
[Sub-Rumble HPF & Gu Cavity Notch] ──► HPF 65 Hz (24 dB/oct) + Narrow Notch @ 105–145 Hz (-4 dB)
   │
   ▼
[Metallic Overtones Dynamic Smoother] ──► 2 Narrow Dynamic Bands @ 2.8 kHz & 4.4 kHz (Max -3.5 dB)
   │
   ▼
[Warm Ribbon/Condenser Body IR (Piezo Only)] ──► Coles 4038 + U47 Acoustic Air (65–80% Wet)
   │
   ▼
[Optical Leveler (2.0:1, Slow Atk 28 ms)] ──► Protects slap transient while lifting quiet overtones
   │
   ▼
[Lush Transparent Spatial Matrix] ──► Reverb HPF 190 Hz (keeps Ding clean!) + Hall/Shimmer (3.2–5.5 s)
```

### Opposing-Shell Polarity Inversion Rule
Whenever miking **both top and bottom** of a steel pan or handpan simultaneously, the bottom soundwave moves **opposite** in polarity relative to the top shell strike. Always engage **`180° Polarity Invert`** on the bottom *Gu* mic channel and check sub-`160 Hz` fullness — flipping polarity instantly locks massive round warmth instead of thin hollowness!

---

## Parameter Specifications

| Stage / Parameter | Handpan / Pantam (Fingers) | Steel Pan (Rubber Mallets) | Acoustic / Mixing Purpose |
| :--- | :--- | :--- | :--- |
| **Input HPF** | $65\text{ Hz} - 78\text{ Hz}$ ($24\text{ dB/oct}$) | $95\text{ Hz} - 125\text{ Hz}$ ($18\text{ dB/oct}$) | Stops stand/lap knocks while keeping `D3` ($146.8\text{ Hz}$) & `Gu` sub warm |
| **Bottom *Gu* Polarity** | **`180° Inverted`** (Top+Bottom) | **`180° Inverted`** (Top+Bottom) | Prevents top-vs-bottom wave cancellation below $200\text{ Hz}$ |
| **Cavity Feedback Notch** | $105\text{ Hz} - 135\text{ Hz}$, $-4.5\text{ dB}$, $Q=5.0$ | $180\text{ Hz} - 240\text{ Hz}$, $-3.5\text{ dB}$ | Suppresses enclosed steel cavity howl on stage wedges |
| **Metallic Ping De-Harsh** | Dynamic Bell @ $2.9\text{ kHz}$ & $4.5\text{ kHz}$ | Dynamic Bell @ $3.4\text{ kHz}$ & $5.2\text{ kHz}$ | Tames narrow steel partials on hard palm slaps / forte mallet hits |
| **Shell Warmth Lift** | $+1.8\text{ dB}$ @ $220\text{ Hz} - 300\text{ Hz}$ | $+1.5\text{ dB}$ @ $350\text{ Hz}$ | Adds round wooden-like body to direct shell contact pickups |
| **Studio Mic IR Mix** | `Coles 4038 + KM184` ($72\%$ Piezo / Bypass Mic) | `U47 + SM57` ($60\%$ Piezo / Bypass Mic) | Replaces contact piezo zing with air and depth (bypass if using real mics!) |
| **Opto Compressor** | Ratio $2.0:1$, Atk $28\text{ ms}$, Rel $240\text{ ms}$ | Ratio $2.6:1$, Atk $20\text{ ms}$, Rel $190\text{ ms}$ | Levels delicate finger grace notes without squashing percussive slaps |
| **Noise Gate** | **OFF** | **OFF** | Preserves 6-second metallic harmonic overtone tails |
| **Reverb / Delay** | Transparent Hall ($3.5\text{ s} - 5.5\text{ s}$, HPF $190\text{ Hz}$) | Bright Studio Plate ($1.4\text{ s}$, HPF $240\text{ Hz}$) | Envelops meditative handpans vs. keeping calypso steel-pan rhythms tight |

---

## Curated Ultrarig Scenes

### 1. Meditative D-Kurd Handpan Sanctuary (Pure & Ethereal)
- **Target Use:** Solo contemplative *pantam* sets, yoga/sound-healing sessions, and intimate fingerstyle percussion.
- **Chain:** `70 Hz HPF` → `Gu Notch @ 118 Hz (-4 dB)` → `Dynamic Metallic Smooth @ 3.1 kHz (-3 dB max)` → `Coles 4038 Ribbon + KM184 IR (if Piezo)` → `Opto Comp (2:1, 30 ms atk)` → `Grand Wooden Hall (4.2 s, Pre-delay 30 ms, Wet HPF 190 Hz)`.
- **Character:** Liquid, bell-like floating overtones with warm low `Ding` weight and zero metallic ring harshness.

### 2. Trinidadian Calypso Steel Pan Ensemble (Mix-Ready Punch)
- **Target Use:** Tropical jazz, soca, and Caribbean fusion bands alongside brass, bass, and drum kit.
- **Chain:** `110 Hz HPF` → `Dynamic Mallet De-Harsh @ 3.8 kHz` → `Presence Lift +2.0 dB @ 1.8 kHz` → `Opto/FET Leveler (2.8:1, 18 ms atk)` → `Warm Tape Saturation (15 ips +1.5 dB VU)` → `Short Bright Plate (1.3 s)`.
- **Character:** Crisp, joyful melodic bounce that punches cleanly above guitars and horns without piercing ears.

### 3. Ambient Electronic Handpan & Dotted-Eighth Delay Cloud
- **Target Use:** Chillout electronica, live ambient looping (*Manu Delago* / *Hang Massive* style), and downtempo grooves.
- **Chain:** `72 Hz HPF` → `Opto Comp (2.4:1)` → `Dotted-1/8 Warm BBD Delay (375 ms, LPF 3.0 kHz, 26% Mix)` → `Parallel Shimmer Reverb (5.5 s, Octave Up 18%, Wet HPF 240 Hz)`.
- **Character:** Turns simple percussive hand patterns into hypnotic rhythmic stereo tapestries.

### 4. Dual-Mic Stage Contact Piezo Anti-Feedback Rig
- **Target Use:** Loud club/festival stages where open overhead condensers bleed too much drum kit.
- **Chain:** `Internal Contact Piezo` → `78 Hz HPF` → `Strict Narrow Notches (-5 dB @ 115 Hz & 245 Hz)` → `Coles 4038 Studio IR (78% Wet)` → `Dynamic 3.2 kHz Trim` → `Stereo Room (1.8 s)`.
- **Character:** High gain-before-feedback on loud monitors while sounding like real studio condensers out front.

---

## Hardware Controller & Preset Mapping

### M-VAVE Tank-G / Tank-B (Stage Handpan / Steel Pan DI)
- **Slot A (Comp):** Very gentle optical leveling (`COMP 22%`, `TONE 42%` slightly warm to smooth shell contact pickups).
- **Slot B (Amp/Preamp):** Bypass guitar amps; select **Acoustic Flat Preamp** (`GAIN 8%`, `BASS 44%` to tame *Gu* boom, `MID 45%`, `TREB 44%` to control steel ping).
- **Slot E (CAB / IR):** Load a warm **Ribbon (`Coles 4038`) / Acoustic Body IR** (`MIX 75%`, `LPF 8.5 kHz`) — bypass if already using studio mics cleanly!
- **Slot F (Delay/Reverb):** Lush Hall Reverb (`DECAY 72%`, `MIX 36%`) + subtle dotted-1/8 delay (`20%`) for ambient handpan grooves.

### M-VAVE Black Box (Acoustic Shell & Looping Mode)
- **Noise Gate:** Keep **OFF (`0`)** strictly across all presets so shimmering stainless overtone decays ring out naturally.
- **CAB / IR Slot:** Store `Handpan_Coles4038_Warm.wav` (`LEVEL 78%`, `HPF 70 Hz`, `LPF 8.8 kHz`) to warm up harsh internal piezos immediately on any FOH mixer.
