# Bandoneón & Concertina Dual-End (Left/Right) Tango Routing Guide

This guide documents Ultrarig dual-microphone signal routing, left-hand bass vs. right-hand treble isolation, reed-valve key-clatter smoothing, bellows *arrastre* dynamic control, and hardware preset mappings for **71-button Diatonic Rheinische Bandoneóns** (*Alfred Arnold / Premier* tango style) and **English/Anglo Concertinas**.

---

## Acoustic Physics & Dual-End Sound Radiation

Unlike a piano accordion where right-hand treble reeds project straight forward through a large treble grille, a **Bandoneón** radiates sound through *two small perforated wooden end-plates* aimed directly sideways away from the performer while the bellows constantly move back and forth:

- **Asymmetric Left-Hand (Bass) vs. Right-Hand (Treble) Chambers:**
  - **Left Hand (Bass/Low-Chord End):** Covers resonant brass/steel reeds down to $C_2$ ($65.4\text{ Hz}$), producing dark, woody bellows pressure (`110 Hz - 420 Hz`) prone to chesty mud when held near monitors.
  - **Right Hand (Melody End):** Radiates piercing reed harmonics between **$1.4\text{ kHz}$ and $5.2\text{ kHz}$**, especially during sharp *Piazzolla*-style staccato *marcatos* and bellows shakes (*trémolo de fuelle*).
- **Internal Mic vs. External Gooseneck Clamps (DPA 4099 / Sennheiser e604/Neumann MCM):**
  - **Internal End-Plate Mics (Harmonik / HDS / Microvox):** Isolate completely from drums/strings on loud stages, but emphasize internal chamber honk ($650\text{ Hz}-1.2\text{ kHz}$) and loud felt-valve mechanical clicks (`2.8–6.5 kHz`).
  - **External Gooseneck Condensers:** Capture sweet natural wood-and-air breath, requiring careful sub-rumble HPF (`75 Hz`) and a narrow anti-feedback notch (`145–190 Hz`).
- **Reed Harshness & Bellows Dynamics:** Free reeds compress slightly at extreme bellows pressure while producing brittle overtones at `3.2–4.8 kHz`. Slow-attack optical compression (`2.2:1`) paired with dynamic `3.8 kHz` smoothing preserves intimate *pianissimo* breath alongside explosive tango *fuelle* accents.

---

## Recommended Ultrarig Dual-Bus Signal Chain

```
[Left-Hand Bass Mic (End-Plate L)] ──► HPF 62 Hz (24 dB) + Box Notch @ 135 Hz (-4 dB)
   │                                   ──► Opto Comp (3.0:1, Atk 22 ms) ──► Pan -18% (Warm Wood IR)
   │
[Right-Hand Melody Mic (End-Plate R)] ► HPF 145 Hz (18 dB) + Nasal Dip @ 1.1 kHz (-3 dB)
   │                                   ──► Dynamic Reed De-Harsh @ 3.6–4.8 kHz (-3.5 dB max)
   │                                   ──► Ribbon/Condenser IR (Coles 4038 + U47) ──► Pan +18%
   ▼
[Stereo Bus Sum + Phase Check] ──► Warm Console/Tape Glue (15 ips +1.5 dB VU)
   │
   ▼
[Buenos Aires Milonga / Teatro Hall Reverb] ──► 2.0 s - 3.2 s, Pre-delay 26 ms, Wet HPF 210 Hz
```

### Stereo Panning & Phase Tip for Dual-End Mics
Keep Left and Right mics panned gently (**`-15% to -25%`** and **`+15% to +25%`**) rather than hard `100% L/R`—hard panning makes the listener feel trapped *inside* the bellows, whereas `±20%` creates a realistic three-dimensional audience perspective. Always toggle **Mono Check** once to confirm zero comb-filtering across the overlapping middle octave ($220\text{ Hz}-550\text{ Hz}$).

---

## Parameter Specifications

| Stage / Parameter | Left Hand (Bass End) | Right Hand (Treble End) | Acoustic / Musical Purpose |
| :--- | :--- | :--- | :--- |
| **Input HPF** | $60\text{ Hz} - 72\text{ Hz}$ ($24\text{ dB/oct}$) | $140\text{ Hz} - 175\text{ Hz}$ ($18\text{ dB/oct}$) | Stops bellows-knee thumps while keeping low `C2` bass weight solid |
| **Chamber / Nasal Notch** | $125\text{ Hz} - 165\text{ Hz}$, $-4.0\text{ dB}$ | $950\text{ Hz} - 1.3\text{ kHz}$, $-3.2\text{ dB}$ | Controls internal box boom and reed-cavity nasality |
| **Reed Harshness & Key Clack** | LPF @ $4.8\text{ kHz}$ (hides pad clicks) | Dynamic Cut @ $3.8\text{ kHz}$ ($-3.5\text{ dB}$) | Smooths piercing fortissimo *marcato* reeds and felt-valve knocks |
| **Body Warmth Restore** | $+1.5\text{ dB}$ @ $220\text{ Hz}$ (if thin) | $+1.8\text{ dB}$ @ $420\text{ Hz}$ ($Q=1.0$) | Adds vintage Alfred Arnold mahogany-and-zinc weight |
| **Mic / Acoustic Body IR** | `Neumann U47 + Coles 4038` ($65\%$) | `Coles 4038 + KM184` ($78\%$) | Replaces dry internal capsule flatness with rich room air |
| **Opto Compressor** | Ratio $3.0:1$, Atk $20\text{ ms}$, Rel $200\text{ ms}$ | Ratio $2.2:1$, Atk $28\text{ ms}$, Rel $220\text{ ms}$ | Keeps bellows-shake peaks musical without crushing soft breathing |
| **Noise Gate** | **OFF** | **OFF** | Never gate soft bellows draw whispers (*susurro*) |
| **Tape Saturation (Optional)** | `15 ips` Warm (`+1.5 dB VU`) | `15 ips` Warm (`+1.5 dB VU`) | Rounds metallic steel reed transients like classic 1960s tango LPs |
| **Reverb** | Tight Room ($0.9\text{ s}$, $<12\%$ Mix) | Teatro Wood Hall ($2.4\text{ s}$, HPF $210\text{ Hz}$) | Surrounds singing right-hand phrasing without muddying bass reeds |

---

## Curated Ultrarig Scenes

### 1. Buenos Aires Teatro Colón Tango Nuevo (Piazzolla Style)
- **Target Use:** Dramatic concert tango (*Libertango*, *Adiós Nonino*), sharp bellows percussive hits (*golpes*), and soaring lyrical solos.
- **Chain:** `Dual End Mics (Pan ±20%)` → `Left 65 Hz HPF / Right 150 Hz HPF` → `Dynamic Reed Smooth @ 3.9 kHz` → `Coles 4038 + U47 Studio IR (80% Wet)` → `15 ips Tape Warmth (+1.5 dB VU)` → `Teatro Wood Hall (2.5 s, Pre-delay 26 ms, Wet HPF 210 Hz)`.
- **Character:** Rich, biting, emotional reed authority with velvety warm wood depth and zero digital shrillness.

### 2. Intimate 1940s Milonga & Bandoneón/Guitar Duo
- **Target Use:** Traditional *vals*, *milonga*, and unplugged chamber duets alongside nylon 7-string or classical guitar.
- **Chain:** `Coles 4038 Ribbon IR (84% Wet)` → `Opto Leveler (2:1, Slow Atk 32 ms)` → `Small Wooden Salon Room (1.4 s, Pre-delay 18 ms)`.
- **Character:** Nostalgic, breathing acoustic tone that leaves generous midrange space for acoustic guitar chords.

### 3. Live Electro-Tango & Stage Club Cut (Gotan Project / Bajofondo)
- **Target Use:** High-SPL club gigs alongside electronic bass, drum kit, DJ synths, and violin.
- **Chain:** `Left 95 Hz HPF / Right 180 Hz HPF` → `Aggressive Box Notches (-5 dB)` → `Presence Lift +2.0 dB @ 2.2 kHz` → `U87 + SM57 Tight Blend IR (70% Wet)` → `Opto/FET Limiter (3.2:1)` → `Short Plate (1.1 s, Wet HPF 260 Hz)`.
- **Character:** Feedback-proof, punchy projection that locks cleanly above heavy electronic sub-bass.

### 4. Irish/Maritime Concertina Folk & Ambient Drone
- **Target Use:** Anglo/English Concertina jigs, slow airs, and cinematic folk pads.
- **Chain:** `110 Hz HPF` → `KM184 Stereo Pair IR (82% Wet)` → `Subtle Dotted-1/8 Tape Echo (340 ms, 16% Mix, Optional)` → `Stone Abbey Reverb (2.8 s)`.
- **Character:** Crisp, articulate button-reed sparkle with warm wooden resonance.

---

## Hardware Controller & Preset Mapping

### M-VAVE Tank-G / Tank-B (Combined Summed Mono Stage Mode)
- **Slot A (Comp):** Gentle optical smoothing (`COMP 24%`, `TONE 44%` slightly dark to soften internal mic valve clicks).
- **Slot B (Amp/Preamp):** Bypass amp distortion; pick **Acoustic Flat Preamp** (`GAIN 10%`, `BASS 44%` to prevent bellows boom, `MID 42%` to trim reed honk, `TREB 46%`).
- **Slot E (CAB / IR):** Load a warm **Ribbon / Condenser Acoustic Body IR** (`MIX 80%`, `LPF 8.0 kHz`).
- **Slot F (Delay/Reverb):** Warm Concert Hall Reverb (`DECAY 64%`, `MIX 30%`) — keep Delay OFF on fast tango *marcatos*.

### M-VAVE Black Box (Dual-End DI & Studio Conditioning)
- **Noise Gate:** Keep **OFF (`0`)** so soft bellows air whispers and delicate high-button phrasing never chop out.
- **CAB / IR Slot:** Load `Bandoneon_Coles4038_U47.wav` (`LEVEL 84%`, `HPF 70 Hz`, `LPF 8.5 kHz`) for ready-to-mix FOH warmth on any tango stage.
