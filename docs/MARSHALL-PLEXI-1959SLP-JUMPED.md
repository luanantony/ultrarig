# Marshall 1959SLP 100W Super Lead (Jumped Channels + `90V` Variac Sag) Guide

This guide covers Ultrarig signal-chain routing, **Channel I (`Bright`) + Channel II (`Normal`) physical jumpering**, **`90V` Variac brown-sound bias sag**, non-master-volume `EL34` phase-inverter overdrive, `4x12 G12M-25 Greenback` cone breakup IRs, and hardware preset mappings modeled after the **1968 Marshall 1959SLP 100W Super Lead ("Plexi")** (*Jimi Hendrix*, *Eddie Van Halen*, *Angus Young*, *Duane Allman*).

---

## Amplifier Topology: Jumped Channels & Non-Master-Volume Saturation

Unlike a cascaded `JCM800 2203` or modern multi-channel amp, a 4-input **1968 Marshall 1959SLP Super Lead** has *zero* master volume and only two parallel preamp stages feeding a roaring quad of **`EL34`** power tubes:

- **Jumpering `Channel I (High Treble)` + `Channel II (Normal)`:** Plugging into `Ch I Top` and patching `Ch I Bottom -> Ch II Top` splits your guitar into both preamp halves simultaneously:
  - **`Volume I (Bright / 5000 pF Bright Cap)`:** Supplies razor-sharp pick transient, glassy upper-mid chime (`2.2–4.8 kHz`), and biting rock harmonics—though alone (`Ch II` off), it can sound thin or spiky at lower volumes until cranked.
  - **`Volume II (Normal / Dark Warmth)`:** Supplies thick, woody `120 Hz–550 Hz` chest weight—though alone, it turns muffled and muddy with humbuckers.
  - **Jumped Balance (`Vol I @ 65–80%` + `Vol II @ 35–55%`):** Lets you dial exact low-end girth underneath bright Plexi bite without ever sounding shrill or flubby!
- **`90V` Variac Sag (`Eddie Van Halen` Brown Sound) vs. Full `120V` AC/DC Punch:** Lowering virtual wall-voltage (`Variac` down to `~89–95V`) drops B+ plate voltage across the `EL34` tubes and warms tube bias slightly—softening stiff transients into chewy, elastic compression (`Eruption`, `Fair Warning`). Keeping full `120V` (`Zero Sag`) delivers razor-fast *Back in Black* dry crunch!
- **Why **`Bass`** Must Stay Low (`15–35%`) When Cranked:** When a non-master Plexi runs flat out (`Vol I/II > 65%`), heavy pre-clipping bass (`>50%`) slams the phase inverter into ugly blocking distortion ("ghost notes" / flubby farts). Keeping **`Bass` at `15%–32%`** while cranking **`Middle` (`65–85%`)** and **`Presence` (`50–68%`)** lets the **`4x12 Greenback`** speaker IR handle all low-end cabinet thump cleanly!

---

## Recommended Ultrarig Jumped Plexi Chain

```
[Stratocaster (SSS) OR PAF Les Paul / Franky Humbucker]
   │
   ▼
[Vintage Pre-Amp Color]
   ├─► Hendrix: Crybaby Wah -> Germanium Fuzz Face (Volume-Knob Cleanup!) -> Uni-Vibe
   ├─► Van Halen: MXR Phase 90 Script (Slow 0.25 Hz) -> Flanger -> 6-Band EQ Mid Frown
   └─► Angus Young / Classic: Pure Guitar Straight In! (Zero Pedals!)
   │
   ▼
[Marshall 1959SLP Preamp (JUMPED CHANNELS!)]
   │  Volume I (Bright): 65–82% | Volume II (Normal): 35–55%
   │  Bass: 15–32% (LOW!) | Middle: 68–88% | Treble: 55–72% | Presence: 50–68%
   ▼
[4x EL34 Power Stage + Power/Variac Select]
   │  120V (Tight AC/DC) OR 90V Variac (Chewy EVH Brown Sound Compression!)
   ▼
[Marshall 1960AX 4x12 Celestion G12M-25 Greenback Cab IR] ──► SM57 + Coles 4038/U47 (LPF 7.6 kHz)
   │
   ▼
[Post-Cab Vintage Studio Reverb & Echo] ──► Sunset Sound Plate / Chamber (1.4 s) + 330 ms Tape
```

### Controlling Plexi Volume Without Switching Presets (`Guitar Volume Roll-Off`)
A properly tuned Jumped 1959SLP cleans up cleanly down to a **sparkling Hendrix *Little Wing* glass tone** simply by rolling your guitar's `Volume` knob down from `10` to `6.5`! Keep Noise Gates **OFF** (or ultra-low `-62 dB`) so delicate volume-knob dynamics remain intact.

---

## Parameter Specifications

| Stage / Parameter | AC/DC Dry Crunch (`120V`) | EVH `90V` Variac Brown Sound | Hendrix Strat + Fuzz (`Vol 7/10`) | Technical Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Input Routing** | `Jumped` (`I: 62%` / `II: 45%`) | `Jumped` (`I: 82%` / `II: 55%`) | `Jumped` (`I: 68%` / `II: 48%`) | Balances `Bright` pick bite against `Normal` chest girth |
| **Pre-Amp Pedals** | **OFF** (`Zero Pedals`) | `Phase 90` + `GEQ Mid Push` | `Fuzz Face` (`22 kΩ`) + `Uni-Vibe` | Preserves raw touch (`AC/DC`) or saturates phase-inverter (`EVH`) |
| **Bass** | **$22\% - 34\%$** | **$15\% - 28\%$** | $35\% - 45\%$ | Stops phase-inverter blocking mud ("ghost-note flub") |
| **Middle** | $68\% - 80\%$ | $78\% - 95\%$ (`Dimed!`) | $65\% - 75\%$ | Drives classic British woody vocal midrange punch |
| **Treble** | $58\% - 66\%$ | $64\% - 76\%$ | $54\% - 62\%$ | Controls upper-harmonic pick snap (`lower slightly with Fuzz`) |
| **Presence** | $54\% - 64\%$ | $58\% - 68\%$ | $48\% - 56\%$ | Adds aggressive pick shimmer in output feedback loop |
| **Variac Voltage** | `120V` (Full Tightness) | **`90V` (Sag + Warm Bias)** | `110V–120V` | Softens attack and creates spongy harmonic overtones (`90V`) |
| **Cab IR Blend** | `1960AX Greenback` (`U47+57`) | `EVH G12M-25` (`SM57+R121`) | `4x12 G12M / G12H30` | Delivers 25W cone compression (`LPF 7.6 kHz`) |
| **Post-Cab HPF / LPF** | $80\text{ Hz} / 8.0\text{ kHz}$ | $82\text{ Hz} / 7.5\text{ kHz}$ | $75\text{ Hz} / 7.8\text{ kHz}$ | Keeps mix punchy without 4 kHz upper hiss |

---

## Curated Ultrarig Scenes

### 1. 1978 Pasadena Variac Brown Sound (`Eruption` / `Unchained`)
- **Target Use:** Classic rock tapped harmonics, aggressive palm-muted swings, and chewy screaming leads (`PAF Humbucker`).
- **Chain:** `MXR Phase 90 Script (Slow 0.25 Hz, Pre-Amp)` → `1959SLP Jumped (Vol I 84%, Vol II 55%, Bass 20%, Mid 88%, Treb 70%, Pres 62%, 90V Variac Sag!)` → `4x12 Heritage 25W Greenback IR (SM57 + R121)` → `Sunset Sound EMT 140 Plate (1.6 s) + 330 ms Tape Echo (Left/Right)`.
- **Character:** Elastic, harmonic-saturated tube warmth that leaps off the fretboard under every artificial harmonic.

### 2. Back in Black / Highway to Hell Dry SG Punch (`120V`)
- **Target Use:** Open-chord arena rock riffs, crisp syncopated rhythms, and zero-effect raw British bark (`SG` / `335`).
- **Chain:** `Noise Gate OFF` → `1959SLP Jumped (Vol I 64%, Vol II 46%, Bass 28%, Mid 72%, Treb 60%, Pres 58%, Full 120V)` → `4x12 Greenback G12M-25 IR (U47 + SM57)` → `Tiny Studio Room (0.6 s)`.
- **Character:** Dry, immediate, authoritative crunch where every chord rings clearly with zero muddy fizz.

### 3. Voodoo Child / Band of Gypsys Strat + Fuzz (`22 kΩ` Load)
- **Target Use:** Psychedelic blues improvisation (`Strat Neck/Bridge`), singing wah solos, and glassy volume-knob cleans.
- **Chain:** `22 kΩ Input Load` → `Crybaby Wah` → `Germanium Fuzz Face` → `Uni-Vibe Chorus (0.8 Hz)` → `1959SLP Jumped (Vol I 68%, Vol II 48%, Bass 38%, Mid 68%, Treb 56%)` → `4x12 G12H-30 + Greenback IR` → `Spring/Room Reverb (1.4 s)`.
- **Character:** Rolling Strat volume to `7` yields crystalline chime; diming to `10` unleashes molten Hendrix roar.

### 4. Fillmore East `59 Les Paul Southern Slide (`Duane Allman`)
- **Target Use:** Expressive glass-slide vocal lines (`Open E`), twin-guitar harmonies, and warm blues-rock sustain.
- **Chain:** `1959SLP Jumped (Vol I 70%, Vol II 52%, Bass 32%, Mid 74%, Treb 58%, 105V Mild Sag)` → `JBL D120F + Greenback 4x12 Hybrid IR` → `Short Studio Plate (1.3 s)`.
- **Character:** Singing, woody, trumpet-like midrange sustain with smooth high-register slide clarity.

---

## Hardware Controller & Preset Mapping

### M-VAVE Tank-G / Tank-B (Non-Master Plexi Rig)
- **Slot A (Comp/Mod):** Keep **OFF** for raw AC/DC touch dynamics, or engage a **Phaser** (`RATE 18%`, `MIX 35%`) / **Fuzz** ahead of the amp for EVH/Hendrix flavor.
- **Slot B (Amp):** Select **UK Plexi / 1959SLP** (`GAIN 58–75%`), and remember the **Cranked Plexi Rule**: set **`BASS` low (`20–32%`)** and **`MID` high (`72–85%`)** so distortion stays crisp and tight without phase-inverter mud!
- **Slot E (Cab IR):** Load a classic **`Marshall_1960AX_Greenback_G12M25.wav` IR (`HPF 80 Hz`, `LPF 7.6 kHz`)**.
- **Slot F (Delay/Reverb):** Subtle Studio Plate (`MIX 18%`) + optional `330 ms` warm tape echo on leads.

### M-VAVE Black Box (Touch-Sensitive Rock & Variac Setup)
- **Noise Gate:** Keep **OFF (`0`)** or ultra-low (`15–20`) so rolling your guitar's `Volume` down from `10 -> 6` produces natural glassy cleans without cutting notes off early!
- **CAB / IR Slot:** Pair Black Box's Plexi crunch with `Greenback_G12M25_SM57_R121.wav` (`LEVEL 85%`) for authentic 1968 wood-and-speaker bloom.
