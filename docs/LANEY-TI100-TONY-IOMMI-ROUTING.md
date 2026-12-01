# Laney TI100 / GH100L & Dallas Rangemaster Treble Booster Routing Guide

This guide outlines Ultrarig signal-chain routing, **Dallas Rangemaster Germanium Treble Booster** pre-amp bass trimming (`1.4 kHz - 2.2 kHz` saturation focus), `6L6` vs. `EL34` doom/heavy-metal headroom, `HH Invader` / `Celestion G12T-75` 4x12 IR pairing, and hardware preset mappings modeled after the **Laney TI100 / LA100BL / GH100L** (*Tony Iommi / Black Sabbath*, *Opeth*, *Mikael Åkerfeldt* / *Mastodon* heritage voice).

---

## Amplifier Topology & Treble-Booster Synergy

While a Plexi breaks up smoothly with thick woody mids and a Rectifier piles on sub-bass preamp fizz, the classic Birmingham **Laney (`LA100BL` -> `GH100L` -> `TI100`)** sound relies on an **open, slightly stiff, high-headroom British circuit** pushed by a **treble booster**:

- **Dallas Rangemaster / Iommi Treble Booster Physics:** A single-transistor (`OC44` germanium or `TI-Boost` silicon) treble booster does **not** sound good into a sterile crystal-clean amp—it sounds thin and piercing! However, fed into a **warm, slightly cranked Laney preamp**, it does two crucial things simultaneously:
  1. **Steep Sub-180 Hz Input Cut Before Clipping:** Strips away flubby `C#-Standard` (`C#2 = 69.3 Hz`) low-string mud *before* hitting the first 12AX7 stage, keeping downtuned fifth-chords and open power chords remarkably articulate.
  2. **Aggressive `1.4 kHz - 2.4 kHz` Harmonic Focus:** Overdrives the upper midrange into thick, singing, vocal tube compression so single-note vibrato and bends cut straight through bass and drums.
- **Laney TI100 vs. GH100L / LA100BL Voicing:**
  - **1970 LA100BL + Rangemaster (`Master of Reality`):** Massive Partridge-style clean power amp pushed into heavy edge-of-breakup saturation by the booster (`Treble` kept lower around `40%`, `Bass` healthy at `60–70%` to rebuild weight after the booster's bass cut!).
  - **TI100 / GH100L (`13` / Heaven & Hell / Modern Doom):** Dual identical channels (or switchable gain stage) powered by **4x 6L6** (tighter, punchier `TI100` low end) or **EL34** (`GH100L` chewy upper-mid grind) with independent `Pre-Boost`, `Enhance`, and `Presence` sculpting.
- **`Bass` Compensation Rule After Treble Boosting:** Because the Rangemaster cuts bass going *into* the amp, you **must push `Amp Bass` higher (`60–75%`)** *after* clipping in the tone stack (or add `Deep / Enhance` in the power stage) to restore massive Sabbath chest punch without mud!

---

## Recommended Ultrarig Signal Chain

```
[SG / Humbucker (P-90 OR High-Output Alnico V/Ceramic in C#-Standard / D-Standard)]
   │
   ▼
[Light Noise Gate (Optional)] ──► Threshold -52 dB (Preserve sustained doom feedback!)
   │
   ▼
[Dallas Rangemaster / Iommi TI-Boost Model]
   │  Pre-HPF: 180–240 Hz (12 dB/oct) | Mid-High Peak: +10 to +16 dB @ 1.5–2.2 kHz
   ▼
[Laney TI100 / GH100L / LA100BL Preamp Model]
   │  Gain: 52–68% | Bass: 62–74% (Rebuilds post-boost thump!) | Mid: 58–68% | Treble: 42–54%
   ▼
[6L6 (TI100 Tight) OR EL34 (LA100BL/GH100L Chewy) Power Stage] ──► Master 48–62%
   │
   ▼
[Laney / Marshall 4x12 Cab IR] ──► HH Invader / Celestion G12T-75 (SM57 + R121 Ribbon Blend)
   │
   ▼
[Post-Cab Polishing EQ] ──► HPF 74 Hz (keeps C#1 heavy!) + LPF 7.4 kHz (smooths boost hiss)
   │
   ▼
[Subtle Studio Room / Plate Reverb] ──► Short Tight Room (0.9 s) or 350 ms Tape Delay (Solos)
```

### P-90 vs. Humbucker Treble-Booster Pairing
With single-coil **P-90s** (*1970 Paranoid / Master of Reality* era), dial `Rangemaster` range slightly lower (`Mid-Boost` mode centered at `1.2 kHz`) and roll `Amp Treble` back to `40–46%` to avoid harshness. With mahogany **Humbuckers** (*TI100* modern era), use the full `1.8–2.2 kHz` Treble Boost setting for razor-sharp riff clarity.

---

## Parameter Specifications

| Stage / Parameter | 1971 Sabbath (`LA100BL`) | TI100 Modern Doom (`C#-Std`) | GH100L Prog Rock (`Opeth`) | Technical Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Treble Booster Mode** | `Full Rangemaster` (`+14 dB`) | `TI-Boost` (`Mid/High Focus`) | Clean TS / Light Boost (`+8 dB`) | Cuts sub-180 Hz mud *pre-clip* and forces singing `1.8 kHz` harmonics |
| **Input Gate** | OFF (or $-56\text{ dB}$) | $-48\text{ dB}$ | $-52\text{ dB}$ | Lets doom chords ring into natural feedback cleanly |
| **Preamp Gain** | $58\% - 68\%$ | $56\% - 66\%$ | $52\% - 62\%$ | Pairs with booster without dissolving into mushy fuzz |
| **Bass (Post-Gain!)** | $66\% - 76\%$ | $62\% - 72\%$ | $54\% - 62\%$ | Re-injects monstrous low-end girth *after* booster bass trim |
| **Middle** | $60\% - 68\%$ | $58\% - 66\%$ | $62\% - 70\%$ | Drives unmistakable Birmingham thick vocal growl |
| **Treble** | $38\% - 48\%$ | $46\% - 56\%$ | $54\% - 62\%$ | Kept conservative so Treble Booster doesn't get spiky |
| **Presence / Enhance** | `45%` | `Pres 50% / Enhance 58%` | `Pres 56%` | Balances upper harmonic cut against `7.4 kHz` post-cab roll-off |
| **Cab IR Blend** | `4x12 Greenback + G12H30` | `Laney 4x12 HH / V30 + R121` | `4x12 G12T-75 + V30` | Matches classic British woody growl or tight modern low-mid punch |
| **Post-Cab HPF / LPF** | $72\text{ Hz} / 6.8\text{ kHz}$ | $74\text{ Hz} / 7.4\text{ kHz}$ | $80\text{ Hz} / 7.8\text{ kHz}$ | Preserves heavy downtuned weight without glassy buzz |

---

## Curated Ultrarig Scenes

### 1. Birmingham 1971 `C#-Standard` Doom Wall (`Master of Reality`)
- **Target Use:** Crushing slow doom riffs (`Into the Void`, `Children of the Grave`), `C#-F#-B-E-G#-C#` tuning.
- **Chain:** `SG Bridge P-90 / Humbucker` → `Dallas Rangemaster Germanium Boost (Drive 80%, Tone Mid-Focused)` → `LA100BL / Plexi Superbass (Gain 62%, Bass 72%, Mid 64%, Treb 42%, Pres 45%)` → `4x12 G12H-30 + Greenback IR (R121 + SM57)` → `HPF 72 Hz / LPF 6.8 kHz`.
- **Character:** Thick, cavernous, wooly-yet-tight thunder where every downtuned chord rings like tectonic plates shifting.

### 2. TI100 Modern `6L6` Articulated Metal Riff & Solo
- **Target Use:** Modern doom, stoner, and heavy melodic metal (`Heaven & Hell`, `13`, *Black Sabbath* reunion tones).
- **Chain:** `Gate (-48 dB)` → `TI-Boost (Pre-Cut 180 Hz, +12 dB @ 1.8 kHz)` → `TI100 6L6 Mode (Gain 60%, Bass 64%, Mid 60%, Treb 52%, Enhance 58%)` → `Laney 4x12 HH Invader + V30 IR` → `Short Studio Room (0.9 s)`.
- **Character:** Surgical low-string definition combined with creamy singing midrange lead sustain.

### 3. Opeth `GH100L` Progressive Melodic Crunch (`Blackwater Park`)
- **Target Use:** Complex minor/diminished arpeggiated metal chords requiring clear note-by-note string separation.
- **Chain:** `Light Clean Boost` → `GH100L EL34 (Gain 56%, Bass 56%, Mid 64%, Treb 58%, Pres 56%)` → `4x12 G12T-75 + V30 Dual IR` → `Stereo Tape Delay (375 ms on Leads)` → `Warm Plate (1.5 s)`.
- **Character:** Open, raw, glassy British midrange grind where dissonant chords stay crystal clear.

### 4. Dual-Tracked Lead Vocal Harmonizer (`Sweet Leaf` / Solo Octaves)
- **Target Use:** Classic doubled British hard-rock guitar solos (`Left/Right` pan or subtle stereo pitch widener).
- **Chain:** `Rangemaster Boost` → `Laney TI100` → `Micro-Pitch Detune (±7 cents, 18% Mix)` → `Analog Slap Delay (115 ms)` → `EMT Plate (1.6 s)`.
- **Character:** Thickens single-guitar solo lines instantaneously into massive 1970s multi-tracked studio leads.

---

## Hardware Controller & Preset Mapping

### M-VAVE Tank-G / Tank-B (Birmingham Doom & Treble Boost Rig)
- **Slot A (Booster / OD):** Engage a bright **Mid/Treble Boost** (`DRIVE 20%`, `TONE 72%`, `VOL 82%`) or graphic EQ cutting `<180 Hz` and boosting `+8 dB @ 1.6 kHz` ahead of the amp.
- **Slot B (Amp):** Select **UK Plexi / JCM800 / British Crunch** (`GAIN 58%`), crank **`BASS` up (`68–72%`)** to rebuild low-end after the boost, and keep **`TREB` moderate (`45–52%`)**.
- **Slot E (Cab IR):** Load a `Greenback_G12H30_R121_57.wav` or `Laney_V30_Warm.wav` IR (`HPF 74 Hz`, `LPF 7.2 kHz`).
- **Slot F (Delay/Reverb):** Keep dry or minimal Room (`MIX 12%`) for heavy riffs; engage `350 ms` tape echo for lead solos.

### M-VAVE Black Box (Downtuned Doom & Live Stage Setup)
- **NOISE GATE:** Set low (`25–34`) so heavy sustained Sabbath chords blossom into controlled musical sustain rather than chopping prematurely.
- **Ultrarig Pairing:** Insert Ultrarig's `Dallas Rangemaster` germanium model cleanly ahead of Black Box's British tube amp model (`Gain 55%`, `Bass 68%`) for true Birmingham *Master of Reality* sag and bite.
