# Diezel Herbert 180W (Clean / Crunch / Lead + Mid-Cut Matrix) Routing Guide

This guide covers Ultrarig signal-chain routing, programmable `Mid-Cut` contour balancing, 180W KT77/EL34/6L6 power-stage headroom (`Deep` & `Presence`), and hardware preset mappings modeled after the **Diezel Herbert MkII / MkIII 180W** 3-channel amplifier.

---

## Amplifier Topology & Mid-Cut Architecture

While the Diezel VH4 emphasizes surgical 4-channel separation and dry mid-forward tightness, the **Herbert** runs a massive six-power-tube (`180W`) output transformer paired with a signature post-preamp **Mid-Cut** filter network:

- **Channel 1 (High-Headroom Crystal Clean):** Ultra-wide clean dynamic ceiling (`180W` bass stiffness) that refuses to sag even with baritone chords or active EMG pickups. Takes stereo chorus and compression effortlessly.
- **Channel 2 (`+/-` Switchable Crunch & Tight Rhythm):** Features a `(-)` vintage British crunch mode and a `(+)` aggressive hot-rodded modern mode. Unlike mushier high-gain amps, Channel 2+ tracks 7- and 8-string drop tunings (`Drop F#`, `Drop A`, `Drop C`) with piano-like low-end clarity even **without** an external Tube Screamer.
- **Channel 3 (Singing Saturated Lead):** Adds rich compression and thick upper-mid harmonic density for fluid soloing and octave melodies without sacrificing low-string tightness.
- **Programmable Mid-Cut (`Intensity` + `Level`):** Rather than an ordinary mid-scoop knob in the tone stack, Herbert's `Mid-Cut` sits **after** the preamp channels and applies a wide musical notch centered around **$400\text{ Hz} - 750\text{ Hz}$** while subtly compensating overall output `Level`.
  - **Mid-Cut OFF:** Thick, punchy, mix-cutting midrange (`Channel 2+` / `Channel 3` solos).
  - **Mid-Cut ON (Intensity 35–55%):** Carves out boxy $500\text{ Hz}$ woodiness, transforming `Channel 2+` into a ferocious modern chug machine while retaining $1.6\text{ kHz}$ pick snap.
- **Deep & Presence (Negative Feedback):** `Deep` injects authoritative sub-punch ($70\text{ Hz} - 95\text{ Hz}$) straight into the speaker resonance without muddying preamp gain; `Presence` shapes upper harmonic bite ($3.5\text{ kHz} - 7.0\text{ kHz}$).

---

## Recommended Ultrarig Signal Chain

```
[7/8-String Active (EMG/Fishman) or High-Output Passive Humbucker]
   │
   ▼
[Fast Sidechain Noise Gate] ──► Keyed from Dry DI, Threshold -46 dB, Hold 15 ms, Rel 35 ms
   │
   ▼
[Optional Pre-Tightener (Drop F# / Baritone Only)] ──► 90 Hz Pre-HPF or Precision OD (Drive 0%)
   │
   ▼
[Diezel Herbert Preamp Model] ──► Ch1 (Clean) / Ch2 (-/+) / Ch3 (Lead)
   │
   ▼
[Programmable Mid-Cut Stage] ──► Parametric Bell (-4 to -7 dB @ 520 Hz, Q 0.85) + Level Make-Up
   │
   ▼
[180W KT77 / 6L6 Power Stage] ──► Deep 52–62%, Presence 54–62% (Zero Power-Tube Sag)
   │
   ▼
[Diezel 4x12 Front-Loaded G12K-100 / V30 Cab IR] ──► SM57 Cap + MD421 / R121 Warm Blend
   │
   ▼
[Post-Cab Surgical EQ] ──► HPF 78 Hz (18 dB/oct) + LPF 7.8 kHz
```

### Mid-Cut vs. Channel Mid EQ Rule
Do **not** scoop the channel `Middle` knob down to 0 and also crank `Mid-Cut Intensity` to 100% — doing both hollows out the guitar completely in a live band mix. Keep channel `Mid` healthy (**50–65%**) to feed harmonic richness into the clipping stages, and let a moderate **Mid-Cut (`35–50%`)** sculpt the post-preamp curve cleanly.

---

## Parameter Specifications

| Stage / Parameter | Ch 1 (Clean) | Ch 2+ (Modern Rhythm) | Ch 3 (Lead) | Technical Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Input Gate Thresh** | Bypass / $-72\text{ dB}$ | $-46\text{ dB}$ to $-40\text{ dB}$ | $-44\text{ dB}$ | Silences extended-range noise between djent/deathcore staccatos |
| **Preamp Gain** | $20\% - 30\%$ | $52\% - 64\%$ | $58\% - 70\%$ | Preserves note-to-note clarity under extreme saturation |
| **Bass** | $54\%$ | $48\% - 56\%$ | $44\% - 50\%$ | Sets pre-clipping low-end weight (keep moderate for 8-strings) |
| **Mid** | $52\%$ | $56\% - 64\%$ | $62\% - 70\%$ | Keeps harmonic thickness intact ahead of the `Mid-Cut` filter |
| **Treble** | $58\%$ | $54\% - 62\%$ | $50\% - 56\%$ | Balances string snap against `Presence` |
| **Mid-Cut Intensity** | OFF (or $25\%$ glossy) | $38\% - 55\%$ ($520\text{ Hz}$ dip) | **OFF** (for solo cut!) | Carves aggressive rhythm scoop on `Ch 2+`, bypassed on `Ch 3` leads |
| **Deep / Presence** | Deep $45\%$ / Pres $52\%$ | Deep $58\%$ / Pres $58\%$ | Deep $50\%$ / Pres $52\%$ | Controls $4\times12$ front-loaded sub slam and upper-harmonic air |
| **Cab IR Blend** | Diezel $4\times12$ Clean / G12K | Front-Loaded V30 + G12K-100 | Warm V30 + R121 Ribbon | Matches Herbert's stiff low-end punch without fizzy highs |
| **Post-Cab HPF / LPF** | $70\text{ Hz} / 10\text{ kHz}$ | $78\text{ Hz} / 7.8\text{ kHz}$ | $85\text{ Hz} / 7.4\text{ kHz}$ | Integrates low-tuned guitars seamlessly with kick drum and bass |

---

## Curated Ultrarig Scenes

### 1. Ch2+ Mid-Cut Modern Drop-A Djent & Metal Rhythm
- **Target Use:** 7/8-string syncopated palm mutes, modern progressive metal, and tight downtuned chugs.
- **Chain:** `Sidechain Gate (-44 dB)` → `Ch2 (+) Mode (Gain 56%, Bass 50%, Mid 60%, Treb 58%)` → `Mid-Cut ON (Intensity 48%, Make-Up +2.5 dB)` → `Deep 58%, Pres 58%` → `Diezel 4x12 Front-Loaded V30/G12K-100 IR` → `HPF 78 Hz / LPF 7.8 kHz`.
- **Character:** Surgical, chest-thumping percussive snap with sculpted $520\text{ Hz}$ clarity and zero flub.

### 2. Ch3 Singing Modern Lead (Mid-Cut Bypassed)
- **Target Use:** Sweeping arpeggios, melodic solos, and expressive vibrato sustain that cut over heavy walls of rhythm guitars.
- **Chain:** `Gate (-45 dB)` → `Ch3 Lead (Gain 64%, Mid 66%, Treb 54%)` → `Mid-Cut OFF` → `V30 + R121 Ribbon IR` → `Micro-Pitch Detune (±6 cents)` → `Stereo Tape Delay (385 ms, Mix 24%)` → `Plate Reverb (1.6 s)`.
- **Character:** Disengaging `Mid-Cut` instantly leaps the guitar forward in the $500\text{ Hz}-1.5\text{ kHz}$ vocal band.

### 3. Ch2 (-) Hot-Rodded Hard Rock Crunch
- **Target Use:** Standard/Drop-D rock anthems, chunky power chords, and dynamic pick-attack riffs.
- **Chain:** `Ch2 (-) Mode (Gain 52%, Bass 52%, Mid 62%, Treb 56%)` → `Mid-Cut ON (Light 25%)` → `4x12 Greenback/V30 Hybrid IR` → `Tight Room Ambience (1.0 s)`.
- **Character:** Organic, woody European crunch with deep KT77 low-end authority.

### 4. Ch1 180W Glassy Ambient Clean
- **Target Use:** Ultra-clean baritone chord arpeggios and shimmering spatial breakdowns.
- **Chain:** `Ch1 Clean (Gain 24%, Mid-Cut 25%, Deep 46%, Pres 55%)` → `4x12 Clean IR` → `Analog Stereo Chorus (0.4 Hz, 28%)` → `Dual Ping-Pong Delay (360/540 ms)` → `Lush Hall (3.4 s)`.
- **Character:** Unshakeable clean headroom even under heavy low-B/low-F# chords.

---

## Hardware Controller & Preset Mapping

### M-VAVE Tank-G / Tank-B (Modern 3-Channel Metal Rig)
- **Preset 1 (Ch1 Clean):** Clean Hi-Headroom amp (`GAIN 22%`) + `CHORUS` (`DEPTH 25%`) + `HALL REV` (`MIX 32%`).
- **Preset 2 (Ch2+ Mid-Cut Rhythm):** `GATE` fast (`58%`) → `AMP` Modern High-Gain (`GAIN 56%`, `BASS 52%`, `MID 45%` to mimic light Mid-Cut, `TREB 60%`) → `IR` `Diezel_V30_G12K.wav` (`HPF 78 Hz`, `LPF 7.8 kHz`).
- **Preset 3 (Ch3 Solo Lead):** `AMP` High-Gain (`GAIN 66%`, `MID 68%` for vocal jump, `TREB 54%`) → `IR` V30 Warm Ribbon → `DLY` Stereo `385 ms` (`MIX 25%`) + `REV` Plate (`MIX 20%`).

### M-VAVE Black Box (Extended-Range Direct & Studio Setup)
- **EQ / Mid-Cut Emulation:** Insert a tight post-amp parametric notch (`-5 dB @ 520 Hz`, `Q 0.9`) inside Ultrarig on `Ch2+` scenes while keeping the Black Box's amp `MID` knob at `60–65%`, then toggle the `Mid-Cut` block OFF via MIDI/hotkey for `Ch3` solos.
- **CAB / IR Slot:** Load `Diezel_4x12_FrontLoaded_G12K.wav` (`LEVEL 85%`, `HPF 78 Hz`, `LPF 7.8 kHz`).
