# Ampeg SVT-CL Classic 300W (`6x 6550`) + `8x10` Sealed Fridge Routing Guide

This guide outlines Ultrarig signal-chain routing, **`Ultra-Lo` / `Ultra-Hi`** switch sculpting, the **5-position passive midrange selector (`220 Hz` to `3.0 kHz`)**, sealed **`8x10` "Fridge"** acoustic compression physics, **Clean DI + `U47 FET` / `RE20`** phase alignment, and hardware preset mappings modeled after the **Ampeg SVT-CL / 1970s "Blueline" SVT** (*P-Bass / Jazz Bass*, rock, punk, Motown, and metal standard).

---

## Amplifier Topology & Sealed `8x10` Compression Physics

Since 1969, the **Ampeg SVT (`Super Valve Technology`)** driving a sealed **`8x10` cabinet** has defined studio and arena bass tone through three distinct mechanical and circuit traits:

- **The 5-Position Passive Midrange Selector (`220 / 450 / 800 / 1.6k / 3.0 kHz`):** Unlike fixed active EQs, the SVT's rotary `Mid-Frequency` switch targets exact bass roles:
  - **`220 Hz` (`Position 1`):** Thick, boxy Motown/classic-rock low-mid chest warmth (great boost with flatwound P-Bass; subtle cut if room booms).
  - **`450 Hz` (`Position 2`):** Warm wooden fingerstyle punch—cutting `-2 dB` here cleans up jazz-bass nasality, boosting `+3 dB` fills sparse trios.
  - **`800 Hz` (`Position 3`):** Signature rock/punk P-Bass bark (*Duff McKagan*, *Mike Dirnt*, *Steve Harris*) that cuts straight through distorted twin guitars!
  - **`1.6 kHz` / `3.0 kHz` (`Positions 4–5`):** Modern pick-attack click and slap-bass crispness without brittle tweeter fizz.
- **`Ultra-Lo` & `Ultra-Hi` Rocker Switches:**
  - **`Ultra-Lo`:** Simultaneously boosts `+2 dB @ 40 Hz` and cuts **`-10 dB @ 500 Hz`**. Great for solo slap/pop, *but* can make fingerstyle bass vanish in dense rock mixes—leave **`Ultra-Lo` OFF** for heavy rock/metal pick tones!
  - **`Ultra-Hi`:** Gently lifts `>6 kHz` string shimmer—helpful for dull flats or dark `U47` mic IRs, turn **OFF** if using aggressive overdrive/fuzz.
- **Sealed `8x10` "Fridge" (`4x 2x10` Sealed Chambers) vs. Ported `4x10`:** Because the classic Ampeg `8x10E` uses four airtight sealed birch chambers with zero bass reflex ports and zero horn tweeter, it **rolls off sub-55 Hz rumble naturally** while compressing `85 Hz–220 Hz` transient peaks like a built-in optical compressor—producing fast, punchy, mix-ready rock authority!
- **Preamp Tube Grit (`6x 6550` Power + `12AU7` Driver):** Pushing `Gain` (`48–68%`) into `Master` (`45–60%`) imparts warm, chewy harmonic saturation (`"that Ampeg grind"`) that glues bass cleanly to kick drums.

---

## Recommended Ultrarig SVT + DI Matrix

```
[Precision Bass (Flat/Roundwounds) OR Jazz Bass / Active 5-String]
   │
   ├──► [PATH A: Clean Direct DI Anchor (<140 Hz Sub Weight)]
   │       ├─► HPF 32 Hz (24 dB/oct) + Opto/1176 Leveler (4.5:1, Atk 14 ms, Rel 140 ms)
   │       ├─► Warm Tube DI (Noble / Neve 1073, Zero Distortion!)
   │       └─► Phase Alignment Trim (0.1–0.9 ms + Polarity Check to lock with Path B!) ──┐
   │                                                                                      ▼
   └──► [PATH B: Ampeg SVT-CL + 8x10 Sealed Cab IR]                               [Master Bass Bus]
           ├─► Optional Pre-Drive (SansAmp / Tube Screamer / Bass Drive)                  ▲
           ├─► Ampeg SVT Model (Gain 50–68%, Mid Selector 800 Hz +4 dB, Ultra-Lo OFF)     │
           ├─► Sealed 8x10 Fridge IR (Neumann U47 FET + EV RE20 Blend, LPF 4.8 kHz) ──────┘
   │
   ▼
[Master Glue Bus] ──► Gentle Bus Comp (2:1, -2 dB GR glues DI + 8x10 into one solid tone!)
```

### Mandatory `DI` to `8x10 IR` Phase Alignment Rule
Never drop a Direct `Clean DI` channel underneath an **`Ampeg 8x10` Cab IR** without aligning them! Speaker cabinet impulses introduce acoustic phase rotation and slight latency (`0.2–1.0 ms`). Solo a low-`E` (`41.2 Hz`) or low-`A` note, sweep the **Clean DI Micro-Delay (`0.05 ms` steps)**, and test `180°` polarity until the `60–150 Hz` chest thump hits maximum weight—then save that offset permanently.

---

## Parameter Specifications

| Stage / Parameter | Vintage Motown Flatwounds | Classic Rock Pick Grind | Modern Metal (`5-String`) | Technical Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Input Comp (Pre-Amp)** | `Opto LA-2A` (`4:1`) | `1176 FET` (`4:1`, Atk `15 ms`) | `5:1` Sub Comp (on DI Path) | Keeps low-B / finger dynamics locked evenly |
| **Preamp Gain** | $32\% - 44\%$ | $54\% - 68\%$ | $48\% - 60\%$ (+ `B7K/SansAmp`) | Adds warm `12AU7/6550` saturation without woolly flub |
| **`Ultra-Lo` / `Ultra-Hi`** | `Ultra-Lo OFF` / `Hi OFF` | `Ultra-Lo OFF` / `Hi ON` (Clean) | **`Ultra-Lo OFF`** / `Hi OFF` | Keeps `500 Hz` rock punch intact; avoids `Ultra-Lo` mid-scoop |
| **Bass** | $56\% - 64\%$ | $50\% - 58\%$ | $46\% - 54\%$ | Sets `8x10` chest fullness (`lower for Drop-A/B 5-strings`) |
| **Mid & Selector Freq** | `+3 dB` @ **`220 Hz`** | `+4 dB` @ **`800 Hz`** | `+3 dB` @ **`800 Hz` or `1.6 kHz`** | Defines exact character: wooly chest vs. biting rock growl |
| **Treble** | $42\% - 50\%$ | $58\% - 68\%$ | $56\% - 64\%$ | Controls pick snap (`lower for flatwound warmth`) |
| **Cab IR Blend (`8x10`)** | `U47 FET` (`LPF 3.5 kHz`) | `RE20 + SM57` (`LPF 4.8 kHz`) | `U47 + SM57` (`LPF 5.2 kHz`) | Sealed `8x10` rolls off harsh tweeter hiss naturally |
| **DI / Mic Blend Ratio** | `50% DI` / `50% 8x10` | `35% DI` / `65% 8x10` | `55% Clean DI` / `45% Grit 8x10` | Anchors sub-55 Hz weight (`DI`) with iconic `800 Hz` growl (`8x10`) |

---

## Curated Ultrarig Scenes

### 1. Classic Rock Pick-Bass `800 Hz` Growl (P-Bass + SVT)
- **Target Use:** Punk, hard rock, grunge, and classic stadium rock (`Guns N' Roses`, `Foo Fighters`, `Green Day`).
- **Chain:** `1176 FET Comp (4:1, Atk 14 ms)` → *Path A (35%):* `Clean Tube DI` | *Path B (65%):* `SVT-CL (Gain 62%, Ultra-Lo OFF, Ultra-Hi ON, Bass 54%, Mid +4 dB @ 800 Hz, Treble 64%)` → `Sealed 8x10 Fridge IR (RE20 + SM57, Phase-Aligned)` → `Shared 2:1 Bus Glue`.
- **Character:** Snarling, woody midrange authority that cuts effortlessly beneath walls of Marshall/Mesa guitars.

### 2. Hitsville 1970 Motown `220 Hz` Warmth (Flatwound P-Bass)
- **Target Use:** Soul, R&B, retro pop, and warm vintage ballads (`James Jamerson` / `Pino Palladino` feel).
- **Chain:** `LA-2A Opto Leveler (4:1)` → `SVT (Gain 36%, Bass 60%, Mid +3 dB @ 220 Hz, Treble 44%, Ultra-Hi OFF)` → `U47 FET 8x10 IR (LPF 3.6 kHz)` → `15 ips Tape Warmth (+2 dB VU)`.
- **Character:** Deep, pillowy, melodic chest warmth that hugs kick drums without clacky string noise.

### 3. Modern 5-String Metal `DI + Grit 8x10` Split (`Drop-A`)
- **Target Use:** Modern metalcore/djent bass needing immovable low-B weight plus grinding SVT/SansAmp bite.
- **Chain:** *Path A (<150 Hz Clean DI, 55%):* `32 Hz HPF` → `VCA 5:1 Comp` → `Noble DI` | *Path B (>150 Hz Grit, 45%):* `SansAmp / SVT (Gain 66%, Mid +3 dB @ 1.6 kHz)` → `8x10 Sealed IR (LPF 5.2 kHz)` → `Phase-Aligned Sum`.
- **Character:** Zero low-end intermodulation flutter combined with aggressive upper-mid pick grind.

### 4. Slap & Funk `Ultra-Lo` + `3 kHz` Crisp Jazz Bass
- **Target Use:** Percussive slap/pop grooves (`Marcus Miller` / `Flea` rock-funk) needing scooped thunder and crisp pops.
- **Chain:** `Fast FET Comp (5:1)` → `SVT (Ultra-Lo ON, Ultra-Hi ON, Gain 42%, Mid +2 dB @ 3.0 kHz)` → `8x10 + Modern 4x10 Tweeter IR` → `Short Studio Room (0.6 s)`.
- **Character:** Deep sub-45 Hz thump paired with snapping, glassy upper-string pops.

---

## Hardware Controller & Preset Mapping

### M-VAVE Tank-B / Tank-G (Bass Fridge Rig)
- **Slot A (Comp):** Push `COMP` moderately high (`45–55%`) to lock fingerstyle and pick attacks tightly like an `1176` studio limiter.
- **Slot B (Amp):** Select **Ampeg SVT / Bass Tube** model (`GAIN 45–58%` for warm grit, `BASS 54%`, `MID 64%` around `800 Hz`, `TREB 58%`).
- **Slot E (Cab IR):** Load a dedicated **`Ampeg_8x10_Sealed_U47_RE20.wav` IR (`HPF 38 Hz`, `LPF 4.8 kHz`)** — avoid bright tweeter-heavy IRs when running SVT distortion!
- **Slot F (Delay/Reverb):** Keep **OFF** on almost all rock/metal bass presets so low-end stays tight and punchy in live rooms.

### M-VAVE Black Box (Clean DI + `8x10` Parallel Blend Inside Ultrarig)
- **Noise Gate:** Keep light (`20–30`) for heavy overdrive, or **OFF (`0`)** for clean soul/Motown fingerstyle.
- **Ultrarig Hybrid Mode:** Feed clean bass DI over USB into **Ultrarig's `Clean DI + Phase-Aligned SVT 8x10` matrix**, getting full studio dual-path weight live on stage or in recordings.
