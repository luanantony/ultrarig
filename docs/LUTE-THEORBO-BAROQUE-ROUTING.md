# Baroque Lute, Archlute & Theorbo Electroacoustic Routing Guide

This guide covers Ultrarig ultra-low-noise signal-chain routing, delicate gut/nylon finger-flesh pluck preservation, extended **Theorbo *Diapason* Bass** balancing ($55\text{ Hz} - 140\text{ Hz}$), shallow ribbed-bowl anti-feedback notches, and hardware preset mappings for **Renaissance/Baroque Lutes** (8–13 courses), **Archlutes**, and **14-course Theorbos**.

---

## Acoustic Physics & Early-Music Amplification Challenges

Unlike steel-string guitars driven by heavy picks, early plucked instruments use low-tension gut, Nylgut, or fluorocarbon double courses strung across an ultra-thin spruce top (`1.5 mm`) over a featherweight ribbed bowl (*yew / maple / rosewood*), plucked softly by bare fingertips (`thumb-under` or delicate *thumb-out*):

- **Ultra-Low Acoustic SPL & Preamp Noise Floor:** A Renaissance Lute produces $10\text{ dB} - 15\text{ dB}$ less acoustic volume than a modern dreadnought. Pushing cheap high-noise guitar preamps or noisy digital compressors injects audible hiss straight into quiet contrapuntal passages. Always engage **clean, transparent preamp staging (`+12 to +18 dB` clean gain)** with zero artificial tube-hiss emulation.
- **Extended Theorbo *Diapason* Bass Strings (`A1 = 55 Hz` / `G1 = 49 Hz` to `E2`):** A 14-course Theorbo adds an extended long neck carrying 6–8 open unfretted bass courses (`diapasons`) whose long, slow-attack harp-like fundamentals dominate the lower octave while treble courses chime softly in the midrange. Over-compressing triggers *pumping* where bass notes push down delicate treble voices!
- **Ribbed Bowl Cavity Boom ($135\text{ Hz} - 220\text{ Hz}$):** Thin ribbed backs coupled through an open carved rose (*rosette*) radiate concentrated low-mid room bloom around $155\text{ Hz}-195\text{ Hz}$ that turns muddy under close condenser mics (`Schoeps CMC64` / `DPA 4099`) or bridge-plate transducers.
- **Zero-Fingernail Warmth vs. Rosin/Flesh Thump:** Because many lutenists play without fingernails, finger pads produce intimate woody warmth (`350 Hz - 1.4 kHz`) with fast transient decay and subtle gut-string finger-slide squeaks (`2.8 kHz - 4.2 kHz`).

---

## Recommended Ultrarig Early-Music Signal Chain

```
[Bridge Soundboard Piezo (K&K/Schatten) OR Low-Noise Condenser Pair (Schoeps MK4/KM184)]
   │
   ▼
[Sub-Rumble Guard & Bowl Notch] ──► HPF 48 Hz (Theorbo) / 75 Hz (Baroque Lute), 18 dB/oct
   │                                + Narrow Cavity Notch @ 155–195 Hz (-3.5 dB, Q 5.0)
   ▼
[Piezo Nasal & Finger-Squeak Trim] ──► Bell -2.8 dB @ 1.15 kHz + Soft De-Ess @ 3.4 kHz (-2 dB max)
   │
   ▼
[Baroque Chamber Body IR (Piezo Only)] ──► Schoeps CMC64 / Neumann U47 + KM184 (78–86% Wet)
   │                                        (Bypass Body IR completely when using real studio mics!)
   ▼
[2-Band Transparent Opto Leveler]
   ├─► Low (<180 Hz Theorbo Diapasons): Gentle 2.4:1, Slow Attack (25 ms) prevents bass pumping!
   └─► High (>180 Hz Lute Courses): Ultra-gentle 1.8:1, Attack 32 ms lifts soft finger notes cleanly
   │
   ▼
[Stone Chapel / Baroque Wood Hall Reverb] ──► 1.8 s - 3.0 s, Pre-delay 28 ms, Wet HPF 190 Hz
```

### Noise Gate & Overdrive Strict Prohibition
**Never engage a noise gate or guitar overdrive** on Renaissance/Baroque Lutes or Theorbos! A noise gate chops off delicate lute *cadences* and lingering open bass *diapasons*, while even mild tube grit destroys the translucent clarity of historical gut/Nylgut polyphony.

---

## Parameter Specifications

| Stage / Parameter | Baroque / Renaissance Lute | 14-Course Theorbo / Archlute | Acoustic / Mixing Purpose |
| :--- | :--- | :--- | :--- |
| **Input HPF** | $72\text{ Hz} - 85\text{ Hz}$ ($18\text{ dB/oct}$) | $46\text{ Hz} - 56\text{ Hz}$ ($24\text{ dB/oct}$) | Protects low *diapason* `G1/A1` bass strings while clearing stage thumps |
| **Ribbed Bowl Notch** | $165\text{ Hz} - 205\text{ Hz}$, $-3.5\text{ dB}$, $Q=5.0$ | $140\text{ Hz} - 175\text{ Hz}$, $-4.0\text{ dB}$, $Q=5.0$ | Controls carved-rose cavity resonance on monitors and close mics |
| **Piezo Bridge Quack** | $1.1\text{ kHz} - 1.35\text{ kHz}$, $-3.0\text{ dB}$ | $950\text{ Hz} - 1.2\text{ kHz}$, $-2.8\text{ dB}$ | Smooths contact transducer woodiness without dulling double-course sparkle |
| **Finger-Squeak Trim** | Dynamic $-2.5\text{ dB}$ @ $3.4\text{ kHz}$ | Dynamic $-2.5\text{ dB}$ @ $3.2\text{ kHz}$ | Softens tied gut-fret slide noise while leaving delicate air untouched |
| **Spruce / Gut Warmth** | $+1.5\text{ dB}$ @ $420\text{ Hz}$ ($Q=1.0$) | $+1.5\text{ dB}$ @ $260\text{ Hz}$ ($Q=1.1$) | Restores intimate wooden chest tone on dry close pickups |
| **Studio Mic IR Mix** | `Schoeps + U47` ($80\%$ Piezo / Bypass Mic) | `U47 + KM184` ($78\%$ Piezo / Bypass Mic) | Simulates matched $50\text{ cm}$ stereo chamber condensers |
| **2-Band Opto Dynamics** | `1.8:1`, Atk $32\text{ ms}$, Rel $240\text{ ms}$ | Low `2.4:1` / High `1.8:1` (Split $180\text{ Hz}$) | Prevents bass *diapasons* from ducking treble melody voices |
| **Noise Gate** | **OFF** | **OFF** | Preserves natural lute sustain down to silence |
| **Reverb** | Chamber Wood / Stone Abbey ($2.0\text{ s}$) | Baroque Stone Chapel ($2.6\text{ s}$, HPF $190\text{ Hz}$) | Surrounds dry treble plucks in historical air while keeping bass crisp |

---

## Curated Ultrarig Scenes

### 1. Bach & Weiss Solo Baroque Chamber (Pure Lute Recital)
- **Target Use:** Solo Baroque suites (*Weiss*, *J.S. Bach BWV 995–1000*), delicate counterpoint, and Dowland fantasias.
- **Chain:** `78 Hz HPF` → `Bowl Notch @ 180 Hz (-3.5 dB)` → `Schoeps CMC64 + U47 Chamber IR (82% Wet)` → `Opto Comp (1.8:1, Atk 34 ms)` → `Intimate Wood Chamber Hall (1.9 s, Pre-delay 26 ms, Wet HPF 190 Hz)`.
- **Character:** Transparent, woody, breathing historical realism where every bass voice and treble ornament reads distinctly.

### 2. Continuo Theorbo Opera Orchestra & Ensemble Cut
- **Target Use:** Supporting baroque violins, harpsichord, cello, and soprano vocals (*Monteverdi / Handel* continuo) in reverberant halls or live stages.
- **Chain:** `50 Hz HPF` → `Notch @ 155 Hz (-4 dB)` → `2-Band Crossover @ 180 Hz` (*Low `2.4:1` Tight Diapasons* / *High `+2 dB @ 2.4 kHz` Crisp Arpeggio Cut*) → `KM184 Close Studio IR (72% Wet)` → `Short Wood Room (1.1 s, Wet HPF 220 Hz)`.
- **Character:** Authoritative harp-like bass foundation with crisp arpeggiated attack that cuts gracefully through strings and harpsichord.

### 3. Renaissance Cathedral & Sacred Echoes (John Dowland)
- **Target Use:** Slow, melancholic pavans (*Lachrimae*), nocturnal solo improvisations, and contemplative early-music film scoring.
- **Chain:** `75 Hz HPF` → `U47 Warm Ribbon/Condenser IR (85% Wet)` → `Opto Leveler (2:1)` → `Stone Cathedral Reverb (3.4 s, Pre-delay 34 ms, Wet HPF 200 Hz, Hi-Damp 4.6 kHz)`.
- **Character:** Singing, spiritual stone-abbey decay without washing out contrapuntal inner voices.

### 4. Modern Ambient Theorbo & Micro-Pitch Soundscape
- **Target Use:** Contemporary experimental lute/theorbo fusion (*Jozef van Wissem* / ambient minimalist cinema).
- **Chain:** `50 Hz HPF` → `Coles 4038 Warm IR` → `Gentle Micro-Detune (±5 cents, 16% Mix)` → `Warm BBD Echo (395 ms, LPF 2.4 kHz, 22% Mix)` → `Lush Dark Hall (4.8 s)`.
- **Character:** Enveloping, meditative soundscapes anchored by deep natural gut *diapasons*.

---

## Hardware Controller & Preset Mapping

### M-VAVE Tank-G / Tank-B (Early-Music Acoustic Stage DI)
- **Gain Staging Alert:** Because lutes and theorbos are very quiet acoustically, plug into an external low-noise **preamp/buffer** before Tank-G if using passive soundboard piezos (`K&K`/`Schatten`) so you don't max out digital gain!
- **Slot A (Comp):** Keep very light (`COMP 18%`, `TONE 46%`) — heavy compression brings up cable/preamp hiss and swallows *diapason* balance.
- **Slot B (Amp/Preamp):** Bypass all guitar amps; use **Acoustic Flat Clean Preamp** (`GAIN 5%`, `BASS 46%`, `MID 48%`, `TREB 50%`).
- **Slot E (CAB / IR):** Load a warm **Schoeps / U47 Chamber Body IR** (`MIX 82%`, `LPF 9.5 kHz`).
- **Slot F (Delay/Reverb):** Warm Timber/Abbey Hall Reverb (`DECAY 58%`, `MIX 28%`) — keep Delay OFF for traditional repertoire.

### M-VAVE Black Box (Quiet Recital & Continuo Mode)
- **Noise Gate:** **Strictly OFF (`0`)** — any threshold above zero interrupts ultra-quiet lute finger strokes.
- **CAB / IR Slot:** Load `BaroqueLute_Schoeps_Chamber.wav` (`LEVEL 84%`, `HPF 52 Hz` for Theorbo / `75 Hz` for Lute) to transform sterile bridge piezos into open concert acoustics straight to FOH.
