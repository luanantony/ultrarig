# Surf Rock 6G15 Outboard Spring Drip & Bias Tremolo Routing Guide

This guide covers Ultrarig pre-amp reverb routing, dispersive spring-tank "drip" physics, `JBL D130F` / `Fender Showman 2x15` aluminum-dustcap IR selection, tube bias tremolo placement, and hardware preset mappings modeled after the classic **1963 Fender 6G15 Outboard Tube Reverb Tank** (*Dick Dale*, *The Ventures*, *The Shadows*, *Tarantino* surf rigs).

---

## 6G15 Spring Physics & Why Pre-Amp Placement Creates "Drip"

Most modern players automatically put reverb *last* after the amp and cabinet IR. While post-cab reverb sounds spacious and hi-fi, authentic 1962–1964 surf rock gets its unmistakable wet splash ("**the drip**") from placing an all-tube **6G15 Spring Unit *in front of* the guitar amplifier**:

- **Tube-Driven Long Accutronics Springs (`Dwell` Control):** Inside a 6G15, a `6K6` / `12AT7` tube pushes a transformer straight into two long coiled springs (`~35–42 ms` initial dispersive bounce). Cranking `Dwell` (`65–85%`) drives the input spring transducer into chirpy dispersion, turning crisp muted staccato picks into metallic water-droplet splashes (*"pew-pew-boing"*).
- **Pre-Amp Amp + Speaker Compression on the Splash:** Feeding the wet spring splash **into** the preamp and `Showman / Twin` power tubes means the **reverb splash hits the amp's breakup and speaker cone compression alongside the dry note** — thickening the splash and glueing it inside the 60s speaker midrange (`500 Hz - 3.8 kHz`).
- **Tone Knob (`Bright Pre-Emphasis -> Darkening`):** The 6G15's `Tone` pot blends dark `400 Hz` warmth against crisp `3.5 kHz` spring metallic sparkle. Setting `Tone` around **55–70%** unlocks liquid drip without ear-piercing ice pick.
- **JBL D130F Aluminum Dustcap Authority (`2x15` Showman / Dual Showman):** Dick Dale ran heavy flatwound strings (`0.016–0.060`) into a Blonde/Blackface `Showman` loaded with `15-inch JBL D130` aluminum-dome speakers. Unlike warm Greenbacks, `JBL D130` / `Jensen C12N` speakers project massive punchy lows (`85 Hz`) and razor-fast high transients (`3 kHz - 6 kHz`) that make spring drip explode off the fretboard.

---

## Recommended Ultrarig Pre-Amp Surf Chain

```
[Stratocaster / Jaguar / Jazzmaster (Bridge + Middle or Bridge Single-Coil)]
   │  (Thick pick, heavy strings .011–.013+ for classic percussive snap)
   ▼
[6G15 Outboard Tube Reverb Unit (PRE-AMP!)]
   │  Dwell: 65–85% | Mix: 35–55% | Tone: 55–68% | Spring Tension: Loose-Medium
   ▼
[Optional Slapback Tape Echo (105 ms)] ──► Subtle Shadows/Rockabilly thickness
   │
   ▼
[Fender Blonde Showman / Twin Reverb Clean-to-Edge Amp] ──► Volume 55–70% (punchy headroom!)
   │
   ▼
[Tube Bias Tremolo (Between Preamp & Power Stage)] ──► Depth 45–65%, Rate 4.5–6.5 Hz
   │
   ▼
[2x15 JBL D130F / 2x12 Jensen C12N Cab IR] ──► SM57 + U47 Blend (LPF 9.0 kHz keeps aluminum snap!)
```

### Post-Amp vs. Pre-Amp Rule for Surf vs. Spaghetti Western
- **Classic SoCal Surf (`Miserlou`, `Pipeline`, `Wipe Out`):** Always run the spring reverb **before the amp** (`Pre-Amp 6G15`) with high `Dwell (70%+)` so double-picked 16th-note runs splash percussively.
- **Spaghetti Western / Cinematic Noir (`Bang Bang`, Twin Peaks):** Add a **Post-Cab Tape Delay (`125 ms`)** or slight **Bias Tremolo** after the `Showman`/`Twin` model while keeping a high-mix `6G15` drip up front.

---

## Parameter Specifications

| Stage / Parameter | Dick Dale Heavy Drip | Ventures Clean Surf | Spaghetti Western Trem | Technical Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Reverb Placement** | **Pre-Amp** (Before Amp!) | **Pre-Amp** (Moderate) | **Pre-Amp** + Post-Room | Makes spring splash saturate and compress inside amp tubes |
| **6G15 Dwell (Input Drive)** | $75\% - 88\%$ | $55\% - 68\%$ | $68\% - 80\%$ | Drives dispersive chirping "drip" on staccato pick attacks |
| **6G15 Mix** | $45\% - 60\%$ | $30\% - 42\%$ | $48\% - 65\%$ | Blends splash prominently beside dry guitar |
| **6G15 Tone** | $58\% - 68\%$ | $52\% - 62\%$ | $45\% - 56\%$ (Darker) | Sets metallic spring splash brightness (`>2.5 kHz`) |
| **Spring Decay** | $2.2\text{ s} - 2.8\text{ s}$ | $1.8\text{ s} - 2.3\text{ s}$ | $2.5\text{ s} - 3.2\text{ s}$ | Long enough for splash tail, fast enough to keep 16th notes clear |
| **Amp Model & Gain** | Blonde Showman (`Vol 68%`) | Blackface Twin (`Vol 48%`) | Twin Reverb (`Vol 55%`) | Pushes clean tubes just to edge-of-breakup percussive punch |
| **Bias Tremolo** | OFF (or subtle `25%`) | OFF | `Depth 62%`, `Rate 4.8 Hz` | Classic pulsing tube-bias throb (*Twin Peaks / Morricone*) |
| **Cab IR Blend** | `2x15 Showman JBL D130F` | `2x12 Jensen C12N` | `2x12 Jensen / Oxford` | Delivers fast aluminum-dustcap snap or warm vintage cone bite |
| **Post-Cab HPF / LPF** | $75\text{ Hz} / 9.2\text{ kHz}$ | $75\text{ Hz} / 9.5\text{ kHz}$ | $80\text{ Hz} / 7.8\text{ kHz}$ | Preserves high spring shimmer without piercing digital screech |

---

## Curated Ultrarig Scenes

### 1. Miserlou 1963 Showman Tsunami Drip (Dick Dale Style)
- **Target Use:** Blistering rapid tremolo picking on thick strings (`Strat Bridge Single-Coil`).
- **Chain:** `6G15 Spring Reverb PRE-AMP (Dwell 82%, Mix 52%, Tone 64%)` → `Blonde Showman (Vol 68%, Bass 55%, Mid 58%, Treb 66%)` → `2x15 JBL D130F Cab IR (LPF 9.2 kHz)`.
- **Character:** Explosive, percussive, dripping water-splash attack with monstrous 15-inch low-end authority.

### 2. Walk Don't Run Mosrite/Jazzmaster Studio Surf
- **Target Use:** Clean chord melodies, crisp palm-muted basslines, and classic Ventures 60s instrumentals.
- **Chain:** `Opto Comp (2.5:1)` → `6G15 Spring PRE-AMP (Dwell 60%, Mix 36%, Tone 58%)` → `Blackface Twin Clean (Vol 46%, Bright ON, Mid 52%)` → `2x12 Jensen C12N IR` → `Short Mono Slap Delay (95 ms, 14% Mix)`.
- **Character:** Sparkling, articulate vintage studio surf with tight spring depth.

### 3. Morricone Spaghetti Western & Tarantino Noir
- **Target Use:** Minor-key baritone/Strat twang melodies, dramatic sustained chords, and brooding film cues.
- **Chain:** `6G15 Spring PRE-AMP (Dwell 74%, Mix 55%, Tone 48%)` → `Twin Reverb Edge (Vol 58%)` → `Tube Bias Tremolo (Sine, Depth 68%, Rate 4.4 Hz)` → `2x12 Oxford IR (LPF 7.6 kHz)` → `Tape Slapback (125 ms)`.
- **Character:** Moody, trembling analog tension dripping with vintage tube reverb.

### 4. Garage-Surf Punk & Fuzz Splash
- **Target Use:** Modern indie/garage surf (*The Cramps*, *Thee Oh Sees*, *Wavves*) with aggressive mid-grit.
- **Chain:** `6G15 Spring PRE-AMP (Dwell 88%, Mix 58%)` → `Silicon Fuzz / Rat (Gain 45%)` → `Tweed Deluxe / Showman Cranked` → `1x12 Jensen P12Q + 2x15 JBL Blend IR`.
- **Character:** Trashy, wild spring explosion saturating straight into roaring tube fuzz.

---

## Hardware Controller & Preset Mapping

### M-VAVE Tank-G / Tank-B (Pre-Amp Surf Trick)
Because hardware multi-effects lock the built-in `REV` slot **post-amp/post-cab** rather than ahead of the amp:
- **Workaround Inside Tank-G:** Place an **external spring reverb pedal** ahead of Tank-G's input (`AMP Clean Showman/Twin` + `JBL 2x15 IR`), OR inside Tank-G raise `REV` `MIX (42–50%)` and `BRIGHTNESS/TONE (65%)` while setting `AMP` (`Blackface Twin`) slightly pushed (`GAIN 38–42%`) and pairing with a bright **`JBL_D130_2x15.wav` IR (`LPF 9.5 kHz`)** for crisp metallic splash.

### M-VAVE Black Box + Ultrarig Pre-Amp 6G15
- **Black Box Output:** Set Black Box or interface input to clean dry DI (or engage `Tube Bias Tremolo` inside Ultrarig).
- **Ultrarig Ordering:** Put Ultrarig's `Spring Reverb (Dwell 80%)` **first in the chain** ahead of the `Blonde Showman / Twin` amp model and `2x15 JBL D130` IR — reproducing authentic 1963 6G15 pre-amp physics effortlessly.
