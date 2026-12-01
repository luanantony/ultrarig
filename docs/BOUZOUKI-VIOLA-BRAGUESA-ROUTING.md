# Irish Bouzouki & Viola Braguesa Electroacoustic Routing Guide

This guide details long-scale double-course acoustics, **GDAD / GDAE / Minho** octave-pair balancing, flat-back cavity feedback suppression ($160\text{ Hz} - 230\text{ Hz}$), and preset configuration for the **8-String Irish Bouzouki** and **10-String Portuguese Viola Braguesa** within UltraRig for M-VAVE hardware (Tank-G v1/v2, Tank-B, and Black Box).

---

## 1. Acoustic Heritage & Double-Course String Layouts

Both instruments descend from historic Mediterranean and Iberian long-necked lutes—combining booming bass fundamentals with shimmering octave and unison steel-string choruses for energetic modal accompaniment and rapid flatpicked melodies:

```
Irish Bouzouki (8-String Flat-Back GDAD): G2+G3 | D3+D4 | A3+A3 | D4+D4  (or GDAE Fifths)
  └── Long 64 cm scale: Massive low G2 (98 Hz) sustain + ringing open fifths/fourths

Portuguese Viola Braguesa (10-String):    C3+C4 | G3+G4 | A3+A4 | D4+D4 | G4+G4  (Raia Soundhole)
  └── 3 low octave courses + 2 high unison courses (historic cousin of Brazilian Viola Caipira)
```

### 1.1 Critical Electroacoustic Obstacles

1. **Shallow Flat-Back Box Boom ($160\text{ Hz} - 230\text{ Hz}$):** Unlike round bowl-back Greek bouzoukis, modern flat-back Celtic bouzoukis (Fylde, Sobell, Lowden) feature broad, shallow spruce tops that excite intense stage monitor resonance between $170\text{ Hz}$ and $220\text{ Hz}$.
2. **Octave vs. Unison Dynamic Disparity:** Striking the heavy wound low string alongside a razor-thin plain steel octave pair creates massive crest-factor imbalance. Single-band compressors either pump awkwardly under the low $G_2$ drone or leave shrill $D_4/E_4$ octave spikes unattenuated.
3. **Aggressive Flatpick Transients ($3.5\text{ kHz} - 6.0\text{ kHz}$):** Rapid Celtic reels, jigs, and Minho *rasgados* hit under-saddle piezos with harsh pick clatter unless rounded cleanly by ultra-fast peak limiting and microphone IR modeling.

---

## 2. DSP Signal Chain & Processing Topology

```
Bouzouki / Viola Braguesa In (Under-Saddle Piezo / Soundhole Mag / Dual Blend)
   │
   ▼
[ High-Z 1MΩ Buffer & High-Pass Filter (Bouzouki: 72 Hz | Braguesa: 95 Hz, 18 dB/oct) ]
   │
   ▼
[ Fast Flatpick Peak Limiter (Attack: 0.7 ms) ] (Clamps sharp double-course pick clicks)
   │
   ▼
[ Dual-Band Dynamic Split (Crossover @ 220 Hz) ]
   ├── Low Band (< 220 Hz: Drone Fundamentals) ──► [ Tight Comp (3.4:1) & Cavity Notch @ 188 Hz ]
   │                                                                   │
   └── High Band (> 220 Hz: Octave & Unison Pairs)► [ Piezo Glare Dip @ 3.8 kHz + Gentle Comp (2.2:1) ]
                                                                       │
                                   ┌───────────────────────────────────┘
                                   ▼
[ Acoustic Body & Studio Mic IR Convolution ] (Sobell Spruce / European Rosewood + KM184 Pair)
                                   │
                                   ▼
[ Optional Tweed / AC15 Folk-Rock Overdrive OR Celtic Abbey Stereo Reverb ] ──► Stereo Output
```

---

## 3. Parameter Specifications

| Module | Parameter | Irish Bouzouki (GDAD) | Viola Braguesa (10-Str) | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Input Filter**| High-Pass Filter | `72 Hz` (18 dB/oct) | `95 Hz` (18 dB/oct) | Preserves $G_2$ ($98\text{ Hz}$) & $C_3$ ($131\text{ Hz}$) while blocking thumps.|
| **Peak Limiter**| Attack / Ceiling | `0.7 ms` / `-4.0 dBFS`| `0.6 ms` / `-4.0 dBFS`| Clamps rapid flatpicking and rhythmic strum spikes cleanly. |
| **Cavity Notch**| Freq / Q / Gain | `188 Hz` / `Q=6.0` / `-7.5 dB`| `225 Hz` / `Q=6.0` / `-6.5 dB`| Eliminates shallow flat-back stage feedback boom. |
| **Glare Dip** | Freq / Q / Gain | `3.8 kHz` / `Q=2.8` / `-4.0 dB`| `4.2 kHz` / `Q=3.0` / `-4.0 dB`| Tames brittle metallic piezo bite on paired plain steel trebles.|
| **Low Comp** | Ratio / Attack | `3.4:1` / `16 ms` | `3.0:1` / `18 ms` | Anchors sustained open bass drones cleanly beneath melodies. |
| **High Comp** | Ratio / Attack | `2.2:1` / `14 ms` | `2.4:1` / `14 ms` | Smooths high octave shimmer without crushing dynamics. |
| **Body IR** | Impulse Response | `Bouzouki_Spruce_KM184.wav`| `Braguesa_Rosewood.wav`| Restores spacious acoustic wood chamber bloom onto piezos. |
| **Reverb** | Type / Decay / Mix| `Celtic Abbey` / `2.1 s` / `22%`| `Minho Wood Room` / `1.6 s` / `18%`| Atmospheric festival hall (Bouzouki) vs. lively folk room (Braguesa).|

---

## 4. Factory Scene Presets

### Scene A: Irish Bouzouki Acoustic Drive (Dónal Lunny / Planxty)
- **Concept:** Punchy, percussive, crystal-clear Celtic rhythm power—tight $G_2/D_3$ drone bass supporting ringing counter-melodies in noisy pub or festival rigs.
- **EQ & IR:** `HPF = 72 Hz`, cavity notch @ `188 Hz`, `Bouzouki_Spruce_KM184.wav` IR, dual-band leveling (`3.4:1` low / `2.2:1` high).
- **Space:** Intimate Wooden Studio Room (`1.4 s`, `16%` mix).

### Scene B: Viola Braguesa Tradicional Minho (Vira & Folk Dances)
- **Concept:** Authentic, lively Portuguese folk voice balancing three octave courses with sparkling high unison *cantadeiras* (*chula* / *vira* rhythms).
- **EQ & IR:** `HPF = 95 Hz`, `Braguesa_Rosewood.wav` IR, glare dip @ `4.2 kHz`, fast `0.6 ms` strum limiter.
- **Space:** Warm Wood Chamber (`1.6 s`, `18%` mix).

### Scene C: Celtic Folk Modal Drone Stereo (Andy Irvine Ambience)
- **Concept:** Lush, wide stereo soundscape expanding the natural beating of unison and octave pairs across expansive stone halls.
- **Modulation & Space:** Subtle stereo micro-detuning (`+5 cents` Left, `-5 cents` Right strictly above `220 Hz`) + Stone Abbey Reverb (`2.8 s`, `26%` mix).

### Scene D: Modern Electric Bouzouki Overdrive (Horslips / Folk-Rock)
- **Concept:** Gritty, soaring Celtic folk-rock texture pushing soundhole magnetic pickups into singing British tube crunch!
- **Amp & FX:** Vox AC15 / Matchless Lightning edge-of-breakup (`GAIN = 52%`, open fifths stay crystal-clear without mud!) + Echoplex Slapback (`130 ms`) + Spring Tank.

---

## 5. Hardware Setup & Mapping

### Tank-G (v1 / v2) Control Assignments
- **Footswitch A:** Scene A (Irish Bouzouki Acoustic Drive) / Scene B (Viola Braguesa Minho).
- **Footswitch B:** Scene C (Celtic Modal Drone Stereo).
- **Footswitch C:** Scene D (Folk-Rock Overdrive) / Dual-Course Quick Tuner.
- **Knob 1 (EQ):** Sweepable Flat-Back Cavity Notch (`155 Hz` to `250 Hz`) for live stage soundchecks.
- **Knob 2 (COMP):** Peak Limiter & Octave Sustain depth.
- **Knob 3 (REVERB):** Acoustic Abbey & Delay balance.

### Tank-B Control Assignments
- Long-scale bouzouki players dropping lowest courses down to $F_2 / E_2$ ($87\text{ Hz} - 82\text{ Hz}$) gain massive clean sub-fundamental definition and bulletproof feedback rejection via Tank-B's dedicated low-end compressor!

### Black Box Desktop Configuration
- **Dual-Source Blending:** Combine a soundhole magnetic pickup (Input L—great for feedback immunity and Scene D folk-rock grit) with an under-saddle piezo (Input R—for shimmering octave chime) straight out of balanced XLR PA feeds!
