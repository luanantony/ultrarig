# Weissenborn Hollow-Neck & Acoustic Lap Steel Routing Guide

This guide outlines recommended Ultrarig signal-chain topologies, acoustic cavity compensation, bar-slide harmonic control, and hardware preset mappings for hollow-neck Hawaiian acoustic lap steel guitars (Weissenborn Style 1–4, all-Koa and Sitka spruce-top replicas) and acoustic square-neck slide instruments played horizontally with a solid stainless steel or brass bar.

---

## Acoustic Physics & Signal Characteristics

Unlike solid-neck acoustic guitars or magnetic-pickup electric lap steels, a traditional Weissenborn constructs both its body and tapered trapezoidal neck as a single continuous hollow soundbox. That architecture produces a distinct acoustic signature:

- **Extended Helmholtz & Neck-Cavity Coupling ($125\text{ Hz} - 210\text{ Hz}$):** The hollow neck adds internal air volume and back/side surface area, boosting low-mid bloom. Under stage amplification (undersaddle piezo, K&K Pure Western soundboard transducers, or magnetic soundhole pickups), this region easily turns into feedback-prone mud.
- **Zero-Fret Steel Bar Harmonics ($2.2\text{ kHz} - 5.5\text{ kHz}$):** Sliding a cylindrical Stevens or Shubb bar over bronze/phosphor-bronze strings eliminates fret buzz while accentuating pure even-order sustain and lateral scraping transients during fast glissandi.
- **Natural Koa Sustain Envelope:** All-Hawaiian Koa instruments exhibit a compressed woody midrange bark with a slower, sweeter upper-treble transient than rosewood dreadnoughts. Over-compressing in DSP flattens the player's bar vibrato dynamics and exaggerates piezo quack.
- **Open & Extended Lap Tunings:** Standard open-D (`D-A-D-F#-A-D`), open-G (`G-B-D-G-B-D` / high-bass `G-B-D-G-B-D` or `D-G-D-G-B-D`), and Hawaiian `C6` (`C-E-G-A-C-E`) generate dense sympathetic octave intervals that demand wide, non-muddy stereo imaging.

---

## Recommended Ultrarig Signal Chain

```
[Dual Source / Piezo or Soundboard Transducer / Soundhole Mag]
   │
   ▼
[Input High-Pass & Sub-Rumble Guard] ──► 75 Hz (18 dB/oct) eliminates lap/stand handling thump
   │
   ▼
[Parametric Anti-Feedback / Cavity Notch] ──► Narrow Q (4.5–7.0) @ 145–190 Hz (hollow-neck bloom)
   │                                           Secondary notch @ 950–1,250 Hz (piezo quack cut)
   ▼
[Acoustic Microphone Body IR Loader] ──► Neumann U47 / KM184 / Coles 4038 studio blends (75–90% Wet)
   │
   ▼
[Optical Dynamics / Gentle Leveler] ──► Ratio 2.0:1, slow attack (25–40 ms) preserves bar bloom
   │
   ▼
[Transient & Fret/Bar Scrape Smoother] ──► Optional soft de-ess @ 3.2–4.8 kHz for phosphor bronze
   │
   ▼
[Analog BBD Chorus / Micro-Detune] ──► Subtle ±6–10 cents shimmer (20–28% Mix)
   │
   ▼
[Tape / Hall / Plate Reverb + Stereo Delay] ──► Dotted-eighth warm tape echo + lush studio room/plate
```

### Dual-Pickup Blending Tip
When using a **magnetic soundhole pickup + passive bridge plate transducer** (e.g., Sunrise S-2 + K&K Pure Mini), pan or sum them in Ultrarig with a **65 Hz HPF** on the transducer and a **3.5 kHz LPF** on the magnetic path to prevent phase cancellation in the upper mids. Invert phase on one channel if low-D fundamentals drop out below $160\text{ Hz}$.

---

## Parameter Specifications

| Stage / Parameter | Recommended Setting | Acoustic / Musical Purpose |
| :--- | :--- | :--- |
| **Input HPF** | $70\text{ Hz} - 85\text{ Hz}$ ($18\text{ dB/oct}$) | Stops table/lap thumps and open-C/low-D sub boom without thinning fundamental weight |
| **Hollow-Neck Notch 1** | $155\text{ Hz} - 185\text{ Hz}$, $-4.5\text{ dB}$, $Q = 5.5$ | Tames continuous hollow-neck air-column resonance on live monitors |
| **Piezo Quack Dip** | $1.05\text{ kHz} - 1.30\text{ kHz}$, $-3.5\text{ dB}$, $Q = 2.8$ | Removes rigid undersaddle midrange chirp while keeping steel bar clarity |
| **Koa Warmth Shelf / Bell** | $420\text{ Hz}$, $+1.5\text{ dB}$, $Q = 1.1$ | Restores hollow-wood body thickness when using a magnetic soundhole pickup |
| **Air & Bar Harmonics** | $6.5\text{ kHz}$ High Shelf, $+2.0\text{ dB}$ | Highlights brass/steel bar vibrato shimmer and fingerpick harmonic overtones |
| **Body IR Mix** | $75\% - 88\%$ Wet (Phase-Aligned) | Replaces direct transducer flatness with U47/KM184 air and wooden soundboard depth |
| **Opto Compressor** | Ratio $2.0:1$, Attack $30\text{ ms}$, Release $240\text{ ms}$ | Evens out thumb-pick bass vs. finger-pick melody notes while retaining dynamic bar swells |
| **Bar Scrape De-Ess** | $3.8\text{ kHz}$, Range $-3.0\text{ dB}$ | Softens aggressive bronze-wound sliding friction during fast Hawaiian glissandi |
| **Stereo Delay** | Dotted $1/8$, $360\text{ ms} - 440\text{ ms}$, LPF $2.4\text{ kHz}$ | Creates enveloping lap-steel pad tails behind sustained chord voicings |
| **Reverb** | Large Wood Room or Warm Plate, $2.2\text{ s} - 3.6\text{ s}$ | Adds natural acoustic space without washing out bass-string pedal notes |

---

## Curated Ultrarig Scenes

### 1. Koa Weissenborn Warmth (Solo Folk & Roots)
- **Target Instrument:** All-Koa hollow-neck Weissenborn in Open D (`D-A-D-F#-A-D`) with K&K soundboard transducer.
- **Chain:** `80 Hz HPF` → `Notch @ 165 Hz (-5 dB, Q 6.0)` → `Coles 4038 + U47 Dual Mic IR (82% Wet)` → `Opto Comp (2:1, 35 ms atk)` → `Warm Studio Wood Room (1.8 s, Pre-delay 24 ms)`.
- **Character:** Intimate, woody, chesty low-end clarity with zero piezo harshness.

### 2. Hawaiian Sunset C6 Reverb (Classic Slack-Key & Bar Gliss)
- **Target Instrument:** Weissenborn Style 2/4 or Koa acoustic lap steel in `C6` tuning (`C-E-G-A-C-E`).
- **Chain:** `75 Hz HPF` → `Piezo Dip @ 1.15 kHz (-4 dB)` → `KM184 Stereo Pair IR (85% Wet)` → `Slow Analog Vibrato/Chorus (0.35 Hz, 22% Mix)` → `Vintage EMT 140 Plate (3.1 s, Hi-Damp 4.2 kHz)`.
- **Character:** Liquid, shimmering harmonic swells ideal for slow two-finger slant chords and behind-the-bar harmonic chimes.

### 3. Acoustic Square-Neck Bluegrass Punch
- **Target Instrument:** Hollow-neck acoustic Dobro / resonator-hybrid or spruce-top Weissenborn in High-Bass Open G (`G-B-D-G-B-D`).
- **Chain:** `90 Hz HPF` → `Notch @ 175 Hz (-3.5 dB)` → `Mid Presence +2.5 dB @ 1.9 kHz` → `Neumann U87 Close Mic IR (78% Wet)` → `FET Peak Limiter (3:1, 18 ms atk)` → `Slapback Tape Echo (105 ms, 18% Mix)` → `Short Club Room (1.1 s)`.
- **Character:** Fast pick-attack cut designed to slice through banjo, mandolin, and acoustic rhythm guitars in ensemble mixes.

### 4. Ambient Hollow-Neck Shimmer Cloud
- **Target Instrument:** Open-D / Open-G Weissenborn played with volume swells (foot pedal) or e-bow / glass slide.
- **Chain:** `70 Hz HPF` → `U47 Tube Mic IR (90% Wet)` → `Opto Sustain Comp (2.5:1)` → `Dotted-1/8 Tape Delay (420 ms, Fdbk 48%)` → `Parallel Octave-Up Shimmer Reverb (5.5 s, Shimmer Blend 26%, LPF 5.2 kHz)`.
- **Character:** Turns long unfretted Weissenborn sustain into cinematic ambient pads for film scoring and solo atmospheric sets.

---

## Hardware Controller & Preset Mapping

### M-VAVE Tank-G / Tank-B (Quick Pedalboard Mode)
- **Slot A (Comp/Boost):** Light optical sustain (`COMP` @ 25–30%, `TONE` neutral) to extend high-string steel bar decay.
- **Slot B (Amp/Preamp Bypass or Clean Acoustic Pre):** Keep amp distortion **OFF**; engage clean flat-response tube preamp (`GAIN` 10–15%, `LOW` -1, `MID` +1, `HIGH` +1).
- **Slot C (EQ / Cavity Trim):** Use 3-band EQ or external notch preset to pull $-4\text{ dB}$ around $160\text{ Hz}$ and trim $1.2\text{ kHz}$ if running a direct piezo.
- **Slot D (Modulation):** Very shallow chorus (`DEPTH` 18%, `RATE` 15%) for Hawaiian C6 stereo width.
- **Slot E (IR Cab / Mic Simulation):** Load a dedicated **Weissenborn U47 / KM184 Acoustic Body IR** (`MIX` 80–90%) — never use electric guitar cab IRs.
- **Slot F (Delay/Reverb):** Warm analog delay (`TIME` 380 ms, `FDBK` 30%, `MIX` 22%) paired with long Plate/Hall reverb (`DECAY` 65%, `MIX` 35%).

### M-VAVE Black Box (Pocket Studio & DI Mode)
- **AMP Slot:** Bypass electric amp or select **Acoustic Flat Preamp** (`VOL` 75, `TREBLE` 54).
- **CAB / IR Slot:** Load `Weissenborn_Koa_U47.wav` or `LapSteel_KM184_Body.wav` IR (`LEVEL` 85%).
- **MOD / DLY / REV:** Combine slow analog chorus (`MOD` 20%) + warm tape echo (`DLY` 25%) + large studio hall (`REV` 38%) for balanced DI FOH and headphone monitoring.
- **Noise Gate:** Keep `THRESH` very low (`-72 dB` or OFF) so natural bar vibrato tails and quiet behind-the-bar chimes never chop off prematurely.
