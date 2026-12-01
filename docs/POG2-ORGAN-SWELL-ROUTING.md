# Polyphonic Organ Synth & Attack-Slider Pads (`POG2 / B9` Style) Guide

This guide documents Ultrarig polyphonic **4-Octave Drawbar Organ Synthesis** (`-2 / -1 / Dry / +1 / +2` voices), **`Attack` Envelope Swell Slider** transient erasure, resonant low-pass + **`Detune` Chorus** voicing, **Leslie 122/147 Rotary Speaker** pairing, and hardware preset mappings modeled after **EHX POG2** and **B9/C9 Organ Machine** workflows.

---

## Polyphonic Drawbar & Attack-Envelope Physics

Standard monophonic octavers glitch badly on barre chords, and raw `+1/+2 Octave` shifters sound sharp, banjo-like, and metallic unless conditioned with three synthesis stages:

- **4-Octave Polyphonic Drawbars (`-2 / -1 / Dry / +1 / +2`):** Unlike Hammond drawbars that include odd harmonic `5ths` (`+7` and `+19` semitones), stacking pure **clean polyphonic octaves (`-2 Oct`, `-1 Oct`, `Dry`, `+1 Oct`, `+2 Oct`)** inside an FFT/granular engine builds giant pipe-organ, cathedral brass, and string-pad voicings across full 6-string chords with zero tracking glitch.
- **The `Attack` Envelope Swell Slider (`0 ms -> 350 ms`):** Removing the guitar's sharp pick transient *before* or *across* the octave voices eliminates the "12-string plucked guitar" sound completely. Setting **`Attack` between `65 ms` and `240 ms`** lets chords bloom like bowed orchestral strings or sustained cathedral organ pipes!
- **`2-Pole / 4-Pole` Low-Pass Filter (`LPF` + Resonance `Q`):** Polyphonic `+2 Octave` (`+24 semitones`) artifacts create piercing aliasing grit above `5.5 kHz`. Sweeping a **musical Resonant Low-Pass Filter (`Cutoff 1.4 kHz – 4.2 kHz`, `Q 15–35%`)** trims digital whistle into velvety analog synth warmth.
- **`Detune` Chorus + `Leslie 122` Horn/Drum Saturation:** Adding subtle **`±6 to ±12 cents` Detune** thickens stacked octaves into orchestral chorus strings, while feeding the entire organ mix into a **lightly overdriven `Leslie 122` Rotary Speaker IR (`Drive 25%`, Slow/Fast Speed)** unlocks dead-on *Deep Purple / Procol Harum / Doors* B3 realism!

---

## Recommended Ultrarig Organ & Synth-Pad Chain

```
[Neck Humbucker / Warm Single-Coil (Tone Rolled Back to 7–8/10)]
   │
   ▼
[Pre-Tracking Sustainer] ──► Opto Compressor (Ratio 4:1, Atk 12 ms, Rel 240 ms)
   │                          (Holds quiet chord sustain steady above Attack-Swell floor!)
   ▼
[Polyphonic Multi-Octave Drawbar Engine (`100%` Clean Poly)]
   │  Voices: Sub -2 (0–40%) | Sub -1 (35–80%) | Dry (0–70%) | +1 Oct (45–85%) | +2 Oct (15–55%)
   │  Attack Slider: 0 ms (B3 Organ Click!) | 90–280 ms (Bowed String / Synth Pad!)
   ▼
[Resonant Low-Pass + Detune Stage] ──► LPF Cutoff (1.6–4.2 kHz, Q 25%) + Detune (±8 cents)
   │
   ▼
[Rotary / Tube Amp Platform (SKIP Dark 4x12 Guitar Cabs on Pipe Organ!)]
   ├─► Mode A (B3 Jazz/Rock Organ): Warm Tube Grit (Drive 25%) -> Leslie 122 Rotary Cab IR
   └─► Mode B (Pipe Organ / String Pad): FRFR / Full-Range Studio Console (Zero Guitar Cab LPF!)
   │
   ▼
[Stereo BBD Chorus & Cathedral Reverb] ──► Large Hall (3.8 s - 6.0 s, Wet HPF 160 Hz)
```

### Routing Rule: `Leslie 122` for B3 Rock vs. `FRFR` for Cathedral Pipe Organ
If building a **B3 Hammond rock organ**, route the POG2 output into a **warm breaking-up amp + `Leslie 122` Rotary Speaker IR** (`LPF 5.8 kHz`) so upper harmonics grit authentically like Jon Lord (`Deep Purple`). If building **cathedral pipe organs or lush string pads**, bypass guitar speakers completely (`FRFR`) so `+2 Octave` air shimmers clearly up to `4.5 kHz`.

---

## Parameter Specifications

| Stage / Parameter | Hammond B3 Rock Organ | Cathedral Pipe Organ | Bowed Violin / String Pad | Technical Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Pre-Comp Ratio / Atk** | `4.0:1`, Atk `10 ms` | `4.5:1`, Atk `15 ms` | `5.0:1`, Atk `12 ms` | Sustains chords smoothly through long slow-attack swells |
| **Dry Voice Level** | $65\% - 80\%$ (Percussion Click!) | $45\%$ | **$0\% - 15\%$** (Hide Guitar!) | Keeps B3 key-click attack (`Dry`) or removes pick sound (`Pad`) |
| **`-2 Oct` / `-1 Oct` Sub** | `-2: 15%` / `-1: 65%` | `-2: 55%` / `-1: 75%` | `-2: 0%` / `-1: 40%` | Builds massive cathedral `16'` / `32'` pedal bass foundation |
| **`+1 Oct` / `+2 Oct` Upper** | `+1: 75%` / `+2: 35%` | `+1: 70%` / `+2: 65%` | `+1: 85%` / `+2: 45%` | Adds bright `4'` / `2'` pipe stops and upper violin harmonics |
| **Attack Swell Slider** | $0\text{ ms}$ (Crisp Key Click) | $35\text{ ms} - 75\text{ ms}$ | **$140\text{ ms} - 280\text{ ms}$** | Erases plucked transient into smooth string-bow swell |
| **Resonant LPF Cutoff** | $2.8\text{ kHz}$ (`Q 22%`) | $3.8\text{ kHz}$ (`Q 15%`) | $2.2\text{ kHz}$ (`Q 28%`) | Strips synthetic upper aliasing on `+2 Oct` notes cleanly |
| **Detune Chorus** | `OFF` (Leslie handles spin!) | `Medium` ($\pm 7\text{ cents}$) | **`High`** ($\pm 11\text{ cents}$) | Thickens multi-octave unison voices into ensemble section |
| **Cab / Rotary IR** | **`Leslie 122`** (`Drive 28%`) | `FRFR` / `Neve 1073 Console` | `FRFR` + `Tape 15 ips` | Adds classic spinning horn dispersion vs. wide hi-fi pipe air |
| **Reverb** | Warm Spring/Room ($1.6\text{ s}$) | **Cathedral Hall ($5.2\text{ s}$)** | Lush Shimmer Hall ($4.8\text{ s}$) | Places synth-organ voices inside authentic acoustic spaces |

---

## Curated Ultrarig Scenes

### 1. Whiter Shade of Pale / B3 Rotary Rock Organ
- **Target Use:** Classic 60s/70s rock organ chords (`Procol Harum`, `The Doors`), soulful gospel swells, and gritty `Deep Purple` comping.
- **Chain:** `Pre-Comp (4:1)` → `POG Voices (Dry 70%, -1 Oct 65%, +1 Oct 75%, +2 Oct 30%, Attack 0 ms)` → `LPF 2.8 kHz` → `Warm Tube Preamp (Drive 28%)` → `Leslie 122 Rotary Cab IR (Exp-Mapped Speed: 1.4 Hz Slow / 5.8 Hz Fast)` → `Short Studio Plate (1.4 s)`.
- **Character:** Thick, growling B3 drawbar warmth complete with spinning rotary horn dispersion and authentic key-click punch.

### 2. Notre-Dame Cathedral Pipe Organ (`32-Foot` Sub Pipes)
- **Target Use:** Dramatic classical intros (*Toccata*), funeral doom atmospheres, and massive soundtrack organ chords.
- **Chain:** `Pre-Comp (4.5:1)` → `POG Voices (-2 Oct 60%, -1 Oct 80%, Dry 40%, +1 Oct 70%, +2 Oct 65%, Attack 55 ms)` → `Detune (±7 cents)` → `LPF 3.8 kHz` → `FRFR Console Preamp (35 Hz HPF!)` → `Grand Stone Cathedral Hall (5.5 s, Pre-delay 35 ms)`.
- **Character:** Monumental architectural scale spanning sub-bass pedal pipes to shimmering upper ranks.

### 3. Slow-Attack Bowed String Orchestra (`Dry 0%`)
- **Target Use:** Ambient intros, worship/cinematic chord pads, and lush orchestral swells behind acoustic guitars or vocals.
- **Chain:** `Pre-Comp (5:1)` → `POG Voices (Dry 0%, -1 Oct 42%, +1 Oct 85%, +2 Oct 45%, Attack 210 ms!)` → `Detune (±11 cents)` → `LPF 2.1 kHz (Q 26%)` → `15 ips Tape Warmth` → `Lush Shimmer Hall (4.8 s)`.
- **Character:** Completely erases guitar identity, turning simple triads into an expressive 20-piece string section.

### 4. Jack White / St. Vincent Glitch-Octave Fuzz (`+1 / -1` Square)
- **Target Use:** Massive, jagged indie-rock riffs (`Blue Orchid`, *Seven Nation Army* solo bassline) with huge octave authority.
- **Chain:** `POG Voices (-1 Oct 85%, Dry 90%, +1 Oct 60%, Attack 0 ms)` → `Big Muff / Fuzz Face` → `Marshall Plexi / Tweed Crunch` → `4x12 Greenback + 1x15 IR (LPF 6.8 kHz)`.
- **Character:** Razor-tight polyphonic octave tracking slammed straight into roaring vintage fuzz.

---

## Hardware Controller & Preset Mapping

### M-VAVE Tank-G / Tank-B (Swell & Organ Simulation Tips)
Compact units lack polyphonic 4-octave drawbars natively:
- **External POG2 / Sub-N-Up Placement:** Plug a physical polyphonic octaver (`POG2` / `Nano POG` / `TC Sub'n'Up`) **before** Tank-G (`Slot B Clean/Edge Amp` + `Slot D Rotary/Tremolo` + `Slot F Hall Reverb`).
- **Ultrarig Polyphonic Organ Engine:** Send compressed clean USB guitar directly into **Ultrarig's Multi-Octave + Attack Swell + Leslie 122 Matrix** for full zero-glitch polyphonic drawbar orchestration!
