# Mesa/Boogie Lone Star Classic (`10W/50W/100W` + Cascaded Drive) Routing Guide

This guide documents Ultrarig signal-chain routing, **Channel 1 Tweed Clean Headroom** vs. **Channel 2 Cascaded `Gain + Drive`**, `10W Class-A` / `50W` / `100W` rectifier sag switching, **BB Preamp / EP Booster** stacking, `Celestion Black Shadow C90` speaker IR matching, and hardware preset mappings modeled after the **Mesa/Boogie Lone Star Classic** (*Andy Timmons*, Texas blues-fusion & studio rock).

---

## Amplifier Topology & Cascaded `Gain + Drive` Physics

Unlike the scooped high-gain Dual Rectifier or stiff Mark IIC+, the **Mesa Lone Star Classic** marries vintage **Blackface/Tweed warmth** with a lush, vocal cascaded-tube overdrive channel powered by **4x `6L6`** (or `EL34`) output tubes and a `5U4G` tube rectifier:

- **Channel 1 (Texas Clean Headroom & Pedal Platform):** Massive, piano-like clean punch with warm $180\text{ Hz}-420\text{ Hz}$ chest body (`Tweed` spongy voltage toggle softens pick attack like a 1959 Bassman!). Takes **BB Preamp**, **Tube Screamer**, and **Klon** pedals transparently without harsh fizz.
- **Channel 2 (`Gain` + `Drive` Cascaded Stages + `Thick / Normal / Thicker` Switch):**
  - Instead of one single gain pot, Ch2 feeds `Gain` (Stage 1) into a switchable extra tube stage controlled by **`Drive`** (Stage 2).
  - **The Lone Star Mud-Avoidance Rule (`Bass` Low When `Drive` Is ON!):** Just like a Mark-series Mesa, the Lone Star's passive tone stack sits *before* its gain stages! Leaving `Bass` cranked above **`45–50%`** on Channel 2 turns distorted power chords and neck-pickup leads flubby and wooly. Keeping Ch2 **`Bass` between `22%` and `38%`** while pushing **`Mid` (`45–58%`)** and **`Treble` (`62–72%`)** gives crisp, vocal Andy Timmons singing sustain!
- **`10W` / `50W` / `100W` & `Tube / Diode` Rectifier Switching:**
  - **`100W` Silicon Diode:** Maximum tight low-end headroom for Ch1 cleans and big rock solos.
  - **`50W` `5U4` Tube Rectifier:** Adds creamy elastic compression and blooming touch-dynamics on blues-fusion phrasing.
  - **`10W` Single-Ended Class-A:** Pushes early even-order harmonics and warm output transformer sag.
- **Open-Back `Celestion C90 (MC-90 Black Shadow)` vs. `V30` Speaker IRs:** Stock Lone Star combos load **Celestion C90 (`90W` Classic Lead 80 variant)** open-back speakers — giving smoother `2.4 kHz` mids and bigger open-back sparkle than compressed closed-back V30s.

---

## Recommended Ultrarig Lone Star Chain

```
[Alder/Ash Superstrat (AT-1 Bridge / Cruiser Neck-Mid) OR ES-335 / Tele]
   │
   ▼
[Pre-Amp Sweetener & Drive Stack]
   ├─► Xotic EP Booster (+3 dB always-on low-mid sparkle)
   └─► Xotic BB Preamp / Tube Screamer (Gain 25–40%, Vol 70%, Bass 45%, Treb 55%) ──► Ch1 OR Ch2!
   │
   ▼
[Mesa Lone Star Preamp Model]
   ├─► Ch1 (Clean/Tweed): Gain 42–55%, Bass 54%, Mid 50%, Treb 62%, Pres 58%
   └─► Ch2 (Drive Lead): Gain 52%, Drive 48–62%, Bass 28–38% (LOW!), Mid 52%, Treb 66%, Thick ON
   │
   ▼
[50W 6L6 + 5U4 Tube Rectifier Stage] ──► Output Master 45–58% + Warm Spring Reverb (24% Mix)
   │
   ▼
[Mesa 2x12 Open-Back C90 Black Shadow Cab IR] ──► SM57 + Coles 4038 / U47 Blend (LPF 8.2 kHz)
   │
   ▼
[Post-Cab Dual Stereo Delay Matrix] ──► Andy Timmons Dual Halo Delay (L: 375 ms / R: 500 ms)
```

### The Andy Timmons `Ch1 + BB Preamp` Secret
Surprisingly, many Lone Star players get their clearest, punchiest crunch tone *not* from maxing Channel 2's `Drive`, but by running **Channel 1 (`Tweed` spongy mode, `Gain 52%`)** pushed by a **BB Preamp** or **Tube Screamer**! Reserve **Channel 2 (`Bass 28%`, `Thick/Thicker`)** for liquid, violin-like neck-pickup legato leads.

---

## Parameter Specifications

| Stage / Parameter | Ch 1 (`EP` Texas Clean) | Ch 1 + `BB` Crunch | Ch 2 (`Drive` Singing Lead) | Technical Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Pre-Amp Pedals** | `EP Booster` (`+3 dB`) | `BB Preamp` (`Gain 38%`) | Optional `TS/EP` (`Gain 15%`) | Adds harmonic sparkle without muddying low strings |
| **Preamp Gain** | $38\% - 50\%$ | $48\% - 58\%$ (`Tweed`) | `Gain 50%` + `Drive 52–65%` | Balances elastic headroom with cascading solo compression |
| **Bass (Pre-Clipping!)** | $52\% - 60\%$ | $46\% - 54\%$ | **$24\% - 36\%$** (`Critical!`) | Prevents wooly mud on Ch2 since tone stack sits pre-clip |
| **Middle** | $48\% - 56\%$ | $54\% - 62\%$ | $48\% - 58\%$ | Fills out sweet single-coil/Cruiser vocal body |
| **Treble** | $60\% - 68\%$ | $60\% - 66\%$ | $62\% - 72\%$ | Supplies pick snap and harmonic clarity ahead of Ch2 Drive |
| **Presence** | $55\% - 62\%$ | $56\% - 64\%$ | $52\% - 62\%$ | Adjusts open-back power-amp chime (`higher on Ch1`) |
| **Power & Rectifier** | `100W Diode` (Sparkle) | `50W 5U4 Tube` (Sag) | `50W 5U4 Tube` (`Thick ON`) | Chooses crisp clean punch vs. blooming blues compression |
| **Cab IR Blend** | `2x12 Open C90` (`U47`) | `2x12 C90` (`SM57+R121`) | `2x12 C90 + 2x12 V30` Blend | Smooth, round open-back Texas chime without $4\text{ kHz}$ harshness |
| **Post-Cab HPF / LPF** | $75\text{ Hz} / 9.5\text{ kHz}$ | $80\text{ Hz} / 8.2\text{ kHz}$ | $85\text{ Hz} / 7.8\text{ kHz}$ | Keeps mix clean alongside bass guitar and drums |

---

## Curated Ultrarig Scenes

### 1. Cry for You Singing Texas Solo (`BB` + Ch1 Tweed / Ch2)
- **Target Use:** Emotional melodic rock/fusion leads (`AT-1` humbucker / single-coils) with expressive pick-dynamics and shimmering delay halos.
- **Chain:** `EP Booster (+3 dB)` → `BB Preamp (Gain 32%, Vol 72%, Bass 46%, Treb 56%)` → `Lone Star Ch1 Tweed (Gain 50%, Bass 48%, Mid 58%, Treb 64%, Pres 60%, 50W Tube)` → `2x12 C90 Black Shadow IR (SM57 + R121)` → `Dual Halo Tape Delay (375 ms / 500 ms, LPF 3.0 kHz, Mix 26%)` → `Spring/Plate (1.6 s)`.
- **Character:** Dynamic, vocal, edge-of-breakup sustain that cleans up smoothly at lighter pick angles and roars on bends.

### 2. Ch2 Liquid Fusion Violin Lead (`Bass 28%` Secret!)
- **Target Use:** Smooth legato scalar runs, high-register sustained chords, and dark neck-pickup jazz-rock soloing.
- **Chain:** `Lone Star Ch2 (Gain 52%, Drive 62%, Thick ON, Bass 28%, Mid 54%, Treb 68%, Pres 58%, 50W 5U4)` → `2x12 C90 + V30 IR` → `Micro-Pitch (±6 cents, 16% Mix)` → `Stereo Tape Delay (390 ms, Mix 24%)`.
- **Character:** Creamy, zero-fizz tube compression with tight low strings and zero neck-pickup mud.

### 3. Austin `100W` Glassy Clean & Slapback Country-Soul
- **Target Use:** Sparkling clean arpeggios, Texas shuffle chords, and ambient clean ballads.
- **Chain:** `EP Booster` → `Lone Star Ch1 Normal (Gain 40%, Bass 56%, Mid 50%, Treb 64%, Pres 62%, 100W Diode)` → `2x12 C90 + U47 Close IR` → `Tube Spring Reverb (28%)` → `Short Analog Slap (115 ms, 18% Mix)`.
- **Character:** Giant, open Blackface clean punch with thicker low-mid richness than a Twin Reverb.

### 4. `10W` Class-A Late-Night Tweed Studio Grind
- **Target Use:** Recording gritty, dynamic blues licks (`ES-335` / `Tele`) with warm transformer bloom.
- **Chain:** `Lone Star Ch1 Tweed 10W Class-A (Gain 68%, Bass 42%, Mid 60%, Treb 62%)` → `1x12 / 2x12 C90 + Jensen Blend IR` → `Short Studio Room (1.0 s)`.
- **Character:** Chewy, touch-sensitive even-order saturation straight out of an old Texas studio.

---

## Hardware Controller & Preset Mapping

### M-VAVE Tank-G / Tank-B (Texas Blues-Fusion Rig)
- **Slot A (Booster/OD):** Engage a warm transparent boost/overdrive (**BB / Bluesbreaker / Klon**: `DRIVE 32%`, `TONE 56%`, `VOL 72%`) ahead of clean-edge amp modeling for Andy Timmons dynamic grind.
- **Slot B (Amp):** Select **Clean US / Blackface-to-Mesa Clean** (`GAIN 48%`, `BASS 46%`, `MID 56%`, `TREB 64%`) — if running a Mesa high-gain model for Ch2 leads, drop **`BASS` down to `28–35%`**!
- **Slot E (Cab IR):** Load a **`Mesa_2x12_C90_BlackShadow.wav` IR (`HPF 80 Hz`, `LPF 8.2 kHz`)** for smooth open-back Texas chime.
- **Slot F (Delay/Reverb):** Warm Dual/Tape Delay (`375 ms` or `480 ms`, `MIX 24%`) + `Spring/Hall Reverb` (`MIX 22%`).

### M-VAVE Black Box (Dual-Mode Clean & Liquid Lead Rig)
- **Noise Gate:** Keep **OFF (`0`)** on Ch1 Clean/Tweed scenes; set light (`24–32`) on Ch2 high-Drive solos so expressive finger-vibrato decays never cut prematurely.
- **USB Ultrarig Pairing:** Send Black Box's `C90 2x12` Texas crunch cleanly into Ultrarig's **Dual Halo Stereo Delay (`375 ms / 500 ms` + subtle `BBD modulation`)** for instant studio album polish.
