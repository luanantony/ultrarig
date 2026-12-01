# Magnatone Twilighter / Panoramic True FM Pitch-Shifting Vibrato Guide

This guide documents Ultrarig signal-chain routing, **varistor-driven true FM pitch-shifting vibrato**, **Dry/Wet Panoramic Stereo vs. Mono Vibrato** switching, warm `6V6` / `6L6` blues-rock breakup, and hardware preset mappings modeled after vintage **Magnatone 260 / 280** and modern **Magnatone Twilighter Stereo** amplifiers (*Lonnie Mack*, *Buddy Holly*, *Neil Young*, *Billy Gibbons*).

---

## Circuit Physics: Why True FM Vibrato Beats Optical Tremolo

Fender famously mislabeled its amplitude-modulating tremolo circuit as *"Vibrato"*. In 1957, **Magnatone** built the real deal using silicon-carbide **varistors** inside a 2-stage all-pass phase-shift network:

- **True Pitch-Shift (`FM`) Without Volume Drop:** Instead of pulsing output volume up and down (like Fender bias/optical tremolo), Magnatone's dual varistor network continuously shifts the phase across the audio spectrum (`12AX7` LFO sweeping varistor resistance), bending the actual pitch smoothly up and down by **`±5 to ±22 cents`** with **zero amplitude flutter**!
- **Panoramic Stereo (`Vibrato` vs. `FM` Chorus-Like Spread):** In the **Twilighter Stereo**, one `12"` speaker plays pure **Dry** guitar while the second `12"` speaker plays **True Pitch-Shifted (`100% Wet`)** guitar (or inverted `±Phase` stereo pitch swings). Just like a Boss CE-1 or Leslie horn, mixing Dry and Pitch-Modulated speakers in stereo creates an enveloping, shimmering 3D liquid swirl!
- **Pre-Power-Stage Placement (`Warm 6V6 / 6L6 Saturation`):** Placing the varistor vibrato *between* the vintage preamp and twin `6V6` power tubes lets pitch-bent chords saturate smoothly through output transformer compression — delivering organic blues grit (*Lonnie Mack "Wham"*) rather than clinical rack modulation.
- **Speaker Pairing (`Jensen P12Q` / `Oxford 12"` / `Custom Magnatone Ceramic`):** Classic `12"` open-back Jensen/Oxford IRs emphasize sweet `700 Hz–2.8 kHz` chime and roll off digital aliasing above `7.5 kHz`.

---

## Recommended Ultrarig Panoramic Magnatone Chain

```
[Stratocaster / Gibson Flying V / ES-335 / Telecaster]
   │
   ▼
[Pre-Amp Pedal Color] ──► Optional Klon / Analog Fuzz / Slapback Echo (110 ms)
   │
   ▼
[Magnatone Preamp Stage] ──► Volume: 40–55% (Clean) | 62–78% (Greasy 6V6 Crunch)
   │                          Treble 58% | Bass 48% (Tames wooly open-back boom)
   ▼
[Dual-Varistor True FM Vibrato Block] ──► Rate: 1.5–6.5 Hz | Depth: 20–65%
   │
   ├──► [PATH A (Left -70% Pan): Dry 6V6 Power Stage + Open-Back 1x12 Jensen P12Q IR]
   │       (Or switch BOTH paths to 100% Wet Pitch-Vibrato for classic Mono/Sea-Sick mode!)
   │
   └──► [PATH B (Right +70% Pan): True Pitch-Shifted (±12 cents) 6V6 Stage + 1x12 Oxford IR]
   │
   ▼
[Tube Spring Tank / Warm Studio Room] ──► Subtle 1.6 s Spring Reverb (20–28% Mix)
```

### Stereo Ensemble vs. Classic Mono Pitch Mode
- **Stereo Ensemble (`Dry L + Pitch R` or `Anti-Phase L/R Pitch`):** Produces wide, lush chorus-like liquid movement (`Depth 25–42%`, `Speed 1.8–3.2 Hz`) that stays perfectly in tune on clean rhythm chords!
- **Classic Mono Pitch Vibrato (`100% Wet Vibrato` on single cab):** Removes the dry path completely (`Speed 4.8–6.2 Hz`, `Depth 45–68%`) for dramatic, hypnotic *Buddy Holly / Lonnie Mack* solo warble.

---

## Parameter Specifications

| Stage / Parameter | Stereo Panoramic Clean | Lonnie Mack `6V6` Blues Grind | Neil Young / Shoegaze Wobble | Technical Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Amp Volume (`Gain`)** | $38\% - 48\%$ | $62\% - 76\%$ | $72\% - 85\%$ | Pushes twin `6V6` tubes into singing harmonic breakup |
| **Treble / Bass** | `Treb 58% / Bass 50%` | `Treb 62% / Bass 44%` | `Treb 56% / Bass 48%` | Keeps open-back low-E tight while preserving upper sparkle |
| **Vibrato Mode** | `Stereo` (`Dry L + Pitch R`) | `Stereo` or `Mono 100% Wet` | `Mono 100% Wet` (Deep Wobble) | Chooses lush ensemble bloom vs. pure solo pitch bend |
| **Vibrato Speed (`Rate`)** | $1.6\text{ Hz} - 3.2\text{ Hz}$ | $4.5\text{ Hz} - 6.2\text{ Hz}$ | $3.5\text{ Hz} - 5.2\text{ Hz}$ | Slow = dreamy liquid shimmer; Fast = classic 50s/60s warble |
| **Vibrato Intensity (`Depth`)** | $28\% - 45\%$ ($\pm 8\text{ cents}$) | $48\% - 65\%$ ($\pm 14\text{ cents}$) | $60\% - 78\%$ ($\pm 20\text{ cents}$) | Sets pitch deviation excursion without going flat out-of-key |
| **Spring Reverb** | $24\% - 32\%$ | $18\% - 26\%$ | $30\% - 40\%$ (Cave!) | Classic warm surf-blues splash behind undulating chords |
| **Cab IR Blend** | `2x12` (`Jensen P12Q + Oxford`) | `1x12 Magnatone Ceramic` (`57+121`) | `1x12` + `1x15` Warm Blend | Smooths gritty tube edge cleanly at `LPF 7.6 kHz` |
| **Post-Cab HPF / LPF** | $75\text{ Hz} / 9.0\text{ kHz}$ | $80\text{ Hz} / 7.8\text{ kHz}$ | $75\text{ Hz} / 7.2\text{ kHz}$ | Keeps low mids tight alongside bass guitar in full mixes |

---

## Curated Ultrarig Scenes

### 1. Twilighter Panoramic Clean Chords (Stereo `Dry + Pitch`)
- **Target Use:** Soulful ballads, country-jazz chords, and lush open-string arpeggios (`Strat / Tele`).
- **Chain:** `Magnatone Preamp (Vol 42%, Treb 58%, Bass 50%)` → `Panoramic Stereo Vibrato (Dry Left -70% / 100% Wet Pitch Right +70%, Rate 2.2 Hz, Depth 36%)` → `6V6 Clean Power Stage` → `2x12 Jensen P12Q + Oxford IR` → `Spring Reverb (28%)`.
- **Character:** Rich, zero-volume-drop stereo shimmer that sounds far warmer and more organic than sterile digital chorus.

### 2. Memphis "Wham!" Cranked `6V6` Blues Lead (Lonnie Mack)
- **Target Use:** Expressive blues-rock soloing (`Flying V / ES-335`), vocal single-note bends, and gritty Southern rock.
- **Chain:** `Klon Push (Gain 15%, Level 72%)` → `Magnatone Crunch (Vol 68%, Treb 62%, Bass 44%)` → `Mono 100% Wet Varistor Vibrato (Rate 5.4 Hz, Depth 52%)` → `1x12 Ceramic/Alnico IR (SM57 + R121)` → `Mono Tape Slap (105 ms)` → `Spring (22%)`.
- **Character:** Singing, slightly ragged `6V6` breakup pulsing with unmistakable vintage pitch-bend throb.

### 3. Buddy Holly / 1958 Rickenbacker & Strat Sparkle
- **Target Use:** Vintage rockabilly ballads, dreamy 50s pop chords, and classic clean picking.
- **Chain:** `Opto Comp (2.5:1)` → `Magnatone Clean (Vol 46%)` → `Mono Varistor Vibrato (Rate 4.8 Hz, Depth 40%)` → `1x12 Jensen P12Q IR` → `Tube Tape Echo (120 ms, Mix 22%)` → `Spring Tank (26%)`.
- **Character:** Nostalgic, bell-like clean chime dripping with authentic late-50s pitch modulation.

### 4. Atmospheric Shoegaze Tape-Warble Wall
- **Target Use:** Slow post-rock/indie chord washes where pitch-shifted overdrive melts into reverb.
- **Chain:** `Magnatone Cranked (Vol 76%)` → `Deep Mono Vibrato (Rate 3.8 Hz, Depth 72%)` → `2x12 Open-Back IR (LPF 7.2 kHz)` → `Dual BBD Delay (360/540 ms)` → `Large Hall Reverb (4.2 s)`.
- **Character:** Hypnotic, undulating wall of warm tube pitch-drift.

---

## Hardware Controller & Preset Mapping

### M-VAVE Tank-G / Tank-B (Varistor Vibrato + `6V6` Rig)
- **Slot A (Comp/Boost):** Light clean boost (`DRIVE 12%`, `VOL 74%`) to push edge-of-breakup `6V6` response cleanly.
- **Slot B (Amp):** Select **Tweed / Blackface `6V6` Crunch** (`GAIN 45–62%`, `BASS 46%`, `MID 58%`, `TREB 60%`).
- **Slot D (Modulation):** Select **Vibrato** (`MIX 100%` for Mono warble, OR `50%` for Panoramic Chorus-like blend! Keep `RATE` `35–55%`, `DEPTH` `40–60%`) — do *not* confuse with **Tremolo** (amplitude)!
- **Slot E (Cab IR):** Load a `1x12_Jensen_P12Q_U47.wav` IR (`HPF 78 Hz`, `LPF 8.0 kHz`).
- **Slot F (Delay/Reverb):** `Spring Reverb` (`MIX 26%`) + optional `110 ms` slapback.

### M-VAVE Black Box (Stereo Panoramic Split Inside Ultrarig)
- **USB Mode:** Feed Black Box's `6V6` clean/crunch amp + `Jensen 1x12` IR dry (`MOD OFF`) into **Ultrarig's Stereo Panoramic Vibrato**, panning `Dry` Left (`-70%`) and `True Pitch-Shifted Wet` Right (`+70%`) for true Twilighter Stereo magic.
