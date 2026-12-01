# Mid/Side (`M/S`) Stereo Widening & Direct-Mix Mastering Guide

This guide covers Ultrarig **Mid/Side (`M/S`)** matrix encoding/decoding on stereo guitar, bass, and acoustic instrument buses — teaching how to lock sub-bass (`<150 Hz`) mono-tight in the `Mid` channel, lift upper shimmer and reverb air in the `Side` channel, and prevent hollow mono-PA collapse.

---

## Mid/Side Mathematics & Acoustic Advantage

Unlike ordinary Left/Right (`L/R`) stereo EQ where boosting treble brightens both the center lead and side effects equally, an **M/S Matrix** decomposes any stereo signal into two orthogonal components:

- **`Mid` Channel ($M = \frac{L + R}{\sqrt{2}}$):** Everything identical in both speakers — your direct mono cab IR, bass fundamentals, kick-locked riffs, and dry solo pick attack. **Crucially, `Mid` is literally what club mono PAs and phone speakers hear when `L + R` sum together.**
- **`Side` Channel ($S = \frac{L - R}{\sqrt{2}}$):** Everything *different* between Left and Right — stereo chorus, ping-pong delays, micro-pitch detune halos, and hall reverb tails. When summed to mono, **`Side` cancels out completely ($M + S + M - S = 2M$)**.
- **Mono-Safe Bass Tightening (`Side HPF @ 160–240 Hz`):** Stereo modulation or room reverb below $150\text{ Hz}$ introduces out-of-phase sub-bass cancellation across rooms and headphones. Putting a steep **High-Pass Filter (`24 dB/oct` @ $160\text{ Hz}-220\text{ Hz}$)** strictly on the **`Side` channel** locks all chest punch dead-center while letting highs float wide.
- **Controlled Air & Width Without Harsher Leads:** Boosting `+1.5 to +2.5 dB` at $4.5\text{ kHz}-8\text{ kHz}$ strictly on the **`Side` channel** (while dipping `-1.5 dB` around $2.8\text{ kHz}$ in `Mid` or `Side` depending on mix) makes stereo choruses and halls sparkle luxuriously around a punchy, non-fatiguing center core.

---

## Recommended Ultrarig Post-Effect M/S Mastering Chain

```
[Stereo Rig Output (Cab IR + Stereo Chorus / Ping-Pong Delay / Reverb)]
   │
   ▼
[M/S Matrix Encoder]
   │
   ├──► [MID Channel (Center Anchor / Mono Sum)]
   │       ├─► Tight HPF @ 75 Hz (Guitar) / 32 Hz (Bass)
   │       ├─► Dynamic Focus @ 1.4–2.4 kHz (Optional +1 dB for lead/vocal presence)
   │       └─► Gentle VCA/Opto Comp (2:1, keeps center transients tight)
   │
   └──► [SIDE Channel (Stereo Ambience / Width)]
           ├─► Elliptical Bass Mono-Maker: Steep HPF @ 165–240 Hz (24 dB/oct!)
           ├─► Boxiness Dip: -2.0 dB @ 450 Hz (keeps reverb tails crystal clean)
           ├─► Shimmer Air Shelf: +1.5 to +2.5 dB @ 5.5 kHz (LPF @ 11 kHz)
           └─► Side Gain Trim (-2.0 dB to +2.5 dB — NEVER boost Side > +3.5 dB!)
   │
   ▼
[M/S Matrix Decoder -> L/R Output] ──► Correlation Meter Check (> +0.35 Safe Zone) ──► Limiter (-1 dBFS)
```

### Phase Correlation & Mono Collapse Guardrail
Never crank `Side Gain` past **+3.0 to +3.5 dB** relative to `Mid`. Over-boosting `Side` drives stereo phase correlation below `0.0`, causing guitars to disappear almost completely whenever a live venue sums `L/R` to mono or plays over a single stage monitor wedge. Keep correlation cleanly above **`+0.35`** on heavy rhythms and **`+0.20`** on lush ambient clean pads.

---

## Parameter Specifications

| Stage / Parameter | `Mid` Channel (Center) | `Side` Channel (L–R Width) | Mixing & Live PA Purpose |
| :--- | :--- | :--- | :--- |
| **HPF (Low-End Safety)** | $75\text{ Hz}$ (Gtr) / $32\text{ Hz}$ (Bass) | **$165\text{ Hz} - 240\text{ Hz}$** ($24\text{ dB/oct}$) | Elliptical mono-maker: locks all sub-bass phase dead center |
| **Low-Mid Mud Cut** | Flat (or $-1.5\text{ dB}$ @ $260\text{ Hz}$) | $-2.0\text{ dB}$ to $-3.5\text{ dB}$ @ $420\text{ Hz}$ | Strips boxy stereo reverb haze out of chord voicings |
| **Presence / Bite** | $+1.0\text{ dB}$ @ $1.8\text{ kHz}$ (Solos) | Cut $-1.5\text{ dB}$ @ $2.8\text{ kHz}$ (if bright) | Keeps dry solo centered while softening wide delay fizz |
| **Air / Shimmer Shelf** | LPF $8.0\text{ kHz}$ (Cab Clarity) | $+2.0\text{ dB}$ @ $5.5\text{ kHz}$ (LPF $11\text{ kHz}$) | Creates wide, airy studio polish around warm central cabs |
| **M/S Compression** | $2.5:1$, Atk $18\text{ ms}$ (Glue) | $1.8:1$, Slow Atk $35\text{ ms}$ (Bloom) | Unlinked `M/S` lets side ambience swell smoothly between dry hits |
| **Side Width Trim** | $0\text{ dB}$ Anchor | $-2.0\text{ dB}$ (Tight) to $+2.5\text{ dB}$ (Wide) | Dials exact panorama width without losing live mono punch |
| **Correlation Target** | $> +0.35$ (Rock/Metal) | $> +0.20$ (Ambient/Clean) | Guarantees zero phase-cancellation surprises on club PAs |

---

## Curated Ultrarig Scenes

### 1. Elliptical Mono-Maker for High-Gain Stereo Rhythms
- **Target Use:** Tight double-tracked or stereo-chorused metal/rock rhythms (`5150 / Herbert / Rectifier`).
- **Chain:** `M/S Matrix Post-Effects` → *Mid:* `78 Hz HPF + Light VCA Glue (2:1)` | *Side:* `220 Hz Steep Elliptical HPF + -2.5 dB @ 450 Hz + +1.0 dB @ 5.5 kHz + Side Trim +0.5 dB` → `Safe Limiter`.
- **Character:** Surgical, chest-punching palm mutes locked mono-tight while upper-harmonic width opens wide in headphones.

### 2. Wide Lush Clean Pop & Worship Shimmer Sculpt
- **Target Use:** Clean JC-120 / Vox AC30 chords soaked in stereo chorus, dual delays, and cathedral shimmer.
- **Chain:** *Mid:* `85 Hz HPF + +1.5 dB @ 1.5 kHz (pick clarity)` | *Side:* `180 Hz HPF + -2 dB @ 380 Hz + +2.5 dB Air Shelf @ 6.0 kHz + Side Trim +2.0 dB`.
- **Character:** Enveloping 180-degree soundstage where dry pick transients remain crisp and clear right in front.

### 3. Acoustic Guitar & Harp Stereo Mic/IR Polish
- **Target Use:** Dual-mic stereo acoustic guitar, harp guitar, or Celtic harp mixes with wide room reverb.
- **Chain:** *Mid:* `70 Hz HPF + Gentle Opto (2.2:1)` | *Side:* `190 Hz HPF + +2.0 dB @ 7.0 kHz + Unlinked Soft Side Squeeze (1.5:1)`.
- **Character:** Eliminates phasey low-end room rumble while making spruce string shimmer feel three-dimensional.

### 4. Pocket Soloist "Carve-a-Space" Lead Focus
- **Target Use:** Making a lead guitar cut straight through a dense stereo backing track or keyboard mix.
- **Chain:** *Mid:* `+2.0 dB @ 1.6 kHz` (Focus) | *Side:* `-2.0 dB` Attenuation (`-1.5 dB` Narrower) + `Side HPF 240 Hz`.
- **Character:** Pulls distracting side clutter slightly inward and propels the central dry solo right through the speakers.

---

## Hardware Controller & Preset Mapping

### M-VAVE Tank-G / Tank-B + Black Box USB Finishing
Pocket pedals process audio in mono (or fixed stereo post-cab) without an internal `M/S` encoder/decoder:
- **Tank-G / Black Box Setup:** Keep hardware presets clean of muddy low-end modulation (`TONE` brighter on delays, `BASS` moderate), then feed stereo USB audio straight into **Ultrarig's M/S Mastering Bus**.
- **Single-Knob Live Width Control:** Assign a quick macro or MIDI knob to **`Side Channel Gain (-4 dB to +2.5 dB)`** with the **`180 Hz Side HPF`** permanently active — letting you adapt instantly from tight mono club PAs (`Side -3 dB`) to wide stereo studio headphones (`Side +2.0 dB`).
