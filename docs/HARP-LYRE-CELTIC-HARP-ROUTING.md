# Electroacoustic Celtic Harp & Lever Harp Multi-Transducer Routing Guide

This guide outlines Ultrarig signal-chain topologies, conical soundbox cavity anti-feedback filtering, multi-transducer soundboard balancing, nylon/gut finger-pluck dynamics, and hardware preset mappings for **34/36-string Celtic Lever Harps** (*Camac*, *Lyon & Healy*, *Dusty Strings*) and **electric/acoustic-electric concert harps**.

---

## Acoustic Physics & Soundboard Challenges

Unlike steel-string guitars excited over a single bridge saddle, a Celtic Lever Harp attaches 26–38 nylon, fluorocarbon, or gut strings (spanning $C_2 \approx 65.4\text{ Hz}$ up to $A_6 \approx 1{,}760\text{ Hz}$) vertically down a tapered spruce soundboard inside a deep conical wooden soundbox:

- **Conical Soundbox Boom ($85\text{ Hz} - 185\text{ Hz}$):** The large lower soundbox chamber resonates powerfully between $90\text{ Hz}$ and $170\text{ Hz}$. Under internal bridge-strip piezos or soundboard contact pickups (like *Dusty Strings P10/P30* or *Fishman*), bass strings easily excite booming low-end feedback on monitors.
- **Multi-Transducer Soundboard Gradient:** Because bass strings sit at the wide bottom of the soundboard while high trebles anchor near the narrow neck top, a single piezo produces unbalanced string volume. Professional electroacoustic harps wire **2 or 3 internal transducers** (Bass + Mid + Treble) summed passively or routed stereo — requiring gentle time/phase and EQ integration in Ultrarig.
- **Nylon / Gut Finger-Pad Pluck vs. Upper-Register Crispness:** Thick finger pads produce soft, rounded transients on mid-strings ($400\text{ Hz}-1.2\text{ kHz}$), whereas top treble strings (`2.5 kHz+`) and flipping sharping levers can click sharply through piezos.
- **Long Sympathetic String Decay:** Every plucked chord excites adjacent unmuted strings sympathetically. Aggressive noise gates chop off shimmering tail resonance and abrupt *étouffé* mutes lose natural wood air.

---

## Recommended Ultrarig Signal Chain

```
[Dual/Multi-Strip Soundboard Piezo + Optional Internal Condenser]
   │
   ▼
[Sub-Rumble & Box Feedback Guard] ──► HPF 55 Hz (24 dB/oct) + Narrow Notches @ 115 Hz & 165 Hz
   │
   ▼
[Piezo Quack & Lever-Click Trim] ──► Bell -3.0 dB @ 1.05 kHz + Soft De-Click @ 4.0 kHz (-2.5 dB)
   │
   ▼
[Spruce Soundboard Mic IR Blend] ──► Neumann KM184 Stereo Pair + U47 Warmth (72–84% Wet)
   │
   ▼
[Optical / Dual-Stage Leveler] ──► Ratio 2.2:1, Slow Attack (28–38 ms) preserves pluck bloom
   │
   ▼
[Stereo Cross-Filter Delay & Reverb] ──► Reverb HPF 190 Hz (keeps C2/G2 bass clean!)
   │                                      Stone Abbey / Concert Wood Hall (2.4 s - 4.2 s)
   ▼
[Master Acoustic Output]
```

### Reverb High-Pass Rule for Celtic Harps
Always insert a **$180\text{ Hz} - 220\text{ Hz}$ High-Pass Filter on your Reverb/Delay Return**! Letting $65\text{ Hz}-140\text{ Hz}$ bass-harp strings enter a $3.5\text{ s}$ cathedral hall creates murky low-end fog that hides rapid left-hand ostinatos (*ostinato* bass patterns). Keeping bass fundamentals tight and dry while wrapping melodies in stereo hall produces instant studio clarity.

---

## Parameter Specifications

| Stage / Parameter | Recommended Setting | Acoustic / Musical Purpose |
| :--- | :--- | :--- |
| **Input HPF** | $52\text{ Hz} - 62\text{ Hz}$ ($24\text{ dB/oct}$) | Protects PA subs from foot/floor thumps while preserving low $C_2$ ($65.4\text{ Hz}$) |
| **Soundbox Cavity Notch 1** | $105\text{ Hz} - 128\text{ Hz}$, $-4.5\text{ dB}$, $Q = 5.2$ | Tames lower conical soundbox boom on stage wedges |
| **Soundbox Cavity Notch 2** | $155\text{ Hz} - 185\text{ Hz}$, $-3.5\text{ dB}$, $Q = 4.5$ | Prevents mid-bass sympathetic howl during sustained chords |
| **Piezo Bridge Quack Cut** | $950\text{ Hz} - 1.25\text{ kHz}$, $-3.0\text{ dB}$, $Q = 2.4$ | Smooths boxy transducer midrange honk on gut and nylon strings |
| **Treble Clarity / Lever Soften** | $+2.0\text{ dB}$ @ $6.8\text{ kHz}$ + De-Ess @ $3.8\text{ kHz}$ | Adds harp air while catching bright top-octave nail/lever clicks |
| **Studio Mic IR Mix** | $72\% - 84\%$ Wet (KM184 + U47 Pair) | Replaces flat internal contact pickups with open $60\text{ cm}$ stereo room air |
| **Opto Compressor** | Ratio $2.2:1$, Atk $28 - 38\text{ ms}$, Rel $240\text{ ms}$ | Evens delicate high-string finger plucks against rich left-hand bass roots |
| **Noise Gate** | **OFF** | Never gate sympathetic harp ringouts or delicate *glissandi* tails |
| **Delay (Contemporary/Celtic)** | Dotted $1/8$ or Stereo $340 / 480\text{ ms}$, LPF $3.2\text{ kHz}$ | Creates rhythmic *Loreena McKennitt* / *Andreas Vollenweider* cascades |
| **Reverb** | Stone Abbey / Concert Wood Hall ($2.4\text{ s} - 4.2\text{ s}$) | Pre-delay $25\text{ ms}$, Return HPF $200\text{ Hz}$ for crystal-clear bass separation |

---

## Curated Ultrarig Scenes

### 1. Dublin Acoustic Recital (Pure Nylon & Spruce Transparency)
- **Target Use:** Traditional Irish/Scottish airs, *O'Carolan* tunes, and unaccompanied classical harp.
- **Chain:** `58 Hz HPF` → `Dual Notches (118 Hz -4 dB, 168 Hz -3 dB)` → `KM184 Matched Pair IR (82% Wet)` → `Opto Comp (2:1, 35 ms atk)` → `Wooden Concert Hall (2.5 s, Pre-delay 28 ms, Wet HPF 200 Hz)`.
- **Character:** Intimate, rich spruce resonance with balanced volume from `C2` bass to top `A6` trebles.

### 2. Vollenweider Electro-Harp Chorus & Dotted-Eighth Cascade
- **Target Use:** New-age, fusion jazz, and rhythmic contemporary harp arrangements.
- **Chain:** `60 Hz HPF` → `U47 + KM184 IR (76% Wet)` → `Opto Leveler (2.8:1)` → `Cross-Over Chorus (>220 Hz only, 0.35 Hz, 24% Mix)` → `Dotted-1/8 Stereo Delay (375 ms, Fdbk 36%, LPF 3.4 kHz)` → `EMT 140 Plate (2.4 s)`.
- **Character:** Shimmering, wide cascading arpeggios where low left-hand grooves remain punchy and center-focused.

### 3. Live Folk Band / Ensemble Cut (High-SPL Stage)
- **Target Use:** Performing alongside bodhrán, fiddle, uilleann pipes, acoustic guitars, or electric bass.
- **Chain:** `75 Hz HPF` → `Aggressive Cavity Notches (-5 dB @ 115 Hz & 172 Hz)` → `Presence Lift +2.0 dB @ 2.4 kHz` → `Close U87 + KM184 IR (70% Wet)` → `Opto/FET Limiter (3:1, 20 ms atk)` → `Short Studio Room (1.1 s, Wet HPF 250 Hz)`.
- **Character:** Feedback-proof stage projection that sits neatly above bass guitar and frame drums without clashing.

### 4. Celtic Fantasy Film Score & Shimmer Cloud
- **Target Use:** Cinematic trailers, fantasy game soundtracks, and atmospheric slow *glissandi*.
- **Chain:** `55 Hz HPF` → `Coles 4038 Ribbon + KM184 IR (85% Wet)` → `Slow Dual BBD Delay (340/510 ms, 28% Mix)` → `Octave-Up Shimmer Hall (5.2 s, Shimmer 22%, Wet HPF 260 Hz, LPF 5.0 kHz)`.
- **Character:** Sweeping lever-harp glissandi blossom into luminous orchestral pads.

---

## Hardware Controller & Preset Mapping

### M-VAVE Tank-G / Tank-B (Stage Acoustic Harp DI)
- **Slot A (Comp):** Light optical smoothing (`COMP 22%`, `TONE 48%`) to support soft upper-octave plucks without pumping bass resonances.
- **Slot B (Amp/Preamp):** Bypass guitar amps; select **Acoustic Flat Preamp** (`GAIN 10%`, `BASS 40%` to curb soundbox boom, `MID 45%` to trim piezo honk, `TREB 55%`).
- **Slot E (CAB / IR):** Load a dedicated **KM184 / U47 Harp Soundboard IR** (`MIX 80%`, `HPF 55 Hz`, `LPF 10 kHz`).
- **Slot F (Delay/Reverb):** Warm Hall Reverb (`DECAY 62%`, `MIX 30%`) with optional subtle tape delay (`MIX 18%`) for contemporary cascades.

### M-VAVE Black Box (Pocket Studio & FOH Anti-Feedback Rig)
- **Noise Gate:** Keep **OFF (`0`)** so natural harp ringout and quiet sympathetic resonances decay organically.
- **CAB / IR Slot:** Load `CelticHarp_KM184_U47.wav` (`LEVEL 84%`, `HPF 55 Hz`), and toggle internal `MOD Chorus` (`DEPTH 16%`) when switching from traditional acoustic airs to contemporary *Vollenweider*-style pieces.
