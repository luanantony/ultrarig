# Randall RG100ES / FET Solid-State & Parametric Mid-Scoop Routing Guide

This guide outlines Ultrarig signal-chain routing, pre-amp **Furz / Furman PQ-3 & MXR 6-Band EQ** parametric mid-scooping, solid-state FET clipping control, `Randall Jaguar / Celestion V30` 4x12 IR pairing, and hardware preset mappings modeled after the legendary **1980s Randall RG100ES** (*Dimebag Darrell / Pantera*, *George Lynch*, *Crowbar* sludge/groove tone).

---

## Solid-State FET Physics & Dimebag Gain-Staging

Unlike vacuum-tube amps that round low-end transients via power-transformer sag, a **Randall RG100ES** uses high-voltage **JFET gain stages** driving a **200W-peak MOSFET/bipolar solid-state power amp** with zero transformer compression:

- **Zero-Sag Solid-State Low End:** Notes stop and start instantaneously—making syncopated *Cowboys from Hell* / *Vulgar Display of Power* palm-mutes hit like concrete blocks without low-end flub.
- **Why Pre-Amp Parametric EQ (`PQ-3` / `PQ-4`) Is Essential:** Stock RG100ES gain without external shaping sounds somewhat boxy and fuzzy around `600 Hz - 900 Hz` and lacks extreme metal saturation on passive pickups. Inserting a **Pre-Amp Parametric EQ (`Furman PQ-3`)** or **MXR 6-Band Graphic EQ (`Frown/Smile` Mid-Push or Scoop)** ahead of the RG100ES input pushes the FET grid cleanly at **$1.2\text{ kHz} - 2.4\text{ kHz}$** while pulling boxy $450\text{ Hz}-750\text{ Hz}$ mud down *before* distortion!
- **`Presence` vs. Solid-State Sizzle ($4.2\text{ kHz} - 7.5\text{ kHz}$):** Hard solid-state clipping generates sharp odd-order harmonics above $4\text{ kHz}$. Keeping `Treble` balanced (`55–68%`), dialing back raw `Presence` (`40–52%`), and using a **V30 / Randall Jaguar 4x12 IR (`LPF 7.2–7.8 kHz`)** delivers crushing chainsaw crunch without brittle bee-in-a-jar hiss.
- **Doubler Chorus / Micro-Pitch Solo Polish:** Because solid-state distortion is razor-dry, pairing a subtle **±8 cents pitch detune** (or `Whammy +1/+2 Oct` dives) post-cab adds 3D stadium weight around Pantera-style harmonic squeals.

---

## Recommended Ultrarig Signal Chain

```
[High-Output Ceramic Humbucker (Bill Lawrence L500XL / Seymour Duncan Dimebucker)]
   │
   ▼
[Ultra-Fast Sidechain Noise Gate] ──► Keyed from Dry DI, Threshold -45 dB, Hold 10 ms, Rel 25 ms
   │
   ▼
[Pre-Amp Parametric EQ (Furman PQ-3 / MXR 6-Band)]
   │  Band 1 (Low): +3 dB @ 100 Hz (Tight punch)
   │  Band 2 (Box Cut): -6 to -9 dB @ 500–680 Hz (Q 1.2) ──► Carves pre-gain clarity!
   │  Band 3 (Attack Push): +6 to +8 dB @ 1.4–2.2 kHz ──► Drives FET stages into singing scream!
   ▼
[Randall RG100ES FET Preamp Model] ──► Red Gain: 68–82% + Pull Treble Boost (Mild)
   │                                   Bass 55% | Mid 25–42% | Treble 58–68% | Pres 42–52%
   ▼
[Solid-State Stiff Power Stage] ──► Zero Sag, High Damping (Instant Attack)
   │
   ▼
[Randall 4x12 Jaguar / Celestion V30 Cab IR] ──► SM57 Cap Edge + MD421 / R121 Warm Fill
   │
   ▼
[Post-Cab Surgical Polish] ──► HPF 82 Hz (18 dB/oct), LPF 7.4 kHz, Optional -3 dB @ 4.5 kHz fizz
   │
   ▼
[Post-Cab Pitch / Leads] ──► Micro-Pitch Detune (±8 cents) + Short Plate / 340 ms Delay (Solos)
```

### The Pre-EQ + Post-EQ Secret for Scoop Without Vanishing
Scooping **only** at the amp's tone stack makes your guitar disappear live whenever cymbals and bass kick in. Instead:
1. Cut boxy **$500\text{ Hz}-700\text{ Hz}$** *before* the amp (`PQ-3`) while boosting **`1.4–2.2 kHz` (+6 dB)** into the FET preamp so upper-mid pick bite saturates aggressively.
2. Keep the amp's post-gain `Middle` around `30–42%` (not completely zero) and let a **post-cab boost at `1.2–1.6 kHz` (+2 dB)** preserve live mix cut!

---

## Parameter Specifications

| Stage / Parameter | Cowboys / Vulgar Rhythm | Far Beyond Driven Heavy Scoop | Crowbar / Sludge Groove | Technical Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Input Gate Thresh** | $-45\text{ dB}$ (Ultra-Fast) | $-42\text{ dB}$ (Ultra-Fast) | $-48\text{ dB}$ | Locks dead silence between syncopated stop-start chugs |
| **Pre-EQ Box Cut** | $-6\text{ dB}$ @ $600\text{ Hz}$ | $-9\text{ dB}$ @ $550\text{ Hz}$ | $-4\text{ dB}$ @ $480\text{ Hz}$ | Eliminates solid-state nasality prior to FET clipping |
| **Pre-EQ Attack Boost** | $+6.5\text{ dB}$ @ $1.8\text{ kHz}$ | $+8.0\text{ dB}$ @ $2.0\text{ kHz}$ | $+4.5\text{ dB}$ @ $1.2\text{ kHz}$ | Pushes passive/ceramic pickups into screaming harmonics |
| **RG100ES Gain** | $72\% - 80\%$ | $78\% - 86\%$ | $68\% - 76\%$ | Achieves razor-sharp FET grind without fuzzy mush |
| **Bass / Mid / Treble** | `58% / 38% / 64%` | `62% / 26% / 68%` | `68% / 48% / 54%` | Balances sub-punch against stiff solid-state treble |
| **Presence** | $48\%$ | $52\%$ | $38\%$ | Avoids glassy solid-state fizz above $4.5\text{ kHz}$ |
| **Cab IR Blend** | `Randall Jaguar` + `V30` | `V30` (`SM57 + MD421`) | `V30 + G12T-75` (`R121` blend) | Shapes stiff metal punch (`LPF 7.4 kHz` critical!) |
| **Post-Cab HPF / LPF** | $82\text{ Hz} / 7.5\text{ kHz}$ | $80\text{ Hz} / 7.2\text{ kHz}$ | $72\text{ Hz} / 6.5\text{ kHz}$ | Removes harsh solid-state upper sizzle while keeping thump |

---

## Curated Ultrarig Scenes

### 1. Walk / Vulgar Display Razor Chug (`PQ-3` + `RG100ES`)
- **Target Use:** Groove metal (`Pantera` D-tuning / C#-tuning), razor-sharp palm mutes, and biting pinch harmonics.
- **Chain:** `Fast Gate (-44 dB)` → `Pre-Parametric EQ (-7 dB @ 580 Hz, +7 dB @ 1.9 kHz)` → `RG100ES Gain 76% (Bass 60%, Mid 34%, Treb 64%, Pres 48%)` → `Randall Jaguar + V30 4x12 IR` → `Post-Cab HPF 82 Hz / LPF 7.4 kHz`.
- **Character:** Surgical, unforgiving mechanical punch with screaming `L500XL` squeals.

### 2. Cemetery Gates Singing Lead & Doubler
- **Target Use:** Harmonic whammy dives, wide shredding solos, and soaring melodic bends.
- **Chain:** `Gate (-45 dB)` → `PQ-3 Boost (+6 dB @ 1.4 kHz)` → `RG100ES (Mid 46%, Pres 44%)` → `V30 + R121 Warm IR` → `Micro-Pitch Detune (±8 cents, 20% Mix)` → `Tape Delay (365 ms, Mix 24%)` → `Plate (1.4 s)`.
- **Character:** Smooths solid-state edges into liquid, stadium-wide solo sustain.

### 3. New Orleans Sludge & Crowbar Crush (`C-Standard`)
- **Target Use:** Slow, crushing downtuned riffs and feedback-laden doom/sludge chords.
- **Chain:** `Light Gate (-50 dB)` → `Boost (+5 dB @ 1.1 kHz)` → `RG100ES (Gain 74%, Bass 68%, Mid 48%, Treb 54%, Pres 38%)` → `4x12 V30 + R121 Ribbon IR (LPF 6.6 kHz)` → `Short Dark Room (0.9 s)`.
- **Character:** Thick, concrete-heavy low-mid weight with zero loose tube sag.

### 4. Clean Solid-State "JC-Meets-Randall" Arpeggio
- **Target Use:** Eerie, glassy clean intros before heavy drop-in riffs (`Cemetery Gates` / `Floods`).
- **Chain:** `Opto Comp (3:1)` → `RG100ES Clean Ch (Gain 22%, Mid 50%, Treb 60%)` → `4x12 Clean IR` → `Analog Stereo Chorus (0.35 Hz, 32% Mix)` → `Large Hall Reverb (2.8 s)`.
- **Character:** Ultra-crisp, shimmering solid-state clean with wide stereo chorus motion.

---

## Hardware Controller & Preset Mapping

### M-VAVE Tank-G / Tank-B (Solid-State Groove Metal Rig)
- **Slot A (OD/Pre-Boost):** Engage a mid-push boost (`DRIVE 15%`, `TONE 68%`, `VOL 85%`) or external 6-band EQ ahead of the amp to push `1.6–2.0 kHz` harmonics while keeping lows tight.
- **Slot B (Amp):** Select tight **High-Gain Modern / Solid-State** voicing (`GAIN 72%`, `BASS 58%`, `MID 32%`, `TREB 62%`).
- **Slot E (Cab IR):** Pair with a warm-filtered **`Randall_V30_SM57_421.wav` IR (`HPF 82 Hz`, `LPF 7.2 kHz`)** — strict `7.2 kHz` roll-off is vital to eliminate solid-state hiss.
- **Slot F (Delay/Reverb):** Keep `OFF` on Walk/Vulgar rhythms; toggle `Chorus (±8 cents)` + `365 ms Delay` for solos.

### M-VAVE Black Box (Pre-EQ + Solid-State Direct Studio Rig)
- **NOISE GATE:** Set very tight and fast (`55–65`) to emulate classic *Rocktron Hush* stop-start silence between riffs.
- **Ultrarig Pre-EQ:** Run Black Box cleanly after Ultrarig's `Furman PQ-3` pre-EQ block (`-7 dB @ 580 Hz`, `+7 dB @ 1.9 kHz`), unlocking authentic 1992 Randall FET aggression instantly.
