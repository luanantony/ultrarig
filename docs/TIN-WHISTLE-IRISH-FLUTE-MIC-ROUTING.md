# Irish Flute, Bansuri & Tin Whistle Microphone Routing Guide

This guide documents Ultrarig microphone conditioning, **embouchure wind-turbulence plosive control**, high-octave tin whistle shrillness smoothing ($3.2\text{ kHz} - 5.8\text{ kHz}$), wooden bore warmth restoration, and hardware preset mappings for **Keyless Wooden Irish Flutes**, **Indian Bamboo Bansuris**, and **High/Low D Tin Whistles**.

---

## Acoustic Physics & Wind-Breath Dynamics

Unlike bowed strings or hammered keys, wood and bamboo flutes generate tone by splitting an air jet across a wooden/metal edge (`fipple` or open `embouchure`), producing extreme dynamic swings between registers:

- **Embouchure Wind Blast & Pop Turbulence (`50 Hz - 240 Hz` & `6.5 kHz+`):** Blowing across an Irish flute or Bansuri embouchure fires intense low-frequency air gusts (`<180 Hz`) plus high-frequency breath hiss (`7 kHz–12 kHz`) straight toward close condensers. Placing the mic **30–40 cm above the instrument aimed midway between the embouchure and tone-holes** (with an angled foam windscreen) paired with a steep **`HPF 210 Hz`** prevents booming breath pops cleanly!
- **2nd/3rd Octave Whistle Shrillness (`D5–B5` @ `1.4 kHz - 4.8 kHz`):** A High-D Tin Whistle jumps $+12\text{ dB}$ louder in its second octave (`>1.1 kHz`), piercing listeners' ears sharply at `2.8 kHz - 4.8 kHz`. Static EQ cuts dull the sweet lower octave (`D4–A4`); instead, apply **2-Band Dynamic EQ + Optical Compression (`2.5:1`)** strictly above `2.4 kHz` so loud upper-octave peaks tame softly (`-4 dB` max) while low breathy tones bloom freely!
- **Low-D Whistle & Bamboo Bansuri Warmth (`260 Hz - 620 Hz`):** Large bamboo Bansuris (`E` / `C#` bass) and Low-D whistles project gorgeous woody chest warmth between `280 Hz` and `550 Hz`. Avoid scooping `350 Hz` mids unless live monitors boom.
- **Zero-Gate Rule on Breathy *Rolls* & *Cuts*:** Traditional Celtic *cuts*, *taps*, and breathy Indian *gamaka* slides live inside quiet air transitions — engaging a noise gate ruins expressive breath phrasing completely!

---

## Recommended Ultrarig Flute & Whistle Chain

```
[Overhead Condenser (KM184 / U87) OR Ribbon (Coles 4038) @ 35 cm Angled Off Embouchure]
   │
   ▼
[Wind-Blast Plosive HPF] ──► Steep HPF 210 Hz (High-D Whistle/Irish Flute) | 125 Hz (Bansuri/Low-D)
   │
   ▼
[Wood & Breath Balance EQ] ──► Warmth +1.8 dB @ 360 Hz (Low-D / Wooden Flute)
   │                           + Optional Breath-Hiss Shelf -2 dB @ 8.5 kHz+
   ▼
[2nd-Octave Shrillness Dynamic Limiter] ──► Dynamic Bell -4.0 dB max @ 2.8–4.5 kHz
   │                                         (Engages ONLY on fortissimo High-D/C#5 shrieks!)
   ▼
[Studio Ribbon / Tape Warming] ──► 15 ips Tape (+1.2 dB VU) OR Coles 4038 Warmth (smooths hiss!)
   │
   ▼
[Gentle Optical Dynamics] ──► Ratio 2.4:1, Attack 22 ms, Release 190 ms (evens 1st vs. 2nd oct)
   │
   ▼
[Celtic Abbey / Mist Hall Reverb] ──► 2.2 s - 3.8 s, Wet HPF 260 Hz (Zero Noise Gate!)
```

### Live Stage Dynamic Mic Tip (`SM58 / Beta 58A` vs. Condenser)
On noisy folk-rock stages where condensers pick up cymbal bleed (`4 kHz–10 kHz`), an angled **Shure Beta 58A** or **SM57 with foam windscreen** positioned slightly above the embouchure naturally rejects drums while Ultrarig's **`+2 dB @ 420 Hz` + `2.8 kHz` Dynamic Limiter** restores missing studio condenser warmth cleanly.

---

## Parameter Specifications

| Stage / Parameter | High-D Tin Whistle | Wooden Irish Flute | Bamboo Bansuri (`Bass E/G`) | Technical Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Input HPF** | **$240\text{ Hz} - 280\text{ Hz}$** ($24\text{ dB}$) | $190\text{ Hz} - 230\text{ Hz}$ ($24\text{ dB}$) | $115\text{ Hz} - 145\text{ Hz}$ ($24\text{ dB}$) | Removes wind-blast pops cleanly below lowest fundamental (`D4`/`E3`) |
| **Body Warmth Shelf/Bell** | $+2.0\text{ dB}$ @ `580 Hz` ($Q=1.0$) | $+2.0\text{ dB}$ @ `360 Hz` ($Q=1.0$) | $+2.2\text{ dB}$ @ `280 Hz` | Restores wooden/metal bore fullness against shrill top octaves |
| **Dynamic Shrillness Cut** | **`-4.5 dB` max @ `3.0–4.6 kHz`** | `-3.5 dB` max @ `2.6–3.8 kHz` | `-2.5 dB` max @ `2.2–3.2 kHz` | Clamps loud 2nd-octave spikes without dulling quiet 1st-octave phrasing |
| **Breath-Hiss Roll-Off** | LPF @ `9.5 kHz` | `-2.0 dB` Shelf @ `7.8 kHz` | `-2.5 dB` Shelf @ `7.2 kHz` | Softens excessive embouchure air turbulence on close mics |
| **Opto Compressor** | Ratio `2.6:1`, Atk `18 ms`, Rel `170 ms` | Ratio `2.2:1`, Atk `24 ms`, Rel `190 ms` | Ratio `2.2:1`, Atk `26 ms` | Bridges the loud volume jump between 1st and 2nd octaves |
| **Tape / Ribbon Smooth** | `Coles 4038` / `15 ips` (`+1.5 dB`) | `15 ips Tape` (`+1.2 dB VU`) | `U47 + Tape` (`+1.5 dB VU`) | Rounds digital harshness into cinematic wooden warmth |
| **Noise Gate** | **OFF** | **OFF** | **OFF** | Never chop breathy ornamental *cuts* or soft *meend* fades |
| **Reverb & Echo** | Stone Abbey ($2.6\text{ s}$) | Wooden Pub/Hall ($1.8\text{ s}$) | Temple Hall ($3.6\text{ s}$) + `390 ms` Tape | Creates lush acoustic space (`Wet HPF 280 Hz`) |

---

## Curated Ultrarig Scenes

### 1. Galway Wooden Flute & Tin Whistle Recital
- **Target Use:** Traditional Irish reels, jigs (*The Bothy Band*, *Matt Molloy* style), and soulful slow airs.
- **Chain:** `210 Hz HPF` → `Wood Warmth +2 dB @ 360 Hz` → `Dynamic 2nd-Octave Smooth @ 3.2 kHz (-3.5 dB)` → `15 ips Tape Smooth (+1.2 dB)` → `Opto Comp (2.2:1, Atk 22 ms)` → `Timber Pub Hall (1.8 s, Pre-delay 24 ms, Wet HPF 260 Hz)`.
- **Character:** Rich, breathy, woody *ebony/cocuswood* charm with comfortable upper octaves.

### 2. Hariprasad Chaurasia Bamboo Bansuri Meditation
- **Target Use:** Indian classical *alap* improvisations, microtonal slides (*meend*), and cinematic ambient themes.
- **Chain:** `125 Hz HPF` → `Warmth +2 dB @ 280 Hz` → `Coles 4038 Ribbon + U47 Studio Room` → `Opto Comp (2.2:1, Atk 26 ms)` → `Warm BBD Analog Echo (410 ms, LPF 2.4 kHz, 22% Mix)` → `Cathedral / Temple Hall (4.2 s)`.
- **Character:** Intimate, meditative bamboo warmth trailing into silky, glowing ambient echoes.

### 3. Titanic / Braveheart Cinema Score Whistle (`Low-D` & `High-D`)
- **Target Use:** Sweeping orchestral themes and wide emotional soundtracks.
- **Chain:** `240 Hz HPF (Low-D: 140 Hz)` → `Dynamic High-Octave Catcher (-4 dB @ 3.6 kHz)` → `U47 Tube Air + 15 ips Tape` → `Dual Delay (360/540 ms, 18% Mix)` → `Grand Stone Hall (3.8 s, Pre-delay 32 ms)`.
- **Character:** Tearful, expressive whistle soaring comfortably over full strings without harsh edge.

### 4. Celtic Punk / Rock Stage Whistle Cut (`Flogging Molly`)
- **Target Use:** Loud club gigs competing with distorted Les Pauls, accordions, and heavy drums.
- **Chain:** `SM58/Beta 58A` → `280 Hz HPF` → `Dynamic Shrillness Cap (-4 dB @ 3.4 kHz)` → `Presence Focus +2 dB @ 1.5 kHz` → `FET/Opto Leveler (3.2:1)` → `Short Plate (1.0 s)`.
- **Character:** Feedback-proof, punchy, mix-cutting Irish whistle that sits cleanly in rock mixes without ear-splitting peaks.

---

## Hardware Controller & Preset Mapping

### M-VAVE Tank-G / Tank-B (Stage Flute & Whistle Conditioning)
- **Slot A (Comp):** Moderate optical leveling (`COMP 30–38%`, `TONE 40%` warm) so upper-octave whistle leaps don't jump $+10\text{ dB}$ over low phrases.
- **Slot B (Amp/Preamp):** Bypass guitar amps; pick **Acoustic Flat Preamp** (`GAIN 5%`, `BASS 45%`, `MID 52%`, `TREB 40%` rolled back slightly to smooth shrill `2nd-octave` air!).
- **Slot E (CAB / IR):** **Bypass Guitar Cab IR** (or use a warm `Coles4038_Room.wav` IR, `HPF 200 Hz`, `LPF 8.0 kHz`).
- **Slot F (Delay/Reverb):** Celtic Stone Hall (`DECAY 65%`, `MIX 32%`) + optional warm tape delay (`20%`) for slow airs.

### M-VAVE Black Box (Acoustic Solo & Cinema Score Setup)
- **Noise Gate:** Keep **OFF (`0`)** strictly so soft breathy ornaments and gentle low-register phrasing remain intact.
- **Ultrarig Hybrid Mode:** Route clean mic preamp audio over USB into **Ultrarig's `2.8–4.5 kHz` Dynamic Shrillness Catcher + `15 ips Tape`**, protecting PA tweeters live while keeping crystal-clear Celtic air!
