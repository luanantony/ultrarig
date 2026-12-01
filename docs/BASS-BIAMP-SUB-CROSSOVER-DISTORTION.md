# Bass Bi-Amp Sub-Crossover & Parallel Grit Routing Guide

This guide details Ultrarig frequency-split **Bi-Amp Bass** routing (`Linkwitz-Riley 24 dB/oct` crossover), sub-fundamental preservation (`<160 Hz` Clean Path), aggressive parallel overdrive/distortion (`>160 Hz` Grit Path like **Darkglass Microtubes B7K / Alpha·Omega** and **Billy Sheehan / Geddy Lee** rigs), phase-coherent summation, and hardware mappings.

---

## Why Frequency-Split Bi-Amp Beats Inline Bass Overdrive

Running a bass guitar straight through a guitar distortion pedal or heavy fuzz destroys fundamental weight (`30 Hz - 110 Hz`) while generating ugly intermodulation flutter whenever low-B (`30.9 Hz`) or drop-A strings ring alongside intervals:

- **Dedicated Clean Sub-Foundation (`32 Hz - 160 Hz`):** A clean, tightly compressed low-pass band carries pure fundamental weight (`1176` / `Opto` 4:1–6:1 compression) through a warm DI preamp (`Neve 1073` / `Noble Tube DI`) — zero fuzz, zero speaker-cab phase smear, locked dead-center for PA subwoofers.
- **Independent Upper-Harmonic Grit Path (`160 Hz - 6.5 kHz`):** High-passing the distortion input at **$140\text{ Hz} - 220\text{ Hz}$** strips out sub-bass energy *before* clipping diodes or tube stages saturate. As a result, `B7K`, `SansAmp`, `RAT`, or `Big Muff` grit attacks only the string harmonics and midrange growl ($450\text{ Hz} - 3.2\text{ kHz}$) with razor-sharp piano clank.
- **Linkwitz-Riley 24 dB/oct Crossover & Phase Alignment:** Unlike loose 6 dB/oct filters that smear crossover zones, a `24 dB/oct Linkwitz-Riley` (or linear-phase FIR split) ensures both bands sit **in phase** at the crossover frequency ($f_c \approx 160\text{ Hz}$) and sum flat without a `160 Hz` volume bump or suckout.
- **Post-Drive Cab IR Strictly on the Grit Bus:** Running the **Grit Path** through a tight `Ampeg 8x10` or `4x10 + SM57/MD421` IR (`LPF 5.8 kHz`) tames buzzy diode fizz cleanly, while keeping the **Clean Sub Path** direct/DI preserves chest-rattling low-octave solidity.

---

## Recommended Ultrarig Bi-Amp Crossover Chain

```
[Active/Passive 4/5-String Bass -> Optional Input Gate (-55 dB)]
   │
   ├──► [LOW BAND (<160 Hz): Clean Sub Foundation]
   │       ├─► Linkwitz-Riley LPF @ 160 Hz (24 dB/oct) + Sub-Protect HPF @ 32 Hz
   │       ├─► Heavy Clean Leveler (VCA/FET 5:1, Atk 12 ms, Rel 140 ms)
   │       ├─► Warm Tube DI (Noble / 1073, +1.5 dB @ 65 Hz, Zero Clipping)
   │       └─► Phase Check (0° / 180° + 0.1–0.6 ms Trim to match Grit Cab IR!) ──┐
   │                                                                              ▼
   └──► [HIGH BAND (>160 Hz): Aggressive Grit & Clank]                     [Master Bass Sum]
           ├─► Linkwitz-Riley HPF @ 160 Hz (24 dB/oct)
           ├─► Parallel Drive (Darkglass B7K / SansAmp / ProCo RAT / SVT Grit)
           ├─► Mid-Clank Sculpt (+2.5 dB @ 1.2–2.2 kHz, Notch 380 Hz if boxy)
           ├─► 8x10 / 4x10 Bass Cab IR (LPF 5.8 kHz kills high fizz!) ────────────┘
```

### Critical Check: Aligning Clean DI Phase to the Grit Cab IR!
Every cabinet IR adds a small phase shift and latency (`0.2 ms - 1.2 ms`) relative to a direct Clean Sub DI path. Once both bands are active, solo a low-E or open-A note and nudge the **Clean Sub Micro-Delay (`0.05 ms` steps)** or flip polarity (`180°`) until the $100\text{ Hz}-220\text{ Hz}$ chest punch locks at **maximum fullness**. Never skip this check after changing Cab IRs!

---

## Parameter Specifications

| Stage / Parameter | Clean Sub Path (`< f_c`) | Grit / Overdrive Path (`> f_c`) | Technical Purpose |
| :--- | :--- | :--- | :--- |
| **Crossover Frequency ($f_c$)** | LPF $140\text{ Hz} - 180\text{ Hz}$ ($24\text{ dB}$) | HPF $140\text{ Hz} - 180\text{ Hz}$ ($24\text{ dB}$) | Splits true sub weight from clank/distortion region ($160\text{ Hz}$ sweet spot) |
| **Sub-Protect HPF** | $30\text{ Hz} - 36\text{ Hz}$ ($24\text{ dB/oct}$) | — | Prevents PA sub over-excursion on low $B_0$ ($30.9\text{ Hz}$) |
| **Compressor** | $5.0:1$, Atk $10 - 15\text{ ms}$, Rel $140\text{ ms}$ | Optional Light ($2.5:1$) or Drive Limiter | Nails unshakeable low-end consistency like a studio kick-locked bass |
| **Drive / Preamp** | `Noble Tube DI` / Clean Solid-State | `Darkglass B7K` / `RAT` / `SVT Cranked` | Keeps bottom octave clean while saturating string pick attack |
| **Midrange Sculpt** | Flat / Cut $-2\text{ dB}$ @ $250\text{ Hz}$ | Boost $+2.5\text{ dB}$ @ $1.2 - 2.4\text{ kHz}$ | Removes wooly mud and sharpens modern steel-string pick clank |
| **Cabinet IR** | **Bypass (Pure DI)** | `8x10 SVT` or `4x10 Mesa` (`LPF 5.8 kHz`) | Preserves tight DI sub-extension while speaker-smoothing distortion highs |
| **Band Balance** | $0\text{ dB}$ Reference | $-4\text{ dB}$ to $0\text{ dB}$ Blend | Blends seamlessly behind guitars (`-4 dB`) or dominates metal mixes (`0 dB`) |
| **Final Master Bus** | Shared Glue Comp (`2:1`) | Shared Brickwall Limiter ($-1.5\text{ dBFS}$) | Fuses both split bands back into one cohesive bass instrument |

---

## Curated Ultrarig Scenes

### 1. Modern Progressive Metal B7K Clank (Nolly / Dingwall Style)
- **Target Use:** 5-string Drop-A / F#0 djent bass, aggressive pick attack, and cutting through 8-string guitars.
- **Chain:** `Split @ 165 Hz` → *Low:* `32 Hz HPF + FET 5:1 Comp + Noble DI (+2 dB @ 60 Hz)` | *High:* `Darkglass B7K Grunt + Attack Boost` → `4x10 V30/Alu Cab IR (LPF 5.8 kHz, +3 dB @ 1.8 kHz)` → `Phase-Aligned Sum` → `Master Bus 2:1 Glue`.
- **Character:** Ferocious piano-string metallic clank over an immovable, chest-rattling clean sub floor.

### 2. Chris Squire / Geddy Lee SansAmp SVT Studio Growl
- **Target Use:** Rickenbacker 4001 / Jazz Bass classic prog rock, driving pick lines, and melodic fills.
- **Chain:** `Split @ 180 Hz` → *Low:* `Opto LA-2A Leveler (4:1)` | *High:* `SansAmp / Ampeg SVT Driven (Gain 58%)` → `8x10 SVT Dynamic Mic IR` → `Subtle Stereo Chorus (>300 Hz only, 18%)`.
- **Character:** Rich tube harmonic purr with effortless note articulation across the whole neck.

### 3. Billy Sheehan / Royal Blood Octave Fuzz Wall
- **Target Use:** Power-trio / bass-and-drums duos where distorted bass carries both sub weight and guitar-like rhythm riffs.
- **Chain:** `Split @ 150 Hz` → *Low:* `Clean Compressed Sub (5:1) + Optional Subtle Sub-Octave (-16 dB)` | *High:* `Guitar Fuzz / Marshall JCM800 Crunch` → `4x12 Greenback/V30 IR (LPF 6.5 kHz)`.
- **Character:** Huge distorted guitar-amp punch on top while the bass player's fundamental stays 100% locked underneath.

### 4. Dub / Pop Tight Sub + Warm Tube Edge
- **Target Use:** Modern pop, R&B, and funk tracks needing gentle vintage warmth without losing deep sub weight.
- **Chain:** `Split @ 135 Hz` → *Low:* `1073 Clean + Brickwall Safe Limiter` | *High:* `Neve/Tape Light Saturation (+3 dB VU)` → `1x15 Ampeg B-15 Warm IR (LPF 4.2 kHz)`.
- **Character:** Thick, pillowy sub foundation topped by woody mid-bass presence that translates on small laptop/phone speakers.

---

## Hardware Controller & Preset Mapping

### M-VAVE Tank-B / Tank-G (Parallel Blend Workaround)
Since compact hardware blocks run a single serial chain without an internal 2-band Linkwitz-Riley splitter:
- **Tank-B Grit & Mix Trick:** Keep `AMP/PRE` on an SVT/Darkglass drive with moderate gain (`40–48%`), engage `COMP` (`45%`) ahead of it, and use an overdrive block that has a **DRY/BLEND knob** (`BLEND 55%`) — or boost `BASS` (`+3 dB`) post-drive while keeping `CAB IR` (`Ampeg_8x10.wav`, `LPF 5.8 kHz`) active to tame fuzz fizz.
- **External Bi-Amp Hardware Split:** Run a clean Bass DI box straight to FOH/Ultrarig `Low Band` while sending `Parallel Out` into Tank-G/Tank-B (`HPF 160 Hz` + Drive + `4x10/8x10 IR`) into Ultrarig `High Band`.

### M-VAVE Black Box + Ultrarig True Bi-Amp Split
- **Black Box Output:** Set Black Box to **Clean Bypass / Transparent DI** (`AMP OFF` or flat `CAB OFF`) over USB into Ultrarig.
- **Ultrarig Routing:** Let Ultrarig execute the `160 Hz Linkwitz-Riley` split, `5:1 Clean Sub Compression`, `B7K/SVT Grit`, and `Phase-Aligned 8x10 IR` summation in real time with zero phase compromise.
