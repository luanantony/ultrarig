# Hurdy-Gurdy (Vielle à Roue) Electroacoustic Multi-Channel Routing Guide

This guide outlines Ultrarig signal-chain topologies, multi-bridge pickup isolation, rosin wheel-friction smoothing, buzzing *trompette/chien* transient control, and hardware preset mappings for acoustic and electroacoustic **Hurdy-Gurdies** (*Vielle à Roue*, *Drehleier*, *Zanfona*).

---

## Acoustic Physics & Three-Voice Architecture

Unlike plucked instruments that decay after each attack, a Hurdy-Gurdy excites multiple string groups continuously via a hand-cranked rosin-coated wooden wheel. Modern electroacoustic models split those voices onto independent pickups:

- **Chanterelles (Melody Strings, 2–4 strings):** Stopped by wooden tangents inside the keybox (`D4/G4` or `G4/C5` unisons/octaves). Because rosined friction produces rich sawtooth-like upper harmonics ($2.5\text{ kHz} - 7.5\text{ kHz}$), direct piezo pickups can sound scratchy and nasal without body-IR rounding and rosin-hiss de-essing.
- **Bourdons (Drone Strings, 2–4 bass/tenor strings):** Continuous fifth/octave fundamentals (`G2/D3/G3` or `C2/G2/C3`) that run unfretted at constant volume. If summed directly with melody and rhythm buzz into an amp or overdrive, drone fundamentals quickly induce mud and intermodulation distortion.
- **Trompette & Chien (Buzzing Bridge Rhythm):** The asymmetric loose *chien* ("dog") bridge chatters against the soundboard whenever the player accelerates crank velocity (*coup de poignet*). Its broad transient burst spans $600\text{ Hz} - 4.5\text{ kHz}$ and requires fast peak control rather than heavy sluggish limiting so crank accents stay punchy without clipping converters.
- **Mechanical Keybox & Wheel Noise ($90\text{ Hz} - 160\text{ Hz}$ & $6\text{ kHz}+$):** Tangent wood clicks and wheel-bearing rumble sit right beneath the drone fundamentals; a steep HPF and dynamic upper-mid control clean the tone without killing woody acoustic character.

---

## Recommended Ultrarig Multi-Bus Signal Chain

```
[1. Chanterelles Pickup] ──► HPF 160 Hz ──► Rosin De-Harsh (3.2–5.5 kHz) ──► Ribbon/Condenser IR (75% Wet)
                                                                                 │
[2. Bourdon / Drone Pickup] ► HPF 55 Hz ──► Box Notch @ 145 Hz ──► Opto Comp ─────┼──► [Stereo Bus Mixer]
                                                                                 │         │
[3. Trompette / Chien Pickup] ► HPF 220 Hz ──► Fast FET Peak Catcher (3:1) ──────┘         ▼
                                                                               [Natural Room / Cathedral Hall]
```

### Single-Output Acoustic / Clip-On Mic Fallback
When using a **single bridge piezo or miniature gooseneck condenser** (DPA 4099 / Neumann MCM), insert a **3-Band Dynamic Splitter / Multiband Sculptor** in Ultrarig: tighten $60\text{ Hz}-180\text{ Hz}$ (drones), keep $450\text{ Hz}-1.8\text{ kHz}$ natural (tangent melody body), and apply soft dynamic compression at $3.4\text{ kHz}-6.0\text{ kHz}$ to tame *trompette* buzz spikes.

---

## Parameter Specifications

| Stage / Parameter | Chanterelles (Melody) | Bourdons (Drones) | Trompette (Chien Buzz) | Technical Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Input HPF** | $150\text{ Hz} - 180\text{ Hz}$ ($18\text{ dB/oct}$) | $50\text{ Hz} - 65\text{ Hz}$ ($24\text{ dB/oct}$) | $200\text{ Hz} - 260\text{ Hz}$ | Isolates wheel bearing thump and frees drone headroom |
| **Rosin / Piezo Notch** | $1.1\text{ kHz}$, $-3.0\text{ dB}$, $Q = 2.8$ | $140\text{ Hz} - 170\text{ Hz}$, $-4.5\text{ dB}$ | $2.4\text{ kHz}$, $-2.5\text{ dB}$ | Removes bridge piezo chirp and lute-back cavity bloom |
| **Dynamic Bow-Hiss De-Ess** | $3.5\text{ kHz} - 5.8\text{ kHz}$ ($-4\text{ dB}$ max) | LPF @ $2.8\text{ kHz}$ | Soft Limiter $-3\text{ dB}$ | Tames scratchy cotton/rosin shimmer while keeping wooden snap |
| **Dynamics / Compression** | Opto $2.2:1$, Atk $25\text{ ms}$ | Opto $3.5:1$, Atk $15\text{ ms}$ | FET $3.0:1$, Atk $4\text{ ms}$ | Stabilizes continuous drones and catches crisp *coup de poignet* hits |
| **Acoustic Body IR** | Coles 4038 + KM184 ($78\%$ Wet) | U47 Warm Tube Mic ($65\%$ Wet) | Close Dynamic / MD421 ($50\%$) | Replaces piezo flatness with natural spruce/maple body projection |
| **Stereo Panning** | Center (or $\pm 10\%$ Doubler) | Center (Sub-Locked) | Slight L/R Offset ($\pm 15\%$) | Gives rhythmic buzz space around steady central drones |
| **Noise Gate** | **OFF** | **OFF** | Optional $-65\text{ dB}$ | Never gate continuous drones or subtle *chanterelle* wheel tails |
| **Delay & Reverb** | Plate/Hall $2.2\text{ s}$ ($28\%$ Mix) | Very Dry ($<10\%$ Room) | Short Room ($0.9\text{ s}$) | Keeps rhythmic *trompette* snaps crisp inside medieval/folk reverb |

---

## Curated Ultrarig Scenes

### 1. Medieval Cathedral & Acoustic Folk Recital
- **Target Use:** Traditional French/Galician *bourrées*, medieval dances, and unaccompanied acoustic repertoire.
- **Chain:** `Chanterelles (Coles 4038 Ribbon IR)` + `Bourdons (U47 Warm IR, -3 dB @ 160 Hz)` + `Trompette (Fast FET Peak Catcher)` → `Stone Cathedral Hall Reverb (3.2 s, Pre-delay 32 ms, Hi-Damp 4.6 kHz)`.
- **Character:** Organic, resonant wood and buzzing parchment warmth without harsh high-frequency rosin fatigue.

### 2. Folk-Metal & Pagan Rock Drive Hybrid (Eluveitie / Patty Gurdy Style)
- **Target Use:** Heavy double-kick metal arrangements where Hurdy-Gurdy *chanterelles* duel distorted guitars.
- **Chain:**
  - *Bourdons:* `Muted / Tight Bass Comp + Clean DI` (so drones don't muddy bass guitar).
  - *Chanterelles:* `180 Hz HPF` → `Clean Tubescreamer Push` → `British Plexi / Orange Crunch (Gain 42%)` → `2x12 V30 + Greenback IR (LPF 6.8 kHz)` → `Stereo Slap Delay (110 ms)`.
- **Character:** Turns the melody strings into a screaming, cello-like distorted lead voice while keeping the *chien* rhythmic pulse tight.

### 3. Dark Cinematic Soundtrack & Ambient Drone
- **Target Use:** Film/game scoring (*Black Sails* / *The Witcher* style textures), ominous slow melodies, and modular atmospheres.
- **Chain:** `Bourdons` → `Sub-Octave -1 (-12 dB) + Dark Tape Saturation`; `Chanterelles` → `Octave/Micro-Pitch (±8 cents)` → `Dotted-1/8 Tape Delay (420 ms, Fdbk 45%)` → `Dark Shimmer Hall (5.5 s, LPF 3.8 kHz)`.
- **Character:** Huge, haunting wall of bowed harmonics and subterranean fifth drones.

### 4. Electro-Gurdy Loop & Dub Groove
- **Target Use:** Solo live-looping performances building beat-synced rhythmic *trompette* percussion grooves.
- **Chain:** `Trompette Bus` → `Band-Pass Accent (600 Hz - 3.2 kHz)` → `Synced 1/8 Ping-Pong Delay` → `Master Bus Limiter`; `Chanterelles` → `Analog BBD Chorus (22%)` + `Warm Studio Plate (1.9 s)`.
- **Character:** Turns mechanical wheel wrist-flicks into crisp, delay-synced electronic groove percussion.

---

## Hardware Controller & Preset Mapping

### M-VAVE Tank-G / Tank-B (Single-Mix Stage Mode)
- **Slot A (Comp):** Gentle leveling (`COMP 24%`) to smooth crank speed transitions without squashing *trompette* buzz.
- **Slot B (Amp/Preamp):** Bypass heavy amp distortion; select **Acoustic Flat Preamp** (`GAIN` 15%, `BASS` 40% to control drone boom, `MID` 48%, `TREB` 46% to soften wheel rosin).
- **Slot E (CAB / IR):** Load a warm **Ribbon / Acoustic Body IR** (`MIX 80%`, `LPF 8.5 kHz`) — avoid bright electric guitar speaker IRs that turn rosin fizz harsh.
- **Slot F (Delay/Reverb):** Large Hall (`DECAY 65%`, `MIX 32%`) for acoustic recital depth, keeping Delay OFF unless running solo ambient loops.

### M-VAVE Black Box (Multi-Voice & Folk-Metal Switching)
- **Noise Gate:** Keep `OFF` on traditional acoustic presets; engage moderately (`30–38`) only on distorted Folk-Metal `Chanterelle` lead patches.
- **Preset Bank A (Acoustic Folk):** `Acoustic Preamp` + `Coles4038_Gurdy.wav` IR (`HPF 75 Hz`) + `Hall Reverb (34%)`.
- **Preset Bank B (Driven Folk-Metal Lead):** `Mid Overdrive` → `British Crunch Amp` → `Greenback_2x12_Warm.wav` IR (`LPF 6.8 kHz`) + `Short Stereo Delay (24%)`.
