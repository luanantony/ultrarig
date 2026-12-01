# Multi-Head Tape & Drum Echo Guide: Binson Echorec & Roland RE-201 Space Echo

This guide details multi-head playback timing matrices, magnetic drum inertia vs. loose tape-loop **Wow & Flutter**, progressive oxide high-frequency damping, and preset configuration for the **Binson Echorec 2** and **Roland RE-201 Space Echo** within UltraRig for M-VAVE hardware (Tank-G v1/v2, Tank-B, and Black Box).

---

## 1. Electromechanical Architecture of Classic Multi-Head Echoes

Long before single-tap digital delays, studio engineers created lush spatial textures and syncopated polyrhythms using multi-head magnetic recording machines. While both machines feature multiple playback heads arranged sequentially past a record head, their physical storage media produce radically different tonal characters:

```
--- BINSON ECHOREC 2 (Spinning Steel Magnetic Drum + Tube Preamp) ---
In ──► [ ECC83 Tube Preamp ] ──► [ Record Head ] ──► [ Rotating Magnetic Flywheel Drum ]
                                                          ├── Head 1 (1/4x): 75 ms  ──┐
                                                          ├── Head 2 (2/4x): 150 ms ──┼──► [ Stereo Pan & Tube Feedback ]
                                                          ├── Head 3 (3/4x): 225 ms ──┤
                                                          └── Head 4 (4/4x): 300 ms ──┘

--- ROLAND RE-201 SPACE ECHO (1/4" Free-Running Tape Loop + Spring Tank) ---
In ──► [ Analog Input Preamp Saturation ] ──► [ Continuous Tape Loop Chamber (3 Heads) ]
                                                  ├── Tape Modes 1-4 (Dry Multi-Head Tape Repeats)
                                                  ├── Hybrid Modes 5-11 (Heads + Built-In 3-Spring Tank)
                                                  └── Mode 12 (Spring Reverb Tank Only)
```

### 1.1 Binson Echorec: Magnetic Flywheel Clarity

1. **Zero Tape Creasing or Slip:** Instead of pulling fragile plastic tape over capstans, the Binson Echorec records onto a heavy spinning brass/steel drum wrapped in magnetic wire. Its high rotational inertia minimizes erratic flutter, delivering crisp, glassy, bell-like transient punch.
2. **4-Head Polyrhythmic Cascading:** Engaging staggered playback heads simultaneously (for example **Heads 1 + 3 + 4** or **Heads 2 + 4**) creates galloping, syncopated multi-tap cascades—immortalized by **David Gilmour** on Pink Floyd's *Time*, *One of These Days*, and *Echoes*.
3. **ECC83 Tube Character:** Warm vacuum-tube input gain saturates pick attacks organically before hitting the magnetic drum.

### 1.2 Roland RE-201 Space Echo: Tape Flutter & Dub Oscillation

1. **Free-Loop Tape Motion:** The RE-201 feeds $1/4\text{"}$ tape loosely into a glass-covered jumble chamber, introducing organic **Wow & Flutter** motor drift and progressive high-frequency oxide dulling on every feedback pass.
2. **12-Way Selector & Coupled Spring Reverb:** Modes `5` through `11` simultaneously route the input and tape head repeats into an integrated **internal spring reverb tank**, forming the foundational architecture of Jamaican Dub (King Tubby, Lee "Scratch" Perry) and modern indie/post-rock (Radiohead, Jon Brion).
3. **Runaway Self-Oscillation:** Pushing **Intensity** past $90\%$ causes the tape saturation limiter to self-oscillate into blooming, pitch-bendable sci-fi sonic waves when sweeping **Repeat Rate**.

---

## 2. DSP Signal Chain & Processing Topology

```
Instrument In ───────────────────────► [ Dry Direct Level ] ───────────────────────────────────┐
      │                                                                                        │
      ▼                                                                                        │
[ Input Preamp Stage: ECC83 Tube (Echorec) OR Discrete Transistor Saturation (RE-201) ]        │
      │                                                                                        │
      ▼                                                                                        │
[ Multi-Head Ring Buffer (Head 1 | Head 2 | Head 3 | Head 4) ] ◄── [ Motor Speed + Wow/Flutter ]
      │                                                                                        │
      ├──► [ Head Selector & Stereo Panning Matrix (Mono Sum OR Stereo Ping-Pong Heads) ]      │
      │                                                                                        │
      ▼                                                                                        │
[ Oxide Compression + Progressive Low-Pass/High-Pass Tone Shaping ]                            │
      │                                                                                        │
      ├──► [ Intensity Feedback Loop (Up to 110% Controlled Runaway Self-Oscillation) ]         │
      │                                                                                        │
      ▼                                                                                        │
[ Optional Built-In RE-201 Spring Reverb Tank ] ──► [ Wet Level ] ─────────────────────────────┴──► Out
```

---

## 3. Parameter Specifications

| Parameter | Range | Default | Unit | Description |
| :--- | :--- | :--- | :--- | :--- |
| `MACHINE_MODEL`| `ECHOREC_DRUM` / `SPACE_ECHO_201` | `SPACE_ECHO_201`| mode | Magnetic flywheel drum (`ECHOREC`) vs. loose tape loop (`RE-201`). |
| `MODE_SELECTOR`| `1` to `12` | `7` | mode | Authentic RE-201 12-position Head + Spring matrix (or Echorec Swell/Rep). |
| `HEAD_MASK` | `H1` / `H2` / `H3` / `H4` | `H2+H3` | bits | Individual playback head enable toggles for custom syncopations. |
| `REPEAT_RATE` | `60` - `1200` | `420` | ms | Master drum/motor capstan speed scaling all active heads proportionally. |
| `INTENSITY` | `0` - `110` | `52` | % | Feedback regeneration (`> 92%` enters warm self-oscillation). |
| `PREAMP_SAT` | `0` - `100` | `40` | % | Input saturation drive hitting magnetic medium. |
| `WOW_FLUTTER` | `0` - `100` | `35` | % | Tape motor speed drift (keep `< 15%` for tight Binson drum feel). |
| `TAPE_BASS_EQ` | `-6` to `+6` | `0.0` | dB | Low-end response on wet repeats (RE-201 tone section). |
| `TAPE_TREBLE_EQ`| `-6` to `+6` | `-1.5` | dB | High-frequency warmth damping on wet tape echoes. |
| `SPRING_MIX` | `0` - `100` | `25` | % | Coupled internal mechanical spring tank level (Space Echo Modes 5-11). |
| `HEAD_STEREO` | `MONO` / `PAN_SPREAD` | `PAN_SPREAD`| mode | Pans Head 1/3 Left and Head 2/4 Right for huge multi-tap stereo width. |

---

## 4. Factory Scene Presets

### Scene A: Pink Floyd Gilmour Echorec Swirl (Heads 2 + 4 Drum)
- **Concept:** Massive, hypnotic, bell-clear rhythmic cascade heard on *Time* and *Echoes*—crisp drum transients with tube warmth and zero muddy flutter.
- **Settings:** `MACHINE_MODEL = ECHOREC_DRUM`, `HEAD_MASK = H2 + H4`, `REPEAT_RATE = 440 ms`, `INTENSITY = 58%`, `WOW_FLUTTER = 10%`.
- **Space & Mix:** `SPRING_MIX = 0%`, `HEAD_STEREO = PAN_SPREAD`, `MIX_WET_DRY = 42%`.

### Scene B: Space Echo RE-201 Dub & Spring (Mode 7 Classic)
- **Concept:** Rich, warm, splashing 1970s Space Echo atmosphere combining Heads 2 and 3 with the built-in mechanical spring tank and tape flutter.
- **Settings:** `MACHINE_MODEL = SPACE_ECHO_201`, `MODE_SELECTOR = 7` (`H2 + H3 + Spring`), `REPEAT_RATE = 380 ms`, `INTENSITY = 62%`, `WOW_FLUTTER = 45%`.
- **EQ & Spring:** `TAPE_TREBLE_EQ = -2.5 dB`, `SPRING_MIX = 35%`, `MIX_WET_DRY = 45%`.

### Scene C: Triplet Syncopated Multi-Head Groove (`H1 + H3 + H4` Ping-Pong)
- **Concept:** Kinetic, rhythmic stereo galloping pattern transforming simple clean arpeggios into dense polyrhythmic landscapes.
- **Settings:** `MACHINE_MODEL = ECHOREC_DRUM`, `HEAD_MASK = H1 + H3 + H4`, `HEAD_STEREO = PAN_SPREAD`, `INTENSITY = 48%`.
- **Mix:** `MIX_WET_DRY = 40%`.

### Scene D: Self-Oscillating Sci-Fi Tape Melt (Expression Pitch Runaway)
- **Concept:** Controlled magnetic saturation chaos for atmospheric song endings, noise bridges, and Radiohead-style tape warp!
- **Settings:** `MACHINE_MODEL = SPACE_ECHO_201`, `INTENSITY = 96%` (self-oscillation boundary), `PREAMP_SAT = 75%`, `TAPE_TREBLE_EQ = -3.0 dB`.
- **Performance:** Sweep `REPEAT_RATE` via Expression Pedal to bend oscillating delay clouds rapidly up and down in pitch!

---

## 5. Hardware Setup & Mapping

### Tank-G (v1 / v2) Control Assignments
- **Footswitch A:** Scene A (Gilmour Echorec Swirl) / Scene B (RE-201 Dub Mode 7).
- **Footswitch B (Hold / Momentary):** Pushes `INTENSITY` temporarily to `100%` for dramatic self-oscillating echo swells while held!
- **Footswitch C:** Tap Tempo / Scene C (Syncopated Groove).
- **Knob 1 (DELAY):** Capstan Speed (`REPEAT_RATE`).
- **Knob 2 (FEEDBACK):** Regeneration Intensity (`INTENSITY`).
- **Knob 3 (REVERB / SPRING):** Coupled Spring Tank Mix (`SPRING_MIX`).

### Tank-B Control Assignments
- Dub, reggae, and post-punk bassists can deploy Scene B with a built-in wet `160 Hz` high-pass filter so deep sub-bass grooves stay rock-solid while crisp tape echoes and spring splashes bounce above in stereo!

### Black Box Desktop Configuration
- **Expression Pedal 1:** Real-time capstan **Repeat Rate** motor pitch-bender (allowing physical tape pitch drops and speed-ups on the fly!).
- **MIDI Clock Sync:** Locks multi-head rhythmic ratios tightly to live tempo grids when `MIDI_SYNC` is enabled.
