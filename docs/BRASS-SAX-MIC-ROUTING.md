# Brass & Saxophone (Clip-On Mic & Live FX) Routing Guide

This guide details horn acoustics, **wind-blast & key-clack filtering**, close-mic **"bell honk" de-harshing** ($1.8\text{ kHz} - 3.6\text{ kHz}$), **RCA/Coles Ribbon Mic IR convolution**, and fusion FX presets for **Saxophones**, **Trumpets**, and **Trombones** using clip-on microphones within UltraRig for M-VAVE hardware (Black Box, Tank-G v1/v2, and Tank-B).

---

## 1. Acoustic Profile & Clip-On Microphone Physics

Amplifying horns live via bell-mounted clip-on condenser microphones (such as the DPA 4099, Shure Beta 98H/C, or Audio-Technica Pro 35) places the capsule merely inches away from extreme sound pressure levels ($125 - 135+\text{ dB SPL}$):

```
Saxophone (Alto / Tenor / Bari): Sound radiates from BOTH the bell AND open side tone-holes
   └── Close clip-on captures sharp reed buzz (2-3.5 kHz) & padded key thumps (< 110 Hz)

Trumpet / Trombone: 100% directional energy fires straight out the brass bell
   └── Extreme transient pressure + piercing metallic glare (2.2-4.8 kHz) + air blasts
```

### 1.1 Critical Live Reinforcement Challenges

1. **Phantom Power & Line-Level Preamp Staging:** Clip-on condenser mics require $48\text{ V}$ phantom power or a dedicated battery belt-pack preamp *before* entering UltraRig's $1/4\text{"}$ input. Keep belt-pack pads engaged (`-10 dB` or `-20 dB`) so loud brass hits never clip UltraRig's input ADCs.
2. **Air-Blast Plosives & Key Clatter ($< 110\text{ Hz}$):** Rapid breath attacks and heavy sax key-pad snaps generate sub-audible air thumps that steal headroom unless blocked by a steep 24 dB/oct High-Pass Filter.
3. **Close-Mic "Bell Honk" & Nasal Bite ($1.8\text{ kHz} - 3.8\text{ kHz}$):** Small electret condenser capsules placed inside the horn's direct soundbeam exhibit unnatural, harsh upper-midrange glare compared to classic studio brass recordings captured two feet away with dark ribbon microphones (RCA 44BX, Coles 4038, Royer R-121).

---

## 2. DSP Signal Chain & Processing Topology

```
Clip-On Horn Mic ──► [ External Phantom / Wireless Preamp (-15 dB Pad) ] ──► UltraRig Input
                                                                                   │
   ┌───────────────────────────────────────────────────────────────────────────────┘
   ▼
[ Stage Bleed Noise Gate ] (Rejects loud drum kit / guitar cab bleed when horn rests)
   │
   ▼
[ Steep Wind-Blast High-Pass Filter (Trumpet/Alto: 120 Hz | Tenor: 95 Hz | Bari/Trombone: 60 Hz) ]
   │
   ▼
[ Fast FET 1176-Style Peak Limiter (Attack: 0.5 ms) ] (Tames sudden fortissimo horn stabs)
   │
   ▼
[ Surgical Bell Honk EQ + Ribbon-Mic Distance IR Convolution ]
   ├── Dynamic Bell Glare Dip: -4.0 dB @ 2.8 kHz (Smooths harsh piercing trumpet/sax squawk)
   └── Ribbon Distance IR: Coles_4038_Horn_2ft.wav (Restores warm smoky jazz room timber)
   │
   ▼
[ Fusion FX Engine (Optional Miles Davis Wah / Brecker Harmonizer / Tape Delay / Hall Reverb) ] ──► Out
```

---

## 3. Parameter Specifications

| Module | Parameter | Trumpet / Alto Sax | Tenor / Bari / Trombone | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Noise Gate** | Threshold / Hold | `-34 dBFS` / `45 ms` | `-36 dBFS` / `50 ms` | Blocks stage snare and cymbal bleed into the horn bell mic. |
| **Wind HPF** | High-Pass Filter | `125 Hz` (24 dB/oct) | `65 - 95 Hz` (24 dB/oct)| Eliminates breath plosives and key clunks cleanly. |
| **FET Limiter**| Ratio / Attack | `8:1` / `0.5 ms` | `6:1` / `0.8 ms` | Catches $+130\text{ dB}$ close-mic peaks before harsh clipping. |
| **Bell Honk** | Dynamic EQ Dip | `3.1 kHz` (`-4.5 dB`)| `2.4 kHz` (`-3.5 dB`) | Eliminates close-mic nasal metallic brass harshness. |
| **Body Warmth**| Low-Mid Shelf | `380 Hz` / `+2.0 dB` | `220 Hz` / `+2.5 dB` | Adds velvety wooden/brass body missing from tight bell mics. |
| **Ribbon IR** | Impulse Response | `RCA_44BX_Horn.wav` | `Coles_4038_Room.wav` | Simulates warm classic studio distance miking over dry condensers.|
| **Optical Comp**| Ratio / Release | `2.8:1` / `160 ms` | `3.0:1` / `180 ms` | Smooths quiet subtone breath lines cleanly beside loud solos. |
| **Reverb** | Type / Decay / Mix| `Studio Plate` / `2.0 s` / `22%`| `Jazz Room` / `1.6 s` / `20%`| Lush acoustic depth without washing out fast staccato riffs. |

---

## 4. Factory Scene Presets

### Scene A: Warm Jazz Tenor Sax (Coles 4038 Ribbon IR)
- **Concept:** Transforms harsh, bright stage clip-on mics into a smoky, dark, vintage Blue Note Records studio tenor saxophone tone!
- **EQ & IR:** `HPF = 95 Hz`, `Coles_4038_Room.wav` ribbon IR, dynamic dip @ `2.4 kHz`, gentle optical leveling (`2.5:1`).
- **Space:** Warm Wooden Jazz Club Reverb (`1.7 s`, `22%` mix).

### Scene B: Miles Davis Fusion Wah-Trumpet (*Bitches Brew* / *Tutu*)
- **Concept:** Electrified 1970s/80s jazz-fusion horn voice featuring dynamic Yellow Halo CryBaby wah sweeps, warm tape echoes, and gritty tube preamp edge!
- **FX Chain:** `INDUCTOR_CORE = YELLOW_HALO` (Envelope or Expression pedal driven) $\to$ mild Tweed preamp grit (`25%`) $\to$ Echoplex Tape Delay (`390 ms`, `35%` feedback) + 6G15 Spring Tank.

### Scene C: Funk Brass Section Tight Punch (Tower of Power Section)
- **Concept:** Razor-sharp, unified live funk/pop horn stabs engineered to cut cleanly through loud rock bands without fatiguing PA audiences.
- **Dynamics & EQ:** Aggressive FET 1176 peak limiting (`12:1`), `HPF = 120 Hz`, dynamic dip @ `3.1 kHz`, tight room ambiance (`0.9 s`, `12%` mix).

### Scene D: Michael Brecker Synth-Harmonizer Sax Lead (Choir Chords)
- **Concept:** Turns a single acoustic saxophone into a soaring 3-part polyphonic horn section or EWI-style electronic synth lead!
- **FX Chain:** Intelligent 2-Voice Diatonic Harmonizer (`+3rd Left` / `-4th Right` or `-12 st` sub-baritone octave) $\to$ Dimension Stereo Chorus + Dotted-8th Ping-Pong Delay.

---

## 5. Hardware Setup & Mapping

### Black Box Desktop Configuration
- **Low-Noise Stage Interface:** Connect your horn's wireless receiver or phantom battery pack directly into Black Box, using balanced XLR Direct Out to send studio-polished Ribbon IR + FX tone straight to the live soundboard (no external sound-engineer EQ rescue needed!).
- **Expression Pedal 1:** Foot-controlled CryBaby wah sweeps on Trumpet/Trombone solos (Scene B) OR continuous Wet Mix control swelling Ambient Harmonizer chords (Scene D)!

### Tank-G (v1 / v2) Control Assignments
- Bypass guitar cab IRs (load dedicated Ribbon Mic Distance IR instead!) and map:
  - **Footswitch A:** Scene A (Warm Jazz Ribbon Horn) / Scene B (Miles Wah Fusion).
  - **Footswitch B:** Scene D (Brecker Diatonic Harmonizer).
  - **Knob 1 (GATE):** Stage Bleed Noise Gate threshold.
  - **Knob 2 (MOD / WAH):** Wah Sensitivity / Harmonizer Blend.
  - **Knob 3 (REVERB / DELAY):** Studio Tape Echo & Plate Reverb mix.

### Tank-B Control Assignments
- **Baritone Saxophone, Bass Clarinet & Tuba Power:** Low brass and reed players reaching $B\flat_1$ / $C_1$ ($58\text{ Hz} - 33\text{ Hz}$) gain massive, punchy, feedback-free sub-bass definition and analog synth octave tracking on Tank-B!
