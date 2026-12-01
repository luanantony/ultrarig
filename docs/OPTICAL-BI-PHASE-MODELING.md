# Optical & Bi-Phase Analog Phaser Modeling Guide (Phase 90, Small Stone & Mu-Tron)

This guide details cascaded **All-Pass Filter (APF)** phase-notch physics (4, 6, 8, and 12 stages), **JFET vs. Optical LDR** photocell ballistics, dual-LFO **Bi-Phase** stereo routing, and preset configuration within UltraRig for M-VAVE hardware (Tank-G v1/v2, Tank-B, and Black Box).

---

## 1. All-Pass Network Physics & Iconic Analog Circuits

Unlike flangers (which utilize uniform time-domain comb delays), a **Phaser** passes audio through $N$ cascaded first-order **All-Pass Filter (APF)** stages. Each APF preserves flat unity amplitude while shifting signal phase by $180^\circ$ at a sweeping corner frequency $f_c(t)$. When summed back with the dry signal, **$N/2$ deep spectral notches** carve organically across the midrange.

```
Instrument In ──┬──► [ Dry Direct Path ] ───────────────────────────────────────────────────────┐
                │                                                                               │
                └──► [ Bank A: 4 or 6 All-Pass Stages (JFET / Optical LDR) ] ◄── [ LFO Gen 1 ]  │
                            │                                                                   │
                            ├── (Bi-Phase Series -> 12-Stage Cascade)                           │
                            ▼                                                                   │
                     [ Bank B: 6 All-Pass Stages ] ◄── [ LFO Gen 2 (Sync / 180° / Free Rate) ] ─┼──► Stereo Out
                            │                                                                   │
                            └──► [ Color / Resonance Feedback Regeneration ] ───────────────────┘
```

### 1.1 Comparing the Three Classic Topologies

1. **'74 Script MXR Phase 90 (4-Stage Matched JFETs):** Uses four JFETs acting as voltage-controlled resistors sweeping 2 smooth spectral notches. With **zero regeneration feedback**, it imparts a warm, chewy, asymmetrical midrange swirl (*Eddie Van Halen*, *David Gilmour*) that stays musical even ahead of heavy distortion.
2. **EHX Small Stone (4-Stage OTA + "Color" Switch):** Adds an internal **Color Feedback** loop sending inverted output back into the first APF stage. Switching **Color ON** deepens and sharpens the notches dramatically—creating lush, sci-fi synth sweeps (*Jean-Michel Jarre*, *Tame Impala*).
3. **Mu-Tron Bi-Phase (Dual 6-Stage Optical LDR + Dual Sweep):** Houses two independent 6-stage photocell phasers (`Phasor A` & `Phasor B`) driven by two LFO generators. Routing them in **Series** delivers an immense 12-stage cosmic cascade; running them in **Parallel Stereo** with $180^\circ$ inverted phase sweeps creates swirling three-dimensional spatial movement (*Smashing Pumpkins*, *Stevie Wonder*).

### 1.2 Pre-Distortion vs. Post-Distortion Placement

- **Pre-Gain (Ahead of Overdrive / Tube Amp):** Smoothing soft 4-stage Script phasing *into* a cranked Plexi or JCM800 creates classic 1970s rock lead grit without overpowering high-mid sweeps.
- **Post-Gain (FX Loop / Clean Studio):** Placing the phaser *after* distortion produces wide, dramatic, glassy jet-plane sweeps across every harmonic!

---

## 2. DSP Signal Chain & Processing Topology

```
Guitar / Bass / Keys In
   │
   ▼
[ Routing Position: Pre-Gain (ahead of Amp) OR Post-Cab Stereo FX Loop ]
   │
   ├───► [ Direct Dry Signal ] ──────────────────────────────────────────────────────────────────┐
   │                                                                                             │
   ▼                                                                                             │
[ Phasor A (4 or 6 All-Pass Stages) ] ◄── [ LFO Generator 1 (Sine / Tri / S&H Step) ]           │
   │                                                                                             │
   ├───► [ Topology: SINGLE / BI_SERIES (12-Stage) / BI_PARALLEL_STEREO ]                        │
   │                                                                                             │
   ▼                                                                                             │
[ Phasor B (6 All-Pass Stages) ] ◄─────── [ LFO Generator 2 (Sync / 180° Inverted / Poly Rate) ] │
   │                                                                                             │
   ▼                                                                                             │
[ Color Feedback Loop + Optical LDR Asymmetry Limiter ] ──► [ Wet Stereo Output ] ───────────────┴──► Out
```

---

## 3. Parameter Specifications

| Parameter | Range | Default | Unit | Description |
| :--- | :--- | :--- | :--- | :--- |
| `PHASER_MODEL` | `SCRIPT_90` / `SMALL_STONE` / `BI_PHASE` | `BI_PHASE` | mode | 4-stage JFET (`SCRIPT`), Color OTA (`STONE`), or Dual 6+6 Optical (`BI_PHASE`).|
| `BI_ROUTING` | `SINGLE` / `SERIES_12` / `STEREO_DUAL`| `STEREO_DUAL`| mode | Combines Phasor A+B into 12-stage mono cascade or dual stereo banks. |
| `RATE_A_HZ` | `0.08` - `12.0` | `0.45` | Hz | Primary sweep speed (syncable to Tap Tempo / MIDI Clock). |
| `RATE_B_HZ` | `0.08` - `12.0` | `0.90` | Hz | Independent Phasor B speed when `SYNC_PHASE` is unlocked. |
| `LFO_SYNC` | `LOCK_0°` / `INVERT_180°` / `FREE_POLY`| `INVERT_180°`| sync | Links LFO 1 & 2 cleanly or runs contrasting polyrhythmic speeds. |
| `COLOR_FEEDBACK`| `0` - `90` | `45` | % | Positive/negative resonance feedback narrowing notch depth (`Color` switch).|
| `CENTER_FREQ` | `180` - `1800` | `620` | Hz | Center anchor around which the all-pass corner frequencies sweep. |
| `PRE_POST_AMP` | `PRE_AMP` / `POST_CAB` | `PRE_AMP` | pos | Pre-gain subtle rock swirl vs. post-cab dramatic synth depth. |
| `MIX_WET_DRY` | `0` - `100` | `50` | % | Must be ~50% for deepest all-pass notch cancellation. |

---

## 4. Factory Scene Presets

### Scene A: '74 Script Phase 90 Subtle Swirl (Van Halen Pre-Gain)
- **Concept:** The unmistakable 1978 chewy rock swirl heard on *Eruption* and *Atomic Punk*—organic, zero feedback peak, sitting effortlessly ahead of cranked tube crunch.
- **Settings:** `PHASER_MODEL = SCRIPT_90`, `RATE_A_HZ = 0.65 Hz`, `COLOR_FEEDBACK = 0%`, `PRE_POST_AMP = PRE_AMP`, `MIX_WET_DRY = 50%`.

### Scene B: Small Stone Color-Switch Lush Sweep (Pink Floyd / Tame Impala)
- **Concept:** Deep, hypnotic, syrupy 1970s psychedelic swirl with dramatic resonant peaks soaring smoothly across clean arpeggios and solos.
- **Settings:** `PHASER_MODEL = SMALL_STONE`, `COLOR_FEEDBACK = 68%` (Color Switch ON), `RATE_A_HZ = 0.28 Hz`, `PRE_POST_AMP = POST_CAB`.
- **Space:** Warm Analog Tape Delay (`410 ms`, `28%` feedback) + Studio Plate Reverb.

### Scene C: Mu-Tron Bi-Phase Dual Stereo Space (`6+6` Parallel Out-of-Phase)
- **Concept:** Massive three-dimensional stereo movement running Phasor A Left and Phasor B Right $180^\circ$ out of phase (or at polyrhythmic contrasting rates).
- **Settings:** `PHASER_MODEL = BI_PHASE`, `BI_ROUTING = STEREO_DUAL`, `RATE_A_HZ = 0.42 Hz`, `LFO_SYNC = INVERT_180°`, `COLOR_FEEDBACK = 52%`.

### Scene D: Slow 12-Stage Step-Phaser Sci-Fi Filter (S&H Synth Mod)
- **Concept:** Stacks both 6-stage optical banks in series (`12-stage`) driven by tempo-synced Sample & Hold / Triangle sweeps for futuristic synth-rock textures!
- **Settings:** `PHASER_MODEL = BI_PHASE`, `BI_ROUTING = SERIES_12`, `COLOR_FEEDBACK = 76%`, `RATE_A_HZ = 1/8 Note (S&H)`.
- **Space:** Dotted-8th Stereo Delay (`375 ms`) + Hall Reverb.

---

## 5. Hardware Setup & Mapping

### Tank-G (v1 / v2) Control Assignments
- **Footswitch A:** Scene A ('74 Script Phase 90) / Scene B (Small Stone Color ON).
- **Footswitch B:** Scene C (Mu-Tron Bi-Phase Stereo).
- **Footswitch C:** Tap Tempo / Scene D (12-Stage Sci-Fi Step Phaser).
- **Knob 1 (MOD / RATE):** Master Phaser Rate (`RATE_A_HZ`).
- **Knob 2 (COLOR / FB):** Resonance Feedback Depth (`COLOR_FEEDBACK`).
- **Knob 3 (BLEND):** Wet/Dry Notch depth balance.

### Tank-B Control Assignments
- **Funk & Prog Bass Classics:** Running `PHASER_MODEL = BI_PHASE` (`CENTER_FREQ = 580 Hz`, `COLOR_FEEDBACK = 45%`) strictly above a `140 Hz` mono sub-crossover preserves massive low-end chest weight while projecting lush swirling upper harmonics (inspired by Geezer Butler and Bootsy Collins)!

### Black Box Desktop Configuration
- **Expression Pedal 1:** Manual Frequency Sweep control—bypasses LFOs temporarily so your foot parks or sweeps all 12 all-pass notches continuously!
- **True Stereo Outputs:** Required to unleash `BI_ROUTING = STEREO_DUAL` ($180^\circ$ anti-phase Left/Right sweeps).
