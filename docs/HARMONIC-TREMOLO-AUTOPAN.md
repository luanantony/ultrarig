# Brownface Harmonic Tremolo & Stereo Auto-Pan Modeling Guide

This guide details the **1960–1963 Fender Brownface Harmonic Tremolo** phase-inverted crossover circuit, **stereo auto-panning phase matrices**, envelope-reactive LFO speed modulation, and practical preset configuration within UltraRig for M-VAVE hardware (Tank-G v1/v2, Tank-B, and Black Box).

---

## 1. Circuit & Psychoacoustic Principles of Harmonic Tremolo

Built exclusively into flagship 1960–1963 Brownface Fender tube amplifiers (Bandmaster 6G7-A, Concert 6G12-A, Showman, and Twin 6G8-A), **Harmonic Tremolo** is widely revered as the most lush, hypnotic modulation circuit ever designed—sounding like an organic cross between a smooth tremolo, a vintage Uni-Vibe, and a warm two-stage phaser.

```
Instrument In ──► [ RC Filter Crossover (~750 Hz) ]
                       │
                       ├──► [ Low-Pass Band (Bass) ] ───► [ VCA Gain A ] ◄───┐ (+ LFO Phase 0°)
                       │                                                     ├── [ Dual-Phase LFO ]
                       └──► [ High-Pass Band (Treble) ] ► [ VCA Gain B ] ◄───┘ (- LFO Phase 180°)
                                     │
                                     ▼
                       [ Phase-Shifted Summing & Stereo Pan Matrix ] ──► Out
```

### 1.1 Anti-Phase Bass/Treble Crossover Modulation

Standard optical or bias tremolo modulates the *entire* audio spectrum up and down simultaneously, creating choppy amplitude dips. In contrast, **Harmonic Tremolo** splits the audio at ~$750\text{ Hz}$ into **Low-Pass** and **High-Pass** bands and modulates them **$180^\circ$ out of phase**:
1. When the Bass band swells up to peak gain, the Treble band attenuates cleanly.
2. Halfway through the LFO period, Treble blooms forward while Bass recedes smoothly.
3. Because total acoustic energy remains remarkably stable across the sweep—and because subtle RC filter phase shifts occur near the $750\text{ Hz}$ crossover point—the sound swirls effortlessly with velvety 3D harmonic richness!

### 1.2 Stereo Harmonic Auto-Panning & Envelope Speed Control

- **Stereo Cross-Phase Auto-Pan:** Expanding this circuit into stereo distributes opposing Bass/Treble swells across Left and Right outputs ($90^\circ$ or $180^\circ$ quadrature offset), creating an immersive swirling soundstage reminiscent of vintage Rhodes electric pianos and ping-pong studio racks.
- **Envelope-Reactive LFO Rate:** An optional envelope follower links picking attack directly to LFO speed—digging in accelerates the pulse up to $6.8\text{ Hz}$ (like hitting fast speed on a rotary horn), then lets it slow down organically as chords decay!

---

## 2. DSP Signal Chain & Processing Topology

```
Guitar / Bass / Keys In
   │
   ├───► [ Sidechain Envelope Follower ] ──► (Optional Rate / Depth Dynamic Mod)
   │
   ▼
[ Mode Switch: Brownface Harmonic Tremolo OR Full-Band Stereo Auto-Pan ]
   │
   ├──► [ Low-Pass Path (< Crossover Hz) ] ──► [ Modulated VCA L (0°) ] ──┐
   │                                                                     ├──► [ Stereo Width Matrix ]
   └──► [ High-Pass Path (> Crossover Hz) ] ─► [ Modulated VCA R (180°) ]┘            │
                                                                                      ▼
[ Vintage Tube Preamp Warmth + 6G15 Spring Reverb & Tape Delay ] ──────────► Stereo L / R Output
```

---

## 3. Parameter Specifications

| Parameter | Range | Default | Unit | Description |
| :--- | :--- | :--- | :--- | :--- |
| `MOD_TOPOLOGY` | `HARMONIC_TREM` / `STEREO_AUTOPAN` / `HYBRID`| `HARMONIC_TREM`| mode | Crossover phase-split Brownface tremolo vs. full-band Left/Right panning. |
| `CROSSOVER_HZ` | `350` - `1400` | `750` | Hz | Split frequency dividing Bass and Treble anti-phase bands. |
| `RATE_HZ` | `0.4` - `14.0` | `3.6` | Hz | Speed of modulation LFO (syncable to Tap Tempo / MIDI Clock). |
| `TEMPO_SYNC` | `FREE` / `1/4` / `1/8` / `DOT_8` | `FREE` | div | Locks modulation cycle cleanly to song BPM. |
| `DEPTH` | `0` - `100` | `72` | % | Amplitude modulation excursion across opposing bands / channels. |
| `LFO_WAVE` | `SINE` / `TRIANGLE` / `SQUARE` | `SINE` | shape | Smooth organic sine pulse vs. aggressive rhythmic square chop. |
| `STEREO_PHASE` | `0°` / `90°` / `180°` | `180°` | deg | Spatial offset between Left and Right modulation channels. |
| `ENV_SPEED_MOD`| `-100` to `+100` | `0` | % | Positive accelerates speed on pick attack; negative slows pulse down. |
| `TUBE_WARMTH` | `0` - `100` | `35` | % | Subtle Brownface 6L6/12AX7 harmonic saturation around crossover. |

---

## 4. Factory Scene Presets

### Scene A: 1961 Brownface Harmonic Tremolo (Classic Vibroverb Swirl)
- **Concept:** The quintessential early-1960s surfing/roots harmonic shimmer—thick, creamy, phaser-like tremolo warmth without choppy volume dropouts.
- **Settings:** `MOD_TOPOLOGY = HARMONIC_TREM`, `CROSSOVER_HZ = 750 Hz`, `RATE_HZ = 3.8 Hz`, `DEPTH = 78%`, `LFO_WAVE = SINE`, `TUBE_WARMTH = 42%`.
- **Space:** Vintage 3-Spring Tank Reverb (`2.1 s`, `25%` mix).

### Scene B: Wide Stereo Ping-Pong Auto-Pan (Rhodes / Studio Synth Swirl)
- **Concept:** Panoramic Left-to-Right panning sweep ideal for clean jazz-funk electric guitar chords, Fender Rhodes keyboards, and modern indie pop.
- **Settings:** `MOD_TOPOLOGY = STEREO_AUTOPAN`, `RATE_HZ = 1/8 Note (Tempo Synced)`, `STEREO_PHASE = 180°`, `DEPTH = 85%`, `LFO_WAVE = TRIANGLE`.
- **Space:** Subtle Studio Plate Reverb (`1.6 s`, `18%` mix).

### Scene C: Envelope-Reactive Speed Vibrato (Expressive Dynamic Pulse)
- **Concept:** Mimics a spinning rotary speaker responding directly to your right hand—fast trembling shimmer on hard stabs that relaxes smoothly during sustained notes!
- **Settings:** `MOD_TOPOLOGY = HYBRID`, `RATE_HZ = 2.2 Hz` (base), `ENV_SPEED_MOD = +75%`, `DEPTH = 70%`, `STEREO_PHASE = 90°`.
- **Space:** Warm Analog Tape Slapback (`130 ms`) + Spring Reverb.

### Scene D: Ambient Harmonic Swell Space (Post-Rock Lush Pad)
- **Concept:** Slow, meditative, hypnotic harmonic drift weaving gently through vast stereo tape echoes and cathedral reverb.
- **Settings:** `MOD_TOPOLOGY = HARMONIC_TREM`, `CROSSOVER_HZ = 650 Hz`, `RATE_HZ = 1.1 Hz`, `DEPTH = 65%`, `STEREO_PHASE = 180°`.
- **Space:** Modulated Dotted-8th Delay (`440 ms`, `35%` feedback) + Hall Reverb (`4.5 s`).

---

## 5. Hardware Setup & Mapping

### Tank-G (v1 / v2) Control Assignments
- **Footswitch A:** Scene A (1961 Brownface Harmonic Tremolo) / Scene B (Stereo Auto-Pan).
- **Footswitch B:** Scene C (Envelope-Reactive Speed).
- **Footswitch C:** Tap Tempo / Scene D (Ambient Swell Space).
- **Knob 1 (MOD FX):** LFO Rate (`0.5 Hz` slow drift to `12 Hz` fast warble).
- **Knob 2 (DEPTH):** Modulation Depth & Tube Crossover Warmth.
- **Knob 3 (REVERB):** Spring Tank & Ambient Decay balance.

### Tank-B Control Assignments
- Soul, reggae, and fusion bassists can employ Scene A (`CROSSOVER_HZ = 520 Hz`) so deep low fundamentals glide smoothly beneath subtle high-harmonic harmonic-tremolo movement without ever thinning out pocket weight!

### Black Box Desktop Configuration
- **True Stereo Outputs (L + R):** Essential for experiencing the full $180^\circ$ cross-phase auto-panning sweep across stereo monitors or live PA mixes.
- **Expression Pedal 1:** Smoothly ramps `RATE_HZ` up and down continuously with your foot—transforming Brownface harmonic tremolo into a manual rotary speed controller!
