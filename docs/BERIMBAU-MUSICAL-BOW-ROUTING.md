# Electroacoustic Berimbau & Musical Bow Routing Guide

This guide details the Helmholtz gourd acoustics, *baqueta* wire-strike transient control, **chiado** harmonic buzz shaping, and preset configuration for the **Brazilian Berimbau** (Gunga, Médio, Viola) and single-string **Musical Bows** within UltraRig for M-VAVE hardware (Tank-B, Tank-G v1/v2, and Black Box).

---

## 1. Acoustic Physics of the Berimbau & Musical Bows

Pioneered internationally in contemporary jazz and world music by Brazilian percussion virtuoso **Naná Vasconcelos**, the **Berimbau** consists of a curved *biriba* wooden bow strung with tensioned steel wire (*arame*) coupled to a hollowed dried gourd (*cabaça*). Despite having only a single string, its timbral vocabulary rivals complex synthesizers through dynamic **Helmholtz resonator modulation**.

```
Berimbau Ensemble Voices:
 ├── Gunga (Low):   Deep gourd (~110 Hz - 140 Hz fundamental)  ──► Rhythmic anchor (Toque de Angola)
 ├── Médio (Mid):   Medium gourd (~140 Hz - 190 Hz)             ──► Complementary rhythmic counterpoint
 └── Viola (High):  Small gourd (~190 Hz - 280 Hz)              ──► Rapid melodic solo repiques

Sound Articulations:
 ├── Som Solto (Open):   Full wire resonance + natural gourd harmonic sweep (320 Hz - 620 Hz)
 ├── Som Preso (Stopped): Stone/copper dobrão pressed firmly (+2 or +3 semitones)
 └── Som Chiado (Buzz):  Light dobrão contact creating shimmering upper-mid buzz (1.8 kHz - 4.8 kHz)
```

### 1.1 Critical Electroacoustic Obstacles

1. **Extreme *Baqueta* Strike Transients:** Striking taut bare steel wire directly with a hardwood stick (*baqueta*) generates sharp instantaneous spikes ($2.5\text{ kHz} - 5.5\text{ kHz}$) that easily clip audio interfaces and sound piercing on contact piezo discs attached to the gourd.
2. **Fixed Cabaça Resonance vs. Organic Abdomen Wah:** Moving the open *cabaça* away from and tightly against the player's stomach continuously sweeps the gourd's Helmholtz resonant peak between $320\text{ Hz}$ and $620\text{ Hz}$—creating an organic **vocal wah-wah effect**. Applying overly wide static mid-cuts destroys this natural expression! Instead, use a narrow surgical notch ($Q = 8.0$) *only* on localized stage feedback spikes while leaving the sweep zone alive.
3. **Contact Piezo Dryness & Stage Bleed:** While contact discs on the *cabaça* reject loud *atabaque* and *pandeiro* bleed inside Capoeira *rodas*, they sound boxy and lack the crisp *caxixi* rattle air captured by external condenser microphones.

---

## 2. DSP Signal Chain & Processing Topology

```
Berimbau In (Contact Cabaça Piezo OR Internal Clip-On Mic)
   │
   ▼
[ High-Z 1MΩ Buffer & High-Pass Filter (Gunga: 75 Hz | Viola: 135 Hz, 24 dB/oct) ]
   │
   ▼
[ Fast FET Peak Limiter (Attack: 0.4 ms) ] (Clamps violent baqueta steel-wire hits)
   │
   ▼
[ Surgical Berimbau EQ ]
   ├── Narrow Feedback Notch (Q = 8.0 @ Venue Monitor Howl Peak, preserving 320-620 Hz wah sweep!)
   ├── Dynamic Wire Clack Dip: -3.5 dB @ 3.2 kHz (Tames harsh metallic contact piezo spikes)
   └── Caxixi & Chiado Air Polish: +2.0 dB @ 8.5 kHz (Brings out basket rattle shimmer)
   │
   ▼
[ Optical Sustainer Compressor (2.6:1, Attack: 18 ms) ] (Levels soft chiado buzz with loud open hits)
   │
   ▼
[ Studio Ribbon / Condenser Distance IR Convolution ] (Coles 4038 / Neumann U47 Room Blend)
   │
   ▼
[ Optional Dub Analog Sub-Octave (-12 st) + Tape Delay & Hall Space ] ──► Stereo Out
```

---

## 3. Parameter Specifications

| Module | Parameter | Gunga / Médio | Viola Solista | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Input Filter**| High-Pass Filter | `75 Hz` (24 dB/oct) | `135 Hz` (24 dB/oct)| Removes hand-grip bumps while keeping deep Gunga weight. |
| **Peak Limiter**| Attack / Ceiling | `0.5 ms` / `-3.5 dBFS`| `0.4 ms` / `-3.5 dBFS`| Eliminates harsh digital overs on energetic *baqueta* strikes. |
| **Stage Notch** | Freq / Q / Gain | `290 Hz` / `Q=8.0` / `-6 dB`| `420 Hz` / `Q=8.0` / `-6 dB`| Controls static monitor feedback without killing abdomen wah sweep. |
| **Wire Tamer** | Dynamic EQ Dip | `3.1 kHz` (`-3.5 dB`)| `3.5 kHz` (`-4.0 dB`)| Softens nasal metallic contact piezo brightness. |
| **Chiado Air** | High Shelf | `8.5 kHz` / `+1.5 dB` | `9.5 kHz` / `+2.5 dB` | Highlights delicate *som chiado* buzz and *caxixi* shimmer. |
| **Optical Comp**| Ratio / Attack | `2.6:1` / `18 ms` | `2.8:1` / `12 ms` | Brings intricate quiet *chiado* patterns forward alongside open hits. |
| **Distance IR** | Impulse Response | `U47_Gourd_Room.wav` | `KM184_Perc_Close.wav`| Adds natural air around dry glued contact piezo discs. |
| **Reverb** | Type / Decay / Mix| `Warm Wood` / `1.4 s` / `18%`| `Stone Room` / `1.2 s` / `16%`| Intimate acoustic realism preserving tight rhythmic grooves. |

---

## 4. Factory Scene Presets

### Scene A: Berimbau Gunga Tradicional de Roda (Deep Angola Warmth)
- **Concept:** Authoritative, warm, grounded low-end *Gunga* voice capturing natural gourd wah inflections cleanly in live Capoeira or folk ensembles.
- **EQ & IR:** `HPF = 75 Hz`, `U47_Gourd_Room.wav` IR, gentle optical leveling (`2.4:1`), subtle `290 Hz` stage notch.
- **Space:** Warm Wooden Studio Room (`1.3 s`, `16%` mix).

### Scene B: Berimbau Viola Solista Articulado (Crisp *Repiques* & *Chiado*)
- **Concept:** Lightning-fast transient response highlighting virtuosic *repiques*, rapid rhythmic syncopations, and metallic *chiado* buzz textures.
- **Dynamics & EQ:** `HPF = 135 Hz`, ultra-fast `0.4 ms` peak limiter, `CHIADO_AIR = +2.5 dB @ 9.5 kHz`, `2.8:1` optical leveling.
- **Space:** Crisp Wood Chamber (`1.1 s`, `14%` mix).

### Scene C: World Fusion Ambient & Delay Echo (Naná Vasconcelos Style)
- **Concept:** Cinematic world-jazz soundscape weaving percussive berimbau *chiado* and *caxixi* accents into hypnotic stereo echoes and cathedral space.
- **Delay & Space:** Stereo Dotted-8th Modulated Tape Delay (`390 ms`, `32%` feedback, high-cut damped at `4.5 kHz`) + Concert Hall Reverb (`3.2 s`, `28%` mix).

### Scene D: Electro-Berimbau Dub Sub-Bass Octave (Experimental Electronic)
- **Concept:** Transforms a single steel *arame* bow into a pounding sub-bass dub synthesizer paired with splashing 6G15 spring tanks!
- **Pitch & FX:** Analog CMOS Sub-Octave Divider (`-12 st` blended at `55%` strictly on low *som solto* notes) $\to$ Echoplex Tape Echo (`340 ms`, `48%` feedback) + Dub Spring Tank (`2.6 s`).

---

## 5. Hardware Setup & Mapping

### Tank-B Control Assignments
- **Built for Gunga & Dub Bass:** Tank-B handles deep Gunga fundamentals (`~110 Hz`) and Scene D's `-12 st` sub-octave dub synthesizer effortlessly without muddying low frequencies!
- **Footswitch 1:** Scene A (Gunga Tradicional) / Scene B (Viola Solista).
- **Footswitch 2:** Scene C (Naná Ambient Echo) / Scene D (Dub Sub-Octave).

### Tank-G (v1 / v2) Control Assignments
- Disable amp/cabinet guitar simulations (flat preamp bypass) and map:
  - **Knob 1 (COMP):** Peak Limiter & *Chiado* Leveler sensitivity.
  - **Knob 2 (DELAY):** World-Fusion Tape Echo Feedback & Time.
  - **Knob 3 (REVERB):** Acoustic Room / Dub Spring mix.

### Black Box Desktop Configuration
- **High-Z 1 MΩ Buffer:** Mandatory for bare contact piezo discs glued directly to the *cabaça* to avoid thin, tinny low-end impedance loading.
- **Dual-Source Blending:** Blend a *cabaça* contact piezo (Input L, great for feedback rejection) with an overhead *caxixi* mini-condenser mic (Input R) directly to stereo balanced XLR PA feeds!
