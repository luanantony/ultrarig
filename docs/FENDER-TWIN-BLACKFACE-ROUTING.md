# Fender Twin Reverb & Blackface AB763 Clean Amplifier Routing Guide

This guide details the iconic **1965 AB763 Blackface** plate-driven mid-scoop tonestack, **Normal vs. Vibrato channel** gain/phase physics, **"Roach" optical LDR vibrato**, and preset configuration for the **Fender Twin Reverb** (85W 4x 6L6) and **Deluxe Reverb** (22W 2x 6V6) within UltraRig for M-VAVE hardware (Tank-G v1/v2, Tank-B, and Black Box).

---

## 1. Circuit Architecture of the 1965 AB763 Blackface Standard

Introduced in late 1963 and standardized through 1967, Fender's **AB763 Blackface** schematic established the timeless reference for sparkling American clean guitar tone—and remains the undisputed benchmark platform for overdrive pedals, fuzzes, and ambient stereo effects.

```
Instrument In
   │
   ├──► [ Normal Channel (V1A/B) ] ──► (Direct Phase; Warmer Mid-Punch; Bypasses Reverb/Vib Stages) ──┐
   │                                                                                                  │
   └──► [ Vibrato Channel (V2A/B) ] ──► [ Plate-Driven Scooped Tonestack (400-550 Hz Scoop) ]         │
                                              │                                                       │
                                              ├──► [ 12AT7 Spring Reverb Tank ] ──────────────────────┤
                                              ▼                                                       ▼
                                     [ Gain Recovery Stage (V4B) ] ◄── [ Optical "Roach" LDR Tremolo ]
                                              │
                                              ▼
[ 2x12 Jensen C12N / JBL D120F IR ] ◄── [ 4x 6L6GC Silicon Rectifier (Twin) OR 2x 6V6 5AR4 Sag (Deluxe) ]
```

### 1.1 The Plate-Driven AB763 Mid-Scoop & Bright Switch

1. **Natural $450\text{ Hz}$ Mid-Scoop:** Unlike the 1959 Tweed Bassman (which drove its tonestack from a low-impedance cathode follower), the Blackface feeds its passive **Treble / Middle / Bass** stack straight from a high-impedance 12AX7 tube plate. This naturally scoops boxy lower-mids between $400\text{ Hz}$ and $550\text{ Hz}$ while opening sparkling top harmonics and deep sub-bass—making single-coils shimmer effortlessly and carving clean space for vocals!
2. **Vibrato Channel Extra Stage & Phase:** Routing through the Vibrato channel incorporates an additional 12AX7 recovery triode (`V4B`) after the spring reverb mixer, yielding brighter chime and earlier dynamic compression (while inverting phase $180^\circ$ relative to the Normal channel).
3. **120 pF Bright Switch:** Adds crystalline glass snap on Telecaster country licks at clean volumes without turning brittle when pushed hard.

### 1.2 Twin Reverb vs. Deluxe Reverb Power Sections

- **Twin Reverb (85W 4x 6L6GC + Silicon Diode Rectifier):** Stiff power supply rails deliver massive clean headroom, instant percussive pick snap, and thunderous 2x12 cabinet punch (ideal for country, jazz, funk, and **Stevie Ray Vaughan** high-volume blues).
- **Deluxe Reverb (22W 2x 6V6 + 5AR4 Vacuum Tube Rectifier):** Drops into creamy, sweet, singing edge-of-breakup compression much earlier with gentle rectifier sag.

---

## 2. DSP Signal Chain & Processing Topology

```
Guitar In (Single-Coils / Telecaster / Jazz Archtop / Humbuckers)
   │
   ▼
[ Optional Pre-Amp Overdrive: TS808 / Klon Clean Boost ] (Mid-push fills the Blackface scoop cleanly!)
   │
   ▼
[ Amp Model: Twin Reverb AB763 (85W Silicon) OR Deluxe Reverb (22W Tube Sag) ]
   │
   ▼
[ Normal / Vibrato Channel Selector + 120 pF Bright Switch ]
   │
   ▼
[ Plate-Driven 3-Band Blackface Tonestack (Treble / Middle / Bass) ]
   │
   ▼
[ Integrated 2-Spring Accutronics Reverb + Optical "Roach" LDR Tremolo ]
   │
   ▼
[ 2x12 Jensen C12N OR Aluminum-Dome JBL D120F IR Convolution ] ──► Stereo Output
```

---

## 3. Parameter Specifications

| Parameter | Range | Default | Unit | Description |
| :--- | :--- | :--- | :--- | :--- |
| `AMP_VOICING` | `TWIN_85W` / `DELUXE_22W` | `TWIN_85W` | mode | High-headroom 6L6 Silicon Twin vs. sweet-breakup 6V6 Tube-Sag Deluxe. |
| `CHANNEL_MODE` | `VIBRATO` / `NORMAL` | `VIBRATO` | mode | Brighter 3-stage Vibrato channel vs. direct warm Normal channel. |
| `BRIGHT_SW` | `OFF` / `ON` | `ON` | bool | 120 pF glass chime boost (turn OFF when driving heavy fuzzes!). |
| `VOLUME_GAIN` | `0` - `100` | `36` | % | Input channel volume (Twin stays clean up to `65%`; Deluxe breaks up at `48%`). |
| `TREBLE` | `0` - `100` | `62` | % | Blackface sparkling high-end shelf. |
| `MIDDLE` | `0` - `100` | `54` | % | Midrange focus (Fixed ~65% on authentic Deluxe models). |
| `BASS` | `0` - `100` | `48` | % | Bottom-end fullness (keep `< 55%` for tight country/funk punch). |
| `SPRING_REVERB`| `0` - `100` | `26` | % | Internal Blackface spring tank wet recovery level. |
| `VIB_SPEED` | `0.8` - `11.0` | `4.2` | Hz | Optical "Roach" LDR tremolo modulation rate. |
| `VIB_INTENSITY`| `0` - `100` | `0` | % | Optical tremolo modulation depth. |
| `CAB_IR` | `JENSEN_C12N` / `JBL_D120F` | `JENSEN_C12N`| file | `2x12 Jensen C12N` (classic) vs. `JBL D120F` (bright aluminum-dome hi-fi).|

---

## 4. Factory Scene Presets

### Scene A: '65 Blackface Crystal Clean (Telecaster Country Twang)
- **Concept:** Lightning-fast, glassy, shimmering clean tone with unmistakable country snap and pedal-ready headroom.
- **Settings:** `AMP_VOICING = TWIN_85W`, `CHANNEL_MODE = VIBRATO`, `BRIGHT_SW = ON`, `VOLUME_GAIN = 34%`.
- **EQ & IR:** `TREBLE = 64%`, `MIDDLE = 52%`, `BASS = 46%`, `CAB_IR = JBL_D120F` (or `JENSEN_C12N`).
- **Space:** Tight Slapback Tape Echo (`105 ms`) + Internal Spring Reverb (`20%`).

### Scene B: Jazz Warm Neck Clean (Wes Montgomery / Joe Pass)
- **Concept:** Round, fat, woody archtop and hollowbody jazz clean tone completely free of harsh pick transients or distortion.
- **Settings:** `AMP_VOICING = TWIN_85W`, `CHANNEL_MODE = NORMAL`, `BRIGHT_SW = OFF`, `VOLUME_GAIN = 28%`.
- **EQ & Space:** `TREBLE = 42%`, `MIDDLE = 64%`, `BASS = 52%`, `SPRING_REVERB = 18%`.

### Scene C: SRV Pushed Twin High-Headroom Blues (*Texas Flood*)
- **Concept:** Big, loud, chest-pounding Texas blues rhythm and singing Stratocaster lead—using an Ibanez TS808 to fill in the AB763 mid-scoop!
- **Routing:** Upstream TS808 Overdrive (`DRIVE = 35%`, `LEVEL = 85%`) $\to$ `TWIN_85W` (`VOLUME_GAIN = 64%`, `BRIGHT_SW = OFF`).
- **EQ & Space:** `TREBLE = 58%`, `MIDDLE = 68%`, `BASS = 54%`, `SPRING_REVERB = 28%`.

### Scene D: Surf & Spaghetti Optical Tremolo (Deluxe 6V6 Warmth)
- **Concept:** Lush, hypnotic 1960s soundtrack and vintage indie vibe bathed in sweet 6V6 breakup, LDR optical pulse, and dripping spring reverb.
- **Settings:** `AMP_VOICING = DELUXE_22W`, `VOLUME_GAIN = 52%`, `VIB_SPEED = 3.8 Hz`, `VIB_INTENSITY = 68%`, `SPRING_REVERB = 42%`.

---

## 5. Hardware Setup & Mapping

### Tank-G (v1 / v2) Control Assignments
- **Footswitch A:** Scene A (Country Crystal Clean) / Scene C (SRV Pushed Blues).
- **Footswitch B:** Scene B (Jazz Warm Neck Clean).
- **Footswitch C:** Scene D (Deluxe Optical Tremolo) / Optical Tremolo Toggle.
- **Knob 1 (GAIN):** Channel Volume (`VOLUME_GAIN`).
- **Knob 2 (EQ / TONE):** Blackface Midrange / Bright Balance.
- **Knob 3 (REVERB):** Internal Spring Tank & LDR Vibrato depth.

### Tank-B Control Assignments
- Soul, Motown, and R&B bassists seeking smooth vintage warmth without heavy distortion can select `AMP_VOICING = TWIN_85W`, `CHANNEL_MODE = NORMAL`, and `CAB_IR = JBL_D120F` (a speaker famously used in classic Fender Showman/Dual Showman bass rigs!) for crisp, singing clean bass weight.

### Black Box Desktop Configuration
- **Stereo 2x12 Dual Miking:** Load `Jensen C12N` (Warm Center) on Left Output and `JBL D120F` (Sparkling Aluminum Dome) on Right Output for classic 1960s studio clean dimension!
- **MIDI CC #95:** Direct footswitch activation of the optical "Roach" Vibrato stage on the fly.
