# Marshall Silver Jubilee 2555 / Diode-Clipped Crunch Routing Guide

This guide outlines Ultrarig signal-chain routing, `Input Gain` vs. `Lead Master` vs. `Output Master` gain staging, `Rhythm Clip` LED/diode matrix behavior, dark-British tone-stack compensation, and hardware preset mappings modeled after the **Marshall 2555 Silver Jubilee 100W / 2555X** (*Slash*, *Joe Bonamassa*, *John Frusciante* signature voice).

---

## Amplifier Topology & Diode-Clipping Behavior

Unlike the raw 3-stage JCM800 2203 or bright 1959SLP Plexi, the **Silver Jubilee 2555** features a unique dual-mode preamp using **asymmetrical LED/silicon diode clipping** combined with an unusually warm, mid-thick tone stack:

- **Three Interlocking Gain Stages (`Input Gain` / `Rhythm Clip` / `Lead Master`):**
  - **Clean Mode (`Rhythm Clip OFF`, `Lead OFF`):** Sparkling, punchy British clean that turns thick and dynamic when `Input Gain` pushes past 50%.
  - **Rhythm Clip (`Pull Gain Knob`):** Inserts asymmetric clipping diodes into the Clean channel, transforming it into an organic, snappy vintage crunch with zero harshness (`John Frusciante / Hendrix` gritty rhythm).
  - **Lead Channel (`Lead Mode ON`):** Engages the full diode-and-tube gain cascade governed by `Lead Master`, delivering creamy, vocal midrange sustain (`Slash Appetite / Use Your Illusion` and `Joe Bonamassa` thick lead singing quality) that naturally lacks shrill JCM800 upper-treble bite.
- **Unusual Tone Stack (`Treble` / `Middle` / `Bass` Interaction):** The Jubilee's EQ pots operate across a darker, thicker voicing range than a JCM800. Running `Presence` and `Treble` **higher than usual (60–75%)** while keeping `Bass` slightly conservative (45–60%) avoids wooliness with mahogany Les Paul neck humbuckers.
- **50W Triode vs. 100W Pentode Output Switch:** Switching down to `Pentode 50W` or `Half-Power` modeling softens negative-feedback stiffness slightly and lets the EL34 power tubes compress around $45\%$ `Output Master`.

---

## Recommended Ultrarig Signal Chain

```
[Les Paul Neck/Bridge Humbucker (Alnico II Pro) OR Strat Single-Coil]
   │
   ▼
[Pre-Amp Color / Dynamic Shaping] ──► Optional Crybaby Wah OR Boss SD-1 / Klon Clean Push
   │                                   (SD-1 Level 80%, Drive 15–25% for solo vocal bite)
   ▼
[Marshall 2555 Silver Jubilee Model] ──► Input Gain (55–72%) + Rhythm Clip OR Lead Mode
   │                                      Treble 62–72% | Mid 58–68% | Bass 48–58% | Pres 60–70%
   ▼
[EL34 100W / 50W Power Stage] ──► Output Master @ 50–65% for singing phase-inverter compression
   │
   ▼
[Marshall 1960A / 2555AV 4x12 Cab IR] ──► Celestion Vintage 30 (SM57 Cap Edge) + G12T-75 / R121
   │
   ▼
[Post-Cab Polishing EQ] ──► HPF 80 Hz (18 dB/oct) + Subtle +1.5 dB @ 2.2 kHz (if Les Paul dark)
   │
   ▼
[Loop Time Effects] ──► Tape Slap / 400 ms BBD Delay (Leads) + Warm Plate Reverb (1.4 s)
```

### Speaker Choice: Vintage 30 vs. G12T-75 on the Jubilee
Because the Silver Jubilee is naturally **darker and thicker in the lower mids** than a JCM800, pairing it with **Celestion Vintage 30s (`1960AV` / `2555BV`)** gives immediate $2.2\text{ kHz}$ midrange focus and vocal cut (classic *Slash* tone). If using **G12T-75s**, keep `Middle` cranked around **68–75%** to prevent the scooped 75s from thinning out lead notes.

---

## Parameter Specifications

| Stage / Parameter | Clean / Frusciante Grit | Rhythm Clip Crunch | Lead Channel (Slash/Bonamassa) | Technical Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Pre-OD Boost** | OFF (or Compressor) | Optional Klon (`Drive 15%`) | `Boss SD-1` (`Drive 15%, Level 80%`) | Sharpens pick transient and pushes diode cascade into harmonic bloom |
| **Input Gain** | $38\% - 52\%$ | $58\% - 68\%$ (Pull `Rhythm Clip`) | $62\% - 74\%$ | Sets saturation across both clean/clipping diode paths |
| **Lead Master** | — | — | $60\% - 75\%$ | Balances Lead channel level & inter-stage drive |
| **Output Master** | $55\% - 68\%$ | $52\% - 65\%$ | $48\% - 60\%$ | Drives EL34 transformer compression without muddy sag |
| **Bass** | $52\%$ | $48\% - 56\%$ | $44\% - 54\%$ | Prevents neck-pickup Les Paul solos from getting wooly |
| **Mid** | $58\%$ | $62\% - 70\%$ | $64\% - 74\%$ | Signature thick Jubilee midrange throatiness |
| **Treble** | $64\%$ | $62\% - 70\%$ | $58\% - 68\%$ | Higher than JCM800 to keep upper strings sparkling |
| **Presence** | $60\%$ | $62\% - 72\%$ | $58\% - 66\%$ | Opens top-end air in the negative-feedback loop |
| **Cab IR Blend** | `1960AX` Greenback (`U47`) | `2555AV` V30 + G12T-75 (`SM57`) | `1960AV` V30 (`SM57 + R121`) | Balances dark amp voice with assertive midrange speaker cut |
| **Post-Cab HPF / LPF** | $75\text{ Hz} / 9.5\text{ kHz}$ | $80\text{ Hz} / 8.2\text{ kHz}$ | $82\text{ Hz} / 7.8\text{ kHz}$ | Fits cleanly alongside bass guitar without dulling pick harmonics |

---

## Curated Ultrarig Scenes

### 1. Sweet Child / Use Your Illusion Neck-Pickup Lead (Les Paul)
- **Target Use:** Thick, flute-like neck-humbucker singing leads and expressive bends (`Les Paul Alnico II`).
- **Chain:** `Boss SD-1 Clean Push (Drive 15%, Level 80%)` → `2555 Lead Channel (Input Gain 68%, Lead Master 70%, Bass 46%, Mid 70%, Treble 64%, Pres 64%)` → `Marshall 1960AV V30 IR (SM57 + R121)` → `Stereo Tape Delay (395 ms, Fdbk 30%, Mix 22%)` → `Short Plate (1.3 s)`.
- **Character:** Creamy, vocal midrange singing sustain that never turns ice-picky even past the 15th fret.

### 2. Californication / Stadium Arcadium Single-Coil Rhythm (`Rhythm Clip`)
- **Target Use:** Stratocaster gritty cleans, percussive funk-rock chords, and expressive single-coil leads.
- **Chain:** `Dyna-Comp Style Squeeze (Soft)` → `2555 Clean + Rhythm Clip ON (Input Gain 60%, Bass 56%, Mid 64%, Treble 66%, Pres 62%)` → `1960A G12T-75 + V30 Blend IR` → `CE-1 Style Analog Chorus (0.4 Hz, 24% Mix)` → `Spring/Room Reverb (1.2 s)`.
- **Character:** Elastic, harmonic-rich edge-of-breakup crunch that cleans up instantly on soft strumming.

### 3. Blues-Rock Bonamassa Thick Power Trio
- **Target Use:** Big, warm stadium blues solos and dynamic volume-knob control (`335 / Les Paul`).
- **Chain:** `2555 Lead Mode (Input Gain 62%, Output Master 62%, Bass 52%, Mid 72%, Treble 60%, Pres 60%)` → `EV12L + V30 Hybrid 4x12 IR` → `BBD Analog Delay (410 ms, Mix 20%)` → `Studio Hall (1.8 s)`.
- **Character:** Massive, authoritative low-mid punch with smooth violin-like overdrive bloom.

### 4. Modern 90s Alt-Rock & Post-Grunge Wall
- **Target Use:** Drop-D wide power-chord anthems and thick fuzz-tinged rock choruses.
- **Chain:** `Rhythm Clip ON + Klon Push` → `2555 Lead (Input Gain 72%, Bass 54%, Mid 58%, Treble 68%, Pres 68%)` → `4x12 V30 + Greenback Dual IR` → `Micro-Pitch (±6 cents)` → `Tight Room (0.9 s)`.
- **Character:** Dense diode-saturated wall of guitar sound with distinct chord voicings.

---

## Hardware Controller & Preset Mapping

### M-VAVE Tank-G / Tank-B (British Diode Crunch Rig)
- **Slot A (Overdrive/Boost):** Engage a warm **SD-1 / Tubescreamer** boost (`DRIVE 15%`, `TONE 60%`, `VOL 80%`) ahead of the amp for singing Lead channel solos.
- **Slot B (Amp):** Select **UK 80s / Jubilee / JCM800** model, push `MID` high (`68–74%`) and `TREB` slightly higher (`64–70%`) than usual to match the Jubilee's dark warmth.
- **Slot E (Cab IR):** Pair with a **V30 4x12 (`1960AV`)** IR (`HPF 80 Hz`, `LPF 8.0 kHz`) so midrange cut stays focused without dark mud.
- **Slot F (Delay/Reverb):** Short Warm Plate (`MIX 18%`) for rhythms, toggling `390 ms` Tape Delay (`MIX 22%`) for leads.

### M-VAVE Black Box (Live & Direct Studio Rig)
- **NOISE GATE:** Keep low (`25–35`) so dynamic guitar volume-knob cleanups and subtle finger-vibrato tails remain responsive.
- **AMP / CAB:** Match British Hot-Rod EL34 model with `Marshall_1960AV_V30_SM57_R121.wav` (`LEVEL 85%`) and boost `PRESENCE/TREB` gently if using dark mahogany guitars.
