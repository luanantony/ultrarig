# Flamenco Guitar (`Blanca` Cypress + *Golpe* Percussive Tap) Routing Guide

This guide covers Ultrarig signal-chain topologies, shallow cypress (*ciprés*) soundbox cavity control, *golpeador* percussive tap limiting, rapid *picado / rasgueado* transient clarity, and hardware preset mappings for Spanish **Flamenco Blanca** (*Paco de Lucía*, *Tomatito*, *Vicente Amigo* cypress-body style) and **Flamenco Negra** guitars.

---

## Acoustic Physics: Why Flamenco Differs from Classical Rosewood Guitars

Although both use six nylon/carbon strings, a traditional Spanish **Flamenco Blanca** builds a thinner spruce soundboard over shallow **Spanish cypress** back and sides with ultra-low string action — creating a completely different acoustic envelope than a deep Indian-rosewood concert classical guitar:

- **Dry, Immediate Midrange Bark & Fast Decay (`350 Hz - 1.8 kHz`):** Whereas rosewood concert guitars emphasize rich `100 Hz` bass sustain and lush cathedral overhang, cypress Flamenco guitars trade long sustain for **explosive percussive immediacy** so blistering *picado* scales and *alzapúa* thumb strokes never blur together.
- **The *Golpe* Soundboard Tap (`75 Hz - 165 Hz` & `1.8 kHz - 3.8 kHz`):** Tapping the *golpeador* pickguard with the ring finger or thumb knuckle excites a huge sub-bass drum thump (`80–130 Hz`) right on top of delicate nylon melodies. Under internal contact transducers (`K&K`, `Schertler`, or undersaddle piezos), *golpes* can clip input preamps and trigger stage monitor howl unless guarded by a **steep `72 Hz` HPF** and a **fast peak limiter**.
- **Fret Buzz (*Ceceo*) & *Rasgueado* Nail Scrape (`3.4 kHz - 5.8 kHz`):** Low flamenco action allows intentional sizzle on hard *rasgueados*, which cheap piezos turn into brittle plastic buzz (`4.2 kHz`) unless tamed via **Dynamic EQ** and **Neumann KM184 / U47** studio condenser IRs.
- **Dual-Source Setup (Internal Condenser + Undersaddle Piezo):** Many touring *tocaores* combine a small internal cardioid mic (`Fishman Ellipse / Carlos Juan`) for natural *golpe* air with an undersaddle piezo for clean band-mix cut — best blended inside Ultrarig with a `70 Hz` HPF on the internal mic.

---

## Recommended Ultrarig Signal Chain

```
[Undersaddle Piezo + Optional Internal Gooseneck Condenser (Phase Checked)]
   │
   ▼
[Sub-Rumble & Golpe Thump Guard] ──► HPF 72 Hz (24 dB/oct) + Cavity Notch @ 145–185 Hz (-4.0 dB)
   │
   ▼
[Stage 1: Golpe Peak Catcher] ──► Fast FET Limiter (Ratio 4:1, Atk 4 ms, Rel 55 ms)
   │                               Catches ONLY heavy Golpe taps (-3 to -5 dB) cleanly!
   ▼
[Piezo Nasal & Nail-Scrape Trim] ──► Bell -3.0 dB @ 1.1 kHz + Dynamic De-Click @ 4.0 kHz
   │
   ▼
[Cypress Wood Studio Mic IR Loader] ──► Neumann KM184 + U47 Close Stereo Pair (75–84% Wet)
   │
   ▼
[Stage 2: Gentle Opto Leveler] ──► Ratio 2.0:1, Slow Attack (26 ms) lifts delicate falsetas
   │
   ▼
[Dry-ish Andalusian Wood Room] ──► Short Studio Room / Plate (0.9 s - 1.6 s, Wet HPF 240 Hz!)
```

### Reverb Discipline for Fast *Compás* (*Bulerías* / *Alegrías*)
Excessive cathedral reverb ruins fast 12-beat *bulerías* syncopation and crisp *picado* runs. Keep reverb short (**`0.9 s - 1.5 s`**) with a snappy **`22–30 ms` pre-delay** and a **`240 Hz` wet-return HPF** so rhythmic *golpes* hit punchy and dry while treble melodies keep airy Spanish studio depth.

---

## Parameter Specifications

| Stage / Parameter | Solo Traditional *Blanca* | Paco Sextet / Nuevo Flamenco | Acoustic / Mixing Purpose |
| :--- | :--- | :--- | :--- |
| **Input HPF** | $68\text{ Hz} - 78\text{ Hz}$ ($24\text{ dB/oct}$) | $85\text{ Hz} - 100\text{ Hz}$ ($24\text{ dB/oct}$) | Prevents *golpe* palm taps from overloading subs and monitors |
| **Cypress Cavity Notch** | $145\text{ Hz} - 185\text{ Hz}$, $-4.0\text{ dB}$, $Q=4.8$ | $155\text{ Hz} - 195\text{ Hz}$, $-5.0\text{ dB}$ | Suppresses thin spruce/cypress soundbox feedback on live stages |
| **Stage 1 *Golpe* Limiter** | FET `4:1`, Atk $4\text{ ms}$, Rel $60\text{ ms}$ | FET `5:1`, Atk $3\text{ ms}$, Rel $50\text{ ms}$ | Tames sudden finger-tap spikes without squashing *rasgueado* dynamics |
| **Piezo / Nail De-Harsh** | `-3 dB` @ `1.1 kHz` + Dynamic @ `4.0 kHz` | Dynamic `-3.5 dB` @ `4.4 kHz` | Smooths rigid bridge chirp and aggressive fingernail brush transients |
| **Cypress Mid Bite** | $+1.8\text{ dB}$ @ $650\text{ Hz}$ ($Q=1.1$) | $+2.2\text{ dB}$ @ $1.8\text{ kHz}$ (Mix Cut) | Spotlights dry cypress percussive bark (`Blanca`) or band clarity |
| **Studio Mic IR Mix** | `KM184 + U47` ($80\%$ Wet) | `KM184 + Coles 4038` ($72\%$ Wet) | Replaces undersaddle flatness with intimate $45\text{ cm}$ studio realism |
| **Stage 2 Opto Comp** | Ratio $2.0:1$, Atk $28\text{ ms}$, Rel $200\text{ ms}$ | Ratio $2.4:1$, Atk $22\text{ ms}$ | Balances delicate high *falsetas* against driving thumb *alzapúa* |
| **Noise Gate** | **OFF** | **OFF** | Protects delicate nail harmonics and natural nylon decay |
| **Reverb** | Warm Wood Room ($1.1\text{ s} - 1.5\text{ s}$) | Short Plate ($1.0\text{ s}$, Wet HPF $250\text{ Hz}$) | Adds spatial sheen while leaving rapid *picados* razor crisp |

---

## Curated Ultrarig Scenes

### 1. Seville *Tablao* Solo Recital (`Blanca` Dry Punch)
- **Target Use:** Traditional *Soleá*, *Bulerías*, and *Fandangos* requiring explosive cypress attack and wooden *golpes*.
- **Chain:** `72 Hz HPF` → `Notch @ 162 Hz (-4 dB)` → `Golpe Peak Limiter (Atk 4 ms)` → `KM184 + U47 Close Stereo IR (82% Wet)` → `Opto Comp (2:1, 28 ms atk)` → `Andalusian Wooden Studio Room (1.2 s, Pre-delay 24 ms, Wet HPF 240 Hz)`.
- **Character:** Crisp, woody, barking cypress snap with warm, chesty *golpe* percussion and zero piezo quack.

### 2. Paco de Lucía Sextet Nuevo Flamenco (*Friday Night in San Francisco*)
- **Target Use:** High-speed *picado* duets alongside cajón, fretless bass, flute, and handclaps (*palmas*).
- **Chain:** `90 Hz HPF` → `Notch @ 172 Hz (-5 dB)` → `Presence Lift +2.2 dB @ 1.9 kHz` → `Close KM184 + U87 IR (72% Wet)` → `FET Limiter + Opto (2.4:1)` → `Short Bright Plate (1.1 s, Wet HPF 260 Hz)`.
- **Character:** Razor-sharp note separation that rides cleanly on top of cajón low end and *palmas*.

### 3. Flamenco Negra Concert Romance (`Entre Dos Aguas`)
- **Target Use:** Rosewood-backed *Flamenco Negra* ballads, *rumba flamenca*, and lyrical *arpeggio* melodies.
- **Chain:** `68 Hz HPF` → `U47 + Coles 4038 Warm IR (80% Wet)` → `15 ips Tape Warmth (+1.5 dB VU)` → `Subtle Micro-Pitch (±4 cents, 12% Mix)` → `Warm Concert Hall (2.1 s, Wet HPF 210 Hz)`.
- **Character:** Sweeter low-mid sustain and lush nylon romance without muddy bass overhang.

### 4. Andalusian Fusion & Acoustic Tap Loop
- **Target Use:** Contemporary flamenco-jazz, looping *cajón*-like *golpes* on the soundboard, and ambient *falsetas*.
- **Chain:** `Golpe Limiter (5:1)` → `KM184 Pair IR` → `Synced Dotted-1/8 Analog Delay (360 ms, LPF 2.8 kHz, 18% Mix)` → `Stereo Room (1.6 s)`.
- **Character:** Turns rhythmic body taps and chordal *rasgueados* into crisp stereo grooves.

---

## Hardware Controller & Preset Mapping

### M-VAVE Tank-G / Tank-B (Stage *Tablao* Flamenco DI)
- **Slot A (Comp):** Set `COMP` light-moderate (`28–34%`, `TONE 46%`) so sudden *golpe* taps don't clip the DI while *falsetas* breathe naturally.
- **Slot B (Amp/Preamp):** Bypass amp distortion completely; select **Acoustic Flat Preamp** (`GAIN 8%`, `BASS 42%` to tame *golpe* boom, `MID 50%` for cypress bark, `TREB 48%` to smooth nail scrape).
- **Slot E (CAB / IR):** Load a tight **KM184 / U47 Nylon Acoustic IR** (`MIX 80%`, `LPF 9.5 kHz`).
- **Slot F (Delay/Reverb):** Short Room/Plate Reverb (`DECAY 40%`, `MIX 22%`) with Delay **OFF** on fast *compás* rhythms.

### M-VAVE Black Box (Acoustic *Tablao* & Sextet Switching)
- **Noise Gate:** Keep **OFF (`0`)** so subtle *ligado* pull-offs and delicate chord tails never cut off abruptly.
- **CAB / IR Slot:** Load `Flamenco_Blanca_KM184.wav` (`LEVEL 84%`, `HPF 75 Hz`, `LPF 9.5 kHz`) for fast, feedback-resistant stage clarity.
