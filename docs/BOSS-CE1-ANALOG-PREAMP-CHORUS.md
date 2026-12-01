# Boss CE-1 Chorus Ensemble (Preamp Crunch + Split Dual-Amp) Routing Guide

This guide documents Ultrarig signal-chain topologies, **`uPC4558` discrete-style preamp saturation**, low-impedance buffer loading, **`MN3002` BBD Dry/Wet dual-amplifier stereo splitting**, and hardware preset mappings modeled after the classic **1976 Roland / Boss CE-1 Chorus Ensemble** (*John Frusciante*, *Andy Summers*, *Johnny Marr*, *Rush / Alex Lifeson*).

---

## Circuit Physics: Why the Original CE-1 Sounds Different from Every CE-2

Before compact 9V pedals existed, the AC-powered **Boss CE-1** (`1976`) was built directly from the modulation circuit inside the **Roland JC-120** jazz amplifier, introducing three quirks that define its cult sound:

- **Hot Input Preamp (`Level` Control & Soft Asymmetric Crunch):** Unlike modern true-bypass pedals, the CE-1 runs your guitar **permanently** through a low-headroom analog mic/line-style input preamp (`High / Low` sensitivity switch). Setting `Level` around `45–65%` in **High** mode adds creamy, touch-sensitive harmonic compression (`Frusciante` Stratocaster edge-of-breakup glue even when Chorus is switched OFF!).
- **Low Input Impedance Loading (`~50 kΩ` Warm Roll-Off):** Just like an analog Fuzz Face, the CE-1's relatively low input impedance gently rounds harsh `4 kHz+` single-coil spikes and thickens lower mids (`220–480 Hz`), making bright Strat and Telecaster pickups sound warm and vocal.
- **True Dual-Output Split (`Dry` Amp A vs. `100% Wet Vibrato` Amp B):** Internally, the CE-1 does **not** mix dry and wet in stereo on both outputs cleanly—it sends **Dry Preamp** straight to **Output L (`Mono/Direct`)** and **100%-Wet `MN3002` BBD Delay-Modulated Signal** to **Output R (`Stereo Effect`)**!
  - **Acoustic Space Blending:** When played through **two separate amps/IRs** (e.g., `Marshall Silver Jubilee` Left + `Fender Showman / Blackface` Right), your two speaker cones mix the Dry and pitch-modulated Wet waves *in the air*, creating huge 3D dimensionality with zero internal phase cancellation!
- **Chorus (Fixed Intensity, Slow Sine-Triangle) vs. Vibrato (`Rate` + `Depth`):**
  - **Chorus Mode:** Uses the single `Intensity` knob to speed up modulation while simultaneously narrowing depth cleanly (*classic shimmering wide sweep*).
  - **Vibrato Mode:** Unlocks independent `Rate` and `Depth` knobs for deeper, faster seasick Doppler pitch warble (`Black Hole Sun` / *Johnny Marr*).

---

## Recommended Ultrarig Dual-Amp CE-1 Chain

```
[Stratocaster (SS) / Telecaster / Rickenbacker 330]
   │
   ▼
[Optional CE-1 Input Impedance Load (50–100 kΩ)] ──► Softens 4 kHz ice-pick cleanly!
   │
   ▼
[CE-1 Analog Input Preamp Stage] ──► High Mode, Level 45–68% (Always-On Warmth & Edge Grit!)
   │
   ├──► [OUTPUT A (Dry Preamp Only): Left Path (-80% Pan)]
   │       └─► Marshall Silver Jubilee / Plexi Clean-Crunch + 4x12 V30/Greenback IR
   │
   └──► [OUTPUT B (100% Wet MN3002 BBD Chorus/Vibrato): Right Path (+80% Pan)]
           ├─► MN3002 Dark BBD Delay (~5–15 ms swept by LFO @ 0.35–1.8 Hz, LPF 3.2 kHz!)
           └─► Fender Twin / Showman / JC-120 Clean Amp + 2x12 Open-Back Jensen IR
   │
   ▼
[Master Room / Spring Ambience] ──► Verify Mono Fold-Down: Wet -2 dB if collapsing to mono!
```

### Inline Mono Amp Tip (Single-Amp Mode)
When running the CE-1 into a **single mono amp**, sum Output A + Output B **inside Ultrarig before the amp** (50/50 blend, with BBD `LPF 3.2 kHz` engaged) OR place the CE-1 **post-cab** if you want pristine hi-fi stereo spread without distorted chorus modulation!

---

## Parameter Specifications

| Stage / Parameter | Frusciante Strat Clean-Crunch | Andy Summers Police Stereo | Johnny Marr Vibrato Shimmer | Technical Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Input Preamp Mode** | `High` (`Level 58%`) | `Low` (`Level 40%`) | `High` (`Level 48%`) | Controls preamp clipping warmth and Stratocaster compression |
| **Input Impedance Sim** | `50 kΩ - 80 kΩ` | `250 kΩ` | `100 kΩ` | Smooths bright single-coil peaks (`>3.5 kHz`) naturally |
| **Effect Mode** | `Chorus` (50/50 Dual Amp) | `Chorus` (Split L/R) | `Vibrato` (or Fast `Chorus`) | Selects slow lush ensemble sweep vs. independent `Rate/Depth` wobble |
| **Intensity / Rate** | $28\% - 40\%$ (`~0.35 Hz`) | $35\% - 50\%$ (`~0.5 Hz`) | Vibrato `Rate 1.4 Hz` | Sets BBD clock sweep speed without seasick pitch drift |
| **Mod Depth** | Fixed by `Intensity` | Fixed by `Intensity` | `Depth 42% - 58%` | Sets `MN3002` delay excursion around $5\text{ ms}-14\text{ ms}$ |
| **BBD Wet LPF** | $2.8\text{ kHz} - 3.4\text{ kHz}$ | $3.2\text{ kHz} - 4.0\text{ kHz}$ | $3.0\text{ kHz}$ | Gives dark, velvety vintage `MN3002` warmth rather than digital shine |
| **Amp A (Dry Path)** | `Marshall Jubilee / Major` | `Marshall Plexi Clean` | `Fender Twin` / `JC-120` | Carries central dry pick transient and harmonic tube grit |
| **Amp B (Wet Path)** | `Fender Showman` / `Twin` | `Roland JC-120` | `Vox AC30 Top Boost` | Projects wide, dark-modulated stereo counterpoint |

---

## Curated Ultrarig Scenes

### 1. Under the Bridge / Blood Sugar Dual-Amp Crunch (Frusciante)
- **Target Use:** Expressive clean-to-edge Stratocaster chording, soul-funk embellishments, and wide chorus ballads.
- **Chain:** `CE-1 Preamp (High Mode, Level 62%, ~60 kΩ Input Load)` → *Left (`-80%`):* `Marshall 2555 Jubilee (Dry, Gain 48%) + 4x12 Greenback IR` | *Right (`+80%`):* `MN3002 Chorus (Intensity 34%, LPF 3.0 kHz)` → `Fender Showman Clean + 2x15/2x12 IR` → `Short Studio Room (1.1 s)`.
- **Character:** Thick, slightly pushed analog warmth that explodes into 3D space the instant Chorus engages.

### 2. Walking on the Moon / Message in a Bottle Wide Stereo (Summers)
- **Target Use:** Clean jazz-tinged suspended triads (`Telecaster` + `Echoplex`), arpeggiated 80s new-wave hooks.
- **Chain:** `Dynacomp Squeeze (3:1)` → `CE-1 Preamp (Low Mode, Level 42%)` → `Chorus Mode (Intensity 44%)` → `Left: Marshall Plexi Clean + 4x12` / `Right: Roland JC-120 + 2x12` → `Echoplex Tape Delay (365 ms, Mix 24%)`.
- **Character:** Glassy, unmistakable late-70s new-wave shimmer with wide stereo separation.

### 3. Smiths-Style Lush Vibrato & Rickenbacker Jangle (Marr)
- **Target Use:** Chimey open-chord indie jangle (`Rickenbacker 330` / `Jaguar`), shimmering arpeggios, and atmospheric rock.
- **Chain:** `CE-1 Vibrato Mode (Rate 1.2 Hz, Depth 45%, 50/50 Dual-Amp Blend)` → `Fender Twin Reverb` (Left) + `Vox AC30 Top Boost` (Right) → `Spring Reverb (1.8 s)`.
- **Character:** Rich, hypnotic harmonic movement without harsh modern chorus sheen.

### 4. Permanent Preamp-Only "Always-On" Grit Trick (Chorus OFF!)
- **Target Use:** Players chasing pure Frusciante/vintage-Marshall preamp warmth without modulation.
- **Chain:** `CE-1 Input Preamp ONLY (Chorus Bypassed, High Mode, Level 64%, 60 kΩ Load)` → `Marshall Jubilee / JTM45` → `4x12 Greenback IR`.
- **Character:** Tames brittle bridge single-coils while feeding creamy harmonic compression straight into British amp tubes.

---

## Hardware Controller & Preset Mapping

### M-VAVE Tank-G / Tank-B (Single-Amp Preamp + Dark Chorus Trick)
- **Slot A (Comp/Warmth):** Use a subtle low-gain boost (`DRIVE 12–18%`, `TONE 42%`) ahead of your clean amp to emulate the CE-1's warm `High-Mode` input preamp saturation.
- **Slot D (Modulation):** Select **Analog Chorus**, keep `RATE` slow (`18–25%`), `DEPTH` moderate (`45–55%`), and **darken `TONE / LPF` if available** (or roll guitar Tone to `8.5/10`) to mimic dark `MN3002` BBD warmth.
- **Slot B / E (Amp & Cab):** Pair with **Marshall Jubilee / Fender Twin** (`GAIN 35%`) + `Greenback_4x12.wav` IR.

### M-VAVE Black Box (USB Dual-Amp Split Inside Ultrarig)
- **USB Routing:** Run Black Box cleanly (`MOD OFF`) into **Ultrarig's Dual-Amp CE-1 Matrix**, letting Ultrarig drive the **Dry Amp (`Jubilee`)** on Left and **`100% Wet MN3002 BBD` (`Twin/JC-120`)** on Right for authentic 1976 studio stereo spread.
