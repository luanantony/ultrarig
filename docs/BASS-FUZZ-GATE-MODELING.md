# Bass Fuzz & Modular Gate Modeling Guide (Big Muff & Woolly Mammoth)

This guide details the 4-transistor **Green Russian Big Muff** cascade, **starved-bias PWM gating** (ZVEX Woolly Mammoth style), phase-coherent parallel low-end retention, and preset configuration for **Bass Fuzz & Modular Gating** within UltraRig for M-VAVE hardware (Tank-B, Tank-G v1/v2, and Black Box).

---

## 1. Circuit Architecture of Bass Fuzz Topologies

Standard guitar fuzz pedals fail on electric bass for two primary reasons: tiny input coupling capacitors strip away sub-$100\text{ Hz}$ fundamentals, and passive mid-scooped tone stacks bury the bass beneath live guitars and snare drums. UltraRig remedies both via two distinct classic fuzz architectures paired with a **phase-coherent clean crossover**.

```
--- GREEN RUSSIAN BIG MUFF (4-Stage Cascaded Transistor Sustainer) ---
Bass In ──┬──► [ Clean Low-End Path (< 150 Hz) ] ───────────────────────────────────────────┐
          │                                                                                 │
          └──► [ Q1 Buffer ] ──► [ Q2 Diode Clip ] ──► [ Q3 Diode Clip ] ──► [ Mid-Switch ] ┼──► Blend Out
                                                                                            │
--- WOOLLY MAMMOTH (Dual-Transistor Starved-Bias Gated Synth Fuzz) ---                      │
Bass In ──────► [ Q1 High-Gain Input ] ──► [ Pinch / Bias Starvation Gate ] ──► [ Q2 Clip ] ┘
```

### 1.1 Green Russian Big Muff vs. Woolly Mammoth

1. **Green Russian Big Muff (Sovtek 4-Transistor Cascade):**
   - Uses oversized `0.1 µF` – `1.0 µF` input coupling capacitors to pass massive low-end weight straight into two cascaded symmetric diode-clipping transistor stages (`Q2` and `Q3`).
   - Delivers thick, woolly, violin-like infinite sustain. Pairing it with a switchable **Midrange Boost / Flat Contour** prevents the classic muff mid-scoop from disappearing in full-band mixes.
2. **ZVEX Woolly Mammoth (Starved-Bias Gated Synth):**
   - Drives a pair of high-gain NPN silicon transistors (`2N3904`) with an asymmetric **Pinch (Bias Starvation)** control.
   - As `PINCH_BIAS` increases, the transistor resting DC operating point shifts toward cutoff—squeezing the waveform duty cycle into a nasal, sub-octave synth-like square wave that **abruptly chokes into dead-silent gated noise-floor cutoff** the instant notes decay!

### 1.2 Phase-Aligned Clean Blend & 150 Hz Crossover

Because multi-stage inverted transistor fuzzes invert signal phase ($180^\circ$ or $360^\circ$ across stages), mixing dry bass back naively causes severe sub-bass phase cancellation! UltraRig includes automatic **polarity alignment** plus an optional **Linkwitz-Riley 150 Hz Crossover** so clean sub-fundamentals stay chest-thumping while upper harmonics tear cleanly through the mix.

---

## 2. DSP Signal Chain & Processing Topology

```
Bass In (Passive P/J Pickups OR Active 18V Humbuckers)
   │
   ├───► [ Phase-Aligned Clean Bass Path (< 150 Hz Optical Comp) ] ───────────────┐
   │                                                                              │
   ▼                                                                              │
[ High-Pass Tracking Pre-Filter (35 Hz) ]                                         │
   │                                                                              │
   ├──► [ Topology A: Green Russian 4-Stage Silicon Diode Cascade ]               │
   │                                                                              │
   └──► [ Topology B: Woolly Mammoth Starved-Bias PWM Gate ]                      │
               │                                                                  │
               ▼                                                                  │
[ Mid-Contour Switch: Scooped / Flat / +4dB @ 950 Hz ]                            │
   │                                                                              │
   ▼                                                                              │
[ Tone Tilt Filter (400 Hz - 4.5 kHz) ] ──► [ Wet Fuzz Level ] ───────────────────┴──► Cab IR (8x10 / 4x15) ──► Out
```

---

## 3. Parameter Specifications

| Parameter | Range | Default | Unit | Description |
| :--- | :--- | :--- | :--- | :--- |
| `FUZZ_TOPOLOGY` | `GREEN_RUSSIAN` / `WOOLLY_GATE` | `GREEN_RUSSIAN`| mode | 4-transistor sustaining muff vs. starved-bias gated synth fuzz. |
| `SUSTAIN_DRIVE` | `0` - `100` | `72` | % | Fuzz gain saturation level feeding clipping stages. |
| `PINCH_BIAS` | `0` - `100` | `45` | % | Starves transistor bias, narrowing pulse width and raising gate threshold. |
| `CLEAN_BLEND` | `0` - `100` | `40` | % | Phase-aligned dry clean bass level retaining low-end definition. |
| `CROSSOVER_HZ` | `OFF` / `100 - 250` | `150` | Hz | Isolates fuzz distortion strictly above chosen frequency threshold. |
| `MID_CONTOUR` | `SCOOP` / `FLAT` / `BOOST` | `BOOST` | mode | Compensates muff mid-scoop so bass cuts cleanly through heavy guitars. |
| `TONE_TILT` | `0` - `100` | `52` | % | Balances dark sub-bass rumble (`< 40%`) against grinding pick fizz (`> 65%`).|
| `CAB_IR` | `8x10_SVT` / `4x15_DOOM` / `BYPASS` | `8x10_SVT` | file | Speaker IR rounding off harsh solid-state square-wave aliasing. |

---

## 4. Factory Scene Presets

### Scene A: Green Russian Creamy Sustaining Fuzz (Cliff Burton / 90s Alt Rock)
- **Concept:** Thick, velvety, singing 4-transistor Sovtek muff wall with rock-solid clean sub foundation.
- **Settings:** `FUZZ_TOPOLOGY = GREEN_RUSSIAN`, `SUSTAIN_DRIVE = 76%`, `CLEAN_BLEND = 38%`, `MID_CONTOUR = BOOST`.
- **Cabinet IR:** `Ampeg_8x10_SVT.wav` (naturally rolls off fizzy distortion harmonics above $4.5\text{ kHz}$).

### Scene B: Woolly Mammoth Synthy Gated Riff (Muse / Royal Blood Drops)
- **Concept:** Extreme pinched square-wave synth fuzz with zero between-riff hum and explosive razor-sharp staccato stops.
- **Settings:** `FUZZ_TOPOLOGY = WOOLLY_GATE`, `SUSTAIN_DRIVE = 85%`, `PINCH_BIAS = 78%`, `CLEAN_BLEND = 25%`, `TONE_TILT = 62%`.
- **Pro Tip:** Active basses with preamps can choke gated fuzzes slightly; engage passive pickup mode or roll volume down slightly (`80%`) to tune the gate sputter!

### Scene C: Muse Hysteria Modern Hybrid Drive (Octaver + Clean Blend)
- **Concept:** Fast, driving, punchy synth-rock bass riff machine blending tight gated fuzz with an $-1\text{ octave}$ analog sub-divider.
- **Routing:** Upstream `-12 st` Analog Octaver (`30%` blend) $\to$ `FUZZ_TOPOLOGY = GREEN_RUSSIAN`, `CROSSOVER_HZ = 140 Hz`, `CLEAN_BLEND = 50%`.
- **Cabinet IR:** `Ampeg_8x10_SVT.wav`.

### Scene D: Sub-Heavy Doom / Stoner Sludge Wall (Sleep / Kyuss Weight)
- **Concept:** Tectonic, room-shaking low-tuned sludge fuzz ($C$ or $B$ standard) pushed into giant 15-inch speaker cabinets.
- **Settings:** `FUZZ_TOPOLOGY = GREEN_RUSSIAN`, `SUSTAIN_DRIVE = 92%`, `CLEAN_BLEND = 18%`, `TONE_TILT = 34%`, `MID_CONTOUR = FLAT`.
- **Cabinet IR:** `Matamp_4x15_Sludge.wav` (or `1x15_JBL_D130F`).

---

## 5. Hardware Setup & Mapping

### Tank-B Control Assignments
- **Built for Tank-B Heavyweights:** The combination of phase-coherent Clean Blend, `150 Hz` Crossover, and `8x10 SVT` IRs turns Tank-B into a powerhouse fuzz rig with zero low-end loss!
- **Footswitch 1:** Scene A (Green Russian Muff) / Scene B (Woolly Mammoth Gated).
- **Footswitch 2:** Scene C (Hysteria Drive) / Bypass.
- **Knob 1 (GAIN):** Fuzz Sustain / Pinch Bias starvation.
- **Knob 2 (BLEND):** Clean Bass Parallel Blend (`0%` to `100%`).
- **Knob 3 (TONE):** Tilt EQ & Mid-Boost contour.

### Tank-G (v1 / v2) Control Assignments
- Guitarists chasing Jack White, Dan Auerbach (Black Keys), or David Gilmour *Time* fuzz tones can engage `GREEN_RUSSIAN` (`CLEAN_BLEND = 0%`, `CAB_IR = 4x12 Greenback`) for colossal singing guitar wall-of-fuzz sustain!

### Black Box Desktop Configuration
- **Expression Pedal 1:** Sweep `PINCH_BIAS` from smooth continuous sustain (`10%`) to choking sputtery velcro-gate (`88%`) mid-phrase!
- **Polarity Check:** Black Box automatically verifies dry/wet phase correlation across all four fuzz stages so mixing clean bass never hollows out low end.
