# Guitar Input Impedance, Active Buffers & Fuzz-Face Loading Guide

This guide documents Ultrarig input-impedance simulation (`22 kΩ` vintage Fuzz loading vs. `1 MΩ` Hi-Z standard vs. `10 MΩ` acoustic piezo), cable-capacitance treble roll-off, active buffer placement rules, and hardware interface configurations for **passive magnetic pickups**, **Germanium/Silicon Fuzz Faces**, **vintage Wah inductors**, and **piezo acoustic transducers**.

---

## Electrical Physics: Why Input Impedance Transforms Tone

A passive electric guitar pickup is an inductive RLC circuit (`~2–10 Henry` coil + `250k/500k` volume/tone pots + shielded cable capacitance). The **input impedance ($Z_{\text{in}}$)** of whatever stage touches the guitar first directly reshapes resonant frequency and pickup cleanup:

- **Standard Amp / Audio Interface `1 MΩ` Hi-Z Input:** Presents almost zero electrical load to passive pickups, allowing the natural `2.5 kHz - 4.5 kHz` resonant peak to ring brightly and dynamically.
- **Line-In / Mic-Pre `10 kΩ–50 kΩ` Mismatch ("Tone Suck"):** Plugging a passive guitar into a low-impedance line input (`10 kΩ`) loads down the pickup coil severely, cutting up to `-8 dB` above $2.2\text{ kHz}$ and stripping sparkle and touch sensitivity.
- **Vintage Fuzz Face / Tone Bender Loading (`~10 kΩ–47 kΩ` Intentional Load):** Classic 2-transistor Fuzz Face circuits sit directly across the guitar's volume pot with low input impedance. That low impedance **pulls down the guitar's treble peak**, thickens low mids, and enables the legendary **"roll guitar volume from 10 down to 7 for glassy Hendrix chime"** cleanup trick!
  - **The Buffered Interface Trap:** Because your USB audio interface or wireless receiver already buffers the guitar at **`1 MΩ` Hi-Z**, plugging a real Fuzz Face *after* a buffer—or running a digital Fuzz Face block inside DSP *without* input-impedance modeling—causes shrill, harsh, glassy fizz that refuses to clean up on guitar volume roll-off!
- **Acoustic Passive Piezo (`5 MΩ–10 MΩ` Ultra-Hi-Z Needed):** Piezoelectric crystals act like tiny high-capacitance sources. Into `1 MΩ` or lower (`470 kΩ`), passive piezos lose bass exponentially below $160\text{ Hz}$ and sound thin and quacky; into a `10 MΩ` piezo buffer/DI, low-end fundamentals return cleanly.

---

## Recommended Ultrarig Impedance & Pre-Conditioning Chain

```
[Physical Instrument -> Audio Interface Hi-Z (1 MΩ) or Piezo Preamp (10 MΩ)]
   │
   ▼
[Ultrarig Input Impedance & Cable-Cap Emulator (FIRST BLOCK!)]
   ├─► Mode A (Modern / Metal / Clean): 1 MΩ Hi-Z + Short 10 ft Cable (Zero Treble Loss)
   ├─► Mode B (Vintage Strat / Long Cable): 230 kΩ–470 kΩ + 25 ft Coiled Cable Cap (650 pF)
   └─► Mode C (Fuzz Face / Vintage Wah): 22 kΩ–47 kΩ Dynamic Load ──► [Germanium Fuzz / Crybaby]
   │
   ▼
[Optional Volume-Knob Cleanup Curves] ──► Guitar Vol 10 (Roaring Fuzz) -> Vol 7 (Glass Crunch)
   │
   ▼
[Amp Model + Cab IR + Post-Effects]
```

### Variable-Z Hardware vs. Software Emulation Rule
If your USB interface has a fixed `1 MΩ` Hi-Z jack, place Ultrarig's **Variable Input Impedance / Passive Load Filter (`22 kΩ – 1 MΩ`) + Cable Capacitance Shaper (`250 pF – 1,000 pF`)** as the **very first block** ahead of Fuzz Face, Rangemaster Treble Booster, and Crybaby Wah models. Conversely, if running a real analog **Germanium Fuzz Face** pedal externally, plug the guitar **straight into the Fuzz Face first** (with *zero* active tuner/buffer ahead of it), then into the audio interface!

---

## Parameter Specifications

| Input Scenario | Target $Z_{\text{in}}$ | Cable Capacitance Sim | Acoustic / Electrical Result |
| :--- | :--- | :--- | :--- |
| **Modern High-Gain / Active Pickups** | `1 MΩ` (or `100 kΩ` Active EMG) | Low (`150 pF` / `6 ft` cable) | Maximum pick snap, tightest low-B clarity (`Drop A/C`) |
| **Germanium Fuzz Face / Tone Bender** | **`22 kΩ - 47 kΩ`** | Moderate (`350 pF`) | Unlocks thick woody fuzz and clean guitar volume-knob chime at `7/10` |
| **Crybaby / Vox Vintage Wah Inductor** | **`47 kΩ - 68 kΩ`** (Loaded) | `400 pF` | Tames shrill $3.5\text{ kHz}$ wah ice-pick when paired with Fuzz Face |
| **Hendrix Coiled-Cable Strat Warmth** | `470 kΩ` | High (`650–900 pF` / `25 ft` coil) | Shifts Strat bridge resonant peak down (~`2.2 kHz`) for sweet vocal bite |
| **Passive Acoustic Piezo Direct** | **`5 MΩ - 10 MΩ`** External Preamp | Short (`<150 pF`) | Prevents sub-160 Hz bass loss and eliminates brittle transducer quack |
| **Line-Level Synth / Active Preamp** | `20 kΩ - 50 kΩ` Line Input | Bypass (`0 pF`) | Avoids clipping sensitive Hi-Z instrument preamps with hot `+4 dBu` signals |

---

## Curated Ultrarig Scenes

### 1. Volume-Knob Cleanup Germanium Fuzz Face (`22 kΩ` Load)
- **Target Use:** Classic Jimi Hendrix / Eric Johnson dynamic fuzz-to-clean transitions strictly from guitar knobs.
- **Chain:** `Input Z Emulator (22 kΩ + 350 pF)` → `Germanium Fuzz Face (Bias Warm, Fuzz 85%)` → `Optional Pre-Plexi Bright Cap Clean` → `Marshall JTM45 / Plexi (Gain 42%)` → `4x12 Greenback IR`.
- **Character:** Thick, roaring wool at Guitar Volume `10`, transforming magically into sparkling, bell-like clean at Volume `6.5–7.5`!

### 2. Coiled-Cable 1969 Strat & Wah Smoothness (`470 kΩ + 750 pF`)
- **Target Use:** Taming bright Telecaster or Stratocaster bridge pickups without losing vintage character (`EQ` stays natural).
- **Chain:** `Cable Capacitance Sim (750 pF Coiled Cable)` → `Vox Clyde McCoy Wah` → `Fender Blackface Twin / Plexi` → `2x12 Alnico / Greenback IR` → `Spring Reverb`.
- **Character:** Rounds spiky `4.2 kHz` ice-pick frequencies naturally into fat, vocal `2.2 kHz` upper-midrange chime.

### 3. Active Pickup / Modern 8-String Zero-Loss Buffer (`1 MΩ` Pure)
- **Target Use:** EMG / Fishman Fluence active pickups or passive Bare Knuckle humbuckers needing extreme clarity.
- **Chain:** `Direct 1 MΩ Hi-Z (Cable Cap 100 pF Bypass)` → `Fast Sidechain Gate` → `Precision Boost` → `Engl Savage / 5150 III` → `V30 4x12 IR`.
- **Character:** Zero upper-harmonic roll-off, preserving every millisecond of crisp djent attack.

### 4. Passive Piezo Acoustic External-Preamp Conditioning (`10 MΩ` Equivalent)
- **Target Use:** Acoustic guitars, violins, or mandolins with *passive* piezos plugged into standard `1 MΩ` interfaces when no `10 MΩ` DI box is on hand.
- **Chain:** `Low-End Impedance Compensation Shelf (+4.5 dB @ 85 Hz, +2 dB @ 140 Hz)` → `1.2 kHz Quack Dip (-3.5 dB)` → `Neumann KM184 + U47 Body IR (80% Wet)`.
- **Character:** Recovers the lost sub-160 Hz bass weight caused by `1 MΩ` piezo loading, restoring rich wooden fullness.

---

## Hardware Controller & Preset Mapping

### M-VAVE Tank-G / Tank-B & Black Box (Input Buffer Rules)
Compact multi-effects units (`Tank-G`, `Tank-B`, `Black Box`) feature **active buffered `Hi-Z` inputs (`~500 kΩ–1 MΩ`)**:
- **Using Real External Fuzz Face:** Always place your analog Germanium Fuzz Face or Vintage Tone Bender **before** the Tank-G / Black Box input (`Guitar -> Fuzz -> Tank-G`), never inside an effects loop or after a buffered tuner!
- **Using Tank-G / Black Box Internal Fuzz:** Roll your guitar's `Tone` control down slightly (`7.5–8.5/10`) or add a gentle `LPF 4.8–5.5 kHz` pre-fuzz in Ultrarig to recreate the warm `22 kΩ` pickup loading of a real unbuffered Fuzz Face circuit.
- **Passive Piezos into Black Box:** If plugging an un-preamped passive piezo straight into Black Box's `1 MΩ` jack, boost `BASS` by `+3 to +4 dB` (or use an external `10 MΩ` acoustic preamp pedal) to restore natural low-string body.
