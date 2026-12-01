# Autoharp, Hammered Dulcimer & Mountain Dulcimer Routing Guide

This guide details multi-course steel-string physics, **felt chord-bar noise rejection**, **wooden hammer transient limiting**, trapezoidal cavity notch filtration, and preset architecture for **Autoharp**, **Hammered Dulcimer**, and **Appalachian Mountain Dulcimer** within UltraRig for M-VAVE hardware (Tank-G v1/v2, Tank-B, and Black Box).

---

## 1. Acoustic Profiles & Transducer Challenges

Folk multi-string zithers share brilliant steel-string harmonics, yet each presents distinct mechanical transients and acoustic chamber behaviors when amplified with contact piezos or magnetic pickups:

```
36-String Autoharp:      F2 (87.3 Hz) -> C6 (1046.5 Hz) | Felt chord-bar thuds (< 120 Hz)
Hammered Dulcimer:       G2 (98.0 Hz) -> D6 (1174.7 Hz) | Sharp wooden hammer transients (3.5 - 7.5 kHz)
Mountain Dulcimer (DAD): D3 (146.8 Hz)-> D4/A4          | Modal drone balance + doubled melody course sparkle
```

### 1.1 Critical Electroacoustic Obstacles

1. **Autoharp Felt Chord-Bar Mechanical Thumps ($< 120\text{ Hz}$):** Engaging and releasing spring-loaded wooden/plastic chord bars slaps felt pads against 36 steel strings simultaneously. Contact transducers mounted to the soundboard pick up heavy sub-120 Hz mechanical thumps that muddy live PA mixes unless aggressively high-pass filtered.
2. **Hammered Dulcimer Mallet Transient Spikes ($3.5\text{ kHz} - 7.5\text{ kHz}$):** Striking double/triple steel string courses with carved hardwood hammers generates razor-sharp instantaneous transients with massive crest factors. Without ultra-fast peak limiting, piezo pickups clip violently and sound piercing.
3. **Trapezoidal Soundbox Cavity Boom ($180\text{ Hz} - 290\text{ Hz}$):** Both Autoharps and Hammered Dulcimers contain wide, shallow hollow spruce cavities that howl easily at stage monitor volumes around $200\text{ Hz} - 260\text{ Hz}$.
4. **Over-Sustaining Sympathetic Wash:** Because unmuted courses ring continuously on Hammered Dulcimers, excessive heavy compression or long muddy reverbs turn rapid melodies into washed-out noise.

---

## 2. DSP Signal Chain & Processing Topology

```
Autoharp / Dulcimer In (Contact Piezo / Magnetic Strip / Internal Condenser)
   │
   ▼
[ High-Z 1MΩ Buffer & Steep High-Pass Filter (Autoharp: 115 Hz | Dulcimer: 85 Hz, 24 dB/oct) ]
   │ (Eliminates felt chord-bar mechanical thuds cleanly)
   ▼
[ Fast FET Peak Limiter (Attack: 0.4 ms) ] (Clamps explosive wooden hammer transients)
   │
   ▼
[ 4-Band Parametric Surgical EQ ]
   ├── Band 1: Cavity Boom Notch @ 225 Hz (Q = 6.0, -7.0 dB - Stops stage monitor howl)
   ├── Band 2: Dynamic Hammer/Pick De-Harsher (Clamps 4.2 kHz - 6.5 kHz spikes)
   ├── Band 3: Woody Warmth Shelf (+2.0 dB @ 320 Hz - Restores spruce box body)
   └── Band 4: Silky Air Polish (+1.5 dB @ 11 kHz)
   │
   ▼
[ Studio Microphone & Folk Body IR Convolution ] (Coles 4038 Ribbon / KM184 Pair)
   │
   ▼
[ Gentle Optical Leveller (2.2:1) ] ──► [ Acoustic Abbey / Wood Room Reverb ] ──► Stereo Output
```

---

## 3. Parameter Specifications

| Module | Parameter | Autoharp | Hammered / Mtn Dulcimer | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Input Filter**| High-Pass Filter | `115 Hz` (24 dB/oct) | `85 Hz` (18 dB/oct) | Rejects felt chord-bar slams and stand vibrations. |
| **Peak Limiter**| Attack / Ceiling | `0.8 ms` / `-4.0 dBFS`| `0.4 ms` / `-3.5 dBFS`| Clamps sharp hardwood hammer & pick transients. |
| **Box Notch** | Freq / Q / Gain | `225 Hz` / `Q=6.0` / `-7 dB`| `240 Hz` / `Q=5.5` / `-6.5 dB`| Eliminates trapezoidal soundbox feedback boom. |
| **De-Harsher** | Dynamic Dip | `3.8 kHz` (`-3.5 dB`)| `4.8 kHz` (`-4.5 dB`) | Softens abrasive wooden mallet strike glare. |
| **Wood Warmth** | Freq / Gain | `340 Hz` / `+2.0 dB` | `300 Hz` / `+2.5 dB` | Adds natural acoustic wood presence. |
| **Mic / Body IR**| Impulse Response | `Autoharp_KM184.wav` | `Dulcimer_Spruce_Pair.wav`| Converts raw contact piezos into spacious studio miking. |
| **Optical Comp**| Ratio / Attack / Rel | `2.4:1` / `18 ms` / `120 ms`| `2.0:1` / `25 ms` / `140 ms`| Preserves shimmering unmuted note decay smoothly. |
| **Reverb** | Type / Decay / Mix | `Wood Studio` / `1.5 s` / `20%`| `Celtic Abbey` / `2.2 s` / `24%`| Places crisp string washes into natural acoustic space. |

---

## 4. Factory Scene Presets

### Scene A: Appalachian Mountain Dulcimer Clarity (Jean Ritchie / Modal Drone)
- **Concept:** Intimate, warm, singing modal drone tone balancing thick open-D drones with crisp doubled-melody courses.
- **EQ & IR:** `HPF = 110 Hz`, notch @ 245 Hz, `Dulcimer_Spruce_Pair.wav` IR, gentle optical leveling (`2.0:1`).
- **Space:** Intimate Wooden Cabin Room (`1.3 s`, `18%` mix).

### Scene B: Hammered Dulcimer Percussive Bloom (Celtic & Folk Concert)
- **Concept:** Explosive dynamic clarity for rapid multi-course hammer runs without harsh brittle spikes or muddy bass ringing.
- **Dynamics & EQ:** Ultra-fast `0.4 ms` hammer limiter, dynamic de-harsher clamping `4.8 kHz`, subtle stereo micro-widening (`+4/-4 cents`).
- **Space:** Stone Abbey Concert Reverb (`2.4 s`, `26%` mix) with `30 ms` pre-delay.

### Scene C: Vintage Carter Family Autoharp (Maybelle Carter Fingerpicking)
- **Concept:** Classic golden-era country/folk autoharp voice rejecting distracting felt bar clunks while delivering warm, punchy chord rhythms.
- **Filtering & Tape:** Steep `HPF = 120 Hz` eliminating mechanical bar noise, subtle vintage tape saturation (`15%` warmth), `Autoharp_KM184.wav` IR.
- **Space:** Vintage Studio Plate (`1.6 s`, `18%` mix).

### Scene D: Celtic Ambient Dulcimer Reverb Cloud (Soundtrack & World)
- **Concept:** Dreamy, ethereal soundtrack texture turning hammered dulcimer notes into cascading crystalline ambient atmospheres.
- **Space:** Stereo Modulated Ping-Pong Delay (`dotted 8th`, `430 ms`, `30%` feedback) feeding Shimmer Cathedral Reverb (`5.0 s`, `36%` mix).

---

## 5. Hardware Setup & Mapping

### Tank-G (v1 / v2) Control Assignments
- **Footswitch A:** Scene A (Mountain Dulcimer) / Scene B (Hammered Dulcimer Bloom).
- **Footswitch B:** Scene C (Vintage Autoharp).
- **Footswitch C:** Scene D (Ambient Dulcimer Cloud) / Quick Tuner.
- **Knob 1 (EQ):** Sweepable Soundbox Notch (`180 Hz` to `300 Hz`) for live stage feedback removal.
- **Knob 2 (COMP):** Hammer Limiter / Optical Sustain level.
- **Knob 3 (REVERB):** Acoustic Abbey / Studio Hall ambient balance.

### Tank-B Control Assignments
- Hammered dulcimer players running extended-bass 17/16 or 16/15 instruments down to $G_2 / F_2$ gain remarkable clean low-end fidelity and notch-feedback stability from Tank-B's transparent compressor and 1024-sample body IR slot.

### Black Box Desktop Configuration
- **Dual-Pickup Stereo Mixing (For Hammered Dulcimers):** Plug Treble Bridge Piezo into Input L and Bass Bridge Piezo into Input R (1 MΩ High-Z), allowing independent panning and stereo EQ across both sides of the dulcimer!
- **Balanced XLR Outputs:** Delivers pure, studio-quiet acoustic sound cleanly to venue FOH consoles.
