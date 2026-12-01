# Dynamic Multi-Band Palm-Mute Thump Control (Andy Sneap C4 Technique)

This guide covers Ultrarig post-cab **Dynamic Multi-Band Low-Mid Compression** (inspired by *Andy Sneap's* classic Waves C4 metal-guitar trick), isolating the $85\text{ Hz} - 230\text{ Hz}$ palm-mute boom zone so chunky chugs stay razor-tight while open power chords remain full, warm, and un-scooped.

---

## Why Static EQ Fails on Palm-Muted Metal Guitars

High-gain 4x12 cabinets (`Mesa OS Recto`, `Engl Pro`, `Marshall 1960`) naturally exhibit a massive acoustic excursion peak between **$100\text{ Hz}$ and $220\text{ Hz}$** whenever a guitarist mutes the low strings with the palm of the picking hand:

- **The Static EQ Trap:** Cutting $-5\text{ dB}$ at $140\text{ Hz}$ with a normal static graphic or parametric EQ successfully stops palm-mute mud — *but it also hollows out every open chord, melodic lead, and clean/crunch passage*, leaving the guitar sounding thin and nasal whenever you lift your palm off the bridge.
- **Dynamic Multi-Band Solution (`95 Hz - 220 Hz` Active Band):** By placing a **4-band dynamic compressor / dynamic EQ** *after* the cabinet IR and targeting **only the low-mid thump band (`85–230 Hz`)**, the band rests at **$0\text{ dB}$ gain reduction** during open chords, tremolos, and solos. The instant a heavy palm mute spikes $140\text{ Hz}$ cabinet boom past threshold, the band clamps down `-3 dB` to `-6 dB` smoothly in `8–15 ms` and releases cleanly before the next pick stroke.
- **Preserving Sub-Kick Separation (`80 Hz HPF` + `140 Hz Clamp`):** Combining a standard `80 Hz` post-cab High-Pass Filter with dynamic $95\text{ Hz}-220\text{ Hz}$ clamping creates clean headroom for the kick drum and bass guitar without sacrificing perceived guitar weight.

---

## Recommended Ultrarig Post-Cab Dynamic Matrix

```
[High-Gain Amp (5150 / Dual Rectifier / Herbert / JCM800) + 4x12 Cab IR]
   │
   ▼
[Post-Cab Sub Trim] ──► HPF 78–85 Hz (18 dB/oct) + Optional LPF 7.8 kHz
   │
   ▼
[4-Band Multi-Band Compressor / Dynamic EQ]
   ├─► Band 1 (Sub < 90 Hz): Bypassed / Tight HPF handles this
   ├─► Band 2 (Palm-Mute Thump: 90 Hz – 225 Hz) ──► ACTIVE CLAMP!
   │      Threshold: Set so open chords = 0 to -0.5 dB GR | Palm Mutes = -3.5 to -6.0 dB GR
   │      Ratio: 3.5:1 | Attack: 8–14 ms | Release: 75–120 ms (Fast tempo recovery!)
   ├─► Band 3 (Midrange Body: 225 Hz – 2.6 kHz) ──► BYPASS (0 dB GR keeps mids natural!)
   └─► Band 4 (Pick Fizz > 2.6 kHz) ──► Optional gentle -1.5 dB clamp @ 4.0 kHz only on harsh riffs
   │
   ▼
[Post-Dynamics Master Output / Parallel Time Effects]
```

### Attack & Release Calibration Rule
- **Attack too fast (`<2 ms`):** Kills the initial wooden *knock* of the palm mute, making chugs feel flat and synthetic. Set **`Attack` between `8 ms` and `14 ms`** so the very front edge of the pick-palm thump hits hard, then gets tightened immediately afterward.
- **Release synced to Riff Tempo (`70–130 ms`):** Make sure the gain-reduction meter snaps back to `0 dB` cleanly *before* the next open chord hits — otherwise lingering compression steals weight from non-muted notes.

---

## Parameter Specifications

| Parameter | Standard `6-String` (`Drop D/C`) | Extended `7/8-String` (`Drop A/F#`) | Mixing & Acoustic Purpose |
| :--- | :--- | :--- | :--- |
| **Post-Cab HPF** | $80\text{ Hz} - 85\text{ Hz}$ ($18\text{ dB/oct}$) | $72\text{ Hz} - 80\text{ Hz}$ ($18\text{ dB/oct}$) | Clears kick-sub territory before dynamic processing |
| **Active Thump Band Low** | $90\text{ Hz}$ | $78\text{ Hz} - 85\text{ Hz}$ | Captures the fundamental $4\times12$ boom peak cleanly |
| **Active Thump Band High** | $215\text{ Hz} - 240\text{ Hz}$ | $190\text{ Hz} - 220\text{ Hz}$ | Upper boundary; stops compression from sucking out `250–400 Hz` chord warmth |
| **Threshold** | $-24\text{ dB}$ to $-16\text{ dB}$ | $-26\text{ dB}$ to $-18\text{ dB}$ | Calibrated strictly so only muted chugs cross threshold |
| **Ratio / Range** | $3.5:1$ (Max GR $-5.5\text{ dB}$) | $4.0:1$ (Max GR $-6.5\text{ dB}$) | Bounds maximum dip so heavy chugs don't sound weirdly scooped |
| **Attack Time** | $8\text{ ms} - 14\text{ ms}$ | $6\text{ ms} - 11\text{ ms}$ | Lets percussive pick snap pass before clamping box bloom |
| **Release Time** | $75\text{ ms} - 115\text{ ms}$ | $60\text{ ms} - 95\text{ ms}$ | Rapid recovery for 16th-note gallops and alternate-picked triplets |
| **Upper Bands (`3 & 4`)** | Bypassed (or $-1.5\text{ dB}$ @ `4 kHz`) | Bypassed (or `-2 dB` @ `3.8 kHz`) | Keeps core midrange untouched while optional high band tames bright fizz |

---

## Curated Ultrarig Scenes

### 1. Classic Andy Sneap "C4" Dual-Rectifier / 5150 Chug Tamer
- **Target Use:** Modern thrash, melodeath, and groove metal (`Testament`, `Megadeth`, `Machine Head`, `Killswitch` style).
- **Chain:** `Mesa Dual Rectifier / 5150 + Oversized V30 4x12 IR` → `82 Hz HPF` → `Dynamic Band (95–225 Hz: Ratio 3.8:1, Atk 10 ms, Rel 90 ms, Max GR -5.5 dB)` → `LPF 7.8 kHz`.
- **Character:** Massive, chest-rattling wall on open power chords that turns laser-tight the instant palm mutes kick in.

### 2. 8-String Djent Sub-Bloom Guard (`Drop F# / E`)
- **Target Use:** Extended-range progressive metal where low-string octave jumps clash with crisp high chords.
- **Chain:** `Diezel Herbert / Savage + Front-Loaded V30 IR` → `75 Hz HPF` → `Dynamic Band (80–205 Hz: Ratio 4.2:1, Atk 7 ms, Rel 75 ms, Max GR -6 dB)` → `Sidechain Gate Pre-Amp (-44 dB)`.
- **Character:** Prevents extended-range sub-harmonics from burying the bass guitar during syncopated djent breakdowns.

### 3. Live Dual-Guitar Stage Un-Muddifier
- **Target Use:** Two-guitar live bands using massive closed-back cab IRs on resonant club PA subwoofers.
- **Chain:** `Any British/US High-Gain IR` → `85 Hz HPF` → `Dynamic Band (100–240 Hz: Ratio 3:1, Atk 12 ms, Rel 110 ms, -4 dB target)` + `Dynamic Upper-Fizz Band (>3.5 kHz: -2 dB)`.
- **Character:** Keeps live wedge and PA sound crystal clear regardless of room acoustics.

### 4. Thick Blues-Rock Neck-Pickup Humbucker Tamer
- **Target Use:** Warm mahogany Les Pauls (`Neck PAF`) through breaking-up Plexi/Jubilee amps where low strings wool out on riffs.
- **Chain:** `Marshall Plexi/Jubilee + Greenback IR` → `75 Hz HPF` → `Gentle Dynamic Band (95–210 Hz: Ratio 2.5:1, Atk 14 ms, Rel 130 ms, -3.5 dB max)`.
- **Character:** Lets fat neck-pickup bends sing warmly while automatically tightening low-E/A riffing.

---

## Hardware Controller & Preset Mapping

### M-VAVE Tank-G / Tank-B (Manual Thump Approximation + Ultrarig Finishing)
Compact hardware units lack per-band post-cab dynamic compression:
- **Hardware Tip:** Set Tank-G/Tank-B `PRE-OD` (`Drive 0–5%`, `Tone 58%`) ahead of the amp to tighten sub-100 Hz input energy *before* clipping, and keep post-cab `BASS` slightly conservative (`45–48%`).
- **Ultrarig Finishing:** Route Tank-G / Black Box USB audio straight into **Ultrarig's 90–225 Hz Dynamic Multi-Band Clamp** (`Atk 10 ms`, `Rel 90 ms`, `-5 dB max GR`) — achieving the exact Andy Sneap studio guitar glue live and in recordings.
