# EVH 5150 III Stealth / EL34 3-Channel Routing Guide

This guide covers Ultrarig signal-chain routing, power-tube voicing, progressive gain staging, and hardware preset mappings modeled after the **EVH 5150 III 100S Stealth** and **EL34 100W** 3-channel tube heads (Green Clean, Blue Crunch, and Red High-Gain Lead).

---

## Amplifier Topology & Channel Voicing

While older 5150 architectures ran shared EQ and aggressive 6L6 mid-scoop characteristics, the **5150 III Stealth / EL34** platform pairs high-headroom cascaded 12AX7 preamp gain stages with concentric per-channel controls and selectable output damping:

- **Channel 1 (Green — Clean / Edge-of-Breakup):** Tight, glassy clean with boosted headroom in the Stealth revision (`Stealth` eliminates premature clean breakup while retaining dynamic chime). Pairs smoothly with analog chorus and plate reverb or serves as a pedal-platform foundation.
- **Channel 2 (Blue — High-Gain Crunch / Modern Rhythm):** Signature brown-sound midrange bark with tighter bass tracking than earlier 6L6 heads. The Stealth/EL34 Blue channel already carries enough saturation for palm-muted djent/hard-rock riffs when pushed lightly by a clean OD boost (`Level 80%+`, `Drive 0–10%`).
- **Channel 3 (Red — Liquid Lead & Modern Saturation):** Cascaded 6-stage preamp compression with extreme sustain and singing upper-mid harmonic bloom. Requires disciplined input gating and sub-100 Hz control so pick attacks remain articulate under heavy gain.
- **Power-Section Resonance & Presence:** Global `Resonance` sets negative-feedback low-end thump ($75\text{ Hz} - 125\text{ Hz}$ speaker excursion), whereas per-channel `Presence` dials upper-harmonic bite ($3.2\text{ kHz} - 6.5\text{ kHz}$) in the phase-inverter loop.
- **EL34 vs. 6L6 Stealth Bias Feel:** EL34 modeling brings chewy $750\text{ Hz} - 1.4\text{ kHz}$ midrange grind and softer transient edges; Stealth 6L6 modeling tightens sub-120 Hz tracking and adds crystalline top-end punch.

---

## Recommended Ultrarig Signal Chain

```
[Guitar Pickup (Active / High-Output Passive Humbucker)]
   │
   ▼
[Fast Sidechain Noise Gate] ──► Keyed from dry DI, -48 dB Thresh, Fast Hold (18 ms)
   │
   ▼
[Tightening Pre-OD Boost (Blue/Red Only)] ──► Tube Screamer / Precision OD (Drive 0%, Level 85%, Tone 60%)
   │                                           Or internal 95–115 Hz pre-EQ cut (-3 dB)
   ▼
[EVH 5150 III 3-Channel Preamp Model] ──► Green (Clean) / Blue (Crunch) / Red (Stealth Lead)
   │
   ▼
[EL34 / Stealth 6L6 Power Amp + Global Resonance] ──► Master @ 35–48% for optimal phase-inverter bloom
   │
   ▼
[4x12 EVH Celestion Heritage G12M / V30 Cab IR] ──► SM57 Cap Edge + R121 Ribbon (20% blend)
   │
   ▼
[Post-Cab Surgical EQ] ──► HPF 85 Hz (18 dB/oct), LPF 7.8 kHz, optional 4.1 kHz fizz notch (-2 dB)
   │
   ▼
[Post-Loop Stereo Time Effects] ──► Micro-Pitch Detune (±7 cents) → Dotted-1/8 Delay (Leads) / Short Plate
```

### Gain-Staging Rule for Blue & Red Channels
Avoid diming `Channel Gain` past **65–70%** when a pre-boost is active. Let the pre-OD trim sub-100 Hz mud before the grid clips, and keep the preamp `Gain` around **45–58%** on **Blue** and **50–62%** on **Red** so extended chords stay intelligible.

---

## Parameter Specifications

| Stage / Parameter | Green (Clean) | Blue (Stealth Crunch) | Red (Liquid Lead) | Technical Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Input Gate Thresh** | Bypass / $-70\text{ dB}$ | $-48\text{ dB}$ to $-42\text{ dB}$ | $-44\text{ dB}$ to $-38\text{ dB}$ | Clamps single-coil/humbucker hum between tight staccato riffs |
| **Pre-OD Drive / Level** | OFF | Drive $0\%$, Level $85\%$ | Drive $5\%$, Level $80\%$ | Tightens pick transient and rolls off sub-100 Hz flub before distortion |
| **Preamp Gain** | $20\% - 32\%$ | $46\% - 58\%$ | $52\% - 64\%$ | Keeps note separation intact while hitting rich tube saturation |
| **Bass** | $52\%$ | $42\% - 48\%$ | $38\% - 45\%$ | Prevents low-string power-chord bloom from choking the power amp |
| **Mid** | $55\%$ | $58\% - 66\%$ | $52\% - 60\%$ | Drives signature EVH growl and mix-cutting solo vocal quality |
| **Treble** | $58\%$ | $54\% - 60\%$ | $50\% - 56\%$ | Sets upper-harmonic pick snap without ice-pick harshness |
| **Presence (Ch-Specific)** | $55\%$ | $58\% - 64\%$ | $48\% - 55\%$ | Balances cab brightness per channel in the negative-feedback loop |
| **Global Resonance** | $45\%$ | $55\% - 62\%$ | $48\% - 54\%$ | Shapes $4\times12$ closed-back speaker thump ($85\text{ Hz}-110\text{ Hz}$) |
| **Cab IR Blend** | EVH G12M + U47 | EVH G12M/V30 + SM57/R121 | V30 + Dual SM57/MD421 | Delivers balanced punch without digital $4\text{ kHz}$ fizz |
| **Post-Cab HPF / LPF** | $75\text{ Hz} / 10\text{ kHz}$ | $85\text{ Hz} / 7.8\text{ kHz}$ | $90\text{ Hz} / 7.5\text{ kHz}$ | Fits seamlessly alongside bass guitar and cymbals in full mixes |

---

## Curated Ultrarig Scenes

### 1. Stealth Glassy Clean & Wet Stereo Mod (Channel 1 — Green)
- **Target Use:** Arpeggiated clean intros, ambient clean passages, or pedal-platform chord voicings.
- **Chain:** `Green Ch (Gain 24%, Bass 52%, Mid 54%, Treb 60%)` → `EVH 4x12 G12M IR` → `Micro-Pitch Detune (±8 cents, 24% Mix)` → `Lush Hall Reverb (2.8 s, Pre-delay 25 ms)`.
- **Character:** Crisp, punchy, zero flub on low strings with 90s rack-style stereo width.

### 2. Blue Channel Modern Crunch Rhythm (Channel 2 — Blue)
- **Target Use:** Drop-C / Drop-B progressive metal, modern hard rock, and tight palm-muted rhythm tracking.
- **Chain:** `Sidechain Gate (-46 dB)` → `Precision Pre-Boost (Drive 0%, Level 85%, Tight Low-Cut)` → `Blue Ch (Gain 50%, Bass 44%, Mid 62%, Treb 56%, Pres 60%)` → `Resonance 58%` → `V30 + G12M Blend IR` → `HPF 85 Hz / LPF 7.8 kHz`.
- **Character:** Dry, percussive chunk on palm mutes with thick EL34-flavored midrange grind.

### 3. Red Channel Liquid 80s/Modern Lead (Channel 3 — Red)
- **Target Use:** Legato soloing, wide-interval tapping, and singing high-register sustain.
- **Chain:** `Gate (-45 dB)` → `Red Ch (Gain 58%, Bass 40%, Mid 56%, Treb 52%, Pres 50%)` → `V30 Dual-Mic SM57/R121 IR` → `Micro-Pitch (±6 cents, 18% Mix)` → `Stereo Tape Delay (390 ms, Fdbk 32%, Mix 24%)` → `Plate Reverb (1.6 s)`.
- **Character:** Endless harmonic compression under fingers while preserving warm, vocal solo edges.

### 4. Brown-Sound Variac Classic Rock (Channel 2 — Pushed EL34 Mode)
- **Target Use:** Eb-tuned classic arena riffs, harmonics, and dynamic volume-knob cleanup.
- **Chain:** `Phase 90 Style Phaser (Pre-Amp, Slow 0.25 Hz, 28% Mix)` → `Blue Ch EL34 Bias (Gain 56%, Master 55% sag, Mid 66%, Treb 58%)` → `EVH 25W Heritage Greenback IR` → `Short Mono Slap Delay (95 ms) + Spring/Room Ambience (1.2 s)`.
- **Character:** Elastic tube sag, blooming pinched harmonics, and vintage woody Greenback compression.

---

## Hardware Controller & Preset Mapping

### M-VAVE Tank-G / Tank-B (3-Channel Live Rig Layout)
- **Preset 1 (Green Clean):** `AMP` clean US/EVH headroom (`GAIN` 22%, `BASS` 52, `MID` 54, `TREB` 60) + `MOD` light chorus (`DEPTH` 22%) + `REV` Hall (`MIX` 32%).
- **Preset 2 (Blue Rhythm Crunch):** `GATE` fast (`THRESH` 55%) + `OD/BOOST` (`DRIVE` 5%, `VOL` 85%) → `AMP` high-gain British/EVH Blue (`GAIN` 50%, `MID` 64, `TREB` 58) → `IR` 4x12 V30/G12M → `DLY/REV` OFF (or tight 10% Room).
- **Preset 3 (Red Lead):** `GATE` (`THRESH` 52%) → `AMP` Red High-Gain (`GAIN` 60%, `BASS` 42, `MID` 58, `PRES` 52) → `IR` V30 Warm Ribbon Blend → `DLY` Stereo 380 ms (`MIX` 25%) + `REV` Plate (`MIX` 22%).

### M-VAVE Black Box (Desktop & Direct FOH Setup)
- **NOISE GATE:** Enable around `45–55` on Blue/Red presets; disable on Green Clean.
- **PRE/OD:** Engage clean overdrive boost (`GAIN 0`, `TONE 62`, `LEVEL 82`) ahead of Blue Rhythm for tighter 7-string/drop-tuned definition.
- **AMP / CAB:** Match EL34/5150 high-gain model with a custom `EVH_G12M_V30_Blend.wav` IR (`HPF 85 Hz`, `LPF 7.8 kHz`).
- **DLY / REV:** Assign foot/button toggle to Stereo Delay (`390 ms`, `FDBK 30%`, `MIX 24%`) so Blue Rhythm instantly transforms into a solo tone without switching amp slots.
