# Dual-Track Looper & Sound-on-Sound Tape Loop Guide

This guide details synchronized **Serial/Parallel Dual-Track Looping**, gradual **Sound-on-Sound (Frippertronics)** tape decay, **Half-Speed / Reverse** transport manipulations, anti-click splice crossfading, and preset configuration within UltraRig for M-VAVE hardware (Tank-G v1/v2, Tank-B, and Black Box).

---

## 1. Architectural Principles of Musical & Tape-Inspired Looping

Standard digital loopers store audio permanently at $100\%$ unity gain—causing stacked overdubs to quickly build muddy walls of noise. Inspired by **Robert Fripp** and **Brian Eno's** dual-reel *Frippertronics* system, UltraRig pairs synchronized multi-track performance with dynamic magnetic tape aging.

```
Instrument / Pre-FX In ──► [ Anti-Click Splice Crossfader (8 ms) ]
                                 │
          ┌──────────────────────┴──────────────────────┐
          ▼                                             ▼
 [ Track A: Primary Groove ]                  [ Track B: Layer / Chorus / SOS ]
 (Sync Quantized 1x Loop)                     (Serial Swap OR Parallel 1x / 2x / 4x)
          │                                             │
          ▼                                             ▼
 [ Overdub Decay (SOS 40-100%) + Tape LPF ]   [ Transport FX: Normal / Half-Speed (0.5x) / Reverse ]
          │                                             │
          └──────────────────────┬──────────────────────┘
                                 ▼
                    [ Post-Loop Stereo Reverb / Mix ] ──► Out
```

### 1.1 Serial Song Mode vs. Parallel Frippertronics (Sound-on-Sound)

1. **Serial Verse / Chorus Switching:** Allows solo performers to record a Verse chord progression on **Track A**, then toggle seamlessly onto **Track B** at the bar boundary to record a contrasting Chorus—preventing Track A and Track B from clashing simultaneously.
2. **Parallel Synced Multiples:** Locks Track B cleanly to Track A's clock as an integer multiplier (`1x`, `2x`, or `4x`), ideal for layering short percussion beats on Track A beneath expansive 4-bar chord melodies on Track B.
3. **Sound-on-Sound (SOS) Tape Aging & Decay:** When **Overdub Decay** is dialed below $100\%$ (typically $65\% - 85\%$), every recirculation pass through the loop attenuates older layers slightly while rolling off high frequencies via an analog tape reconstruction filter. Old phrases fade organically into warm atmospheric mist while newly played melodies cut crisply in front!

### 1.2 Half-Speed (`-12 st`), Reverse & Splice Anti-Click

- **Half-Speed Transport (`0.5x`):** Cuts loop read speed in half—simultaneously dropping pitch by $-1$ octave ($-12\text{ st}$) and doubling loop duration. Recording bright guitar arpeggios and flipping Half-Speed yields colossal sub-ambient synth pads!
- **Raised-Cosine Splice Window (`6 ms - 12 ms`):** Automatically fades amplitude across loop start/end boundaries via short zero-crossing crossfades, eliminating rhythmic clicks during ambient chord washes.

---

## 2. DSP Signal Chain & Processing Topology

```
Input (Guitar / Bass / Preamp + Cab IR)
   │
   ├───► [ Dry Live Instrument Bus ] ──────────────────────────────────────────────┐
   │                                                                               │
   ▼                                                                               │
[ Pre-Loop vs. Post-Loop Placement Matrix ] (Pre-Amp for Re-Amping; Post-IR for Live Gigging)
   │                                                                               │
   ├──► [ Track A Buffer (Up to 60s Stereo) ] ──► [ Track A Level & Decay ] ───────┤
   │                                                                               │
   └──► [ Track B Buffer (Sync / Free SOS) ] ───► [ Speed (1x / 0.5x / Rev) ] ─────┤
                                                       │                           │
                                                       ▼                           │
[ Tape Oxide Warmth + Progressive HF Damping + Wow/Flutter ] ──────────────────────┴──► Master Out
```

---

## 3. Parameter Specifications

| Parameter | Range | Default | Unit | Description |
| :--- | :--- | :--- | :--- | :--- |
| `LOOP_TOPOLOGY`| `SERIAL_A_B` / `PARALLEL_SYNC` / `FREE_SOS` | `PARALLEL_SYNC`| mode | Song verse/chorus switching vs. layered tracks vs. free tape SOS. |
| `TRACK_B_MULT` | `1x` / `2x` / `4x` / `FREE` | `2x` | ratio | Length multiple of Track B locked to Track A bar clock. |
| `SOS_DECAY` | `30` - `100` | `100` | % | Feedback retention per loop cycle (`100%` = static; `<85%` = evolving fade).|
| `TAPE_LPF` | `2.5` - `18.0` | `8.5` | kHz | Progressive analog tape roll-off applied per overdub pass. |
| `WOW_FLUTTER` | `0` - `100` | `25` | % | Vintage tape capstan micro-pitch warble across loop tracks. |
| `TRANSPORT_FX` | `1X_FWD` / `HALF_0.5X` / `REVERSE`| `1X_FWD` | mode | Playback pitch/speed/direction manipulation on Track B. |
| `SPLICE_FADE` | `2` - `25` | `8` | ms | Anti-click crossfade window applied cleanly at loop boundaries. |
| `ROUTING_POS` | `PRE_AMP` / `POST_IR` | `POST_IR` | mode | `POST_IR` keeps loop tone fixed; `PRE_AMP` lets you swap amps while looping!|
| `LOOP_LEVEL` | `0` - `100` | `80` | % | Playback balance of loop tracks beneath live soloing. |

---

## 4. Factory Scene Presets

### Scene A: Tight Rhythmic Verse/Chorus Dual Loop (Serial Quantized)
- **Concept:** Clean, stage-ready live looping workflow allowing instant transitions between tight Verse grooves (Track A) and soaring Chorus progressions (Track B).
- **Settings:** `LOOP_TOPOLOGY = SERIAL_A_B`, `SOS_DECAY = 100%`, `WOW_FLUTTER = 0%`, `ROUTING_POS = POST_IR`.
- **Quantize:** Bar-boundary quantization synced to Tap Tempo or MIDI Clock.

### Scene B: Frippertronics Decaying Tape Cloud (Sound-on-Sound)
- **Concept:** Classic Robert Fripp & Brian Eno evolving ambient loop—layers fade softly into warm magnetic fog without ever overloading or cluttering.
- **Settings:** `LOOP_TOPOLOGY = FREE_SOS`, `SOS_DECAY = 76%`, `TAPE_LPF = 5.2 kHz`, `WOW_FLUTTER = 38%`, `SPLICE_FADE = 18 ms`.
- **Space:** Upstream Auto-Swell + Shimmer Reverb feeding the tape loop!

### Scene C: Half-Speed Ambient Bass/Pad Layer (`0.5x` Drop)
- **Concept:** Layer crisp clean guitar chords onto Track B, then engage Half-Speed to morph them into deep $-12\text{ st}$ cello/synth foundations for solo improvisation!
- **Settings:** `LOOP_TOPOLOGY = PARALLEL_SYNC`, `TRACK_B_MULT = 2x`, `TRANSPORT_FX = HALF_0.5X` (Track B), `TAPE_LPF = 4.8 kHz`.

### Scene D: Reverse Sound-on-Sound Texture (Psychedelic Backwards Loop)
- **Concept:** Ethereal backwards-tape phrasing where recorded loops reverse direction continuously while gently decaying over time.
- **Settings:** `LOOP_TOPOLOGY = FREE_SOS`, `TRANSPORT_FX = REVERSE`, `SOS_DECAY = 82%`, `SPLICE_FADE = 15 ms`.
- **Space:** Post-loop Stereo Plate Reverb (`2.8 s`, `25%` mix).

---

## 5. Hardware Setup & Mapping

### Tank-G (v1 / v2) Control Assignments
- **Footswitch A:** **Track A Rec / Play / Overdub** (Double-tap Stop; Hold 1s Undo/Clear).
- **Footswitch B:** **Track B Rec / Play** (or Verse/Chorus switch in `SERIAL_A_B` mode).
- **Footswitch C:** **Transport FX Toggle** (Instantly flips Track B into `HALF_0.5X` or `REVERSE`!).
- **Knob 1 (SOS DECAY):** Adjusts Sound-on-Sound overdub fade speed (`60%` rapid wash to `100%` permanent hold).
- **Knob 2 (TAPE / FLUTTER):** Analog Tape Aging LPF & Wow/Flutter.
- **Knob 3 (LOOP VOL):** Playback volume beneath dry solo guitar.

### Tank-B Control Assignments
- Bassists can utilize `ROUTING_POS = POST_IR` to lock down a tight bassline groove on Track A, then drop a chordal high-register harmonic layer on Track B (or flip `HALF_0.5X` for sub-octave drops) cleanly!

### Black Box Desktop Configuration
- **Pre-Amp Re-Amping Mode (`ROUTING_POS = PRE_AMP`):** Record a clean dry DI guitar riff into Track A, set it looping, and use both hands freely to audition amp models, EQ curves, and cabinet IRs in real time without holding a pick!
- **MIDI Clock Sync:** Locks Track A/B start/stop points tightly to external Ableton Live or hardware drum machines.
