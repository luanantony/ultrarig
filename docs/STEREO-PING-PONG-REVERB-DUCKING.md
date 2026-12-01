# Ducking Delay & Sidechain-Gated Reverb Routing Guide

This guide covers Ultrarig parallel wet/dry bus topologies, sidechain envelope ducking (*TC Electronic 2290 / Lexicon PCM* studio technique), attack/release timing calibration, and hardware mappings for keeping fast guitar solos, staccato riffs, and busy chord voicings 100% articulated while lush stereo delays and long reverbs bloom automatically in the gaps.

---

## Sidechain Ducking Physics & Studio Rationale

Heavy time-based effects (`500 ms` stereo delays, `4.0 s` cathedral halls, shimmer clouds) often wash out pick attacks and blur rapid scalar runs—especially under high-gain distortion or in dense band mixes. **Dynamic Ducking** solves the classic "dry clarity vs. epic tail" dilemma:

- **Parallel 100%-Wet Aux Send + Sidechain Compressor:** Instead of inserting delay and reverb inline (where compressing the reverb tail also squashes dry notes), route a **post-cab dry send** to a dedicated **100%-Wet Effects Bus** followed by a fast sidechain compressor keyed directly from the **uncompressed post-cab dry guitar**.
- **Envelope Attenuation While Playing (`-6 dB` to `-14 dB`):** As soon as the guitarist picks a phrase, the dry signal pushes the sidechain compressor down, pulling echo repeats and reverb early reflections neatly behind the dry guitar.
- **Musical Tail Bloom on Rests (`Release 160–420 ms`):** The instant the player sustains a long bend or pauses at the end of a phrase, the sidechain releases smoothly, letting the hidden delay trails and expansive stereo reverb swell back up to full cinematic volume.
- **Pre-Delay + Dynamic Mid-Dip Synergy:** Pairing a `30–65 ms` reverb pre-delay with a `250 Hz` wet-bus HPF ensures the initial pick transient lands clean before sidechain gain reduction even kicks in, while preventing low-end smear.

---

## Recommended Ultrarig Parallel Ducking Chain

```
[Amp + Cab IR Output (Post-Cab Dry Signal)]
   │
   ├──► (Dry Main Bus) ──────────────────────────────────────────────────────────┐
   │                                                                             │
   ├──► (Sidechain Key Tap) ──────────────────────────┐                          │
   │                                                  ▼                          ▼
   └──► (Aux Send -> 100% Wet Bus)            [Sidechain Compressor]       [Stereo Master Mix]
           ├─► Wet HPF 220 Hz + LPF 6.5 kHz           ▲                          ▲
           ├─► Stereo Ping-Pong Delay (100% Wet) ─────┤                          │
           └─► Large Plate / Hall Reverb (100% Wet) ──┴──► (Ducked Wet Return) ──┘
```

### Inline vs. True Parallel Send Rule
- **True Parallel Bus (Recommended):** Allows independent `HPF 220 Hz / LPF 6.5 kHz` EQ strictly on the delay+reverb return and lets you duck **both** early echoes and reverb decay cleanly without touching dry pick tone.
- **Integrated "Ducking" Knob on Pedals:** When using a built-in ducking delay block, aim for `Duck Threshold` just above quiet finger-noise (`-32 dB` post-cab) and `Release` around `250 ms` so fast 16th-note runs stay dry while quarter-note bends bloom seamlessly.

---

## Parameter Specifications

| Stage / Parameter | Recommended Setting | Sonic & Mixing Purpose |
| :--- | :--- | :--- |
| **Wet Bus Input HPF** | $180\text{ Hz} - 280\text{ Hz}$ ($18\text{ dB/oct}$) | Strips low-string chug mud out of delay and reverb returns |
| **Wet Bus LPF** | $5.2\text{ kHz} - 7.2\text{ kHz}$ | Keeps pick-scrape fizz out of shimmering studio tails |
| **Sidechain Key HPF** | $140\text{ Hz}$ (Internal SC Filter) | Stops palm-muted bass thumps from over-triggering ducking during quiet high solos |
| **Ducking Threshold** | $-34\text{ dB}$ to $-24\text{ dB}$ | Set so soft sustains begin releasing the tail while active picking engages full attenuation |
| **Ducking Ratio** | $4.0:1$ to $8.0:1$ | Determines how aggressively repeats get pushed down during active phrasing |
| **Ducking Attack** | $3\text{ ms} - 12\text{ ms}$ | Fast clamping hides the first muddy millisecond of reverb smear behind dry transients |
| **Ducking Release** | $180\text{ ms} - 450\text{ ms}$ | Short ($180\text{ ms}$) for rhythmic rock solos; long ($400\text{ ms}+$) for ambient pads |
| **Max Gain Reduction** | $-6\text{ dB}$ (Subtle) to $-15\text{ dB}$ (Dramatic) | Avoid $-24\text{ dB}$ full muting unless going for obvious electronic sidechain pumping |
| **Delay Mode** | Stereo Ping-Pong / Dual $1/4$ + Dotted $1/8$ | Creates wide left-right spatial bounce once the phrase ends |
| **Reverb Pre-Delay** | $35\text{ ms} - 70\text{ ms}$ | Separates dry fret attack cleanly before spatial reflections arrive |

---

## Curated Ultrarig Scenes

### 1. 80s LA Studio 2290 Lead (Steve Lukather / Landau Style)
- **Target Use:** High-speed fusion/rock soloing that still sounds cavernous on final sustained notes.
- **Chain:** `Post-Cab Soldano/Friedman Lead` → `100% Wet Parallel Bus (HPF 240 Hz, Dual 370/520 ms Delay + 2.4 s Studio Hall)` → `Sidechain Ducking Comp (Threshold -28 dB, Ratio 6:1, Atk 5 ms, Rel 240 ms, Max -10 dB)`.
- **Character:** Razor-sharp, in-your-face articulation during shred passages that explodes into wide stadium tails the instant you stop picking.

### 2. Progressive Djent Clean-Stop & Ambient Bloom
- **Target Use:** Contrasting ultra-tight palm-muted stops with sudden ethereal clean/ambient chords.
- **Chain:** `Dual-Path Clean/Crunch` → `Wet Bus (Ping-Pong Dotted-1/8 @ 390 ms + Shimmer Plate 4.2 s, LPF 5.5 kHz)` → `Fast Aggressive Duck (Ratio 8:1, Atk 3 ms, Rel 160 ms, -14 dB reduction)`.
- **Character:** Zero reverb mud during staccato riffing; dramatic breath-in bloom between syncopated rests.

### 3. Worship / Post-Rock Endless Cloud Without Mud
- **Target Use:** Fingerpicked arpeggios inside dense chord progressions (`C -> G -> Am -> F`) without harmonic clash.
- **Chain:** `Vox AC30 Clean` → `Wet Bus (HPF 280 Hz, Analog BBD Delay 410 ms Fdbk 55% + Cathedral 5.5 s)` → `Gentle Ducking (Threshold -30 dB, Ratio 3.5:1, Atk 18 ms, Rel 380 ms, -7 dB)`.
- **Character:** Smooth, transparent cushion that keeps each new arpeggio transient audible above lush trailing chords.

### 4. Reverse-Swell Rhythmic Sidechain Pump (Electronic Rock)
- **Target Use:** Synth-guitar beds, shoegaze, and tempo-locked electronic breakdowns.
- **Chain:** `Wet Bus (100% Reverse Delay + 1/4 Shimmer Hall)` keyed either by **Dry Guitar** OR by **External Kick/Click Track (Quarter-Note BPM)**.
- **Character:** Rhythmic breathing swell that locks huge guitar washes cleanly to the kick drum pulse.

---

## Hardware Controller & Preset Mapping

### M-VAVE Tank-G / Tank-B (Simulated Low-Clutter Lead Setup)
Since compact multi-effects units run delay/reverb inline without a dedicated sidechain bus compressor:
- **Slot F (Delay/Reverb Balance):** Keep **Pre-Delay** or **Delay Tone/LPF** slightly darkened (`TONE 38%`) and `MIX` moderate (`20–24%`) so dry solos aren't masked.
- **Dynamic Trick via Guitar Volume / Picking:** Place **Volume Pedal** or **Expression** mapped to `DLY/REV MIX` (`12%` heel while shredding → `38%` toe on sustained final bends) to recreate manual studio ducking effortlessly on stage.

### M-VAVE Black Box + Ultrarig Parallel Bus (Studio & Live Hybrid)
- **Black Box Output:** Run amp/cab model completely **dry** (`DLY OFF`, `REV OFF`) into Ultrarig via USB.
- **Ultrarig Routing:** Split post-Black Box input inside Ultrarig to a **100% Wet Stereo Ping-Pong + Hall Bus** keyed by the dry channel's sidechain compressor (`Atk 5 ms`, `Rel 240 ms`, `Max GR -10 dB`).
- **Result:** Full studio-grade TC 2290/Lexicon ducking clarity using zero extra DSP on the pocket hardware.
