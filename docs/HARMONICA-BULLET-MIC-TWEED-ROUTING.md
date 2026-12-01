# Blues Harmonica (`Green Bullet 520DX` + Tweed Bassman) Distortion Routing Guide

This guide documents Ultrarig signal-chain routing, **High-Z ceramic/crystal bullet microphone** (`Shure 520DX` / `Astatic JT-30`) cupped-hand compression physics, pre-amp anti-feedback filtering, `1959 Fender Tweed Bassman 4x10` / `Tweed Champ` saturation, and hardware preset mappings for **amplified Chicago Blues Harmonica** (*Little Walter*, *Sonny Boy Williamson II*, *Jason Ricci*, *Paul Butterfield*).

---

## Bullet Mic Physics & Why Guitar Amps Squeal on Harp

Unlike plugging an electric guitar into an amplifier, singing and cupping a **high-impedance (`50 kΩ - 1 MΩ`) bullet microphone** directly over a brass-reed blues harp pushes hot acoustic soundwaves inside a feedback loop right next to live stage monitors:

- **Cupped-Hand Acoustic Compression (`350 Hz - 1.6 kHz` Fatness):** Sealing both hands tightly around the harp and `Green Bullet` diaphragm creates a resonant air chamber that boosts `300 Hz - 1.1 kHz` by `+10 dB` while rolling off piercing `4 kHz+` screech — producing that thick, horn-like Chicago saxophone growl before the signal even hits the amp!
- **Why High-Gain Guitar Amps Squeal Instantly (`>2.2 kHz` Feedback):** Modern guitar amps stack huge gain at `2.5 kHz–5 kHz`. Running a bullet mic into a `JCM800` or `5150` triggers deafening instant squeal! Authentic harp amps (**`Tweed Bassman 4x10`**, **`Tweed Champ`**, **`Gibson GA-40`**) use lower-gain `12AY7 / 5751` preamp tubes (`less harsh gain`, `warmer 10" Jensen P10R breakup`), letting you crank volume without painful whistling.
- **Anti-Feedback Pre-Amp Notching & `LPF 4.2 kHz`:** Because diatonic blues harps (`C`, `A`, `G`) rarely produce useful fundamentals above `2.6 kHz`, inserting a **gentle `LPF 4.2–5.0 kHz`** plus **1–2 narrow anti-feedback notches (`1.4 kHz` & `2.8 kHz`)** *before* amp saturation kills squeal while leaving fat Chicago midrange growl 100% untouched!
- **`4x10 Jensen P10R` Alnico Compression + `110 ms` Tape Slapback:** Four `10-inch` Alnico speakers compress quickly under breath peaks (`4x10 Bassman`), while a mono **`100–130 ms` warm analog slapback delay** widens single-note bends into classic 1955 Chess Records magic!

---

## Recommended Ultrarig Chicago Harp Chain

```
[Diatonic Blues Harp -> Shure 520DX Green Bullet / Astatic JT-30 (Hi-Z Input 1 MΩ)]
   │  (Or Dynamic SM57 + Hi-Z Impedance Transformer into Interface!)
   ▼
[Harp Anti-Feedback & Breath Guard] ──► HPF 110 Hz (stops breath-pop thumps!)
   │                                      LPF 4.8 kHz (kills high-frequency feedback squeal!)
   │                                      Narrow Notch @ 1.65 kHz / 2.9 kHz (-4 dB)
   ▼
[Warm Pre-Amp Compression (Optional)] ──► Soft Opto 2.5:1 (evens draw vs. blow reeds!)
   │
   ▼
[1959 Fender Tweed Bassman / Tweed Champ Model]
   │  Gain: 45–62% (Low-Gain 12AY7 Style!) | Presence: 25–40% (LOW!)
   │  Bass: 48% | Mid: 68–78% (Thick Horn Growl!) | Treble: 38–48%
   ▼
[4x10 Jensen P10R Alnico Cab IR] ──► Neumann U47 + Coles 4038 Ribbon (LPF 5.8 kHz!)
   │
   ▼
[Classic Chess-Records Slapback] ──► Mono BBD / Tape Echo (115 ms, 1 repeat, 22% Mix) + Room
```

### SM57 / Vocal Mic Substitute Tip
If you don't own a `520DX Green Bullet` and use an ordinary **`Shure SM57`** or vocal dynamic mic into Ultrarig, add a **Pre-Amp Mid-Horn Shaper (`HPF 140 Hz`, `+5 dB @ 650 Hz`, `LPF 3.8 kHz`)** right at the input! That exact curve mimics a cupped crystal bullet capsule and makes an `SM57` roar through Tweed amp models without shrillness.

---

## Parameter Specifications

| Stage / Parameter | Chicago Chess `4x10` (`Little Walter`) | Dirty Garage Champ (`1x8` Grit) | Modern Clean-Cut Jazz/Country Harp | Technical Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Input HPF** | $110\text{ Hz} - 140\text{ Hz}$ ($18\text{ dB/oct}$) | $125\text{ Hz}$ | $130\text{ Hz}$ | Eliminates breath-pop and hand-bump rumble cleanly |
| **Input LPF (Squeal Guard!)** | **`4.5 kHz - 5.2 kHz`** | **`4.2 kHz`** | `6.8 kHz` | Kills acoustic feedback bands *before* amp clipping |
| **Feedback Ring Notches** | `-4 dB` @ `1.7 kHz` & `2.9 kHz` | `-4 dB` @ `2.2 kHz` | `-3 dB` @ `1.9 kHz` | Prevents cupped-hand howling on loud stage wedges |
| **Pre-Amp Model & Gain** | `59 Tweed Bassman` (`Gain 52%`) | `57 Tweed Champ` (`Gain 65%`) | `65 Deluxe / Twin` (`Gain 30%`) | Uses softer `12AY7`-style breakup that compresses smoothly |
| **Bass / Mid / Treble** | `48% / 74% / 42%` | `42% / 70% / 46%` | `52% / 62% / 55%` | Thickens sax-like midrange while keeping treble squeal-free |
| **Presence** | $25\% - 38\%$ (Keep Low!) | — | $45\%$ | Avoids harsh feedback peaks in power-amp loop |
| **Cab IR Blend** | `4x10 Jensen P10R` (`U47+4038`) | `1x8 / 1x10 Vintage Tweed` | `2x12 Open Jensen` (`U47`) | Compresses breath attacks into warm, fat Alnico punch |
| **Post-Cab LPF** | $5.6\text{ kHz} - 6.2\text{ kHz}$ | $5.4\text{ kHz}$ | $7.5\text{ kHz}$ | Keeps harp rich and horn-like in dense band mixes |
| **Delay & Reverb** | `115 ms` Tape Slap (`22% Mix`) | `105 ms` Slap + `Spring (18%)` | `Hall Reverb` (`1.6 s`, `24%`) | Gives huge classic 1950s acoustic room dimension |

---

## Curated Ultrarig Scenes

### 1. 1955 Chess Records Chicago `4x10` Growl (Little Walter)
- **Target Use:** Amplified Chicago blues shuffles, deep octave tongue-blocking, and distorted vocal warbles (`A/C` harps).
- **Chain:** `Green Bullet (Hi-Z)` → `HPF 115 Hz + LPF 4.8 kHz + Notch 1.7 kHz (-4 dB)` → `59 Tweed Bassman (Gain 54%, Bass 48%, Mid 76%, Treb 42%, Pres 30%)` → `4x10 Jensen P10R IR (Coles 4038 + U47, LPF 5.8 kHz)` → `Mono Tape Slapback (115 ms, 24% Mix)` → `Wooden Studio Room (0.9 s)`.
- **Character:** Thick, raspy, saxophone-like Chicago blues roar with zero feedback squeal.

### 2. Small-Combo `5F1` Tweed Champ Grit (Home & Studio)
- **Target Use:** Raw, compressed Delta-meets-Chicago studio recording and intimate blues duo gigs.
- **Chain:** `125 Hz HPF + LPF 4.4 kHz` → `57 Tweed Champ (Volume 66%, Tone 46%)` → `1x8 / 1x10 Tweed Alnico IR` → `Short Analog Slap (105 ms)` → `Spring Tank (20%)`.
- **Character:** Creamy, explosive single-ended tube compression that saturates effortlessly even at whisper breath pressure.

### 3. Jason Ricci Modern Overdriven Rock-Harp Cut
- **Target Use:** High-speed blues-rock soloing and overblow phrasing cutting over distorted electric guitars.
- **Chain:** `SM57 / Ultimate 57 + Mid-Horn EQ (+4 dB @ 700 Hz, LPF 4.6 kHz)` → `Opto Comp (2.8:1)` → `Tweed / Plexi Crunch (Gain 58%)` → `4x10 P10R + 1x12 V30 Blend IR (LPF 6.2 kHz)` → `Stereo Tape Delay (320 ms, 18% Mix)`.
- **Character:** Aggressive, modern singing sustain with crystal-clear note bends across upper octaves.

### 4. Stevie Wonder / Jazz Chromatic Acoustic Sweetness
- **Target Use:** Smooth chromatic harmonica ballads, bossa nova, and pop melodies (`zero distortion`).
- **Chain:** `Condenser Mic` → `120 Hz HPF` → `Clean Twin / Acoustic Preamp (Gain 18%, Zero Grit)` → `U47 Studio Air IR (Bypass Electric Cabs!)` → `Opto Leveler (2.2:1)` → `Warm Concert Hall (2.2 s, Hi-Damp 4.8 kHz)`.
- **Character:** Silky, flute-like jazz warmth with lush studio reverb.

---

## Hardware Controller & Preset Mapping

### M-VAVE Tank-G / Tank-B (Chicago Harp Blues Rig)
- **Gain & Squeal Warning:** Keep `Slot B AMP GAIN` moderate (**`38–52%`**) and **turn `TREBLE` (`35–42%`) and `PRESENCE` down** — guitar-level treble settings will cause immediate harp mic feedback!
- **Slot A (Comp):** Very light optical smoothing (`COMP 25%`, `TONE 38%` dark) to tame sudden cupped breath peaks.
- **Slot B (Amp):** Select **Tweed Bassman / Fender Tweed** model (`BASS 48%`, `MID 74%`, `TREB 40%`).
- **Slot E (Cab IR):** Load a warm **`4x10_Jensen_P10R_4038.wav` IR (`HPF 115 Hz`, `LPF 5.6 kHz`)**.
- **Slot F (Delay/Reverb):** Short `115 ms` Analog Slapback Delay (`FDBK 10%`, `MIX 22%`) + tight Room Reverb (`MIX 15%`).

### M-VAVE Black Box (Bullet Mic & Slapback Setup)
- **Noise Gate:** Keep **low (`15–22`)** or **OFF** — aggressive gating chops off soft vibrato and tongue-slaps.
- **Impedance Note:** Always use a **Hi-Z `1 MΩ` bullet-mic adapter/input** when running a real crystal/ceramic `520DX` into Black Box so low-mid Chicago fatness isn't sucked out by a `10 kΩ` mic input!
