# Electric Viola & Baritone Octave Violin Routing Guide

This guide details alto string formants ($350\text{ Hz} - 680\text{ Hz}$), bridge piezo nasal suppression, **Tertis / Gasparo da Salò** body IR convolution, and preset configuration for **4/5-String Electric Violas** and **Baritone Octave Violins (*Oktavgeige*)** within UltraRig for M-VAVE hardware (Tank-G v1/v2, Tank-B, and Black Box).

---

## 1. Acoustic Profile & Bowed Physics of the Alto & Baritone Register

Sitting warmly between the piercing soprano brilliance of the violin and the deep bass resonance of the cello, the **Viola** and the **Octave Violin** possess velvety, melancholic alto/baritone timbres that suffer severely when plugged directly into PA mixers via raw bridge piezos.

```
Orchestral Viola (Fifths):        C3 (130.8 Hz) | G3 (196 Hz) | D4 (293.7 Hz) | A4 (440 Hz)
Baritone / Octave Violin (Oktav): G2 (98.0 Hz)  | D3 (146.8 Hz)| A3 (220 Hz)   | E4 (329.6 Hz)
```

### 1.1 Critical Electroacoustic Obstacles

1. **Missing Alto Wood Formant ($350\text{ Hz} - 680\text{ Hz}$):** Because a traditional 16.5-inch viola soundbox is physically undersized for its low $C_3$ ($130.8\text{ Hz}$) fundamental, an acoustic viola obtains its smoky, vocal character from strong midrange resonances between $350\text{ Hz}$ and $680\text{ Hz}$. Direct piezos bypass these wooden modes completely, turning lush violas into thin, nasal violins!
2. **Piezo Nasal Honk ($1.6\text{ kHz} - 3.2\text{ kHz}$):** Under-saddle and bridge-mounted piezo elements (Yamaha SVV, NS Design, Barbera, Fishman V-100) accentuate abrasive upper-midrange scratch right where the human ear is most sensitive.
3. **Heavy Octave-String Bow Bite & Slow Start:** Baritone octave violins utilize heavy wound low-$G_2$ ($98\text{ Hz}$) strings that require extra bow pressure and rosin grip—producing scratchy initial friction transients ($2.8\text{ kHz} - 4.4\text{ kHz}$) before the full fundamental wave settles.

---

## 2. DSP Signal Chain & Processing Topology

```
Electric Viola / Octave Violin In (Bridge Piezo / NS Polar Transducer)
   │
   ▼
[ High-Z 1MΩ Buffer & High-Pass Filter (Viola: 95 Hz | Octave Violin: 68 Hz, 18 dB/oct) ]
   │
   ▼
[ Alto Warmth & Nasal Tamer EQ ]
   ├── Band 1: Alto Wood Chest Boost (+3.5 dB @ 440 Hz, Q = 1.4 - Restores dark wooden richness)
   ├── Band 2: Piezo Nasal Cut (-5.0 dB @ 2.3 kHz, Q = 2.6 - Eliminates bridge buzz)
   └── Band 3: Dynamic Rosin Friction Clamp (-4.0 dB @ 3.9 kHz - Smooths bow bite)
   │
   ▼
[ Concert Viola Body IR Convolution ] (Tertis 16.5" Viola OR Gasparo da Salò Mic IR)
   │
   ▼
[ Slow-Attack Optical Leveler (2.2:1, Attack: 30 ms) ] (Levels heavy C3/G2 strings vs. A4/E4 cleanly)
   │
   ▼
[ Stereo Chamber / Hall Reverb OR Fusion Delay & Mild Tube Drive ] ──► Stereo Out
```

---

## 3. Parameter Specifications

| Module | Parameter | Orchestral Viola | Baritone Octave Violin | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Input Filter**| High-Pass Filter | `95 Hz` (18 dB/oct) | `68 Hz` (24 dB/oct) | Clears bow-arm handling thump while keeping low $C_3$ or $G_2$. |
| **Alto Wood** | Freq / Q / Gain | `440 Hz` / `Q=1.4` / `+3.5 dB`| `360 Hz` / `Q=1.5` / `+4.0 dB`| Restores smoky, chocolatey alto resonance missing from raw piezos.|
| **Piezo Honk** | Freq / Q / Gain | `2.3 kHz` / `Q=2.6` / `-5.0 dB`| `2.1 kHz` / `Q=2.4` / `-4.5 dB`| Removes harsh, tinny bridge transducer nasal coloration. |
| **Rosin Clamp**| Dynamic EQ Dip | `3.9 kHz` (`-4.0 dB`)| `3.6 kHz` (`-4.0 dB`) | Smooths scratchy heavy-string bow starts smoothly. |
| **Body IR** | Impulse Response | `Tertis_165_Viola.wav` | `Salò_Warm_CelloBlend.wav`| Injects classical concert box bloom onto solid-body electric violas.|
| **Optical Comp**| Ratio / Attack | `2.2:1` / `30 ms` | `2.8:1` / `22 ms` | Evens string-to-string volume jumps without killing bow phrasing.|
| **Reverb** | Type / Decay / Mix| `Chamber Hall` / `2.4 s` / `25%`| `Studio Room` / `1.5 s` / `18%`| Intimate quartet hall vs. tight punchy rhythm groove. |

---

## 4. Factory Scene Presets

### Scene A: Orchestral Concert Viola IR (Tertis Alto Warmth)
- **Concept:** Converts any solid-body electric viola into a velvety, resonant 16.5-inch acoustic Tertis concert viola.
- **EQ & IR:** `HPF = 95 Hz`, `+3.5 dB @ 440 Hz`, `-5.0 dB @ 2.3 kHz`, `Tertis_165_Viola.wav` IR.
- **Space:** Golden Chamber Concert Hall (`2.4 s`, `25%` mix) with `28 ms` pre-delay.

### Scene B: Baritone Octave Violin Groove (Wood Viper / Funk Arco)
- **Concept:** Punchy, percussive baritone groove tailored for rhythmic *chopping*, pizzicato basslines, and dark contemporary string riffs down to $G_2$ ($98\text{ Hz}$).
- **Dynamics & EQ:** `HPF = 68 Hz`, tighter `2.8:1` optical leveling, subtle `120 Hz` warmth push (`+2.5 dB`), crisp transient attack clarity.
- **Space:** Tight Studio Wood Room (`1.1 s`, `14%` mix).

### Scene C: Chamber Quartet Dark Satin (Intimate Melancholy)
- **Concept:** Deeply warm, dark, cinematic satin string tone inspired by intimate acoustic film scores and string quartets.
- **EQ & IR:** Coles 4038 dark ribbon mic contour rolling highs gently above `6.5 kHz`, smooth rosin clamp at `3.6 kHz`.
- **Space:** Wooden Chamber Reverb (`2.1 s`, `24%` mix).

### Scene D: Electric Viola Fusion Delay & Hall (Laurie Anderson / Prog Lead)
- **Concept:** Singing, ambient electric viola lead blending mild Dumble/Tube Screamer warmth, steep speaker LPF (`3.8 kHz`), and vast stereo echoes.
- **FX Chain:** Smooth Tube Overdrive (`32%`) $\to$ Cabinet LPF (`3.8 kHz` eliminating bow fizz!) $\to$ Dotted-8th Stereo Delay (`410 ms`, `30%` feedback) + Shimmer Hall.

---

## 5. Hardware Setup & Mapping

### Tank-G (v1 / v2) Control Assignments
- **Footswitch A:** Scene A (Orchestral Viola IR) / Scene B (Octave Violin Groove).
- **Footswitch B:** Scene C (Chamber Quartet Dark Satin).
- **Footswitch C:** Scene D (Fusion Delay & Hall) / Quick Tuner.
- **Knob 1 (EQ / ALTO):** Sweeps `ALTO_WOOD_WARMTH` (`+0 dB` to `+6 dB` around `420 Hz`).
- **Knob 2 (DE-HARSH):** Piezo Honk & Rosin Friction smoothing.
- **Knob 3 (REVERB):** Chamber Hall & Delay wet balance.

### Tank-B Control Assignments
- Players performing on 5-string electric violas or Baritone Octave Violins ($G_2 = 98\text{ Hz}$ / $C_2 = 65.4\text{ Hz}$ sub-octave pickups) gain unmatched low-end clarity, optical sustain, and `-12 st` cello/contrabass tracking on Tank-B!

### Black Box Desktop Configuration
- **High-Z 1 MΩ Input:** Mandatory for passive piezo viola pickups (Realist / Barbera / Fishman) to retain lush `350 Hz - 680 Hz` alto wood body without impedance thinning.
- **Expression Pedal 1:** Morph smoothly between pure acoustic Chamber Viola (Scene A) and soaring Overdriven Fusion Lead (Scene D) mid-performance!
