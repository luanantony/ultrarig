# Fender '65 Princeton Reverb (`6V6` Tube Sag & Studio Breakup) Routing Guide

This guide outlines Ultrarig signal-chain routing, **12W `6V6` push-pull tube sag** calibration, `10-inch Jensen C10R` vs. `12-inch Eminence Cannabis Rex` speaker IR selection, tube bias vibrato/tremolo, and hardware preset mappings modeled after the **1965 Blackface Fender Princeton Reverb** (*studio recording standard*, *Jim Campilongo*, *Chris Stapleton*, *Ryan Adams* indie/country/jazz voice).

---

## Amplifier Topology & Studio Sweet-Spot Physics

While a `Twin Reverb` stays loud and ultra-clean to ear-splitting stage levels and a `Deluxe Reverb` features bright midrange scoop on its Vibrato channel, the **'65 Princeton Reverb** is revered in studios worldwide for three distinct circuit traits:

- **No Middle Control — Fixed `6.8k` Slope / Fixed Mid Warmth:** Unlike a Twin or Bassman, the Princeton lacks a `Mid` pot and wires a slightly thicker fixed resistor in its Blackface tone stack. Result: **sweeter, warmer `450 Hz–750 Hz` mids** that prevent Stratocasters and Telecasters from sounding hollow or brittle.
- **`5AR4 / GZ34` Tube Rectifier + Twin `6V6GT` Power Sag (`12–15W`):** Because the power tubes draw current through a tube rectifier rather than stiff silicon diodes, pushing **`Volume` past 5.5 (`55–75%`)** causes natural power-supply sag and creamy, elastic compression under your fingers! Every single pick attack blooms gently before decaying cleanly.
- **Tube-Driven Bias Tremolo (`Intensity` + `Speed`):** Unlike optical *roto-cell* Deluxe/Twin tremolos that sound choppy, the Princeton modulates the **bias voltage directly on the `6V6` power tubes** — creating the smoothest, most liquid, undulating harmonic throb in guitar history.
- **`1x10 Jensen C10R` vs. `1x12 Cannabis Rex` Speaker IR Swaps:**
  - **Stock `10" Jensen C10R / Oxford`:** Tight, boxy, punchy upper-mid focus (`650 Hz - 2.8 kHz`) that slices effortlessly through dense pop/country mixes without hogging bass space.
  - **Upgraded `12" Eminence Cannabis Rex` (Hemp Cone):** Thick, velvety, dark-smooth highs (`LPF ~6.5 kHz`) and big woody low-end body—turns a Telecaster bridge pickup into a fat, round jazz/blues solo machine!

---

## Recommended Ultrarig Signal Chain

```
[Telecaster / Stratocaster / ES-335 Semi-Hollow]
   │
   ▼
[Pre-Amp Pedal Color] ──► Klon Centaur (Gain 20%, Level 75%) OR Tube Screamer / Analog Fuzz
   │                        (Keep Noise Gate OFF to feel full 6V6 volume-knob cleanup!)
   ▼
[Fender '65 Princeton Reverb Preamp] ──► Volume: 35–48% (Clean) | 58–78% (Studio Breakup)
   │                                      Treble 55–66% | Bass 42–58% (lower when cranked!)
   ▼
[5AR4 Tube Rectifier + Dual 6V6 Power Stage] ──► Real Bias Tremolo (Speed 4.5 Hz, Int 45%)
   │
   ▼
[Tube-Driven 2-Spring Reverb Tank] ──► Mix 22–38% (sitting before power stage just like 1965!)
   │
   ▼
[1x10 Jensen C10R OR 1x12 Cannabis Rex Cab IR] ──► Neumann U47 + Royer R121 / SM57 (Close 15 cm)
   │
   ▼
[Post-Cab Polishing EQ] ──► HPF 78 Hz (18 dB/oct) + Subtle Console Tape Glue (15 ips +1.5 dB VU)
```

### The `Bass` Roll-Off Rule When Cranking a Princeton!
Just like a Tweed Deluxe, a cranked Princeton (`Volume > 60%`) clips its phase inverter and `6V6` grids easily on low strings. When setting **Edge-of-Breakup (`Vol 65%`)**, roll **`Bass` down to `35–46%`** while raising `Treble` to **`60–68%`**. Keep higher `Bass` (`52–60%`) strictly for sparkling low-volume cleans (`Vol 32–42%`).

---

## Parameter Specifications

| Stage / Parameter | Sparkling Jazz/Clean | Studio Edge-of-Breakup | Cranked 6V6 Blues/Indie | Technical Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Pre-OD Boost** | OFF (or Opto Comp `2.5:1`) | Optional `Klon` (`Gain 15%`) | `TS-808` / `Bluesbreaker` | Adds vocal harmonic push without hiding tube rectifier sag |
| **Amp Volume (`Gain`)** | $32\% - 44\%$ | $56\% - 68\%$ | $72\% - 85\%$ | Crosses threshold into singing `6V6` phase-inverter breakup |
| **Treble** | $56\% - 64\%$ | $58\% - 68\%$ | $62\% - 70\%$ | Preserves chime as power tubes darken under drive |
| **Bass** | $52\% - 60\%$ | $42\% - 50\%$ | $32\% - 42\%$ | Prevents low-E power chords from flubbing out `10"` speakers |
| **Tube Bias Tremolo** | Optional (`Int 35%`, `Spd 4.2 Hz`) | `Int 48%`, `Spd 4.8 Hz` | OFF (or dramatic `68%`) | Produces creamy power-tube bias wobble during clean/edge chords |
| **Onboard Spring Reverb** | $26\% - 36\%$ | $20\% - 30\%$ | $15\% - 22\%$ | Classic warm studio depth (lower mix at high gain so mud doesn't build) |
| **Cab IR Blend** | `1x12 Cannabis Rex` (`U47`) | `1x10 Jensen C10R` (`57+121`) | `1x10 Oxford` + `1x12` Blend | Chooses silky jazz hemp-cone warmth vs. boxy studio rock cut |
| **Post-Cab HPF / LPF** | $75\text{ Hz} / 9.2\text{ kHz}$ | $80\text{ Hz} / 8.0\text{ kHz}$ | $82\text{ Hz} / 7.4\text{ kHz}$ | Polishes direct recordings cleanly for console tape mixes |

---

## Curated Ultrarig Scenes

### 1. Classic Studio Telecaster Edge-of-Breakup (`Vol 6.5`)
- **Target Use:** Americana, country-soul (*Chris Stapleton*), indie rock, and touch-sensitive Nashville studio rhythm.
- **Chain:** `Tele Bridge/Middle` → `Princeton (Volume 64%, Treble 64%, Bass 44%)` → `Bias Tremolo (Int 40%, Spd 4.4 Hz)` → `Onboard Spring (26%)` → `1x10 Jensen C10R IR (SM57 + R121)` → `15 ips Tape Glue (+1.5 dB VU)`.
- **Character:** Snappy, tight `10-inch` midrange punch that sparkles cleanly when plucked softly and barks musically when dug in.

### 2. Hemp-Cone Jazz & Warm Hollowbody (`Cannabis Rex`)
- **Target Use:** Warm archtop/ES-335 jazz standards, neo-soul chords, and smooth bedroom blues (`Neck Humbucker`).
- **Chain:** `Princeton Clean (Volume 38%, Treble 58%, Bass 56%)` → `Spring Reverb (28%)` → `1x12 Eminence Cannabis Rex IR (Neumann U47 Close, LPF 7.0 kHz)` → `Short Wooden Room (0.9 s)`.
- **Character:** Thick, round, bell-like clean warmth with zero harshness on plain top strings.

### 3. Cranked Garage-Blues `6V6` Sag & Tape Slap (`Vol 8`)
- **Target Use:** Raw blues-rock leads, *Neil Young* / *Black Keys*-style ragged tube overdrive, and dynamic fuzz cleanup.
- **Chain:** `Klon Push (Gain 18%, Level 75%)` → `Princeton Cranked (Volume 78%, Treble 66%, Bass 36%)` → `1x10 Jensen C10R + 1x12 Tweed Blend IR` → `Mono Tape Slapback (115 ms, 20% Mix)` → `Spring (18%)`.
- **Character:** Elastic, sputtering, explosive tube-rectifier compression full of raw harmonic overtones.

### 4. Chris Isaak / Twin Peaks Nocturnal Bias Tremolo
- **Target Use:** Moody baritone or Stratocaster arpeggios, slow 50s/90s noir ballads, and cinematic surf-blues.
- **Chain:** `Princeton Edge (Volume 50%, Treble 60%, Bass 48%)` → `Tube Bias Tremolo (Depth 65%, Rate 3.8 Hz)` → `Deep Spring Tank (38% Mix)` → `1x12 Jensen P12N / C10R IR` → `Warm BBD Echo (360 ms, 18% Mix)`.
- **Character:** Lush, hypnotic, undulating tube-tremolo waves dripping in authentic vintage spring depth.

---

## Hardware Controller & Preset Mapping

### M-VAVE Tank-G / Tank-B (Studio 6V6 Blues/Indie Rig)
- **Slot A (Comp/OD):** Keep clean or engage a light **Klon / Warm Boost** (`DRIVE 15%`, `VOL 75%`) to push edge-of-breakup into singing studio lead territory.
- **Slot B (Amp):** Select **Blackface Clean / Deluxe / Princeton** model (`GAIN 45–62%`), keeping **`BASS` lowered (`40–45%`)** and **`MID` slightly lifted (`56–62%`)** to match the Princeton's thicker fixed-mid tone stack.
- **Slot D (Modulation):** Engage **Bias / Optical Tremolo** (`RATE 38%`, `DEPTH 52%`) for moody nocturnal ballad scenes.
- **Slot E (Cab IR):** Load a `1x10_Jensen_C10R.wav` or `1x12_Cannabis_Rex_U47.wav` IR (`HPF 80 Hz`, `LPF 8.0 kHz`).
- **Slot F (Delay/Reverb):** `Spring Reverb` (`MIX 28%`, `DECAY 50%`) + optional `115 ms` tape slapback.

### M-VAVE Black Box (Direct Studio Tracking Setup)
- **Noise Gate:** Keep **OFF (`0`)** so natural `6V6` rectifier sag and finger-touch dynamics respond freely across quiet phrasing.
- **CAB / IR Swap:** Pair Black Box's Blackface/Tweed amp model with `Princeton_JensenC10R_57_121.wav` (`LEVEL 85%`) for instant mix-ready 10-inch studio presence.
