# Supro Thunderbolt S6420 / Dual Tone (`1x15` Blues-Rock & Led Zeppelin I) Routing Guide

This guide covers Ultrarig signal-chain routing, **Valco-era `5881 / 6L6` Class-AB blues-rock sag**, `1x15 Jensen C15N` open-back cabinet voicing, **Sola Sound Tone Bender MkII** fuzz pairing, and hardware preset mappings modeled after the **1964–1968 Supro S6420 Thunderbolt** (*Jimmy Page / Led Zeppelin I*, *Joe Walsh*, *Dan Auerbach*).

---

## Amplifier Topology & `1x15` Open-Back Authority

Originally designed by Valco in Chicago as a bass/accordion/steel-guitar combo before blues-rock guitarists discovered its roaring breakup, the **Supro S6420 Thunderbolt** delivers a uniquely huge, elastic voice completely unlike Tweed Fenders or British Marshalls:

- **Minimalist Single-Channel Preamp (`Volume` + `Tone` Only):** Without a 3-band EQ tone stack siphoning signal away from the tubes, the Thunderbolt pushes your Telecaster or Les Paul straight through a high-gain `12AX7` phase inverter into twin **`5881 / 6L6`** power tubes (`~35W` Class AB).
- **Massive `5U4GB` Tube Rectifier Sag & Asymmetric Compression:** Pushing `Volume` past `55%` causes dramatic supply voltage sag—every hard pick attack compresses slightly (`soft elastic "bloom"`) before sustaining into thick, singing harmonic grind (`Communication Breakdown`, `Good Times Bad Times`).
- **`1x15 Jensen C15N` Open-Back Speaker Physics:** Unlike a tight closed `4x12` cab or snappy `10"` Princeton speaker, a single **15-inch ceramic/alnico speaker** inside a shallow open pine cabinet produces cavernous `85 Hz - 160 Hz` low-end chest bloom alongside sweet, rolling-off highs above `4.8 kHz` — naturally smoothing abrasive Tone Bender fuzzes!
- **Telecaster Bridge + Tone Bender MkII Magic:** A bright single-coil **1959 Telecaster** (which sounds thin into giant clean amps) balances the Supro's dark `15-inch` bottom end effortlessly, while a **Germanium Tone Bender MkII** feeding a lightly breaking-up Supro produces instant 1969 *Led Zeppelin I* studio thunder.

---

## Recommended Ultrarig Signal Chain

```
[1959 Dragon Telecaster (Bridge/Middle) OR Les Paul / Harmony Stratotone]
   │
   ▼
[Pre-Amp Fuzz & Dynamics (Unbuffered Low-Z Input!)]
   │  Sola Sound Tone Bender MkII (Attack 65–80%, Level 75%) OR Clean Vox/Crybaby Wah
   │  (Keep Noise Gate OFF so guitar volume-knob cleanups & sustain blossom!)
   ▼
[Supro S6420 Thunderbolt Preamp] ──► Volume: 48–62% (Edge) | 68–82% (Roaring Zeppelin Crunch)
   │                                  Tone: 55–70% (Higher with Mahogany Humbuckers!)
   ▼
[5U4GB Rectifier + 5881/6L6 Power Stage] ──► High Sag, Zero Master Volume (Organic Compression!)
   │
   ▼
[Supro 1x15 Open-Back Jensen C15N Cab IR] ──► Neumann U47 + SM57 OR Ambient Coles 4038 Room Mic
   │
   ▼
[Post-Cab Low-End Tightener] ──► HPF 78 Hz (controls wooly 1x15 stage boom) + Subtle 220 Hz -1.5 dB
   │
   ▼
[1969 Olympic Studios Room Ambience] ──► Short Wood Room / Binson Echorec (310 ms) + EMT 140 Plate
```

### Controlling `1x15` Low-End Boom with Humbuckers
If playing a mahogany **Les Paul or ES-335** into a `1x15` Supro IR (instead of a bright Telecaster), roll **`Pre-Amp Bass` or `Input HPF` up to `105–125 Hz`** *before* the Supro input (`or insert a subtle Klon/Treble Booster push`), otherwise neck humbuckers turn the 15-inch speaker woofy during rhythm riffs.

---

## Parameter Specifications

| Stage / Parameter | Zep I Telecaster Crunch | Tone Bender Fuzz Lead | Greasy Delta Slide Blues | Technical Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Input HPF / Pre-Trim** | $75\text{ Hz}$ (Natural) | $95\text{ Hz}$ (`22 kΩ` Fuzz Load) | $80\text{ Hz}$ | Keeps `1x15` bottom tight without thinning Tele twang |
| **Tone Bender MkII** | OFF (Pure Amp!) | `Attack 72%`, `Level 75%` | Optional `Boost 20%` | Injects thick germanium fuzz compressed seamlessly by `1x15` cab |
| **Amp Volume (`Gain`)** | $64\% - 76\%$ | $52\% - 64\%$ (Clean-Edge!) | $58\% - 70\%$ | Drives `5881` power tubes into elastic sag and sweet clipping |
| **Amp Tone** | $58\% - 68\%$ | $54\% - 64\%$ | $50\% - 60\%$ | Sets high-mid bark (`higher for humbuckers, moderate for Tele`) |
| **Rectifier Sag** | High (`5U4GB Tube`) | High (`5U4GB Tube`) | High (`5U4GB Tube`) | Adds classic elastic compression bloom under hard pick strokes |
| **Cab IR Blend** | `1x15 Jensen C15N` (`U47+57`) | `1x15 Jensen` + `Far Room Mic` | `1x15` + `1x12 Dual Tone` | Delivers woody 15-inch chest weight and smooth treble roll-off |
| **Post-Cab HPF / LPF** | $78\text{ Hz} / 7.8\text{ kHz}$ | $82\text{ Hz} / 7.2\text{ kHz}$ | $75\text{ Hz} / 8.0\text{ kHz}$ | Integrates huge `1x15` bass cleanly with kick drum and bass guitar |
| **Ambience / Space** | `Olympic Wood Room` ($1.1\text{ s}$) | `EMT 140 Plate` + `310 ms Tape` | `Spring Tank` + `110 ms Slap` | Recreates natural room-mic depth ("distance makes depth") |

---

## Curated Ultrarig Scenes

### 1. Good Times Bad Times Telecaster Studio Punch (`Led Zeppelin I`)
- **Target Use:** Muscular 60s British blues-rock riffs, sharp bridge-pickup staccatos, and explosive room feel.
- **Chain:** `Tele Bridge Single-Coil` → `Supro S6420 (Volume 72%, Tone 64%, High 5U4GB Sag)` → `1x15 Jensen C15N IR (Neumann U47 Close + Ambient Room Mic -8 dB)` → `Post-Cab HPF 80 Hz / LPF 7.8 kHz` → `Short Studio Plate (1.1 s)`.
- **Character:** Sounds ten times bigger than a single combo—punchy, barky, and dripping in vintage Olympic Studios air.

### 2. Dazed & Confused Tone Bender MkII Sustain Wall
- **Target Use:** Soaring psychedelic blues solos, bow/slide passages, and vocal germanium fuzz melodies.
- **Chain:** `22 kΩ Fuzz Load` → `Tone Bender MkII (Attack 75%, Level 76%)` → `Supro Thunderbolt Clean-Edge (Volume 56%, Tone 58%)` → `1x15 Jensen C15N IR (LPF 7.2 kHz)` → `Binson Echorec / Tape Echo (315 ms, Mix 24%)` → `EMT Plate (1.8 s)`.
- **Character:** Rolling off guitar volume cleans into glassy chime, while cranking to 10 unleashes singing violin fuzz with zero harshness.

### 3. Black Keys / Joe Walsh Greasy Slide & Fuzz Riff
- **Target Use:** Raw, fuzzed-out garage rock (`Open G` / `Open E` slide) and thick single-note power-duo riffs.
- **Chain:** `Les Paul / Silvertone` → `110 Hz Pre-Trim` → `Supro S6420 (Volume 78%, Tone 68%)` → `1x15 + 1x12 Dual Tone Cab IR` → `Short Analog Slapback (105 ms, 20% Mix)` → `Vintage Spring (1.4 s)`.
- **Character:** Greasy, sputtering midrange bark that fills a bass-less duo mix effortlessly.

### 4. Warm Roots Clean & Tube Bias Tremolo (`1x15` Jazz/Soul)
- **Target Use:** Soulful clean chords, swampy Louisiana rhythms, and rich ballad arpeggios.
- **Chain:** `Supro Clean (Volume 42%, Tone 56%)` → `Tube Bias Tremolo (Depth 55%, Rate 4.2 Hz)` → `1x15 Jensen C15N U47 Close IR` → `Spring/Hall Reverb (2.0 s)`.
- **Character:** Huge, pillowy 15-inch clean depth with intoxicating vintage tremolo warmth.

---

## Hardware Controller & Preset Mapping

### M-VAVE Tank-G / Tank-B (60s `1x15` Blues-Rock Rig)
- **Slot A (Fuzz/Boost):** Engage a warm **Fuzz / Tone Bender-style drive** (`DRIVE 65%`, `TONE 48%`) for solos, or keep clean/light mid boost (`DRIVE 12%`) when running humbuckers into the dark `15"` cab.
- **Slot B (Amp):** Select **Tweed / Vintage Valco-style Crunch** (`GAIN 58–68%`, `BASS 52%`, `MID 58%`, `TREB 62%`) to mirror simple, wide-open tube compression.
- **Slot E (Cab IR):** Load a **`Supro_1x15_Jensen_C15N_U47.wav` IR (`HPF 78 Hz`, `LPF 7.6 kHz`)** — swapping a standard `4x12` for a **`1x15`** IR is 80% of the secret to authentic *Led Zeppelin I* magic!
- **Slot F (Delay/Reverb):** Short Ambient Room / Plate (`MIX 22%`) + optional `110 ms` slapback or `310 ms` tape echo.

### M-VAVE Black Box (Telecaster + Studio Room Setup)
- **Noise Gate:** Keep **OFF (`0`)** so natural `5U4GB` rectifier bloom and Telecaster volume-knob cleanups breathe freely.
- **CAB / IR Slot:** Pair Black Box's Tweed/Vintage Crunch amp with `Supro_S6420_1x15_C15N.wav` (`LEVEL 85%`) and add `10–15%` room ambience for instant 1969 studio depth.
