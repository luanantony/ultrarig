# Peavey 5150 / EVH Block Letter High-Gain Routing Guide

This guide details the **5-stage 12AX7 preamp cascade**, cold-biased **6L6GC crossover bite**, **Resonance & Presence** power-amp feedback controls, **OD808/TS9 front-end boosting**, and preset configuration for the **Peavey 5150 (Block Letter / 6505)** within UltraRig for M-VAVE hardware (Tank-G v1/v2, Tank-B, and Black Box).

---

## 1. Circuit Architecture of the 1991 Peavey 5150

Designed in 1991 by James Brown in close collaboration with **Eddie Van Halen**, the 120-watt **Peavey 5150 (Block Letter)** redefined modern high-gain guitar amplification. Taking inspiration from the Soldano SLO-100 while adding raw midrange ferocity and unprecedented 5-stage preamp gain, it forged the iconic tone of Van Halen (*F.U.C.K.* / *Balance*), Gothenburg Melodic Death Metal (In Flames, At the Gates), and modern Metalcore (Killswitch Engage, Machine Head, Trivium).

```
Guitar In ──► [ Noise Gate ] ──► [ Optional OD808 / TS9 Clean Boost (Drive: 0%, Level: 100%) ]
                                               │
                                               ▼
                         [ Rhythm Channel (V1A -> V1B + Bright/Crunch) ]
                                               │
                                               ▼ (Lead Channel: Engages Full 5-Stage 12AX7 Cascade!)
                                  [ V2A -> V2B -> V3A High-Gain Stages ]
                                               │
                                               ▼
                                  [ Passive 3-Band EQ (Low / Mid / High) ]
                                               │
                                               ▼
[ 4x12 Cab IR (V30 Fredman 45° / Sheffield 1200) ] ◄── [ Cold-Biased 4x 6L6GC Power Amp + Resonance/Presence ]
```

### 1.1 Five-Stage Cascade & Cold-Biased 6L6GC Power Bite

1. **Rhythm Crunch vs. Lead 5-Stage Saturation:**
   - **Rhythm Channel:** With the **Crunch** switch disengaged, it delivers crisp, slightly gritty clean-to-rock tones. Engaging **Crunch** activates an additional triode gain stage—producing Eddie Van Halen's signature roaring arena crunch, and serving as the *secret weapon* for modern metal rhythm players when boosted by an overdrive pedal!
   - **Lead Channel:** Cascades all **five** 12AX7 preamp stages (`V1A` $\to$ `V1B` $\to$ `V2A` $\to$ `V2B` $\to$ `V3A`) separated by steep high-pass coupling caps that tighten bass mud while pushing upper-midrange aggression ($1.2\text{ kHz} - 2.2\text{ kHz}$).
2. **Cold Crossover Power Bias:** Factory Block Letter 5150s run their four 6L6GC output tubes unusually cold (~15–20 mA). Instead of smooth spongy tube sag, cold Class-AB crossover distortion injects stiff, percussive pick bite and aggressive upper harmonics that stay razor-sharp under rapid palm-muted riffs.
3. **Resonance & Presence Controls:** Both controls reside inside the power amplifier's global negative feedback (NFB) loop—**Resonance** swells low-end 4x12 cabinet thump ($75\text{ Hz} - 110\text{ Hz}$), while **Presence** dials razor upper-treble cut ($> 3\text{ kHz}$).

### 1.2 The Gothenberg / Modern Metal Boost Secret (OD808 + Fredman V30 IR)

Running Preamp Gain too high on a 5150 (> `7/10`) creates fizz and hiss. Studio engineers keep **Pre-Gain conservative (`4.5 - 5.5`)** and run a **Maxon OD808 or Ibanez TS9** (`DRIVE = 0 - 10%`, `LEVEL = 100%`, `TONE = 55%`) in front. This trims sub-$100\text{ Hz}$ mud before V1 and drives tight midrange harmonics into a dual-mic **Fredman 4x12 Celestion Vintage 30 IR** (one SM57 straight on-axis + one SM57 angled $45^\circ$).

---

## 2. DSP Signal Chain & Processing Topology

```
Guitar In (High-Output Passive / Active EMG 81 Humbuckers)
   │
   ▼
[ Fast Downward Noise Gate ] (Silences 5-stage idle hiss for staccato syncopation)
   │
   ├──► [ Optional Front-End Maxon OD808 / TS9 Boost ] (Drive 10%, Level 95%, Tightens <100 Hz)
   │
   ▼
[ Channel Matrix: Rhythm Clean / Rhythm Crunch / Lead 5-Stage Cascade ]
   │
   ▼
[ 3-Band Passive EQ (Low / Mid / High) ]
   │
   ▼
[ 120W Cold-Biased 6L6GC Power Amp + Resonance (75-110 Hz) & Presence (>3 kHz) ]
   │
   ▼
[ Cabinet IR Convolution: Mesa/Marshall 4x12 V30 (Fredman Dual-57) OR Sheffield 1200 ] ──► Out
```

---

## 3. Parameter Specifications

| Parameter | Range | Default | Unit | Description |
| :--- | :--- | :--- | :--- | :--- |
| `CHANNEL_MODE` | `RHY_CLEAN` / `RHY_CRUNCH` / `LEAD` | `LEAD` | mode | Selects Rhythm Clean, Rhythm Crunch, or 5-stage Lead channel. |
| `BRIGHT_SW` | `OFF` / `ON` | `OFF` | bool | Boosts sparkling upper harmonics on Rhythm channel. |
| `OD808_BOOST` | `OFF` / `ON` | `ON` | bool | Engages front-end Maxon OD808/TS9 tighten & mid-push stage. |
| `PREAMP_GAIN` | `0` - `100` | `54` | % | Input Pre-Gain feeding cascaded 12AX7 stages (keep 45-60% for tightest metal). |
| `LOW` | `0` - `100` | `58` | % | Passive tone stack low-frequency body. |
| `MID` | `0` - `100` | `46` | % | Passive midrange focus (keep 40-55% to tame nasal honk; boost for solos). |
| `HIGH` | `0` - `100` | `56` | % | Passive treble bite and string articulation. |
| `RESONANCE` | `0` - `100` | `68` | % | Power amp NFB low-end cabinet thump ($80\text{ Hz}$ chest punch). |
| `PRESENCE` | `0` - `100` | `62` | % | Power amp NFB upper-treble cut and pick sizzle. |
| `BIAS_COLDNESS`| `COLD_STOCK` / `WARM_MOD` | `COLD_STOCK`| mode | Stock stiff percussive crossover bite vs. modded warm power saturation. |
| `CAB_IR` | `V30_FREDMAN` / `SHEFFIELD_1200` | `V30_FREDMAN`| file | 4x12 metal/rock speaker impulse response. |

---

## 4. Factory Scene Presets

### Scene A: 5150 Rhythm Crunch (Van Halen F.U.C.K. Era)
- **Concept:** Massive, wide, chewy 1991 arena rock crunch capturing Eddie Van Halen's iconic studio wall-of-sound.
- **Preamp & Power:** `CHANNEL_MODE = RHY_CRUNCH`, `BRIGHT_SW = ON`, `OD808_BOOST = OFF`, `PREAMP_GAIN = 64%`, `RESONANCE = 58%`, `PRESENCE = 60%`.
- **Cabinet IR & Space:** `Sheffield_1200_4x12.wav` IR feeding subtle Eventide H3000 Stereo Micro-Pitch Detuner ($\pm 9\text{ cents}$).

### Scene B: Swedish Melodeath High-Gain (TS9 Boosted Rhythm)
- **Concept:** The authentic Gothenburg metal blueprint (In Flames / At the Gates)—blistering midrange roar with razor-fast pick attack.
- **Preamp & Boost:** `CHANNEL_MODE = RHY_CRUNCH`, `OD808_BOOST = ON`, `PREAMP_GAIN = 68%`, `LOW = 54%`, `MID = 48%`, `HIGH = 60%`.
- **Cabinet IR:** `V30_Fredman_Dual57.wav` (straight + 45° off-axis SM57 blend).

### Scene C: Modern Metalcore Tight Chug (Lead Channel + Hard Gate)
- **Concept:** Crushing, synchronized drop-tuned metalcore rhythm (Killswitch Engage / Trivium) with dead-silent gaps between djent/breakdown hits.
- **Preamp & Boost:** `CHANNEL_MODE = LEAD`, `OD808_BOOST = ON`, `PREAMP_GAIN = 48%`, `RESONANCE = 74%`, `PRESENCE = 66%`, Noise Gate at `-28 dBFS`.
- **Cabinet IR:** `V30_Fredman_Dual57.wav`.

### Scene D: Brown-Sound Singing Lead (Saturated Harmonic Solo)
- **Concept:** Liquid, singing lead solo tone bursting with effortless pinch harmonics and warm mid-focused sustain.
- **Preamp & Power:** `CHANNEL_MODE = LEAD`, `BIAS_COLDNESS = WARM_MOD`, `MID = 68%`, `PREAMP_GAIN = 62%`.
- **Space:** Stereo Dotted-8th Modulated Delay (`410 ms`, `28%` feedback) + Studio Plate Reverb.

---

## 5. Hardware Setup & Mapping

### Tank-G (v1 / v2) Control Assignments
- **Footswitch A:** Scene A (5150 Arena Crunch) / Scene B (Melodeath Boosted).
- **Footswitch B:** Scene C (Modern Metalcore Chug).
- **Footswitch C:** Scene D (Singing Harmonic Lead) / OD808 Boost Toggle.
- **Knob 1 (GAIN):** Preamp Gain (`PREAMP_GAIN`).
- **Knob 2 (RESONANCE / EQ):** Power Amp Cabinet Low-End Thump (`RESONANCE`).
- **Knob 3 (GATE / REVERB):** Noise Gate Tightness / Solo Delay balance.

### Tank-B Control Assignments
- Heavy rock and metal bassists can pair `CHANNEL_MODE = RHY_CRUNCH` (`PREAMP_GAIN = 35%`, `RESONANCE = 78%`) strictly above a `150 Hz` clean crossover for ferocious, grindy David Ellefson / Rex Brown style metallic bass distortion!

### Black Box Desktop Configuration
- **Stereo Dual-57 Fredman IR:** Load straight-on SM57 on Left and 45°-angled SM57 on Right for crushing stereo studio guitar width straight out of the balanced XLR jacks.
- **MIDI CC #93:** Instant toggle of the front-end **OD808 Boost** and **Noise Gate** simultaneously.
