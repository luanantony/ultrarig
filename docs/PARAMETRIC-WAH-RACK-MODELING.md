# Parametric Wah, Q-Zone & Rack Wah Modeling Guide

This guide details **Fasel / Halo inductor magnetic saturation**, asymmetric **LPF-to-Resonant-Peak** wah topologies, fixed **"Cocked Wah" / Q-Zone** tonal focus, and preset configuration for classic and rack-style wah circuits (CryBaby GCB95, Vox V847, DCR-1SR Rack Wah) within UltraRig for M-VAVE hardware (Tank-G v1/v2, Tank-B, and Black Box).

---

## 1. Inductor Physics & Circuit Architecture of Classic Wahs

A true analog wah pedal is far more complex than a sterile digital bandpass filter. In classic circuits (CryBaby, Clyde McCoy, Vox V847), a common-emitter BJT amplifier drives an **LC Resonant Tank** built around a **500 mH – 660 mH magnetic inductor** inside the feedback loop:

```
Guitar In ──► [ Input Buffer (True Bypass OR JFET Buffer for Fuzz Compatibility) ]
                    │
                    ▼
   [ Asymmetric BJT Gain Stage ] ◄───► [ Magnetic Inductor Core (Red Fasel / Yellow Halo) ]
                    │                    (Non-linear Core Saturation & Asymmetric Q Shift)
                    ▼
   [ Swept Resonant Peak + Partial Direct Bass Bleed ] (320 Hz Heel <-> 2.3 kHz Toe)
                    │
                    ▼
   [ Optional Q-Zone Fixed Boost (+0 to +12 dB) ] ──► [ Tube Preamp / Fuzz / Overdrive ]
```

### 1.1 Red Fasel vs. Yellow / Halo Inductor Profiles

1. **Red Fasel (Modern CryBaby / Slash / Dimebag):** Features a ferrite cup core that yields focused, aggressive upper-midrange resonance ($380\text{ Hz} - 2.3\text{ kHz}$) with crisp singing sustain—slicing cleanly through high-gain tube stacks.
2. **Yellow Fasel / Italian Halo (Vox V847 / Hendrix):** Exhibits softer, warmer magnetic core saturation across a smoother sweep ($320\text{ Hz} - 1.85\text{ kHz}$), ideal for 1960s funk strums and psychedelic Germanium Fuzz Face stacking.
3. **Partial Bass Bleed Topology:** Unlike thin synth bandpass filters that wipe out bottom end at toe-down settings, classic CryBaby circuits retain partial low-end harmonic bleed so single-note guitar solos never turn brittle.

### 1.2 The Fixed "Cocked Wah" & Q-Zone Architecture

Parking a wah pedal stationary at its resonant midpoint ($750\text{ Hz} - 1.15\text{ kHz}$) directly ahead of an overdriven tube amplifier—bypassing mechanical heel-to-toe sweeping entirely—produces the legendary horn-like **"Cocked Wah"** lead voice of **Michael Schenker**, **Mick Ronson**, and **Mark Knopfler** (*Money for Nothing*). UltraRig replicates this cleanly in **Q-Zone Mode** without tying up an expression pedal.

---

## 2. DSP Signal Chain & Processing Topology

```
Guitar / Bass In
   │
   ▼
[ Routing Mode: Expression Pedal Sweep / Fixed Cocked Q-Zone / Envelope Auto-Wah ]
   │
   ▼
[ Inductor Core Model: Red Fasel (Cutting) OR Yellow Halo (Warm Vocal) ]
   │ (Dynamic Q Modulation & Magnetic Saturation)
   ▼
[ Adjustable Frequency Range Matrix (Heel: 260-480 Hz | Toe: 1.5-2.6 kHz) ]
   │
   ▼
[ Rack Wah Post-Sweep Boost (+0 to +12 dB) & 6-Band Pre-Drive EQ ]
   │
   ▼
[ Downstream Fuzz / Tube Preamp Saturation (JCM800 / Tweed / Randall) ] ──► Cab IR ──► Out
```

---

## 3. Parameter Specifications

| Parameter | Range | Default | Unit | Description |
| :--- | :--- | :--- | :--- | :--- |
| `WAH_MODE` | `EXPR_PEDAL` / `COCKED_QZONE` / `ENVELOPE`| `EXPR_PEDAL`| mode | Foot expression sweep, fixed stationary Q-Zone, or dynamic auto-wah. |
| `INDUCTOR_CORE` | `RED_FASEL` / `YELLOW_HALO` | `RED_FASEL` | core | Ferrite cutting scream (`RED`) vs. vintage warm vocal (`YELLOW`). |
| `PEDAL_POS` | `0` - `100` | `52` | % | Sweep position (`0%` = Heel down; `100%` = Toe down; fixed in Q-Zone).|
| `HEEL_FREQ_HZ` | `250` - `500` | `360` | Hz | Lowest resonant throat cutoff at full heel-down position. |
| `TOE_FREQ_HZ` | `1400` - `2600` | `2150` | Hz | Highest piercing treble peak at full toe-down position. |
| `Q_RESONANCE` | `2.0` - `14.0` | `6.8` | - | Sharpness and vocal squelch intensity of the resonant inductor hump. |
| `INDUCTOR_SAT` | `0` - `100` | `45` | % | Magnetic core saturation softening harsh highs on heavy attacks. |
| `QZONE_BOOST_DB`| `0.0` to `+12.0` | `+4.0` | dB | Output push driving downstream distortion stages into singing sustain. |
| `AUTO_ENGAGE_MS`| `OFF` / `100 - 600`| `220` | ms | Automatically activates wah when moving expression pedal; bypasses at heel.|

---

## 4. Factory Scene Presets

### Scene A: Slash Appetite CryBaby Expressive Lead (Red Fasel)
- **Concept:** Singing, vocal, aggressive rock solo wah cutting effortlessly through a hot-rodded Marshall JCM800 stack.
- **Settings:** `WAH_MODE = EXPR_PEDAL`, `INDUCTOR_CORE = RED_FASEL`, `HEEL_FREQ_HZ = 360 Hz`, `TOE_FREQ_HZ = 2200 Hz`, `Q_RESONANCE = 7.2`, `QZONE_BOOST_DB = +4.5 dB`.
- **Downstream Chain:** JCM800 Hot-Rod `#39` + Vintage 30 4x12 IR + Studio Slapback.

### Scene B: Schenker / Money for Nothing Cocked Wah (Fixed Q-Zone)
- **Concept:** Legendary parked-wah midrange megaphone voice—thick, hollow, unmistakable classic-rock cut with hands/feet completely free!
- **Settings:** `WAH_MODE = COCKED_QZONE`, `INDUCTOR_CORE = YELLOW_HALO`, `PEDAL_POS = 48%` (~$940\text{ Hz}$ sweet spot), `Q_RESONANCE = 7.8`, `QZONE_BOOST_DB = +6.0 dB`.

### Scene C: Funk Clean Percussive V847 (Shaft / Hendrix Vocal)
- **Concept:** Tight, liquid, responsive 1970s funk rhythm and Hendrix lead voice built around sweet vintage Halo inductor saturation.
- **Settings:** `WAH_MODE = EXPR_PEDAL` (or `ENVELOPE`), `INDUCTOR_CORE = YELLOW_HALO`, `HEEL_FREQ_HZ = 330 Hz`, `TOE_FREQ_HZ = 1850 Hz`, `Q_RESONANCE = 5.8`, `INDUCTOR_SAT = 55%`.
- **Downstream Chain:** Clean Blackface Twin + Optical Comp (`2.6:1`) + Short Wood Room.

### Scene D: Dimebag High-Q Swept Metal Solo (DCR-1SR Rack Wah)
- **Concept:** Brutal, wide-ranging screaming rack wah spanning from guttural low growl ($280\text{ Hz}$) up to razor-sharp harmonic shred ($2.45\text{ kHz}$)!
- **Settings:** `WAH_MODE = EXPR_PEDAL`, `INDUCTOR_CORE = RED_FASEL`, `HEEL_FREQ_HZ = 280 Hz`, `TOE_FREQ_HZ = 2450 Hz`, `Q_RESONANCE = 11.5`, `QZONE_BOOST_DB = +8.0 dB`.

---

## 5. Hardware Setup & Mapping

### Tank-G (v1 / v2) Control Assignments
- **Footswitch A:** Scene A (Slash CryBaby Lead) / Scene B (Schenker Cocked Q-Zone Solo Boost!).
- **Footswitch B:** Scene C (Funk V847 Envelope/Pedal).
- **Footswitch C:** Scene D (Dimebag High-Q Rack Wah) / Bypass.
- **Knob 1 (FREQ / POS):** Manual Stationary `PEDAL_POS` dial (turns Tank-G into an instant adjustable Q-Zone pedal!).
- **Knob 2 (Q / PEAK):** Resonance Sharpness (`Q_RESONANCE`).
- **Knob 3 (BOOST):** Rack Wah Pre-Drive Gain Push (`QZONE_BOOST_DB`).

### Tank-B Control Assignments
- Funk, metal, and psychedelic bassists (Cliff Burton / Justin Chancellor style) can drop `HEEL_FREQ_HZ` to `180 Hz` and blend `35%` clean sub-bass beneath the wah so sweeps scream through heavy bands without ever losing low-end weight!

### Black Box Desktop Configuration
- **Expression Pedal 1 (`AUTO_ENGAGE = 220 ms`):** Rest the pedal at heel (`0%`) to bypass automatically; nudge toe forward to engage classic CryBaby sweeping cleanly mid-solo without hunting for a tiny toe switch!
- **JFET Buffer Mode:** Prevents treble collapse when placing fuzz circuits immediately *after* the wah stage.
