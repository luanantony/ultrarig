# 3-Band Multiband Compressor Guide for Extended-Range Bass & Guitar

This guide details phase-coherent **4th-order Linkwitz-Riley (24 dB/oct)** spectral splitting, **anti-pumping independent band ballistics**, Andy Sneap-style **palm-mute low-band control**, and preset configuration for **3-Band Multiband Compression** within UltraRig for M-VAVE hardware (Tank-B, Tank-G v1/v2, and Black Box).

---

## 1. Spectral Dynamics & Why Broadband Compressors Pump

On extended-range instruments—such as **5/6-string electric basses** ($B_0 = 30.87\text{ Hz}$ to $C_3$) and **7/8-string baritone metal guitars** ($F\#_1 = 46.2\text{ Hz}$ to $E_4$)—low strings produce substantially more raw voltage energy than plain treble strings.

```
Instrument In ──► [ Linkwitz-Riley 24 dB/oct 3-Band Crossover ] (Flat 0 dB Sum / Zero Phase Dip)
                       │
                       ├──► [ Low Band (< 140 Hz) ] ──────► [ Tight Comp (4.5:1 | Att: 24 ms) ] ───┐
                       ├──► [ Mid Band (140 Hz - 1.6 kHz) ]► [ Gentle Comp (2.5:1 | Att: 15 ms) ] ─┼──► Sum Out
                       └──► [ High Band (> 1.6 kHz) ] ────► [ Fast Pop Limiter (6:1 | Att: 1.5 ms) ]┘
```

### 1.1 Solving the Broadband "Low-End Pumping" Problem

1. **The Broadband Flaw:** If a single-band compressor clamps $-8\text{ dB}$ of gain reduction to control a heavy low $B_0$ thumb slap or palm-muted chug, it simultaneously pulls down the midrange and high frequencies by $-8\text{ dB}$. Treble pops vanish, upper chords breathe erratically, and clarity collapses.
2. **Linkwitz-Riley LR4 (24 dB/oct) Crossover Splitting:** Dividing audio via cascaded Butterworth stages guarantees exact **$0\text{ dB}$ flat frequency summation** and zero phase cancellation at crossover boundaries:
   - **Low Band ($< 140\text{ Hz}$):** Anchors sub-fundamentals tightly with high ratio (`4.5:1`) and slower attack (`24 ms`), locking low-B/E chest weight uniformly without choking transients.
   - **Mid Band ($140\text{ Hz} - 1.6\text{ kHz}$):** Runs light compression (`2.2:1 - 3.0:1`), preserving woody vocal growl and open chord dynamics.
   - **High Band ($> 1.6\text{ kHz}$):** Employs fast peak limiting (`1.5 ms` attack) to tame piercing slap pops or fret clack *without* ducking low-end bass sustain!

### 1.2 The Metal Production Secret: Andy Sneap Low-Band Chug Taming

During heavy palm-muted rhythm chugs on 7/8-string guitars or downtuned 6-strings, speaker cabinets build up massive localized low-mid spikes around $100\text{ Hz} - 220\text{ Hz}$. Setting the Low Band (`< 210 Hz`) to compress *only* when palm mutes exceed its threshold keeps rhythm chugs surgical and razor-tight while leaving normal open notes and leads fat and natural!

---

## 2. DSP Signal Chain & Processing Topology

```
Instrument Input (Extended-Range Bass / 7 & 8-String Guitar / Post-Cab Master Bus)
   │
   ├───► [ Unprocessed Parallel Dry Blend (New-York Compression Mix) ] ───────────────────┐
   │                                                                                      │
   ▼                                                                                      │
[ 4th-Order Linkwitz-Riley 3-Band Crossover (f_low: 140-220 Hz | f_high: 1.4-2.4 kHz) ]   │
   ├── Band 1 (Low Sub):  RMS Comp (Ratio 4.5:1 | Attack 24 ms | Release 140 ms | Makeup) ┼──► Sum Out
   ├── Band 2 (Mid Body): Soft Optical Comp (Ratio 2.5:1 | Attack 16 ms | Release 180 ms) ┤
   └── Band 3 (High Snap): Fast Peak Limiter (Ratio 6.0:1 | Attack 1.5 ms | Release 70 ms)┘
```

---

## 3. Parameter Specifications

| Parameter | Range | Default | Unit | Description |
| :--- | :--- | :--- | :--- | :--- |
| `CROSS_LOW_HZ` | `80` - `300` | `145` | Hz | Crossover boundary separating sub-fundamentals from midrange. |
| `CROSS_HIGH_HZ`| `800` - `4000`| `1600` | Hz | Crossover boundary separating vocal mids from snap/string brilliance. |
| `LOW_RATIO` | `1.5:1` - `12:1`| `4.5:1`| ratio| Compression ratio controlling sub-bass consistency. |
| `LOW_THRESH` | `-40` to `0` | `-20` | dBFS | Threshold engaging low-band sub clamping. |
| `MID_RATIO` | `1.0:1` - `8:1`| `2.5:1` | ratio| Gentle midrange dynamic control preserving woody bloom. |
| `HIGH_RATIO` | `1.5:1` - `12:1`| `5.0:1`| ratio| Clamps piercing fret pops and pick transients independently. |
| `HIGH_ATTACK` | `0.5` - `20.0`| `1.5` | ms | Fast attack speed taming slap/pick clack on upper harmonics. |
| `BAND_MAKEUP_L`| `-6` to `+12` | `+2.5` | dB | Independent output trim per band (doubles as a dynamic 3-band EQ!).|
| `PARALLEL_MIX` | `0` - `100` | `90` | % | Mixes uncompressed raw dynamics back beneath compressed bands. |

---

## 4. Factory Scene Presets

### Scene A: Modern 5-String Slap Precision (Marcus Miller / Hyper Luminal)
- **Concept:** Massive, studio-mastered 5-string slap bass voice—rock-solid low $B_0/E_1$ weight locked uniformly underneath fast, non-piercing $G$-string pops.
- **Crossovers:** `CROSS_LOW_HZ = 140 Hz`, `CROSS_HIGH_HZ = 1.8 kHz`.
- **Ballistics:** Low (`4.5:1`, `-20 dBFS`, `+2.5 dB` makeup), Mid (`2.0:1`, `-16 dBFS`), High (`6.0:1`, `1.2 ms` attack, `+2.0 dB` sparkle).
- **Mix:** `PARALLEL_MIX = 85%`.

### Scene B: 7/8-String Metal Djent Tightness (Post-Cab Palm-Mute Control)
- **Concept:** Replicates the classic metal studio multiband trick clamping low-end palm-mute thump ($< 210\text{ Hz}$) dynamically without thinning open chords!
- **Crossovers:** `CROSS_LOW_HZ = 210 Hz`, `CROSS_HIGH_HZ = 2.4 kHz`.
- **Ballistics:** Low (`5.5:1`, `-18 dBFS`, fast `10 ms` attack), Mid (`1.5:1` nearly bypassed), High (`3.0:1` gentle pick fizz polish).
- **Placement:** Post-Cabinet IR (`Diezel V30` / `Peavey 5150`).

### Scene C: Acoustic Fingerpicking Balanced Bloom (7-String & Steel Folk)
- **Concept:** Prevents heavy thumb basslines (*baixarias*) from ducking delicate treble melodies on classical, nylon 7-string, and dreadnought acoustics.
- **Crossovers:** `CROSS_LOW_HZ = 200 Hz`, `CROSS_HIGH_HZ = 2.2 kHz`.
- **Ballistics:** Low (`3.4:1`, `18 ms` attack), Mid (`2.0:1`), High (`3.5:1`, `2.5 ms` attack taming nail clicks).

### Scene D: Mastering Bus Broadcast Polish (Final Live Output Glue)
- **Concept:** Transparent, gentle mastering-style 3-band leveling ensuring consistent SPL translation across club PA systems and live streams.
- **Ballistics:** Gentle `2.0:1` across all bands (`CROSS_LOW = 120 Hz`, `CROSS_HIGH = 2.5 kHz`), `PARALLEL_MIX = 100%`.

---

## 5. Hardware Setup & Mapping

### Tank-B Control Assignments
- **Built for Tank-B Extended-Range:** Tank-B bassists playing 5- and 6-string instruments gain instant studio consistency from Scene A (`CROSS_LOW_HZ = 140 Hz`), ensuring your low $B_0$ string translates cleanly on tiny practice speakers and massive festival subs alike!
- **Footswitch 1:** Scene A (Slap Precision) / Scene D (Broadcast Output Glue).
- **Knob 1 (LOW COMP):** Low-Band Threshold & Makeup Weight.
- **Knob 2 (HIGH SNAP):** High-Band Slap Pop Limiter / Treble Sparkle.

### Tank-G (v1 / v2) Control Assignments
- Insert Scene B (`210 Hz` Low-Band Chug Control) directly *after* high-gain amp/cab modeling blocks (e.g., 5150, Rectifier, VH4) to eliminate muddy stage cabinet woof instantaneously!

### Black Box Desktop Configuration
- **Real-Time Gain Reduction Metering:** Monitor Low, Mid, and High band compression activity independently in the web editor to calibrate `LOW_THRESH` precisely to your instrument's pickup output!
