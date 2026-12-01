# Multi-Mic Cab IR Blending & Sub-Millisecond Phase Alignment Guide

This guide documents Ultrarig dual/triple Impulse Response (`IR`) routing, sub-millisecond time-of-flight phase alignment, Fredman-technique dual-57 placement, `SM57 + Royer R121` dynamic/ribbon summation, and hardware export guidelines for building phase-coherent guitar and bass cabinets.

---

## Acoustic Physics & Comb-Filtering Behavior

Loading two cabinet IRs in parallel inside Ultrarig (or mixing a direct close-mic IR with a room/ambient mic IR) rarely sums linearly unless their impulse peaks align in time and polarity:

- **Time-of-Flight Comb Filtering ($0.05\text{ ms} - 0.8\text{ ms}$ Offset):** Every $1\text{ cm}$ difference in microphone distance from the speaker dustcap adds roughly $0.029\text{ ms}$ of acoustic delay (at $343\text{ m/s}$). Summing an `SM57` on the grille with an `R121` $5\text{ cm}$ back produces a $0.145\text{ ms}$ offset — creating a deep cancellation notch around $3.45\text{ kHz}$ ($f = 1 / 2\Delta t$) and hollow midrange suckout if left unaligned.
- **Minimum-Phase vs. Raw-Phase IR Captures:**
  - **MPT (Minimum-Phase Transformed) IRs:** Strip pure acoustic delay so two MPT IRs align automatically on the initial sample spike — great for mixing different libraries (`OwnHammer` + `York Audio`), though subtle natural room depth changes slightly.
  - **Raw / Natural-Phase IRs:** Preserve exact diaphragm arrival time and capsule phase rotation. Require deliberate sub-millisecond delay trimming (`0.02 ms` steps) or purposeful micro-offsets to sculpt upper-mid bite without thinning low-end weight.
- **Dynamic + Ribbon Classic Complementary Roles:**
  - **Shure SM57 (Cap Edge):** Aggressive $1.8\text{ kHz} - 4.5\text{ kHz}$ midrange bite and tight low-end focus; lacks deep sub-weight and can sound boxy alone.
  - **Royer R121 / Coles 4038 (Figure-8 Ribbon):** Massive $85\text{ Hz} - 250\text{ Hz}$ chest thump and silky rolled-off highs above $5\text{ kHz}$, naturally smoothing digital fizz.
- **Polarity Check on Dual-Speaker Blends:** When combining two completely different speakers (e.g., `Celestion V30` + `G12M Greenback`), low-end phase rotation below $160\text{ Hz}$ may differ slightly. Flipping polarity (`180°`) and nudging `0.10 ms - 0.35 ms` quickly reveals which polarity locks chest punch vs. hollow thinness.

---

## Recommended Ultrarig Dual-IR Matrix

```
[Amp / Power-Stage Output]
   │
   ├──► [IR Slot A: Dynamic Close Mic (SM57 Cap Edge / Fredman)]
   │       ├─► Level: 0 dB (Primary Bite Anchor)
   │       ├─► Micro-Delay: 0.00 ms to 0.40 ms (Sweep by 0.05 ms while checking 120–400 Hz weight)
   │       └─► HPF 75 Hz / Optional 4.1 kHz fizz dip
   │
   ├──► [IR Slot B: Ribbon / Condenser Body Mic (R121 / U47 / MD421)]
   │       ├─► Level: -3.5 dB to -1.5 dB (Warmth & Low-Mid Fill)
   │       ├─► Polarity: Normal or 180° Test + Sub-ms Align
   │       └─► LPF 6.8 kHz (keeps air smooth)
   │
   └──► [Optional IR Slot C: Far-Field Room Mic (U67 / KM184 @ 1.5 m)]
           ├─► Delay: Keep natural 4–8 ms room arrival intact! (Do NOT time-align room mics!)
           ├─► Level: -14 dB to -10 dB, HPF 220 Hz
           └─► Mixes natural wood room depth cleanly ──► [Stereo Master Bus]
```

### Rule: Align Close Mics, Keep Room Mics Delayed
Always time-align **close microphones** (`SM57`, `MD421`, `R121`, `e906`) so their low-end ($80\text{ Hz}-250\text{ Hz}$) sums constructively (+3 dB to +6 dB solid punch). By contrast, **never** strip the natural `4 ms - 12 ms` arrival delay from distant room mics — that gap is what makes a room mic sound three-dimensional rather than comb-filtered.

---

## Parameter Specifications

| Blend / Technique | Slot A (Primary) | Slot B (Secondary) | Alignment & Crossover Tips |
| :--- | :--- | :--- | :--- |
| **Classic 57 + 121 Studio Rock** | `SM57 Cap Edge` ($0\text{ dB}$) | `Royer R121 Cap Edge` ($-2.5\text{ dB}$) | Align peaks within $0.05\text{ ms}$; adjust `R121` level for exact low-mid chest weight |
| **Fredman Dual-57 Metal** | `SM57 On-Axis` ($0\text{ dB}$) | `SM57 45° Off-Axis` ($-3.0\text{ dB}$) | Co-locate capsule tips (nearly $0.00\text{ ms}$); off-axis cuts $3\text{ kHz}-4\text{ kHz}$ harshness naturally |
| **57 + MD421 Scoop Punch** | `SM57 Cap` ($0\text{ dB}$) | `Sennheiser MD421 Cone` ($-2.0\text{ dB}$) | Align sub-fundamentals; `421` supplies aggressive $90\text{ Hz}$ thump and crisp pick snap |
| **V30 + Greenback Speaker Mix** | `4x12 V30 (SM57)` ($0\text{ dB}$) | `4x12 G12M-25 (R121)` ($-2.0\text{ dB}$) | Check $100\text{ Hz}-200\text{ Hz}$ phase correlation; trim $0.15\text{ ms}$ if low mids thin out |
| **Bass Blend (SVT + DI)** | `8x10 Ampeg (U47 FET)` ($0\text{ dB}$) | `Clean/Driven DI (<180 Hz)` ($-2.0\text{ dB}$) | Time-align cab IR to match DI low-end phase around $60\text{ Hz}-140\text{ Hz}$ |
| **Post-Sum Surgical EQ** | Global Bus | Global Bus | `HPF 75–85 Hz` ($18\text{ dB/oct}$) + `LPF 7.5–8.5 kHz` ($12\text{ dB/oct}$) |

---

## Curated Ultrarig Scenes

### 1. Zero-Fizz High-Gain 57 + 121 Metal Standard
- **Target Use:** Modern metalcore, thrash, and tight rock rhythms on `5150 / Mesa / Diezel` models.
- **Chain:** `Mesa 4x12 V30: SM57 Cap Edge (0 dB, 0.00 ms)` + `Royer R121 (Cap Edge, -2.5 dB, Phase-Aligned +0.12 ms)` → `Post-Sum HPF 82 Hz / LPF 7.8 kHz`.
- **Character:** Surgical pick articulation from the `57` fused with massive ribbon girth, removing the need for steep $4\text{ kHz}$ surgical EQ cuts.

### 2. Fredman 45° Dual-57 Modern Crunch
- **Target Use:** Scandinavian melodeath, modern hardcore, and aggressive drop-tuned tracking.
- **Chain:** `SM57 Straight On-Axis (0 dB)` + `SM57 45° Angled Off-Axis (-3.5 dB, +0.08 ms intentional micro-notch)` → `Post-Sum HPF 85 Hz / LPF 7.5 kHz`.
- **Character:** Naturally scoops annoying $3.2\text{ kHz}$ fizz acoustically via microphone geometry rather than post-EQ.

### 3. Vintage Tweed / Plexi Woody Room Blend (Close + Room)
- **Target Use:** Classic rock, roots blues, and dynamic single-coil tones that feel like an amp in a real wooden tracking room.
- **Chain:** `Greenback 4x12: Coles 4038 Close (0 dB)` + `SM57 Cap Edge (-4.0 dB)` + `Neumann U67 Far Room (-11 dB, +6.5 ms natural delay, HPF 220 Hz)`.
- **Character:** Warm, breathing air around chords without losing close-mic transient immediacy.

### 4. Dual-Cab Stereo Spread (Left V30 / Right G12T-75 or Creamback)
- **Target Use:** Single-guitarist live stereo rigs or wide clean/edge-of-breakup chord beds.
- **Chain:** `IR Left: V30 SM57+R121 Mix (Pan 100% L)` / `IR Right: Creamback H-75 SM57+U47 Mix (Pan 100% R, +0.25 ms subtle stereo offset for width, verify mono fold-down)`.
- **Character:** Huge dual-cabinet wall of sound while maintaining safe mono compatibility on single-channel club PAs.

---

## Hardware Controller & Preset Mapping

### M-VAVE Tank-G / Tank-B & Black Box (Pre-Baked Multi-Mic `.wav` Export)
Compact hardware pedals typically host **one IR slot per preset**, meaning dual-mic blending and phase alignment must be **baked into a single summed `.wav` IR** before loading onto hardware:
- **Step 1 (Ultrarig / DAW Bake):** Combine your `SM57` + `R121` (and optional low-level room mic) inside Ultrarig, verify phase alignment (`0.05 ms` sweep until low-mids hit maximum fullness), apply `HPF 80 Hz / LPF 8.0 kHz`, and export a `24-bit / 44.1 kHz` (or `48 kHz`) mono `.wav` impulse (`20 ms - 40 ms` length for zero latency).
- **Step 2 (Tank-G / Black Box Load):** Upload the pre-blended `SM57_R121_PhaseAligned.wav` directly into your hardware `CAB` slot (`LEVEL 82–88%`).
- **Benefit:** You get studio two-mic authority in a single slot on pocket hardware without extra CPU load or phase mismatches live.
