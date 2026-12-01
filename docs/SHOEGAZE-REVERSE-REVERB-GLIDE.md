# Shoegaze Pre-Fuzz Reverse Reverb & Glide-Guitar Routing Guide

This guide documents Ultrarig **Pre-Dirt Reverse / Gated Reverb** signal chains (*Alesis Midiverb II / Yamaha SPX90* early reflections ahead of distortion), **Jazzmaster Glide-Guitar** dynamics, **Big Muff / Tone Bender / ProCo RAT** wall-of-sound saturation, and hardware preset mappings modeled after **My Bloody Valentine (`Loveless`)**, **Slowdive (`Souvlaki`)**, and **Nothing / Whirr**.

---

## Pre-Fuzz Reverse Physics: Why Order Defines Shoegaze

Putting lush cathedral reverb *after* fuzz produces a bright, airy ambient lead (`post-rock`). By contrast, classic **1991 shoegaze** flips the pedalboard backwards—feeding **Reverse or Gated Reverb directly *into* fuzz and a cranked tube amplifier**:

- **Reverse Reverb Envelope (`180 ms - 450 ms` Pre-Delay & Swell):** Instead of decaying softly after a note, an `SPX90` / `Midiverb II` reverse-gate patch swells reflections *upward* into a sudden cutoff wall. When fed into a **Big Muff, Tone Bender, or Marshall JCM800**, the swirling harmonic overlap intermodulates inside the clipping diodes, turning strummed major-7th chords into breathing, jet-engine-like sheets of pink noise!
- **Pre-Reverb HPF (`180 Hz - 260 Hz`) Is Mandatory:** Sending low-E/A bass fundamentals (`82–140 Hz`) into reverse reverb *before* fuzz creates chaotic sub-bass mud and flubby speaker fart. Rolling off sub-200 Hz inside the **Reverse Reverb block only** (or keeping a short `40–70% Mix`) leaves crisp chord root definition intact!
- **Jazzmaster Tremolo-Arm "Glide Guitar" Dynamics:** Kevin Shields' signature pitch-drifting strum relies on keeping light **optical compression (`2.5:1`)** or gentle **pre-amp breakup** responsive to vibrato-arm dips while keeping Noise Gates **OFF** (or very low `-62 dB`) so breathy reverse tails never snap abruptly.
- **Speaker Cab Smoothing (`4x12 Greenback` / `Roland JC-120` + `Fender Twin`):** Running pre-fuzz reverse noise into a **dark `Greenback` / `V30` IR (`LPF 6.8–7.4 kHz`)** eliminates harsh high-frequency static fizz while preserving huge midrange chord swell.

---

## Recommended Ultrarig Pre-Fuzz Shoegaze Chain

```
[Jazzmaster / Jaguar (Bridge + Neck Single-Coils, Tremolo Arm)]
   │
   ▼
[Pre-Reverb Dynamics & Tone] ──► Optional Opto Comp (2.5:1) + Pre-HPF 180 Hz (Wet Path Only!)
   │
   ▼
[PRE-FUZZ REVERB: Alesis Midiverb II / SPX90 Reverse OR Gated Reverb]
   │  Decay: 220–420 ms | Wet Mix: 45–85% (100% Wet for pure vacuum-cleaner MBV wash!)
   │  Filter: Wet HPF 210 Hz, Wet LPF 4.8 kHz (keeps fuzz smooth!)
   ▼
[Fuzz & Overdrive Wall] ──► Op-Amp / Ram's Head Big Muff OR Marshall Guv'nor / Tone Bender
   │                         (Sustain 60–78%, Tone 48–55% — avoid extreme Fuzz 100% mud!)
   ▼
[Amp Platform] ──► Marshall JCM800 / Plexi Edge (Kevin Shields) OR Fender Twin / JC-120 (Slowdive)
   │
   ▼
[Cab IR Blend] ──► 4x12 Greenback/V30 (LPF 7.2 kHz) OR 2x12 Alnico/Jensen (Slowdive Clean)
   │
   ▼
[Optional Post-Cab Glue] ──► Subtle Analog Chorus / PS-2 Pitch-Delay + Stereo Hall (Low Mix 18%)
```

### Mixing Tip: `50–65%` Reverse Mix vs. `100%` Wash
At **`100% Wet`** on a pre-fuzz Reverse Reverb, pick transients disappear completely into an amorphous, rhythmic vacuum-cleaner drone (*To Here Knows When*). For live bands where you still need chord rhythms to punch through drums and bass, dial the **Pre-Fuzz Reverse/Gated Mix to `45–62%`** so dry string attack survives into the fuzz while reflections bloom underneath!

---

## Parameter Specifications

| Stage / Parameter | MBV *Loveless* Glide Wall | Slowdive *Souvlaki* Shimmer | Modern Nugaze (`Whirr / Nothing`) | Technical Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Pre-Dirt Effect Type** | `Reverse` / `Early Reflections` | `Soft Focus` (`Plate + Chorus`) | `Gated Hall` (`320 ms`) | Shapes envelope swell feeding into distortion diodes |
| **Reverse Decay / Gate** | $280\text{ ms} - 420\text{ ms}$ | $1.8\text{ s}$ (Pre-Dist) + $3.5\text{ s}$ (Post) | $240\text{ ms} - 340\text{ ms}$ | Sets rhythmic breath speed before chord wash cuts off |
| **Pre-Dirt Wet Mix** | $65\% - 100\%$ Wet | $38\% - 52\%$ | $45\% - 62\%$ | Balances blurred ambient wash against dry strum definition |
| **Pre-Dirt Wet HPF / LPF** | `HPF 220 Hz / LPF 4.5 kHz` | `HPF 180 Hz / LPF 6.0 kHz` | `HPF 240 Hz / LPF 5.0 kHz` | Prevents sub-bass flub and static fizz inside fuzz pedals |
| **Fuzz / Drive Model** | `Tone Bender` / `Guv'nor` / `Muff` | `ProCo RAT` (`Filter 52%`) | `Op-Amp Big Muff` (`Sust 68%`) | Compresses and saturates reverse reverb tails into pink-noise wall |
| **Amp Model & Gain** | `Marshall JCM800 / Vox` (`50%`) | `Roland JC-120` / `Twin Clean` | `Hiwatt DR103` / `5150 Blue` (`40%`) | High-headroom cleans handle Op-Amp Muff; Marshall clips Tone Bender |
| **Cab IR & LPF** | `4x12 Greenback` (`LPF 7.0 kHz`) | `2x12 JC-120 / Twin` (`8.5 kHz`) | `4x12 V30 + R121` (`LPF 7.2 kHz`) | Smooths harsh upper static while keeping dense wall-of-sound mids |
| **Noise Gate** | **OFF** (or $-65\text{ dB}$) | **OFF** | $-52\text{ dB}$ (Staccato breaks only) | Never choke evolving reverse-reverb chord swells |

---

## Curated Ultrarig Scenes

### 1. Only Shallow / To Here Knows When Glide-Guitar Wall (`MBV`)
- **Target Use:** Whammy-arm *glide* strumming (`Jazzmaster`), dreamy wall-of-sound choruses, and hypnotic drone chords.
- **Chain:** `Reverse Reverb PRE-FUZZ (Decay 340 ms, Mix 72%, Wet HPF 220 Hz, LPF 4.6 kHz)` → `Marshall Guv'nor / Tone Bender Crunch (Gain 65%)` → `Marshall JCM800 / Vox AC30 Edge (Mid 64%, Treb 56%)` → `4x12 Greenback + R121 IR (LPF 7.0 kHz)`.
- **Character:** Breathing, textured wave of distorted reverb that swells up into every chord change.

### 2. Alison / Souvlaki Space Station Twin-Verb (`Slowdive`)
- **Target Use:** Sparkling arpeggiated major-7th melodies, chorus-soaked clean rhythms, and soaring post-fuzz pads.
- **Chain:** `Soft Focus Plate PRE-RAT (Mix 40%, 1.6 s)` → `ProCo RAT (Dist 42%, Filter 50% — Clean-Crunch Solo)` → `Roland JC-120 Clean + 2x12 IR` → `Boss PS-2 Digital Pitch Delay (380 ms, +12 cents shimmer)` → `Cathedral Hall (4.0 s)`.
- **Character:** Ethereal, shimmering wall of glass that effortlessly fills huge atmospheric spaces.

### 3. Modern Heavy Nugaze Drop-D Wall (`Nothing / Whirr`)
- **Target Use:** Crushing alt-metal-meets-shoegaze riffs with audible heavy snare/kick punch underneath.
- **Chain:** `Gated Hall PRE-MUFF (Decay 260 ms, Mix 48%, Wet HPF 240 Hz)` → `Op-Amp Big Muff (Sustain 66%, Tone 54%)` → `Hiwatt DR103 / Clean 100W Headroom (Mid 68%)` → `4x12 V30 + G12T-75 IR (HPF 82 Hz, LPF 7.2 kHz)` → `Short Plate (1.5 s)`.
- **Character:** Massive fuzzy weight where riffs still hit hard without collapsing into indistinct mush.

### 4. Tremolo-Picked Post-Blackgaze Shimmer (`Deafheaven`)
- **Target Use:** Rapid minor-key tremolo picking soaked in emotional post-fuzz reverb and warm overdrive.
- **Chain:** `HM-2 / Tube Screamer Push` → `5150 / Mesa Crunch` → `4x12 V30 IR` → `Post-Cab Stereo Shimmer Hall (4.8 s, Wet HPF 240 Hz, LPF 5.5 kHz)`.
- **Character:** Contrasts pre-fuzz blur with crisp post-cab tremolo clarity inside cathedral ambience.

---

## Hardware Controller & Preset Mapping

### M-VAVE Tank-G / Tank-B (Pre-Dirt Shoegaze Workaround)
Because compact pedals lock `Slot F REV` **after** distortion rather than ahead of it:
- **Hardware Workaround:** Plug an inexpensive external reverse/hall reverb pedal (or Zoom MS-70CDR) **before** Tank-G's input (`Guitar -> Pre-Reverb -> Tank-G Fuzz/Marshall -> Greenback IR`), OR inside Tank-G stack `DLY (Short 140 ms Slap, FDBK 45%, MIX 38%)` + dark `AMP Fuzz` + `MOD Chorus` + `Hall Reverb (MIX 45%)` for instant lush dreamy haze!

### M-VAVE Black Box + Ultrarig Pre-Fuzz Matrix
- **Noise Gate:** Keep **OFF (`0`)** across shoegaze presets so reverse swell tails breathe naturally.
- **Ultrarig Ordering:** Put Ultrarig's `Reverse Reverb (220 Hz Wet HPF)` **ahead** of Black Box's `Op-Amp Muff / Marshall` amp and `Greenback 4x12` IR over USB for authentic 1991 *Loveless* studio textures.
