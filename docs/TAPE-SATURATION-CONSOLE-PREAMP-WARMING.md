# Post-Cab Tape Saturation & Console Preamp Warming Guide

This guide explains Ultrarig studio signal-chain sweetening using **Neve 1073 / API 312 / Helios console preamps** and **15 ips / 30 ips reel-to-reel analog tape machines** placed *after* the amplifier and speaker cabinet IR — eliminating harsh digital transients while adding classic record-ready low-end density and glue.

---

## Why Post-Cab Analog Coloring Matters in Digital Rigs

Even with a great amp model and phase-aligned cabinet IR, direct-in-the-box guitar and bass tracks bypass two critical stages present on almost every classic album: the **studio microphone transformer preamp** and the **analog magnetic tape deck**:

- **Console Transformer Iron (Neve 1073 vs. API 312):**
  - **Neve 1073 Class-A Marinair Transformer:** Adds thick even-order low-mid harmonic weight ($75\text{ Hz} - 220\text{ Hz}$) and silky, slightly darkened upper transients. Ideal for single-coils, acoustic guitars, and vintage crunch tones.
  - **API 312 Discrete 2520 Op-Amp:** Delivers fast, punchy midrange snap ($600\text{ Hz} - 2.2\text{ kHz}$) with tighter sub-bass tracking — unbeatable for high-gain metal rhythm guitars and slap/pick bass.
- **Analog Tape Self-Limiting (`IPS` Speed & Flux Compression):**
  - **15 ips (Classic Warmth / 70s Rock):** Exhibits a gentle **"head bump"** around $65\text{ Hz} - 110\text{ Hz}$ (+1.5 to +2.5 dB low-end chest bloom) and smooth high-frequency self-erasure above $8\text{ kHz}$, rounding spiky pick clicks without sounding muffled.
  - **30 ips (Modern Studio Sheen / 80s–Modern):** Shifts the head bump higher ($110\text{ Hz} - 150\text{ Hz}$, tighter sub-bass) with extended high-frequency headroom and crisp harmonic saturation.
- **Natural Transient Rounding Without Digital Limiting Artifacts:** Unlike harsh brickwall limiters, magnetic tape hysteresis compresses micro-millisecond speaker-cone spikes smoothly (`-1 dB` to `-3 dB` VU swing), making direct amp sims feel "pushed through air and wood."

---

## Recommended Ultrarig Post-Cab Mastering Chain

```
[Amp Model + Multi-Mic Cab IR (e.g. SM57 + R121)]
   │
   ▼
[Console Preamp Stage] ──► Neve 1073 (Warm Thick) OR API 312 (Fast Mid-Punch)
   │                        Drive: -12 to -6 VU (0.5–1.5% THD, subtle edge!)
   ▼
[1073 / Console Musical EQ] ──► Optional 80 Hz HPF + Gentle +1.5 dB @ 100 Hz / 12 kHz Air
   │
   ▼
[2-Track Master Tape Deck] ──► 15 ips (Vintage Head Bump) or 30 ips (Modern Tight)
   │                             Input Drive: +1 to +3 dB VU | Wow/Flutter: Low (5–12%)
   ▼
[Post-Tape Time Effects] ──► Stereo Delays & Hall/Plate Reverbs stay crystal wide!
   │
   ▼
[Master Output Bus] ──► Safe Ceiling (-1.0 dBFS)
```

### Placement Rule: Pre-Delay/Reverb vs. Post-Effects
Place the **Console Preamp + Tape Deck** right after the **Cab IR** (and *before* stereo reverb/delay) when chasing classic studio guitar-channel saturation — that lets your delays and reverbs bloom cleanly around an already "printed" album guitar tone. For lo-fi tape-warble master aesthetics, place a gentle `15 ips` tape pass at the very end of the master bus instead.

---

## Parameter Specifications

| Stage / Parameter | Recommended Setting | Musical & Mixing Effect |
| :--- | :--- | :--- |
| **Preamp Model** | `Neve 1073` (Warm/Clean) / `API 312` (Metal/Bass) | Chooses smooth low-mid weight vs. aggressive midrange transient punch |
| **Preamp Input Trim** | $-10\text{ dB}$ to $-4\text{ dB}$ VU ($1.5\text{–}3\%$ THD) | Adds transformer thickness without audible fuzz distortion |
| **Neve Low Shelf / Bell** | $+1.5\text{ dB}$ @ $110\text{ Hz}$ (or $60\text{ Hz}$ Bass) | Fills out thin cab IRs cleanly via broad Class-A inductor curves |
| **Tape Speed (`IPS`)** | `15 ips` (Vintage/Acoustic) / `30 ips` (Djent/Clean) | Tunes low-end head-bump frequency and upper-treble HF compression |
| **Tape Formula / Bias** | `GP9` (+3 dB headroom) / `456` (Warm glue) | Controls how easily loud palm mutes saturate magnetic oxide |
| **Tape Drive / Flux** | $1.5\text{–}3.0\text{ dB}$ over $0\text{ VU}$ ($185\text{–}250\text{ nWb/m}$) | Rounds sharp pick-attack spikes ($2.5\text{–}5\text{ kHz}$) organically |
| **Wow & Flutter** | $5\% - 15\%$ (Subtle) / $35\%+$ (Lo-Fi) | Keep very low on high-gain rhythm; push gently on ambient clean/synth pads |
| **Noise / Hiss Floor** | **OFF** (or $-78\text{ dB}$ low) | Avoid stacking artificial hiss on top of high-gain amp rigs |
| **Post-Tape Ceiling** | $-1.0\text{ dBFS}$ True Peak | Keeps output hot and mix-ready without DAC clipping |

---

## Curated Ultrarig Scenes

### 1. Classic 70s Sunset Sound Console + 456 Tape (Plexi / Tweed)
- **Target Use:** Classic rock rhythms, gritty Stratocaster cleans, and warm blues solos.
- **Chain:** `Plexi / Tweed Amp + Greenback IR` → `Neve 1073 Preamp (+2.5 dB Transformer Drive, 80 Hz HPF)` → `Studer A800 15 ips (456 Tape, +2.5 dB VU Flux, Bias Normal)` → `EMT 140 Plate (1.6 s)`.
- **Character:** Instantly transforms dry digital IRs into woody, album-finished 1970s vinyl warmth.

### 2. Tight API 312 + 30 ips GP9 Modern Metal Punch
- **Target Use:** 7-string djent, thrash, and drop-tuned dual-tracked rhythms needing zero fizz and tight low end.
- **Chain:** `5150 III / Diezel + V30 IR` → `API 312 Console Preamp (Tight Drive +1.5 dB, +1.5 dB @ 1.5 kHz API 550 Bell)` → `30 ips GP9 Tape (+2.0 dB VU, Zero Flutter)` → `Post-Sum HPF 80 Hz / LPF 8.0 kHz`.
- **Character:** Shaves spiky $4\text{ kHz}$ digital pick transients while snapping palm mutes forward in the mix.

### 3. Direct-Console Beatles / Funk Clean (No Cab IR!)
- **Target Use:** *Revolution*-style gnarly DI fuzz, Nile Rodgers ultra-crisp funk cleans, and indie rhythm tracks.
- **Chain:** `Strat / Tele Direct (Cab IR Bypassed!)` → `Neve 1073 Overdriven (+12 to +24 dB Mic Pre Trim, 120 Hz HPF, LPF 6.5 kHz)` → `15 ips Tape (+3 dB VU)` → `1176 FET Limiter (4:1)` → `Tight Studio Room (0.7 s)`.
- **Character:** Authentic, snapping console-direct breakup with explosive transient immediacy.

### 4. Analog Master Glue for Acoustic & Fretless Instruments
- **Target Use:** Acoustic steel-string, nylon classical, upright/fretless bass, and Weissenborn DI recordings.
- **Chain:** `Acoustic Body IR` → `Neve 1073 Clean Warmth (+1.5 dB @ 110 Hz, +1 dB @ 12 kHz)` → `15 ips 250 nWb/m Tape (+1.5 dB VU, Soft Compression)` → `Concert Hall (2.2 s)`.
- **Character:** Melts away brittle piezo edge while making wood resonance feel deep and three-dimensional.

---

## Hardware Controller & Preset Mapping

### M-VAVE Tank-G / Tank-B (Cab-IR EQ & Analog Polish)
Because Tank-G/Tank-B do not include a standalone 2-track tape module:
- **Post-Cab Warmth Trick:** Slightly roll back high-frequency `TREB` (`45–48%`) or global `LPF` (`7.8 kHz`), bump low-mid `BASS/BODY` by `+1 dB` around `100–120 Hz`, and feed a clean **Tube Preamp / Light Boost** (`GAIN 8–12%`) into a studio-mastered IR that was already captured through a Neve/API console chain.

### M-VAVE Black Box + Ultrarig Studio Finishing
- **Black Box Output:** Keep Black Box running amp + cab IR cleanly at conservative output headroom (`-6 dBFS` peaks so digital clipping never occurs over USB).
- **Ultrarig Post-Chain:** Insert Ultrarig's `Console Preamp (1073/312)` + `15/30 ips Tape Saturation` directly behind the Black Box USB input to add authentic analog transformer iron and tape transient smoothing in real time.
