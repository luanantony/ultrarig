# Hiwatt DR103 Custom 100 (Partridge Transformers & Pedal Platform) Guide

This guide covers Ultrarig signal-chain routing, Normal/Brilliant linked-channel blending, massive `Partridge` clean headroom calibration, `Fane Crescendo` 4x12 speaker IR matching, and hardware preset mappings modeled after the **Hiwatt DR103 Custom 100** (*David Gilmour*, *Pete Townshend*, *Alex Lifeson* clean/fuzz platform).

---

## Amplifier Topology & Clean-Headroom Philosophy

While a Fender Twin scoops its midrange around `450 Hz` and a Plexi breaks up early into brown compression, a **Hiwatt DR103** is built on military-spec turret wiring and oversized **Partridge transformers** with an ultra-linear, stiff power supply:

- **Linked `Normal` & `Brilliant` Channel Blending:** Classic players jump a patch cable between `Normal` (full-bodied, punchy midrange) and `Brilliant` (crisp upper-harmonic chime above `1.8 kHz`), setting both volumes independently to dial exact top-end bite without losing piano-like low-E authority.
- **Zero-Sag Clean Headroom & Pedal Transparency:** Even at gig volume, the DR103 refuses to collapse into flubby low-end sag. Because its preamp stays open and dynamic, external **Big Muff (`Ram's Head`)**, **Silicon Fuzz Face**, **BK Butler Tube Driver**, and **Binson Echorec** units retain full transient punch rather than turning into mushy compressed fuzz.
- **Unique Active-Passive Tone Stack (`Treble` / `Middle` / `Bass` + `Presence`):** Unlike standard Marshall/Fender tone stacks, the Hiwatt EQ sits after three clean cathode-follower stages and leaves huge midrange clarity intact. Pushing `Middle` (`55–70%`) feeds forward British rock authority, while `Presence` shapes high-end glassiness cleanly.
- **WEM Starfinder 4x12 `Fane Crescendo` Speakers:** Fane cast-frame speakers handle extreme transient peaks with crisp, articulate upper mids ($1.5\text{ kHz}-4.2\text{ kHz}$) and zero cone-cry breakup—essential for authentic *Dark Side of the Moon* / *Animals* textures.

---

## Recommended Ultrarig Signal Chain

```
[Stratocaster (CS69 / SSL-5) OR P-90 / Telecaster]
   │
   ▼
[Pre-Amp Pedal Platform]
   ├─► Clean Compressor (Dynacomp / CS-2 Style: Ratio 3.5:1, Atk 18 ms)
   ├─► Fuzz / Overdrive (Big Muff Ram's Head OR BK Butler Tube Driver OR RAT)
   └─► Optional Pre-Modulation (Uni-Vibe Chorus OR MXR Phase 90 Script)
   │
   ▼
[Hiwatt DR103 Preamp (Normal + Brilliant Linked)]
   │  Normal Vol: 50–65% | Brilliant Vol: 35–55% | Master Vol: 45–60%
   ▼
[EL34 Quad Partridge Power Stage] ──► Stiff clean authority + edge-of-breakup snap on hard strums
   │
   ▼
[WEM 4x12 Fane Crescendo Cab IR] ──► Neumann U47 / Coles 4038 + SM57 Blend (LPF 8.5 kHz)
   │
   ▼
[Post-Cab Spatial Rig] ──► Electric Mistress Flanger / CE-2 Chorus → Binson Echorec 310 ms → Hall
```

### Gilmour Fuzz Rule on the Hiwatt
Do **not** set the Hiwatt preamp into heavy crunch if placing a **Big Muff** in front—a distorted Muff feeding a fuzzy amp turns boxy and loses note clarity. Keep the DR103 **clean-to-edge-of-breakup** (`Normal Vol 52%`, `Master 50%`) so the amp behaves like a giant, warm hi-fi speaker for the fuzz pedal.

---

## Parameter Specifications

| Stage / Parameter | Pure Glassy Clean | Fuzz / Gilmour Platform | Townshend Live Crunch | Technical Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Normal Volume** | $45\% - 55\%$ | $50\% - 60\%$ | $68\% - 78\%$ | Supplies punchy midrange foundation and clean pick weight |
| **Brilliant Volume** | $38\% - 48\%$ | $30\% - 45\%$ | $55\% - 65\%$ | Blends upper harmonic sparkle (`>2 kHz`) without ice-pick thinness |
| **Master Volume** | $55\%$ | $48\% - 58\%$ | $65\% - 75\%$ | Controls EL34 Partridge transformer air and dynamic bark |
| **Bass** | $48\% - 55\%$ | $46\% - 54\%$ | $45\% - 52\%$ | Tightens low-string authority for big power-chord hits |
| **Middle** | $58\% - 65\%$ | $60\% - 68\%$ | $62\% - 72\%$ | Prevents Big Muff mid-scoop from vanishing in a dense band mix |
| **Treble** | $54\% - 62\%$ | $50\% - 58\%$ | $58\% - 65\%$ | Sets top-end pick crispness (`lower slightly with Fuzz Face`) |
| **Presence** | $52\% - 60\%$ | $48\% - 56\%$ | $60\% - 68\%$ | Opens studio condenser chime in the power-amp feedback loop |
| **Cab IR Blend** | `Fane 4x12` (`U47 + SM57`) | `Fane 4x12` (`Coles 4038 + 57`) | `Fane + Greenback Blend` | Smooths fuzz edges naturally without choking glassy cleans |
| **Post-Cab HPF / LPF** | $75\text{ Hz} / 10\text{ kHz}$ | $80\text{ Hz} / 7.8\text{ kHz}$ | $80\text{ Hz} / 8.5\text{ kHz}$ | Lets wide clean sparkles breathe while taming pedal fuzz highs |

---

## Curated Ultrarig Scenes

### 1. Shine On Crazy Diamond Strat Glass & Echorec
- **Target Use:** Iconic expressive clean Strat bends, ambient arpeggios, and singing single-note introspection.
- **Chain:** `CS-2 Opto Comp (3.5:1)` → `DR103 Linked (Normal 52%, Brilliant 44%, Mid 64%, Pres 58%)` → `WEM 4x12 Fane Crescendo IR (U47 + SM57)` → `CE-2 Analog Chorus (20%)` → `Multi-Head Echorec Tape Delay (310 ms + 465 ms)` → `Large Hall (3.2 s)`.
- **Character:** 3D piano-like clean sustain that rewards subtle picking dynamics with sparkling clarity.

### 2. Comfortably Numb Ram's Head Fuzz Solo Wall
- **Target Use:** Violin-like sustaining melodic solos (`Strat Bridge SSL-5`), atmospheric anthems, and soaring bends.
- **Chain:** `Ram's Head Big Muff (Sust 72%, Tone 48%)` → `Tube Driver Light Push` → `DR103 Clean Foundation (Normal 52%, Brilliant 35%, Mid 68%!)` → `WEM Fane 4x12 IR (Coles 4038 + SM57, LPF 7.6 kHz)` → `Electric Mistress Flanger (Subtle 18%)` → `Stereo Delay (440 ms, Mix 26%)` → `Plate (1.8 s)`.
- **Character:** Huge, singing harmonic sustain where the Hiwatt's `Mid 68%` rescues the Big Muff's natural mid-scoop cleanly.

### 3. Live at Leeds SG / P-90 Explosive Crunch
- **Target Use:** Pete Townshend-style thunderous open power chords, windmill strumming, and raw British 70s rock.
- **Chain:** `P-90 / Humbucker` → `DR103 Linked High (Normal 74%, Brilliant 60%, Master 72%, Mid 64%, Pres 64%)` → `Fane + Greenback 4x12 Dual IR` → `Short Studio Room (1.1 s)`.
- **Character:** Earth-shaking dynamic punch that cleans up cleanly with a lighter pick touch and erupts on hard chords.

### 4. Post-Rock Stereo Pedal-Platform Canvas
- **Target Use:** Looping shoegaze/post-rock layers, reverse swells, and multi-pedal ambient modulation without amp compression.
- **Chain:** `DR103 High-Headroom Clean (Normal 44%, Brilliant 40%, Master 50%)` → `4x12 Fane Clean IR (LPF 9.5 kHz)` → `Parallel Wet/Dry Wings (Ping-Pong Delay + Shimmer Reverb)`.
- **Character:** Absorbs stacked reverbs, octave shifters, and tape delays with zero muddiness.

---

## Hardware Controller & Preset Mapping

### M-VAVE Tank-G / Tank-B (Clean Headroom & Fuzz Rig)
- **Slot A (Comp/Drive):** Engage **Opto Comp (`35%`)** for *Shine On* cleans, or **Big Muff / Fuzzy Drive** (`DRIVE 65%`, `TONE 48%`) ahead of clean Hiwatt voicing for solos.
- **Slot B (Amp):** Select **UK Clean / Hiwatt-style High Headroom** (`GAIN 28–35%`, `BASS 50%`, `MID 64%`, `TREB 56%`) — keep amp gain low so pedals do the clipping!
- **Slot E (Cab IR):** Load a `WEM_Fane_4x12_SM57_4038.wav` IR (`HPF 80 Hz`, `LPF 8.2 kHz`).
- **Slot F (Delay/Reverb):** Multi-tap / Tape Delay (`310 ms` or `440 ms`, `MIX 26%`) + `Hall Reverb` (`MIX 32%`).

### M-VAVE Black Box (Pedalboard Hub & Studio DI)
- **NOISE GATE:** Keep **OFF (`0`)** on clean scenes; set mild (`30–36`) only on Big Muff lead scenes to catch single-coil hum between phrases.
- **CAB / IR Slot:** Pair `Fane_Crescendo_4x12.wav` (`LEVEL 85%`) with subtle post-cab `Chorus` or `Flanger` (`DEPTH 20%`) for classic Gilmour panoramic depth.
