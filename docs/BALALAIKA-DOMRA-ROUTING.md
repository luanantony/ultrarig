# Balalaika & Domra Electroacoustic (Triangular & Bowl Lute) Routing Guide

This guide outlines Ultrarig signal-chain routing, triangular/bowl soundbox cavity feedback control, rapid *tremolo* pick-click smoothing, low-register Contrabass Balalaika sub conditioning, and hardware preset mappings for **Prima/Secunda/Contrabass Balalaikas** and **3/4-string Domras**.

---

## Acoustic Physics & Triangular vs. Bowl Lute Behavior

Traditional Russian folk plucked instruments construct resonant soundboxes with sharp geometry and unusually taut, short-scale steel/nylon strings:

- **Triangular Balalaika Box Resonance ($195\text{ Hz} - 310\text{ Hz}$ Prima / $65\text{ Hz} - 125\text{ Hz}$ Contrabass):** A Prima Balalaika's shallow triangular spruce-and-maple body projects bright midrange snap with a focused cavity peak around $220\text{ Hz}-285\text{ Hz}$. By contrast, a massive **Contrabass Balalaika** resting on a floor spike outputs thunderous sub-bass ($41\text{ Hz}-110\text{ Hz}$) prone to stage monitor runaway.
- **Domra Round-Bowl Overtones ($180\text{ Hz} - 260\text{ Hz}$):** Like a Russian mandolin-lute (`E–A–D` or `G–D–A–E`), a Domra's curved segmented bowl focuses nasal upper-bass warmth while its flat hard pick (*mediator*) excites sharp $3.5\text{ kHz}-6.2\text{ kHz}$ string transients during sustained *tremolo* melodies.
- **Hybrid Nylon + Steel String Tension (Prima Balalaika `E4–E4–A4`):** Two unison nylon (or fluorocarbon) strings paired with one bright steel `A4` top string create mismatched attack transients under a bridge transducer — requiring gentle **optical dynamic leveling** (`2.4:1`, medium attack) plus a **dynamic $3.8\text{ kHz}-5.2\text{ kHz}$ pick smoother** so the lone steel `A4` doesn't pierce above the warm `E4` unisons.
- **Floating Wooden Bridge Piezo Honk ($1.0\text{ kHz} - 1.45\text{ kHz}$):** Contact transducers mounted on or beneath floating hardwood bridges exhibit rigid piezo chirp unless blended with **Neumann KM184 / Coles 4038 acoustic body IRs**.

---

## Recommended Ultrarig Signal Chain

```
[Floating Bridge Piezo OR Internal/Clip Condenser (DPA 4099 / Schertler)]
   │
   ▼
[Register-Specific HPF & Box Cavity Notch]
   │  Prima/Domra: HPF 115 Hz + Notch @ 225–275 Hz (-4 dB)
   │  Contrabass Balalaika: HPF 36 Hz (24 dB/oct) + Notch @ 95–125 Hz (-5 dB)
   ▼
[Bridge Quack & Tremolo Pick Smoother] ──► Bell -3.0 dB @ 1.2 kHz + Dynamic De-Click @ 4.0–5.2 kHz
   │
   ▼
[Wood Body Studio Mic IR Loader] ──► Neumann KM184 + U47/Coles 4038 Pair (75–85% Wet)
   │
   ▼
[Optical Dynamics Leveler] ──► Ratio 2.4:1, Attack 18–26 ms (evens nylon/steel string blend!)
   │
   ▼
[Natural Concert Hall Reverb] ──► 1.8 s - 3.0 s, Wet HPF 210 Hz (Zero Noise Gate!)
```

### Tremolo & Pick-Attack Conditioning Tip
Rapid continuous *tremolo* with a stiff leather or celluloid pick builds up cumulative energy in the **$3.8\text{ kHz} - 5.5\text{ kHz}$** zone. Instead of permanently dulling the tone with a low-pass filter (which kills crisp acoustic *brio* on single-note runs), use a **Dynamic EQ Band** (`Threshold -22 dB`, `Max -3.5 dB` at `4.4 kHz`) so quiet fingerstyle *glissandi* stay sparkling while fortissimo tremolos remain velvet-smooth.

---

## Parameter Specifications

| Stage / Parameter | Prima Balalaika / Domra | Contrabass Balalaika | Acoustic / Musical Purpose |
| :--- | :--- | :--- | :--- |
| **Input HPF** | $110\text{ Hz} - 135\text{ Hz}$ ($18\text{ dB/oct}$) | $34\text{ Hz} - 42\text{ Hz}$ ($24\text{ dB/oct}$) | Stops body-tap thumps while protecting low $E_1$ ($41.2\text{ Hz}$) on Contrabass |
| **Soundbox Cavity Notch** | $220\text{ Hz} - 280\text{ Hz}$, $-4.0\text{ dB}$, $Q=4.8$ | $92\text{ Hz} - 125\text{ Hz}$, $-5.0\text{ dB}$, $Q=5.2$ | Eliminates triangular/bowl box resonance feedback on stage wedges |
| **Piezo Bridge Quack** | $1.15\text{ kHz} - 1.4\text{ kHz}$, $-3.2\text{ dB}$ | $650\text{ Hz} - 900\text{ Hz}$, $-2.5\text{ dB}$ | Removes woody contact-piezo nasality without dulling string snap |
| **Tremolo De-Harsh** | Dynamic Cut @ $4.4\text{ kHz}$ ($-3.5\text{ dB}$ max) | LPF @ $3.8\text{ kHz}$ (hides thick-string clack) | Controls aggressive steel `A4` / mediator peaks during sustained tremolos |
| **Spruce/Maple Body Warmth** | $+1.8\text{ dB}$ @ $480\text{ Hz}$ ($Q=1.1$) | $+2.0\text{ dB}$ @ $75\text{ Hz}$ (Sub body) | Restores authentic wooden body weight |
| **Studio Mic IR Mix** | $75\% - 85\%$ Wet (`KM184 + U47`) | $60\% - 75\%$ Wet (`U47 + Coles 4038`) | Simulates balanced $50\text{ cm}$ stereo studio mic placement |
| **Opto Compressor** | Ratio $2.4:1$, Atk $20\text{ ms}$, Rel $190\text{ ms}$ | Ratio $3.8:1$, Atk $14\text{ ms}$, Rel $180\text{ ms}$ | Matches `E4` nylon vs. `A4` steel loudness and tightens leather-pick bass |
| **Noise Gate** | **OFF** | **OFF** (or $-70\text{ dB}$ ultra-low) | Preserves gentle pizzicato and long wood sustain decays |
| **Reverb** | Warm Wood Hall ($2.0\text{ s} - 3.0\text{ s}$) | **Tight Short Room Only** ($0.7\text{ s}$, $<10\%$) | Keeps Contrabass pizzicato tight and Prima/Domra melodies resonant |

---

## Curated Ultrarig Scenes

### 1. Moscow Folk Orchestra Recital (Prima & Domra Duo)
- **Target Use:** Classical Russian folk melodies (*Kalinka*, *Korobeiniki*), rapid tremolos, and crisp *pizzicato*.
- **Chain:** `120 Hz HPF` → `Notch @ 245 Hz (-4 dB)` → `Dynamic Tremolo Smooth @ 4.4 kHz` → `KM184 Matched Pair + U47 IR (82% Wet)` → `Opto Comp (2.2:1, 22 ms atk)` → `Wooden Conservatory Hall (2.4 s, Pre-delay 25 ms, Wet HPF 210 Hz)`.
- **Character:** Sparkling, balanced nylon-plus-steel articulation with natural spruce air and zero shrillness.

### 2. Contrabass Balalaika Orchestra Anchor
- **Target Use:** Supporting acoustic ensembles or folk-rock bands with leather-plectrum bowed/plucked basslines.
- **Chain:** `36 Hz HPF (24 dB/oct)` → `Cavity Notch @ 108 Hz (-5 dB)` → `Coles 4038 + U47 FET IR (65% Wet)` → `Opto/VCA Leveler (3.8:1, Atk 14 ms)` → `LPF 3.8 kHz` → `Subtle Studio Room (0.7 s)`.
- **Character:** Massive, woody upright-bass-meets-tuba acoustic weight that sits cleanly inside PA subwoofers.

### 3. Live Gypsy-Folk & World-Fusion Stage Cut
- **Target Use:** High-energy stage ensembles alongside accordion, violin, drums, and electric bass.
- **Chain:** `135 Hz HPF` → `Notch @ 255 Hz (-5 dB)` → `Presence Lift +2.2 dB @ 2.4 kHz` → `Close KM184 + SM57 Warm Blend IR (72% Wet)` → `FET Limiter (3:1, 14 ms atk)` → `Short Plate (1.1 s)`.
- **Character:** Punchy, feedback-proof projection that slices above accordion bellows and percussion without piercing ears.

### 4. Driven Electro-Domra Folk-Rock Lead
- **Target Use:** Progressive folk-rock solos where Domra tremolo melodies lock against distorted guitars.
- **Chain:** `130 Hz HPF` → `Dynamic Pick Smooth @ 4.5 kHz` → `Clean Tubescreamer Push` → `Vox AC30 / Marshall Crunch (Gain 38%)` → `2x12 Alnico Blue / Greenback IR (LPF 6.4 kHz)` → `Stereo Tape Delay (360 ms)` → `Plate (1.6 s)`.
- **Character:** Electric-mandolin-meets-violoncello singing rock tone that keeps crisp pick articulation intact.

---

## Hardware Controller & Preset Mapping

### M-VAVE Tank-G / Tank-B (Stage Acoustic & Folk DI)
- **Slot A (Comp):** Moderate-light optical leveling (`COMP 26%`, `TONE 46%`) to bridge the level gap between nylon unisons and steel top strings.
- **Slot B (Amp/Preamp):** Bypass distortion; pick **Acoustic Flat Preamp** (`GAIN 10%`, `BASS 42%` to avoid box boom, `MID 45%` to tame piezo honk, `TREB 48%`).
- **Slot E (CAB / IR):** Load a warm **Acoustic KM184/U47 Body IR** (`MIX 80%`, `LPF 9.0 kHz`).
- **Slot F (Delay/Reverb):** Conservatory Hall Reverb (`DECAY 62%`, `MIX 30%`) for Prima/Domra; keep Reverb near `0–8%` if running a Contrabass Balalaika.

### M-VAVE Black Box (Acoustic Duo & Ensemble Setup)
- **Noise Gate:** Keep **OFF (`0`)** so quiet finger-plucked passages and tail decays remain natural.
- **CAB / IR Swap:** Store `Balalaika_KM184_Recital.wav` (`HPF 115 Hz`) and `Contrabass_U47_Sub.wav` (`HPF 36 Hz, LPF 4.0 kHz`) on adjacent slots for rapid instrument changes on stage.
