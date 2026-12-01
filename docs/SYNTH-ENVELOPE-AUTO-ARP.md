# Synth Envelope, Step-Filter & Pitch-Tracking Auto-Arpeggiator Guide

This guide documents Ultrarig signal-chain topologies, pitch-tracking stabilization, envelope-follower calibration, resonant ladder/state-variable step filters, and hardware mappings for **Guitar-to-Synth textures**, **Auto-Arpeggiators** (Boss SY-series / EHX Synth9 / Meris Enzo style), and **Step-Sequenced Filter Grooves**.

---

## Tracking Physics & Envelope Calibration

Converting plucked guitar or bass transients into glitch-free synthesizer waveforms and rhythmic pitch arpeggios depends entirely on clean pre-conditioning before the pitch detector or wave-shaper:

- **Fundamental Isolation ($75\text{ Hz} - 1.2\text{ kHz}$ Pre-Filter):** Pick scrapes, string buzz, and upper-harmonic ringouts confuse zero-crossing and autocorrelation pitch trackers, causing octave-jump glitches. Placing a pre-synth **neck-pickup tone roll-off** or gentle LPF ($2.2\text{ kHz} - 3.2\text{ kHz}$) plus a tight HPF ($75\text{ Hz}$ guitar / $35\text{ Hz}$ bass) yields rock-solid note lock.
- **Pre-Tracking Sustain Compression (`4:1`–`6:1`):** Synthesizers and step-arpeggiators rely on steady amplitude above the trigger threshold. Compressing the dry instrument first stops quiet held notes from dropping out mid-arpeggio.
- **Mono Pitch-Tracking vs. Polyphonic Chord Synthesis:**
  - **Monophonic Lead/Bass Synth:** Tracks single-note lines cleanly with sub-octave saw/square oscillators, glide (`portamento 15–65 ms`), and $24\text{ dB/oct}$ Moog-style ladder filters. Requires crisp muting between notes.
  - **Polyphonic Pad / Step Arpeggiator:** Extracts individual chord partials or sequences harmonic intervals (`Root -> 5th -> Octave -> +9th`) clocked to MIDI/Tap BPM (`1/8` or `1/16` subdivisions) without requiring strict single-note playing.
- **Envelope Follower vs. LFO Step Sequencer:**
  - **Dynamic Envelope Filter (`Auto-Wah` / `Mutron` style):** Sweeps filter cutoff (`220 Hz -> 2.8 kHz`) strictly proportional to picking dynamics.
  - **BPM-Synced Step Filter / Arpeggiator:** Quantizes filter cutoff or pitch shift to an 8- or 16-step grid synced to Ultrarig's master clock (`MIDI Clock` / `Tap Tempo`).

---

## Recommended Ultrarig Signal Chain

```
[Neck Humbucker / Warm Bridge Roll-Off]
   │
   ▼
[Tracking Pre-Conditioner] ──► HPF 75 Hz + Soft Pre-LPF 3.0 kHz + Clean Noise Gate (-58 dB)
   │
   ▼
[Pre-Synth Sustain Compressor] ──► Ratio 5:1, Attack 6 ms, Release 260 ms (holds tracker steady)
   │
   ├──► (Dry Blend Path, Optional 15–35%) ───────────────────────────────┐
   │                                                                      │
   ▼                                                                      ▼
[Pitch Tracker + Dual Oscillator / Step Arpeggiator]                     [Parallel Mixer]
   │  (Sub Square -1 Oct + Sawtooth + Glide / BPM Step Intervals)         ▲
   ▼                                                                      │
[Resonant 24 dB/oct Low-Pass Filter] ◄── [Envelope Follower OR Step LFO]  │
   │                                                                      │
   ▼                                                                      │
[Full-Range FRFR / Studio Cab Bypass] ──► Avoid dark guitar V30 IRs! ─────┘
   │
   ▼
[Stereo BBD Chorus + Ping-Pong Delay + Wide Hall Reverb]
```

### Critical Rule: Bypass Guitar Cab IRs on Synth Paths
Guitar speakers roll off everything above $5\text{ kHz}$ and boost midrange honk ($800\text{ Hz} - 2.5\text{ kHz}$), stripping away crisp sawtooth harmonics and sub-octave punch. Route Ultrarig synth scenes **directly to FRFR / PA / Studio Monitors** (or use a full-range studio console preamp + slight tape limiter instead of a $4\times12$ cab IR).

---

## Parameter Specifications

| Stage / Parameter | Recommended Setting | Musical & Tracking Purpose |
| :--- | :--- | :--- |
| **Pre-Tracker LPF** | $2.4\text{ kHz} - 3.2\text{ kHz}$ | Eliminates pick-click harmonics that trigger false octave misfires |
| **Pre-Comp Ratio / Attack** | $5.0:1$, Attack $5 - 8\text{ ms}$, Rel $250\text{ ms}$ | Sustains note energy above pitch-detector floor during held bars |
| **Oscillator Mix** | Sub Square ($-1\text{ Oct}$) $45\%$ + Saw $55\%$ | Delivers classic fat analog bass weight with bright upper filter sweep material |
| **Portamento / Glide** | $18\text{ ms} - 55\text{ ms}$ | Smooths legato slurs into liquid synth pitch slides without step glitches |
| **Filter Slope & Cutoff** | $24\text{ dB/oct}$ Low-Pass, Base $180\text{ Hz} - 350\text{ Hz}$ | Controls dark-to-bright filter resting floor before envelope/step opens it |
| **Resonance ($Q$)** | $35\% - 65\%$ ($75\%+$ squelchy acid) | Adds vocal liquid peak at the cutoff frequency without shrill ear fatigue |
| **Envelope Sensitivity** | Calibrated to peak at $-6\text{ dB}$ input | Ensures soft fingerpicking stays warm while hard strikes open to $3.5\text{ kHz}$ |
| **Arp / Step Division** | $1/8$, Dotted $1/8$, or $1/16$ (Tap Synced) | Locks sequenced pitch jumps or filter steps cleanly to live drummer/DAW clock |
| **Dry / Wet Blend** | $100\%$ Wet (Synth Lead) / $25\%$ Dry (Hybrid) | Keeps transient guitar pick definition when layering beneath synth chords |
| **Output Limiter** | Brickwall $-1.5\text{ dBFS}$ | Protects speakers from high-$Q$ filter resonance spikes across sub-octaves |

---

## Curated Ultrarig Scenes

### 1. Analog Sub-Bass & Prophet Brass Lead (Mono Synth)
- **Target Use:** Funk synth-bass doubling, 80s synthwave solo lines, and Daft Punk/Stevie Wonder-style leads.
- **Chain:** `Neck Pickup (Tone 7/10)` → `Pre-Comp (5:1)` → `Mono Saw + Sub-1 Octave (Glide 25 ms)` → `24 dB Ladder Filter (Cutoff 260 Hz, Res 48%, Envelope Sweep +2.4 kHz, Atk 12 ms)` → `Full-Range Tape Saturation` → `Stereo Chorus (0.4 Hz, 28%)`.
- **Character:** Massive, responsive analog synth brass where pick strength dictates filter brightness.

### 2. Synced 16th-Note Electro Arpeggiator (Step Sequencer)
- **Target Use:** Electronic/prog-pop verses, ambient pulses, and Muse / Coldplay-style rhythmic ostinatos.
- **Chain:** `Pre-Comp (4:1)` → `Poly/Clean Pitch Tracker` → `8-Step Arp (`Root`, `Oct`, `5th`, `Oct`, `Root`, `+3rd`, `5th`, `Oct` @ `1/16` BPM-synced)` → `12 dB State-Variable Filter` → `Stereo Ping-Pong Delay (1/8 note, Mix 28%)` → `Clean Hall (2.4 s)`.
- **Character:** Turns simple held chords or bass notes into locked, pulsing synthesizer arpeggios.

### 3. Mutron Envelope Funk Step-Filter (Hybrid Guitar)
- **Target Use:** Slap bass, funky clean rhythm chords, and Zappa/Bootsy-style liquid filter grooves.
- **Chain:** `Dry Blend 30% + Synth Square 70%` → `Band-Pass / Low-Pass Envelope Filter (Cutoff 220 Hz, Res 62%, Env Atk 4 ms, Decay 140 ms)` → `Fender Twin Clean Preamp (No Dark Cab LPF)` → `Short Studio Room (0.8 s)`.
- **Character:** Retains percussive string snap while wrapping every chord staccato in a rubbery resonant "quack-sweep".

### 4. Lush Blade Runner Poly-Pad Swell
- **Target Use:** Cinematic intros, post-rock swells, and wide ambient chord beds.
- **Chain:** `Auto-Volume Swell (Atk 320 ms)` → `Dual Detuned Poly Saw (±11 cents)` → `Slow LFO Filter Sweep (0.18 Hz, Cutoff 420–1,900 Hz, Res 30%)` → `Analog BBD Chorus (40% Mix)` → `Large Shimmer/Hall Reverb (5.5 s, LPF 5.2 kHz)`.
- **Character:** Completely masks guitar attack transients, turning triads into warm orchestral analog synthesizer pads.

---

## Hardware Controller & Preset Mapping

### M-VAVE Tank-G / Tank-B (Hybrid Envelope & Octaver Rig)
Because Tank-G/Tank-B do not contain a dedicated polyphonic saw-oscillator synth block, approximate synth-envelope behavior cleanly using stacked modules:
- **Slot A (Comp):** Push `COMP` high (`55–65%`) to maximize tracking sustain.
- **Slot B (Amp/Preamp):** Bypass guitar distortion or pick **Clean Flat Preamp** (`CAB/IR` **OFF** or use a flat studio acoustic/FRFR IR so synth harmonics aren't choked).
- **Slot D (Modulation):** Select **Auto-Wah / Envelope Filter** (`SENS` 60%, `RANGE/Q` 65%) or **Tremolo/Slicer** synced to tempo for rhythmic step-chop grooves.
- **Slot F (Delay/Reverb):** Pair short Stereo Delay (`280 ms`, `MIX 28%`) with Lush Hall (`DECAY 70%`, `MIX 40%`) for poly-pad sustain.

### M-VAVE Black Box & Ultrarig DSP Pairing
- **AMP/CAB Bypass Mode:** Disable guitar cabinet simulation on synth-focused presets and route directly to Ultrarig's `Synth / Step-Filter` plugin chain over USB audio.
- **Expression / Footswitch Assignment:** Map external expression pedal to **Filter Cutoff (`200 Hz -> 4.2 kHz`)** and tap-tempo footswitch to **Arpeggiator Clock (`1/8` / `1/16`)** for real-time DJ-style filter sweeps live on stage.
