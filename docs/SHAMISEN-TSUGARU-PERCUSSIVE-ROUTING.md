# Tsugaru Shamisen (`Bachi` Skin Slap & *Sawari* Buzz) Routing Guide

This guide covers Ultrarig signal-chain topologies, leather drumhead (*dou*) thump management, wide *bachi* plectrum transient catching, delicate **Sawari** buzzing-ridge sustain preservation, and hardware preset mappings for **Tsugaru / Nagauta / Jiuta 3-string Japanese Shamisens**.

---

## Acoustic Physics & Dual Drum-Plus-String Character

Unlike wooden soundboard lutes, a Shamisen stretches three twisted silk or Tetoron/nylon strings across a floating bamboo/ivory bridge (*koma*) resting directly on a **tightly stretched dog/calfskin or synthetic drumhead (`dou`)** over a square hardwood frame:

- **Percussive *Bachi* Drumhead Slap (`95 Hz - 240 Hz` & `2.2 kHz - 5.2 kHz`):** Playing Tsugaru style involves striking the skin *simultaneously* with the string using a wide wedge-shaped ivory/acrylic plectrum (*bachi*). That strike creates a massive, lightning-fast transient spike (`10–15 dB` louder than sustained notes) containing both snare-like `dou` skin thump (`120–210 Hz`) and sharp acrylic click (`3.2–5.0 kHz`).
- **The *Sawari* Harmonic Buzz (`600 Hz - 3.2 kHz`):** On the lowest thick string (`1st string / Ichi no Ito`), the string grazes a finely carved ridge (*azuma-sawari*) near the nut to generate a sitar-like sympathetic buzz that rings across open chords. **Never engage a noise gate or steep mid-notch over *sawari* tails**, or you erase the soul of the instrument.
- **Contact Piezo vs. Bridge/Skin Mic (`K&K` / `Kondenser` Blend):** Under-skin contact pickups (`Miki` / `Fishman`) isolate stages well but turn `dou` skin thumps boomy (`140–220 Hz`) and make *bachi* slaps sound like harsh plastic clicks unless routed through a **fast peak limiter + Coles 4038 / U47 acoustic body IR**.

---

## Recommended Ultrarig Signal Chain

```
[Under-Skin Contact Piezo / External Condenser (DPA 4099 / KM184)]
   │
   ▼
[Sub-Rumble HPF & Dou Cavity Notch] ──► HPF 78 Hz (24 dB/oct) + Narrow Notch @ 145–195 Hz (-4 dB)
   │
   ▼
[Fast Bachi Slap Peak Limiter] ──► FET Limiter (Ratio 4:1, Fast Attack 2–5 ms, Rel 65 ms)
   │                                Catches ONLY sharp skin-slap spikes (-3 to -5 dB) cleanly!
   ▼
[Bachi Click & Skin Nasal Tamer] ──► Dynamic Bell -3.0 dB @ 1.25 kHz + Soft De-Click @ 4.2 kHz
   │
   ▼
[Acoustic Studio Mic Body IR] ──► Neumann U47 + KM184 / Coles 4038 Blend (75–85% Wet)
   │
   ▼
[Gentle Optical Sustain Leveler] ──► Ratio 2.0:1, Slow Attack (30 ms) lifts Sawari sustain!
   │
   ▼
[Natural Wood Hall Reverb] ──► 1.8 s - 3.2 s, Wet HPF 220 Hz (Zero Noise Gate!)
```

### Two-Stage Dynamics Tip (*Bachi* Attack vs. *Sawari* Decay)
Single compressors fail on Tsugaru Shamisen: a fast compressor set hard enough to tame *bachi* slaps squashes the *sawari* sustain completely, while a slow compressor lets *bachi* peaks clip preamps. Splitting dynamics into a **Fast Peak Limiter (`Atk 3 ms, Rel 60 ms`, catching only the top `-4 dB` slap)** followed by a **Slow Optical Leveler (`2:1, Atk 30 ms`)** preserves explosive drum snap while making delicate *sawari* buzz sing!

---

## Parameter Specifications

| Stage / Parameter | Solo Acoustic Tsugaru | Modern Shamisen-Rock Band | Technical Purpose |
| :--- | :--- | :--- | :--- |
| **Input HPF** | $75\text{ Hz} - 90\text{ Hz}$ ($24\text{ dB/oct}$) | $95\text{ Hz} - 115\text{ Hz}$ ($18\text{ dB/oct}$) | Tightens *dou* drumhead low-end without killing body punch |
| **Dou Box Cavity Notch** | $145\text{ Hz} - 195\text{ Hz}$, $-4.0\text{ dB}$, $Q=4.8$ | $155\text{ Hz} - 205\text{ Hz}$, $-5.0\text{ dB}$ | Prevents square-drum cavity feedback on stage wedges |
| **Stage 1 Peak Limiter** | FET `4:1`, Atk $3\text{ ms}$, Rel $65\text{ ms}$ | FET `5:1`, Atk $2\text{ ms}$, Rel $55\text{ ms}$ | Tames explosive *bachi*-on-skin transient peaks cleanly |
| **Piezo / Click Tamer** | Bell $-3\text{ dB}$ @ $1.2\text{ kHz}$ + De-Click @ $4.2\text{ kHz}$ | Dynamic $-3.5\text{ dB}$ @ $4.5\text{ kHz}$ | Removes harsh acrylic plectrum clack on contact pickups |
| **Studio Mic IR Mix** | `U47 + KM184` ($80\%$ Wet) | `SM57 + U47` ($68\%$ Wet) | Restores open leather-and-rosewood studio realism |
| **Stage 2 Opto Leveler** | Ratio $2.0:1$, Atk $30\text{ ms}$, Rel $220\text{ ms}$ | Ratio $2.4:1$, Atk $24\text{ ms}$ | Smoothly lifts ringing *sawari* harmonics between phrases |
| **Noise Gate** | **OFF** | **OFF** (or $-68\text{ dB}$ max) | Protects delicate buzzing *sawari* decays and quiet slides |
| **Reverb** | Warm Wood Hall ($2.0\text{ s}$, Wet HPF $220\text{ Hz}$) | Short Plate ($1.1\text{ s}$, Wet HPF $260\text{ Hz}$) | Adds live hall air while keeping rapid *tataki* strokes crisp |

---

## Curated Ultrarig Scenes

### 1. Aomori Traditional Solo Recital (*Jonkara Bushi* Style)
- **Target Use:** Blistering solo Tsugaru improvisations, dramatic *bachi* slaps, and expressive open *sawari* drones.
- **Chain:** `80 Hz HPF` → `Notch @ 168 Hz (-4 dB)` → `Fast FET Limiter (Atk 3 ms, -4 dB peaks)` → `Neumann U47 + KM184 Stereo IR (82% Wet)` → `Opto Comp (2:1, 30 ms atk)` → `Wooden Concert Hall (2.2 s, Wet HPF 220 Hz)`.
- **Character:** Snappy, percussive leather-drum punch paired with warm, buzzing *sawari* richness and zero harshness.

### 2. Yoshida Brothers Shamisen-Rock Ensemble
- **Target Use:** Modern high-energy bands alongside heavy rock drums, slap bass, and electric guitars.
- **Chain:** `105 Hz HPF` → `Notch @ 175 Hz (-5 dB)` → `FET Limiter (5:1)` → `Presence Lift +2.5 dB @ 2.4 kHz` → `Close U87 + SM57 Blend IR (70% Wet)` → `15 ips Tape Punch (+1.5 dB VU)` → `Short Club Plate (1.1 s)`.
- **Character:** Explosive, drum-like transient cut that duels electric guitars effortlessly without stage feedback.

### 3. Driven Electro-Shamisen Cyberpunk / Anime Rock
- **Target Use:** Wagakki-Band-style progressive rock leads, heavy distortion riffs, and synth-rock crossover.
- **Chain:** `110 Hz HPF` → `Fast Limiter (4:1)` → `TS-Style Mid Overdrive` → `Marshall JCM800 / Plexi Crunch (Gain 44%)` → `2x12 Greenback IR (LPF 6.2 kHz!)` → `Stereo Delay (360 ms, 20% Mix)`.
- **Character:** Ferocious electric-sitar-meets-Les-Paul rock lead that preserves crisp *bachi* percussive fire.

### 4. Nagauta / Ambient Cinematic Film Score
- **Target Use:** Sparse atmospheric Japanese themes, slow melancholic melodies, and subtle echoing drones.
- **Chain:** `78 Hz HPF` → `Coles 4038 Ribbon IR (84% Wet)` → `Opto Leveler (2.2:1)` → `Warm BBD Delay (390 ms, LPF 2.6 kHz, 24% Mix)` → `Stone Temple Hall (3.8 s)`.
- **Character:** Deep, haunting acoustic space surrounding ringing silk-string harmonics.

---

## Hardware Controller & Preset Mapping

### M-VAVE Tank-G / Tank-B (Stage Tsugaru DI Mode)
- **Slot A (Comp):** Set `COMP` moderate (`35–42%`) with `TONE` slightly warm (`44%`) to catch extreme *bachi* skin spikes without clipping input headroom.
- **Slot B (Amp/Preamp):** Bypass guitar overdrive on traditional sets; select **Acoustic Flat Preamp** (`GAIN 10%`, `BASS 42%` to control *dou* boom, `MID 48%`, `TREB 46%` to soften acrylic click).
- **Slot E (CAB / IR):** Load a warm **Acoustic U47/KM184 Body IR** (`MIX 80%`, `LPF 8.5 kHz`).
- **Slot F (Delay/Reverb):** Tight Wooden Hall (`DECAY 55%`, `MIX 24%`) so fast 16th-note runs stay crisp and articulate.

### M-VAVE Black Box (Acoustic Duo & Shamisen-Rock Switching)
- **Noise Gate:** Keep **OFF (`0`)** on traditional scenes so the *sawari* buzzing bridge tail decays naturally without stuttering.
- **Preset Pair:** Use **Preset 1** (`Acoustic Preamp + U47 IR + Wood Hall`) for solo pieces, and **Preset 2** (`British Crunch + Greenback IR`) for modern *Wagakki*-style rock choruses.
