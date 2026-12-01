# West-African Kora (21-String Bridge-Harp) Electroacoustic Routing Guide

This guide documents Ultrarig signal-chain routing, calabash gourd cavity anti-feedback control, notched rosewood bridge piezo balancing, polyrhythmic *kumbengo* transient leveling, and hardware preset mappings for traditional and modern amplified **21-string Koras** (*Toumani Diabaté*, *Ballaké Sissoko*, *Sona Jobarteh* style).

---

## Acoustic Physics & Calabash Resonator Behavior

Constructed from a large half-calabash gourd covered in taut cowhide leather (`soundboard`) with a tall vertical notched bridge carrying 21 nylon/monofilament strings split into left-hand (11 strings) and right-hand (10 strings) banks, the Kora behaves very differently from wooden guitars:

- **Calabash Gourd Helmholtz Resonance ($110\text{ Hz} - 165\text{ Hz}$):** The spherical gourd and round rear soundhole radiate a dense, woody sub-bass resonance right between $110\text{ Hz}$ and $160\text{ Hz}$. Under internal bridge piezos (`Schertler` / `Shadow` / `Fishman` dual-contact pickups), this frequency feeds back rapidly on PA wedges.
- **Left/Right Bridge Piezo Placement & Percussion Bleed (*Konkoba* Knocking):** Players often strike the cowhide or wooden rosewood handles rhythmically while plucking cascading *kumbengo* patterns. Placing a transducer near the bridge captures crisp string attack (`800 Hz - 4.5 kHz`) alongside deep leather-drum body thuds ($70\text{ Hz} - 130\text{ Hz}$).
- **Monofilament Nylon Snap vs. Thin Upper-Register Piezo Chirp ($2.4\text{ kHz} - 4.8\text{ kHz}$):** Unlike bronze guitar strings, heavy monofilament fishing-line strings lack metallic overtones above $6\text{ kHz}$ while producing sharp midrange snap right where contact piezos resonate. Blending a **Coles 4038 Ribbon** or **Neumann U47/KM184 Acoustic IR** restores natural cowhide-and-gourd air smoothly.
- **Dual-Pickup / Stereo Bridge Separation:** On modern Koras wired with two independent piezos on the Left and Right sides of the notched bridge (or bridge piezo + gooseneck condenser inside/above the gourd), panning Left slightly `-15%` and Right `+15%` creates enchanting stereo polyrhythm without losing central gourd weight.

---

## Recommended Ultrarig Signal Chain

```
[Bridge Contact Piezo(s) + Optional Overhead/Internal Condenser]
   │
   ▼
[Sub-Thump HPF & Calabash Notch] ──► HPF 65 Hz (24 dB/oct) + Narrow Notch @ 125–155 Hz (-4.5 dB)
   │
   ▼
[Cowhide & Piezo Quack Trim] ──► Bell -3.0 dB @ 1.15 kHz + Soft De-Click @ 3.6 kHz (-2.5 dB)
   │
   ▼
[Calabash & Skin Body IR Blend] ──► Neumann U47 + KM184 Acoustic Room Pair (75–85% Wet)
   │
   ▼
[Optical Dynamics Leveler] ──► Ratio 2.4:1, Medium-Slow Attack (20–30 ms) balances thumb bass vs. treble
   │
   ▼
[Stereo Reverb & Optional Warm Echo] ──► Reverb HPF 190 Hz (keeps thumb bass punchy!)
   │                                       Warm Wooden Hall (2.2 s - 3.4 s) + Zero Noise Gate
   ▼
[Master Acoustic Output]
```

### Preserving Thumb Bass Against Index Cascades
In West-African Kora technique, thumbs pluck deep bass counter-rhythms while index fingers weave rapid high-register melodies. Setting the **Optical Compressor Attack at `22–28 ms`** lets the thumb's low-frequency transient punch through naturally before gently lifting quiet upper-register index plucks.

---

## Parameter Specifications

| Stage / Parameter | Recommended Setting | Acoustic / Musical Purpose |
| :--- | :--- | :--- |
| **Input HPF** | $60\text{ Hz} - 75\text{ Hz}$ ($24\text{ dB/oct}$) | Stops accidental stand/foot knocks while preserving low $F_2/G_2$ thumb notes |
| **Calabash Cavity Notch** | $120\text{ Hz} - 160\text{ Hz}$, $-4.5\text{ dB}$, $Q=5.0$ | Controls spherical gourd Helmholtz feedback on live monitors |
| **Bridge Piezo Mid Cut** | $1.05\text{ kHz} - 1.35\text{ kHz}$, $-3.2\text{ dB}$, $Q=2.5$ | Removes rigid transducer nasal chirp on taut monofilament strings |
| **Monofilament Snap Smooth** | $3.4\text{ kHz} - 4.6\text{ kHz}$ (`-2.5 dB` dynamic) | Tames sharp fingernail/handle clicks without dulling acoustic shimmer |
| **Cowhide Body Warmth** | $260\text{ Hz} - 340\text{ Hz}$, $+1.5\text{ dB}$, $Q=1.0$ | Restores skin-and-gourd chest resonance lost in close contact pickups |
| **Studio Mic IR Mix** | $75\% - 85\%$ Wet (`U47 + KM184`) | Emulates a warm $45\text{ cm}$ stereo condenser pair over the bridge |
| **Opto Compressor** | Ratio $2.4:1$, Atk $22 - 30\text{ ms}$, Rel $200\text{ ms}$ | Keeps rapid polyrhythmic *birimintingo* runs balanced with thumb bass |
| **Noise Gate** | **OFF** | Protects delicate sympathetic gourd ringouts and soft *konkoba* taps |
| **Reverb** | Warm Wood Hall ($2.2\text{ s} - 3.4\text{ s}$) | Pre-delay $24\text{ ms}$, Return HPF $190\text{ Hz}$ keeps bass crisp |
| **Stereo Delay (Ambient/Afro-Fusion)** | Dotted $1/8$ or $360\text{ ms}$ Tape, LPF $2.8\text{ kHz}$ | Used sparingly on modern Afro-jazz / cinematic solo sets (`15–22% Mix`) |

---

## Curated Ultrarig Scenes

### 1. Bamako Acoustic Recital (Pure Calabash & Cowhide)
- **Target Use:** Traditional *Mande* griot repertoire, solo *kumbengo* improvisations, and intimate duo concerts.
- **Chain:** `65 Hz HPF` → `Notch @ 138 Hz (-4.5 dB)` → `Piezo Dip @ 1.2 kHz (-3 dB)` → `Neumann U47 + KM184 Stereo IR (82% Wet)` → `Opto Comp (2.2:1, 26 ms atk)` → `Warm Wood Recital Hall (2.4 s, Wet HPF 190 Hz)`.
- **Character:** Authentic, woody calabash warmth and liquid monofilament clarity with zero piezo harshness.

### 2. Afro-Fusion & World-Jazz Live Band
- **Target Use:** High-SPL stage ensembles alongside djembe, balafon, bass guitar, and drum kit.
- **Chain:** `80 Hz HPF` → `Cavity Notch @ 142 Hz (-5.5 dB)` → `Presence Lift +2.0 dB @ 2.2 kHz` → `Close U87 + SM57 Acoustic Blend IR (72% Wet)` → `Opto/FET Leveler (3:1, 16 ms atk)` → `Short Club Plate (1.2 s, Wet HPF 240 Hz)`.
- **Character:** Feedback-resistant midrange focus that weaves effortlessly around bass guitar and hand percussion.

### 3. Ambient Saharan Blues & Cinematic Echo
- **Target Use:** Contemplative soundtrack scoring, cross-cultural guitar/kora duets (*Ali Farka Touré / Ry Cooder* spirit).
- **Chain:** `65 Hz HPF` → `Coles 4038 Ribbon IR (84% Wet)` → `Opto Comp (2.5:1)` → `Warm BBD Analog Delay (380 ms, Fdbk 34%, LPF 2.6 kHz, 22% Mix)` → `Lush Stone Hall (3.8 s)`.
- **Character:** Hypnotic, warm analog repeats trailing behind cascading harp-lute phrases.

### 4. Dual-Bridge Stereo Polyrhythm Rig
- **Target Use:** Modern Koras fitted with independent Left-Hand and Right-Hand bridge pickups.
- **Chain:** `Left Pickup (Pan -18%)` + `Right Pickup (Pan +18%)` → `Center Sub-Bass Sum (<180 Hz Mono)` → `Shared U47 Stereo Room IR` → `Gentle Hall (2.5 s)`.
- **Character:** Places left-hand and right-hand rhythmic counterpoint distinctly across headphones while keeping low bass solid in the middle.

---

## Hardware Controller & Preset Mapping

### M-VAVE Tank-G / Tank-B (Stage Kora DI Mode)
- **Slot A (Comp):** Gentle optical sustain (`COMP 24%`, `TONE 46%`) to support sparkling treble cascades without squashing thumb bass.
- **Slot B (Amp/Preamp):** Bypass guitar overdrive; choose **Acoustic Flat Preamp** (`GAIN 10%`, `BASS 40%` to curb calabash feedback, `MID 45%` to tame bridge piezo chirp, `TREB 52%`).
- **Slot E (CAB / IR):** Load a dedicated **Kora / Acoustic Body Mic IR** (`MIX 80%`, `LPF 9.5 kHz`).
- **Slot F (Delay/Reverb):** Warm Studio Hall (`DECAY 60%`, `MIX 30%`) and optional low-mix analog delay (`18%`) for Afro-fusion solos.

### M-VAVE Black Box (Pocket Acoustic Stage & Studio Setup)
- **Noise Gate:** Keep **OFF (`0`)** so natural gourd decay and soft thumb-dampened percussion remain intact.
- **CAB / IR Slot:** Load `Kora_U47_KM184_Calabash.wav` (`LEVEL 84%`, `HPF 65 Hz`), toggling subtle `Analog Delay` via footswitch for solo atmospheric interludes.
