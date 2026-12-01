# Woodwind Stage & Studio Routing Guide (Clarinet, Oboe & Bassoon)

This guide covers Ultrarig microphone conditioning, **key-hole vs. bell dual-zone radiation** physics, key-pad mechanical click control, *chalumeau* low-register warmth, double-reed nasal formant smoothing ($1.4\text{ kHz} - 3.2\text{ kHz}$), and hardware preset mappings for **Bb/Bass Clarinets**, **Oboes / English Horns**, and **Bassoons**.

---

## Acoustic Physics: Why Never Mic Directly Into a Woodwind Bell!

Unlike trumpets or trombones where 95% of the sound shoots straight out of the flared horn bell, **clarinets, oboes, and bassoons radiate sound primarily out of the open tone-holes along the upper and middle wooden joints**—only the very lowest notes (`all keys closed`) exit the bottom bell:

- **The "Point-at-the-Bell" Mistake:** Placing a single clip-on mic right inside or under the bell makes low notes boom loudly while high *clarion/altissimo* notes suddenly drop `-8 dB` and sound thin and distant! Aim a clip-on condenser (`DPA 4099` / `Shure Beta 98` / `Neumann KM184`) **30–40 cm away aimed midway between the left- and right-hand key stacks** (or blend a **Barrel Mic + Middle-Joint Mic** inside Ultrarig for live stages).
- **Clarinet *Chalumeau* (`147 Hz - 440 Hz`) vs. *Clarion* (`>500 Hz`) Jump:** Because a cylindrical clarinet tube emphasizes odd harmonics (`1x`, `3x`, `5x`), the woody *chalumeau* register carries rich lower warmth while the upper *altissimo* can turn shrill (`2.5–4.5 kHz`) during loud *Benny Goodman* big-band solos. Dynamic upper-mid smoothing keeps both registers cohesive.
- **Double-Reed Oboe & Bassoon Nasal Peak (`1.4 kHz - 3.2 kHz`):** Conical double-reed instruments project sharp, penetrating formants right around `1.6 kHz - 2.9 kHz` alongside mechanical silver-key pad clicks (`3.5 kHz - 6.5 kHz`). Pairing **Coles 4038 Ribbon** warmth (`or 15 ips tape rounding`) with a **dynamic nasal bell (`-3.5 dB` max)** preserves vocal beauty without ear fatigue.
- **Zero-Gate Breath & *Subtone* Integrity:** Soft *subtone* clarinet jazz phrasing (`Ben Webster` / `Jimmy Giuffre` style) starts barely above the room floor; engaging a noise gate slices off gentle reed-start whispers.

---

## Recommended Ultrarig Woodwind Signal Chain

```
[Mid-Joint Cardioid Condenser (KM184 / DPA 4099 @ Key-Stack Angle) OR Ribbon (Coles 4038)]
   │  (Optional Barrel Contact Mic / Piezo blended -6 dB for noisy live club stages!)
   ▼
[Sub-Rumble & Air-Breath HPF] ──► HPF 120 Hz (Clarinet/Oboe) | 52 Hz (Bassoon/Bass Clarinet)
   │
   ▼
[Wood-Tube Resonance & Nasal Tamer] ──► Dynamic Bell -3.0 dB @ 1.6–2.4 kHz (Oboe/Clarion Honk!)
   │                                     + Box/Low-Reed Notch @ 240–320 Hz (-2.5 dB if muddy)
   ▼
[Key-Pad Click & Reed-Spit De-Ess] ──► Soft Dynamic High-Band @ 4.0–5.8 kHz (-3 dB max)
   │
   ▼
[Studio Ribbon/Tape Warming] ──► 15 ips Tape (+1.2 dB VU) OR Coles 4038 Air IR (Piezo/Clip Only!)
   │
   ▼
[Gentle Optical Dynamics] ──► Ratio 2.2:1, Slow Attack (24–32 ms) preserves crisp staccato tonguing
   │
   ▼
[Concert Hall / Jazz Club Wood Room] ──► 1.4 s - 2.8 s, Wet HPF 240 Hz (Zero Noise Gate!)
```

### Internal Barrel Pickup (*Rumberger* / *Piezo*) Rescue
Players using internal **barrel-mounted piezo/electret capsules** (`Rumberger WP-1X`) on loud rock/klezmer stages avoid feedback completely, yet suffer harsh internal bore honk (`750 Hz - 1.5 kHz`). Blending Ultrarig's **Neumann U47 + KM184 Acoustic Room IR (`75% Wet`)** + a `-3.5 dB` notch around `950 Hz - 1.3 kHz` turns an internal barrel pickup into a natural `40 cm` studio condenser!

---

## Parameter Specifications

| Stage / Parameter | Bb Clarinet (Jazz/Klezmer) | Oboe / English Horn (Double Reed) | Bassoon / Bass Clarinet | Technical Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Input HPF** | $115\text{ Hz} - 135\text{ Hz}$ ($18\text{ dB}$) | $180\text{ Hz} - 220\text{ Hz}$ ($18\text{ dB}$) | $48\text{ Hz} - 62\text{ Hz}$ ($24\text{ dB}$) | Blocks stand thumps while keeping low `E3/Bb1` fundamentals whole |
| **Bore / Barrel Notch** | $850\text{ Hz} - 1.2\text{ kHz}$, $-3.0\text{ dB}$ | $1.1\text{ kHz}$, $-2.5\text{ dB}$ | $135\text{ Hz} - 180\text{ Hz}$, $-3.5\text{ dB}$ | Tames internal barrel mic honk and bass-reed cavity boom |
| **Nasal Formant Smooth** | Dynamic `-3 dB` @ `2.2–3.2 kHz` | Dynamic `-4 dB` @ `1.7–2.6 kHz` | `-2.5 dB` @ `900 Hz–1.4 kHz` | Softens high-register clarion/oboe bite on fortissimo peaks |
| **Key-Pad Click Trim** | Soft De-Ess @ `4.5 kHz` (`-2.5 dB`) | Soft De-Ess @ `4.8 kHz` (`-3 dB`) | LPF @ `6.5 kHz` (hides pad clatter) | Reduces mechanical key-clack without dulling reed breath |
| **Warmth Restore** | $+1.8\text{ dB}$ @ `280–360 Hz` | $+2.0\text{ dB}$ @ `420 Hz` | $+1.5\text{ dB}$ @ `110 Hz` (Chest) | Adds rich grenadilla/maple wood weight to close clip mics |
| **Studio Mic IR Mix** | `U47 + Coles 4038` (`75%` Barrel) | `Schoeps + U47` (`78%` Clip) | `Coles 4038 + U47 FET` (`70%`) | Replaces close/internal harshness (bypass if using pro room mics!) |
| **Opto Compressor** | Ratio `2.2:1`, Atk `26 ms`, Rel `190 ms` | Ratio `2.4:1`, Atk `24 ms`, Rel `200 ms` | Ratio `2.8:1`, Atk `20 ms`, Rel `180 ms` | Balances *chalumeau* vs. *clarion* volume cleanly |
| **Noise Gate** | **OFF** | **OFF** | **OFF** | Protects delicate *subtone* breath entrances and soft fades |
| **Reverb** | Warm Jazz Club (`1.4 s`) | Baroque Chamber Hall (`2.4 s`) | Concert Wood Hall (`2.0 s`) | High-passed at `240 Hz` so bassoons stay crisp and focused |

---

## Curated Ultrarig Scenes

### 1. Benny Goodman / New Orleans Jazz Clarinet (`Subtone` + *Clarion*)
- **Target Use:** Swing big-band solos, smoky quartet *subtone* ballads, and lyrical New Orleans polyphony.
- **Chain:** `120 Hz HPF` → `Chalumeau Warmth +1.8 dB @ 310 Hz` → `Dynamic Clarion Smooth @ 2.8 kHz (-3 dB max)` → `Coles 4038 Ribbon / 15 ips Tape (+1.2 dB VU)` → `Opto Comp (2.2:1, Atk 28 ms)` → `Vintage Jazz Club Wood Room (1.4 s, Wet HPF 240 Hz)`.
- **Character:** Woody, velvety vintage recording smoothness that sings warmly on high clarion leaps.

### 2. Orchestral Chamber Oboe & English Horn
- **Target Use:** Classical chamber recitals, cinema solo themes (*Gabriel's Oboe*), and acoustic film cues.
- **Chain:** `190 Hz HPF` → `Dynamic Double-Reed Smooth @ 2.1 kHz (-3.8 dB max)` → `Body Warmth +2 dB @ 420 Hz` → `Schoeps CMC64 + U47 Chamber IR (if Clip Mic)` → `Opto Leveler (2.2:1)` → `Cathedral / Timber Hall (2.6 s, Pre-delay 28 ms, Wet HPF 260 Hz)`.
- **Character:** Expressive, vocal, tearful double-reed purity with smooth key clicks and lush hall space.

### 3. Klezmer & Balkan Wedding Clarinet (`Rumberger` Barrel Stage Cut)
- **Target Use:** High-energy dancing stages alongside accordion, trumpet, tuba, and loud percussion.
- **Chain:** `Internal Barrel Pickup` → `135 Hz HPF` → `Barrel Bore Notch @ 1.05 kHz (-4 dB)` → `U47 + KM184 Acoustic IR (76% Wet)` → `Presence Lift +2.0 dB @ 1.8 kHz` → `FET/Opto Leveler (2.8:1)` → `Warm BBD Echo (340 ms, 18% Mix)` → `Plate (1.3 s)`.
- **Character:** High gain-before-feedback stage projection that bends and wails expressively without piercing ears.

### 4. Electric Bassoon / Bass Clarinet Jazz-Rock Hybrid (`Octave` + `Envelope`)
- **Target Use:** Progressive jazz, avant-garde fusion, and solo looping basslines (*Michael Brecker EWI* / *Paul Hanson* style).
- **Chain:** `54 Hz HPF` → `Clean Opto Comp (3:1)` → `Parallel Sub-Octave (-1 Oct, -12 dB) + Mutron Auto-Wah Envelope Filter` → `Warm Tube Preamp (Gain 24%, LPF 5.2 kHz)` → `Stereo Ping-Pong Delay (360 ms)`.
- **Character:** Transforms deep wooden reeds into funky, synth-like fusion lead voices.

---

## Hardware Controller & Preset Mapping

### M-VAVE Tank-G / Tank-B (Stage Woodwind & Barrel Mic Conditioning)
- **Slot A (Comp):** Gentle optical leveling (`COMP 24%`, `TONE 42%` warm) so soft *chalumeau* notes keep up with bright high notes without pumping breath noise.
- **Slot B (Amp/Preamp):** Bypass guitar amps; select **Acoustic Flat Preamp** (`GAIN 6%`, `BASS 50%` for wood warmth, `MID 40%` to pull double-reed/barrel honk down, `TREB 44%` to hide key-pad clicks).
- **Slot E (CAB / IR):** Load a warm **Ribbon (`Coles 4038`) / Acoustic Mic IR (`MIX 75%`, `LPF 8.0 kHz`)** for internal barrel pickups (or **Bypass IR** when using pro studio mics cleanly).
- **Slot F (Delay/Reverb):** Warm Timber/Jazz Hall (`DECAY 56%`, `MIX 26%`).

### M-VAVE Black Box (Acoustic Recital & Klezmer Stage Setup)
- **Noise Gate:** Keep **OFF (`0`)** so quiet *subtone* breath entrances and gentle vibrato fadeouts never chop prematurely.
- **CAB / IR Swap:** Store `Clarinet_Coles4038_Barrel.wav` (`HPF 120 Hz`, `LPF 8.2 kHz`) for internal pickups to sound like natural studio condensers straight to FOH.
