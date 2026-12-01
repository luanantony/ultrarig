# Turkish Bağlama / Saz & Electro-Saz Routing Guide

This guide documents Ultrarig signal-chain routing, mulberry bowl-back resonance notches, *tezene* pick-click smoothing, microtonal *koma* pitch-purity preservation, and hardware preset mappings for acoustic and **Anatolian Psychedelic Electro-Saz** (*Kısa Sap* / *Uzun Sap* 7-string Bağlama, *Divan Saz*, and *Cura*).

---

## Acoustic Physics & Dual-Personality Sound

The Turkish Bağlama / Saz features three doubled/tripled thin steel courses (`G–D–A` or `A–D–E` relative *bozuk düzen* / *bağlama düzeni*) stretched across a long neck with movable tied nylon frets (*perde*) — including quarter-tone *koma* intervals — over a carved mulberry (*dut*) or walnut pear-shaped bowl (*tekne*):

- **Mulberry Bowl Cavity Resonance ($175\text{ Hz} - 290\text{ Hz}$):** Unlike deep dreadnoughts, a shallow-to-medium mulberry bowl focuses resonance higher up in the low-mids. Under internal contact piezos (Schatten/Fishman), this band can honk or feed back rapidly on live stages.
- **Magnetic Electro-Saz Pickups vs. Piezo Acoustic Quack:** Traditional 1970s Anatolian rock (*Erkin Koray*, *Barış Manço*, *Altın Gün*) uses **dual/triple single-coil magnetic pickups** mounted straight onto the soundboard. Magnetic electro-saz setups produce bright, Telecaster-like glassy chime ($3\text{ kHz}-6.5\text{ kHz}$) and zero acoustic feedback, whereas acoustic piezos exaggerate brittle *tezene* plastic-pick snaps ($3.8\text{ kHz}-5.8\text{ kHz}$).
- **Zero-Chorus Rule for Quarter-Tone *Koma* Purity:** Microtonal *makam* melodies rely on precise quarter-tone intervals (`~50 cents` steps). Heavy pitch-detune or deep BBD chorus smears *koma* intonation against open drone strings unless kept strictly subtle (`±4 cents` or bypassed in traditional solo sets).
- **Open-String Drone Sympathy (`Dem`):** Fast *tezene* strumming across all three courses simultaneously creates ringing octave-and-fifth sympathetic overtones that sustain naturally; heavy noise gates chop off delicate *şelpe* finger-tapping decays.

---

## Recommended Ultrarig Signal Chain

### Path A: Acoustic Bağlama / Divan Saz (Recital & Folk)
```
[Bridge Piezo + Soundboard Mic]
   │
   ▼
[Sub-Rumble HPF & Bowl Notch] ──► HPF 110 Hz (Divan: 80 Hz) + Notch @ 210–255 Hz (-4.0 dB)
   │
   ▼
[Tezene Pick-Snap Dynamic EQ] ──► Soft band-compress @ 3.8–5.5 kHz (-3.0 dB max)
   │
   ▼
[Mulberry Body Mic IR Loader] ──► Neumann KM184 + Coles 4038 Ribbon Blend (75–85% Wet)
   │
   ▼
[Optical Leveler (2.2:1)] ──► Slow Attack (24–32 ms) preserves open-string octave chime
   │
   ▼
[Concert Hall / Warm Plate Reverb] ──► 2.0 s - 3.2 s, Wet HPF 220 Hz, Zero Pitch-Chorus!
```

### Path B: Anatolian Psychedelic Electro-Saz (Magnetic Pickup)
```
[Magnetic Electro-Saz Pickup (Bridge/Neck Blend)]
   │
   ▼
[Light Comp + Optional Fuzz / Auto-Wah] ──► Germanium Fuzz OR Mutron Envelope Filter
   │
   ▼
[Vox AC30 / Fender Twin / Plexi Clean-Crunch] ──► Master pushing light tube sparkle
   │
   ▼
[2x12 Alnico Blue / Open-Back Jensen IR] ──► LPF 7.2 kHz (smooths steel-string treble!)
   │
   ▼
[Spring Reverb + BBD Tape Echo / Uni-Vibe] ──► Dotted-1/8 Analog Echo + Dripping Spring Tank
```

---

## Parameter Specifications

| Stage / Parameter | Acoustic Bağlama (Piezo) | Anatolian Electro-Saz (Mag) | Technical Purpose |
| :--- | :--- | :--- | :--- |
| **Input HPF** | $105\text{ Hz} - 125\text{ Hz}$ ($80\text{ Hz}$ Divan) | $85\text{ Hz} - 100\text{ Hz}$ | Keeps lap thumps out while preserving lowest drone fundamental |
| **Bowl / Piezo Notch** | $210\text{ Hz} - 260\text{ Hz}$, $-4.0\text{ dB}$, $Q=4.5$ | Bypass (or $-2\text{ dB}$ @ $320\text{ Hz}$) | Stops carved mulberry bowl feedback without thinning neck resonance |
| **Pick-Snap / Treble Control** | Dynamic Cut @ $4.2\text{ kHz}$ ($-3\text{ dB}$) | Amp Tone Roll-off / `LPF 7.2 kHz` | Tames thin steel-course *tezene* snap and single-coil shrillness |
| **Body IR / Speaker Cab** | `KM184 + Coles 4038` ($78\%$ Wet) | `2x12 Alnico Blue` / `Twin Jensen` | Acoustic realism (`Path A`) vs. 70s psychedelic tube grit (`Path B`) |
| **Compressor** | Opto $2.2:1$, Atk $26\text{ ms}$, Rel $200\text{ ms}$ | FET/Opto $3.0:1$, Atk $16\text{ ms}$ | Levels *şelpe* finger-taps and fast *tezene* tremolos |
| **Modulation** | **OFF** (keeps *koma* pitch pure) | `Uni-Vibe` / `Phaser` / `Auto-Wah` | Respects microtonal intonation in folk; drives psych grooves in rock |
| **Noise Gate** | **OFF** | $-56\text{ dB}$ (Fuzz scenes only) | Protects delicate sympathetic open-string decays |
| **Delay & Reverb** | Warm Stone Hall ($2.2\text{ s} - 3.2\text{ s}$) | Spring Tank ($2.0\text{ s}$) + BBD ($365\text{ ms}$) | Matches classical Anatolian recital space vs. vintage studio echo |

---

## Curated Ultrarig Scenes

### 1. Anatolian Acoustic Solo (Pure *Bağlama Düzeni* Recital)
- **Target Use:** Traditional *türkü*, expressive *uzun hava* improvisations, and finger-tapped *şelpe* pieces.
- **Chain:** `115 Hz HPF` → `Notch @ 230 Hz (-4 dB)` → `Piezo Trim @ 1.15 kHz (-2.5 dB)` → `KM184 + U47 Acoustic IR (80% Wet)` → `Opto Comp (2:1, 28 ms atk)` → `Warm Stone Hall (2.5 s, Pre-delay 24 ms)`.
- **Character:** Woody, intimate mulberry resonance with sparkling treble shimmer and 100% intact quarter-tone clarity.

### 2. 1974 Istanbul Psychedelic Electro-Saz (Erkin Koray / Altın Gün)
- **Target Use:** Funky Anatolian rock grooves, octave riffs, and fuzzy microtonal leads.
- **Chain:** `Magnetic Saz` → `Mutron Envelope Filter (Optional) / Fuzz Face (Gain 55%)` → `Vox AC30 Top Boost (Gain 42%, Treb 50%)` → `2x12 Alnico Blue IR (LPF 7.0 kHz)` → `Spring Reverb Tank (1.9 s)` → `Tape Delay (345 ms, Mix 24%)`.
- **Character:** Chewy, hypnotic 70s cassette/vinyl crunch where thin doubled steel strings chime like a fuzz-drenched Telecaster.

### 3. Deep Divan Saz Cinematic Ostinato
- **Target Use:** Long-neck bass *Divan Saz*, dark ambient film scoring, and moody drone arrangements.
- **Chain:** `80 Hz HPF` → `Coles 4038 Ribbon IR (84% Wet)` → `Opto Comp (2.5:1)` → `Dual BBD Delay (350/525 ms, LPF 2.8 kHz)` → `Cathedral Hall (4.2 s, Wet HPF 220 Hz)`.
- **Character:** Rich baritone authority with expansive hypnotic stereo trails.

### 4. Modern Istanbul Electro-Folk Stage Mix
- **Target Use:** High-energy live bands alongside darbuka, bass guitar, drums, and synths.
- **Chain:** `125 Hz HPF` → `Notch @ 245 Hz (-5 dB)` → `Presence Lift +2.0 dB @ 2.2 kHz` → `Close KM184/SM57 Blend IR (72% Wet)` → `FET Peak Limiter (3:1, 14 ms atk)` → `Short Club Plate (1.2 s)`.
- **Character:** Punchy, feedback-proof midrange focus that cuts right above dense percussion.

---

## Hardware Controller & Preset Mapping

### M-VAVE Tank-G / Tank-B (Acoustic & Psych Switching)
- **Preset 1 (Acoustic Recital):** `COMP` light (`22%`) → `AMP` Acoustic Flat (`GAIN 10%`, `BASS 42%` to prevent bowl boom, `MID 46%`, `TREB 48%`) → `IR` `Baglama_KM184_U47.wav` (`MIX 80%`) → `REV` Hall (`MIX 30%`).
- **Preset 2 (Anatolian Psych Electro-Saz):** `MOD` Phaser/Vibe or Auto-Wah → `AMP` British AC30 / Tweed (`GAIN 42%`, `TREB 48%`) → `IR` `2x12_Alnico_Blue.wav` (`LPF 7.2 kHz`) → `DLY` Tape (`350 ms`, `MIX 24%`) + `REV` Spring (`MIX 28%`).

### M-VAVE Black Box (Stage & Studio Rig)
- **Noise Gate:** Keep **OFF (`0`)** on acoustic *şelpe* and traditional sets so open drone decays never choke.
- **CAB / IR Swap:** Store `Saz_Coles4038_Acoustic.wav` and `AlnicoBlue_2x12_Warm.wav` side by side to flip seamlessly from unplugged folk ballads to driving psychedelic rock choruses.
