# Guitarra Portuguesa (Lisboa & Coimbra Fado) Electroacoustic Routing Guide

This guide details pear-shaped soundboard acoustics, **12-string double-course octave balance**, **artificial-nail (*unhas*) transient control** ($3.8\text{ kHz} - 6.8\text{ kHz}$), and preset configuration for the **Guitarra Portuguesa** (Lisboa and Coimbra tunings) within UltraRig for M-VAVE hardware (Tank-G v1/v2, Tank-B, and Black Box).

---

## 1. Acoustic Heritage & Double-Course Tunings

The iconic voice of Portuguese **Fado**—immortalized globally by **Carlos Paredes**, **Armandinho**, and **António Chainho**—originates in the **Guitarra Portuguesa**: a pear-shaped 12-string chordophone strung in 6 double steel courses tensioned across a floating bridge.

```
Afinação de Lisboa (Bright / High Tension):  D3+D4 | A3+A4 | B3+B4 | E4+E4 | A4+A4 | B4+B4
Afinação de Coimbra (Warm / One Tone Lower): C3+C4 | G3+G4 | A3+A4 | D4+D4 | G4+G4 | A4+A4
  └── Courses 1-3: Unison plain steel | Courses 4-6: Wound low bass + thin high octave steel
```

### 1.1 Critical Electroacoustic Challenges

1. **Sculpted Nail (*Unhas*) & *Dedeira* Transient Glare ($3.8\text{ kHz} - 6.8\text{ kHz}$):** Traditional Fado technique plucks paired steel strings upward and downward using reinforced fingernails (*unhas*). Contact piezos mounted to the spruce top or floating bridge (Schertler, K&K, Carlos Juan) capture harsh, glass-cutting treble spikes and scraping noise during rapid *trinados* and *dedilhados*.
2. **Pear-Shaped Cavity Resonance ($240\text{ Hz} - 340\text{ Hz}$):** Unlike flat-waisted guitars, the curved pear soundbox concentrates low-mid air resonance squarely between $240\text{ Hz}$ and $340\text{ Hz}$, triggering hollow boxy coloration and stage monitor feedback.
3. **Octave Course Separation & *Rubato* Dynamics:** Fado relies deeply on expressive *rubato* phrasing (whisper-soft passages surging into dramatic chords). Heavy compression suffocates this musical breath, while zero limiting risks digital overs on sharp *rasgados*.

---

## 2. DSP Signal Chain & Processing Topology

```
Guitarra Portuguesa In (Floating-Bridge Piezo / Soundboard Contact Transducer)
   │
   ▼
[ High-Z 1MΩ Buffer & High-Pass Filter (Lisboa: 125 Hz | Coimbra: 105 Hz, 18 dB/oct) ]
   │
   ▼
[ Fast Transient Peak Limiter (Attack: 0.6 ms) ] (Clamps sharp unha pluck spikes softly)
   │
   ▼
[ Surgical Pear-Body EQ ]
   ├── Band 1: Cavity Boom Notch @ 275 Hz (Q = 6.0, -7.0 dB - Clears boxy stage boom)
   ├── Band 2: Dynamic Nail Glare De-Harsher (Clamps 4.6 kHz - 6.4 kHz spikes)
   └── Band 3: Wooden Chest Polish (+2.0 dB @ 360 Hz - Restores rosewood warmth)
   │
   ▼
[ Luthier Pear-Soundbox IR Convolution ] (European Spruce / Rosewood with Neumann KM184 Mic)
   │
   ▼
[ Transparent Slow-Attack Optical Comp (2.1:1, Attack: 28 ms) ] ──► [ Wood Room / Stone Hall ] ──► Out
```

---

## 3. Parameter Specifications

| Module | Parameter | Lisboa Model | Coimbra Model | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Input Filter**| High-Pass Filter | `125 Hz` (18 dB/oct)| `105 Hz` (18 dB/oct) | Removes body thumps while retaining $C_3$ ($130.8\text{ Hz}$). |
| **Nail Limiter**| Attack / Ceiling | `0.6 ms` / `-4.0 dBFS`| `0.8 ms` / `-4.5 dBFS`| Softens abrupt *unha* upward/downward plucks cleanly. |
| **Pear Notch** | Freq / Q / Gain | `285 Hz` / `Q=6.0` / `-7 dB`| `255 Hz` / `Q=6.0` / `-6.5 dB`| Eliminates hollow pear-chamber resonance and monitor feedback. |
| **Glare Tamer** | Dynamic EQ Dip | `4.8 kHz` (`-4.5 dB`)| `4.4 kHz` (`-3.5 dB`) | Smooths piercing acrylic/natural nail bite on unison $B_4 / A_4$ pairs.|
| **Body IR** | Impulse Response | `Lisboa_Spruce_KM184.wav`| `Coimbra_Coles_4038.wav`| Restores warm concert hall microphone bloom onto contact piezos. |
| **Optical Comp**| Ratio / Attack | `2.0:1` / `30 ms` | `2.2:1` / `25 ms` | Maintains wide Fado expressive *rubato* dynamics. |
| **Air Shelf** | Freq / Gain | `11.5 kHz` / `+1.5 dB`| `10.5 kHz` / `+2.0 dB`| Preserves delicate octave bell-like chime without harshness. |
| **Reverb** | Type / Decay / Mix| `Alfama Tavern` / `1.5 s` / `20%`| `Stone Cloister` / `2.1 s` / `24%`| Authentic Portuguese tavern acoustics vs. majestic Coimbra halls. |

---

## 4. Factory Scene Presets

### Scene A: Fado de Lisboa Tradicional (Carlos Paredes Brilliance)
- **Concept:** Sparkling, articulate, crystalline Lisbon tone balancing piercing rapid *trinados* with intimate wooden soundboard warmth.
- **EQ & IR:** `HPF = 125 Hz`, `Lisboa_Spruce_KM184.wav` IR, pear notch @ `285 Hz`, dynamic nail glare dip @ `4.8 kHz`.
- **Space:** Intimate Wooden Alfama Tavern Room (`1.5 s`, `20%` mix).

### Scene B: Fado de Coimbra Encorpado (Deep Serenata Warmth)
- **Concept:** Dark, emotional, resonant Coimbra serenade voice tuned lower ($C_3 - A_4$) with rich ribbon-mic low-mid projection.
- **EQ & IR:** `HPF = 105 Hz`, `Coimbra_Coles_4038.wav` ribbon IR, chest warmth `+2.5 dB @ 330 Hz`, smooth rolloff above `9.5 kHz`.
- **Space:** Ancient Stone University Cloister (`2.2 s`, `24%` mix).

### Scene C: Guitarra Portuguesa Estéreo Moderna (World Music / Chainho)
- **Concept:** Polished concert-stage stereo sound utilizing subtle micro-detuning to showcase the 12-string octave courses in large venues.
- **Modulation & Space:** Micro-stereo widener (`+4 cents` Left, `-4 cents` Right strictly above `300 Hz`) + Studio Plate Reverb (`2.0 s`, `22%` mix).

### Scene D: Fado Ambiental com Reverb de Catedral (Contemporary Soundtrack)
- **Concept:** Cinematic contemporary Fado atmosphere transforming solitary variations (*variações*) into floating cathedral echo landscapes.
- **Delay & Space:** Modulated Stereo Dotted-8th Delay (`430 ms`, `28%` feedback) into Cathedral Hall (`4.5 s`, `34%` mix).

---

## 5. Hardware Setup & Mapping

### Tank-G (v1 / v2) Control Assignments
- **Footswitch A:** Scene A (Fado de Lisboa) / Scene B (Fado de Coimbra).
- **Footswitch B:** Scene C (Estéreo Moderna).
- **Footswitch C:** Scene D (Fado Ambiental) / Chromatic Tuner (essential for maintaining 12-string *leque* unison/octave tuning on stage!).
- **Knob 1 (EQ):** Sweepable Pear Cavity Notch (`220 Hz` to `340 Hz`) for live stage feedback removal.
- **Knob 2 (COMP):** Nail Transient Peak Limiter & Optical warmth.
- **Knob 3 (REVERB):** Acoustic Room & Cathedral balance.

### Tank-B Control Assignments
- Players performing accompanying *Viola Baixo* or deep Coimbra *C3* arrangements gain clean low-mid authority and silent feedback protection using Tank-B's surgical notch filters.

### Black Box Desktop Configuration
- **High-Z 1 MΩ Input:** Essential for passive soundboard transducers (Schertler / K&K / Carlos Juan) to preserve delicate woody attack without high-end impedance collapse.
- **Balanced Direct XLR:** Sends noise-free, studio-treated acoustic tone straight to theater FOH consoles.
