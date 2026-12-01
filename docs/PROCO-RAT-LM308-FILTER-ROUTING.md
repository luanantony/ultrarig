# ProCo RAT (`LM308` Slew-Rate) & Reverse Filter Routing Guide

This guide documents Ultrarig signal-chain topologies, **`LM308` op-amp slew-rate limiting** physics, reverse passive `Filter` (`Low-Pass` roll-off) calibration, clean-push overdrive vs. doom fuzz clipping, and hardware preset mappings modeled after the **Vintage Whiteface / Blackface ProCo RAT** (*John Scofield*, *Jeff Beck*, *David Gilmour*, *Nuno Bettencourt*, *Sunn O)))*).

---

## Circuit Physics: Why the `LM308` RAT Bridges Overdrive, Distortion & Fuzz

Built around a slow-slewing **Motorola `LM308` operational amplifier** with a `30 pF` compensation capacitor feeding hard-clipping **1N914 / 1N4148 silicon diodes** (or LEDs in *Turbo RAT* mode), the RAT morphs dramatically depending on `Distortion` and `Filter`:

- **`LM308` Slew-Rate Rounding (`0.3 V/µs`):** Unlike fast modern op-amps (`TL072` at `13 V/µs`), the `LM308` cannot follow ultra-fast high-frequency transients instantly when `Distortion` increases. That sluggish slewing rounds off spiky pick clicks above `3.5 kHz`, creating a **woody, chewy, almost-tubular midrange saturation** instead of brittle square-wave fizz.
- **Reverse `Filter` Knob (`Passive Low-Pass` Control):** Turning the RAT's `Filter` clockwise **rolls OFF treble** (unlike standard `Tone` knobs!).
  - **`Filter` Low (`15–35%`):** Open, aggressive upper-mid bark (`Jeff Beck`, *Metallica Kill 'Em All* pushing a JCM800).
  - **`Filter` Middle (`45–62%`):** Sweet spot that smooths silicon diode edge into fat singing rock sustain (`Gilmour`, `Blur`, `Nuno`).
  - **`Filter` High (`70–85%`):** Dark, sludgy, sub-heavy fuzz wall (`Sunn O)))`, *Boris*, *Sleep*).
- **Input Bass Cut Before Clipping (`Ruetz Mod` Optional):** Stock RATs trim sub-100 Hz slightly before the `LM308` clips (`tight low end` at medium gain), then turn fuzzy and wooly past `75%` `Distortion`. Adding a clean low-end/mid bypass (`Ruetz` resistor lift) reduces gain saturation and turns the RAT into a thick, punchy bass or rhythm overdrive.

---

## Recommended Ultrarig Signal Chain

```
[Guitar (Single-Coil / PAF Humbucker / Semi-Hollow Ibanez AS200) OR Bass]
   │
   ▼
[Optional Pre-Gain Boost / Comp] ──► Dyna-Comp / Opto Comp (Clean Squeeze before Low-Gain RAT)
   │                                  OR Clean Tube Screamer (only when boosting JCM800 with RAT)
   ▼
[ProCo RAT (LM308) Model]
   │  Distortion: 20–35% (OD) | 50–68% (Rock) | 85–100% (Doom Fuzz)
   │  Filter (Reverse LPF!): 30–45% (Bright) | 55% (Smooth) | 75% (Dark Sludge)
   │  Clip Mode: Silicon 1N914 (Classic) / LED (Turbo Headroom) / Ge (Dirty)
   ▼
[Amp Platform Selection]
   ├─► Clean / Edge Fender Twin / Vox AC30 (RAT supplies primary dirt!)
   └─► Marshall JCM800 / Sunn Model T Crunch (Low-Dist RAT pushes amp into liquid scream!)
   │
   ▼
[Speaker Cab IR] ──► 2x12 Alnico / Jensen (Indie/Fusion) OR 4x12 Greenback/V30 (Rock/Metal)
   │
   ▼
[Post-Cab Time Effects] ──► Analog BBD Chorus / Tape Echo (360 ms) / Spring-Hall Reverb
```

### Two Classic Rules for Pairing RAT with Amps
1. **Low-Gain RAT Pushing a Breaking-Up Amp (*Scofield / Nuno*):** Set `RAT Distortion` low (**15–32%**), `Filter` bright (**25–40%**), and `Volume` high (**70–85%**) into a slightly crunching Vox AC30, Twin, or JCM800. You get expressive jazz-fusion or snappy Nuno-style transient clarity!
2. **High-Gain RAT into a Clean Headroom Amp (*Gilmour / Blur / Indie*):** Set `RAT Distortion` **55–72%**, `Filter` **48–58%**, into a clean **Hiwatt DR103** or **Fender Twin**. The `LM308` delivers smooth, violin-like sustain without muddy double-distortion.

---

## Parameter Specifications

| Stage / Parameter | Scofield Fusion OD | Classic 80s/90s Rock Dist | Sunn O))) Doom / Bass Grit | Technical Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Distortion** | $18\% - 32\%$ | $52\% - 70\%$ | $82\% - 100\%$ | Sets op-amp gain and `LM308` slew-rate compression depth |
| **Filter (Reverse LPF!)** | $25\% - 38\%$ (Brighter) | $48\% - 58\%$ (Smooth) | $68\% - 82\%$ (Dark Wall) | Higher values darken `2.5–6 kHz` silicon diode bite |
| **Volume / Level** | $72\% - 85\%$ | $62\% - 72\%$ | $70\% - 85\%$ | Drives downstream amp input or matches unity loudness |
| **Clipping Diodes** | `Silicon 1N914` (or `Turbo LED`) | `Silicon 1N914` | `Silicon` + Optional `Ruetz Bass` | `LED` increases clean headroom; `1N914` compresses aggressively |
| **Paired Amp Model** | `Vox AC30` / `Twin Clean-Edge` | `Hiwatt DR103` / `JCM800` | `Sunn Model T` / `Orange OR120` | Matches clean headroom vs. roaring British/Doom stack saturation |
| **Cab IR Blend** | `1x12` / `2x12` Open-Back | `4x12 Greenback` (`SM57 + R121`) | `4x12 V30` + `2x15` (`LPF 6.2 kHz`) | Shapes smooth fusion chime vs. towering doom speaker air |
| **Post-Cab HPF / LPF** | $80\text{ Hz} / 8.8\text{ kHz}$ | $82\text{ Hz} / 7.8\text{ kHz}$ | $55\text{ Hz} / 6.4\text{ kHz}$ | Preserves massive fuzz bottom on doom while clearing band mixes |

---

## Curated Ultrarig Scenes

### 1. John Scofield Semi-Hollow Jazz-Fusion Crunch (`AS200`)
- **Target Use:** Expressive chord-melody soloing, funk-jazz comping, and vocal touch-sensitive overdrive.
- **Chain:** `Semi-Hollow Humbucker` → `ProCo RAT (Dist 24%, Filter 32%, Vol 78%)` → `Fender Twin / AC30 Edge-of-Breakup` → `2x12 Open-Back Jensen/G12-65 IR` → `Subtle Stereo Chorus (0.35 Hz, 16% Mix)` → `Short Studio Room (1.0 s)`.
- **Character:** Snappy, articulate wooden midrange bite that responds fluidly to light fingerpicking vs. hard pick snaps.

### 2. A Momentary Lapse / Division Bell Gilmour RAT Lead
- **Target Use:** Soaring melodic solos on Stratocaster/Telecaster without Big Muff mid-scoop.
- **Chain:** `Opto Comp (3.5:1)` → `RAT (Dist 58%, Filter 52%, Vol 68%)` → `Hiwatt DR103 High-Headroom Clean` → `WEM 4x12 Fane Crescendo IR` → `CE-2 Chorus (22%)` → `Stereo Tape Delay (430 ms, Mix 26%)` → `Hall (2.6 s)`.
- **Character:** Thick, mid-forward singing sustain that cuts cleanly through keyboards and bass.

### 3. Graham Coxon / 90s Indie Britpop Wall (`Song 2`)
- **Target Use:** Explosive quiet-loud alt-rock choruses (`Telecaster / Les Paul`) and grinding power chords.
- **Chain:** `RAT (Dist 68%, Filter 42%, Vol 72%)` → `Marshall Plexi / 1959SLP Crunch (Gain 45%)` → `4x12 Greenback IR (SM57 + U47)` → `Tight Room (0.8 s)`.
- **Character:** Cheeky, raw, aggressive `LM308` midrange bark that slams straight out of the speakers.

### 4. Sunn O))) / Bi-Amp Doom Bass & Sludge Wall
- **Target Use:** Crushing drop-A/C drone riffs and bass overdrive (`160 Hz` crossover split for bassists!).
- **Chain:** *Low (<160 Hz Clean):* `5:1 Comp + Clean DI` | *High (>160 Hz):* `RAT (Dist 92%, Filter 72%)` → `Sunn Model T / Orange Amp` → `4x12 V30 + 2x15 IR (LPF 6.2 kHz)` → `Dark Spring Reverb (2.2 s)`.
- **Character:** Massive, oscillating harmonic fuzz blanket sitting firmly atop tight sub-bass authority.

---

## Hardware Controller & Preset Mapping

### M-VAVE Tank-G / Tank-B (RAT Overdrive & Distortion Rig)
- **Slot A (Drive):** Choose a gritty mid-forward overdrive/distortion (`DRIVE 25%` for Scofield fusion, `65%` for classic rock), and remember the **Reverse Filter** rule: roll high treble/tone *down* slightly (`TONE 40–48%`) if stacking into a bright clean amp to recreate `LM308` slew warmth!
- **Slot B (Amp):** Pair with a clean/edge **AC30 / Fender Twin / Clean British** model (`GAIN 28–38%`).
- **Slot E (Cab IR):** Use `Greenback_4x12_SM57_R121.wav` (`LPF 7.6 kHz`) to keep silicon clipping musical.

### M-VAVE Black Box (Physical RAT + Studio DI Rig)
- **External RAT Placement:** Plug an analog RAT pedal ahead of Black Box (`Clean Twin/Hiwatt` model + `Fane/Greenback IR`) for instant Scofield, Gilmour, or Britpop versatility with zero harsh direct-DI fizz.
