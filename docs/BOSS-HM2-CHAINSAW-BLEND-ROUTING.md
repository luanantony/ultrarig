# Boss HM-2 "Swedish Chainsaw" & Parallel Blend Routing Guide

This guide outlines Ultrarig signal-chain topologies, dual-gyrator EQ resonance shaping (`85 Hz` + `1.0 kHz`), **Parallel Amp/Clean Blending** (*Entombed*, *Dismember*, *Nails*, *Kurt Ballou / GodCity* technique), and hardware preset mappings modeled after the **MIJ Boss HM-2 Heavy Metal** pedal.

---

## HM-2 Circuit Physics & The "All Knobs Dimed" Chainsaw Resonance

Originally designed in 1983 to make Stratocasters sound like Marshall stacks, the **Boss HM-2** became an extreme metal icon in early 1990s Stockholm when players cranked **all four knobs (`Level`, `Low`, `High`, `Distortion`) to 10 (`dimed`)** into a crunching tube amp:

- **Dual Gyrator Active EQ (`~85 Hz` Low + `~1.05 kHz` High Peak):** Contrary to typical tone stacks, the HM-2's `Low` and `High` controls are fixed active gyrator filters capable of massive `+18 dB` narrow boosts. Diming `High` produces the infamous nasal, tearing **$1.0\text{ kHz}-1.3\text{ kHz}$ "chainsaw"** buzzsaw spike, while diming `Low` injects thunderous $85\text{ Hz}$ low-end girth.
- **Why Raw Inline HM-2 Fails in Modern Dense Mixes:** Running a dimed HM-2 straight into a clean or heavily distorted amp turns complex palm-muted chords into an indistinct, booming wall of mush where note fundamentals and pick transients vanish.
- **The Modern Studio Secret — Parallel Blend Routing:** Instead of running the HM-2 100% inline in front of everything, split the guitar inside Ultrarig:
  - **Path A (Core Tight Amp — 55–70%):** Guitar (or light TS boost) → **5150 / JCM800 / Marshall Plexi** (`Tight Crunch`, zero mud).
  - **Path B (Chainsaw Bite — 30–45%):** Guitar → **HM-2 Dimed (`Dist 80–100%`, `HPF 140 Hz` pre-trim optional)** → same or clean amp channel + **phase-aligned 4x12 Cab IR**.
  - **Result:** The tight 5150/JCM800 supplies surgical pick articulation and solid palm-mute low end while the parallel HM-2 sprays unmistakable Swedish chainsaw grind across `$1.0\text{ kHz}$`!
- **Phase Alignment Warning on Parallel Splits:** If mixing a **HM-2 into a Clean/Crunch Amp** alongside a **Tight 5150**, verify **polarity (`0° / 180°`)** at the parallel sum! Some distortion topologies invert audio phase by $180^\circ$ — if low-mids drop out when blending Path B up, flip polarity on the HM-2 path immediately.

---

## Recommended Ultrarig Parallel Chainsaw Chain

```
[Passive / High-Output Humbucker (B-Standard / C-Standard / Drop D)]
   │
   ▼
[Fast Sidechain Noise Gate] ──► Keyed from Dry DI, Threshold -44 dB, Hold 12 ms
   │
   ├──► [PATH A: Tight Rhythm Core (60% Mix)]
   │       ├─► Optional TS Pre-Boost (Drive 0%, Tone 60%, Level 85%)
   │       └─► Peavey 5150 / Marshall JCM800 Crunch (Tight Palm-Mute Anchor)
   │
   └──► [PATH B: Swedish Chainsaw Parallel (40% Mix)]
           ├─► Optional Pre-HPF 130 Hz (keeps sub-bass from flubbing!)
           ├─► Boss HM-2 Model (Level 100%, Low 75–100%, High 100%, Dist 70–100%)
           └─► Marshall / Peavey Amp Clean-to-Crunch + Polarity Check (0° / 180°)
   │
   ▼ (Phase-Aligned Sum!)
[4x12 Marshall 1960 G12T-75 / Celestion V30 Cab IR] ──► SM57 + MD421 (LPF 7.4 kHz)
   │
   ▼
[Post-Cab Multi-Band Clamp] ──► 90–210 Hz Dynamic Thump Control + HPF 80 Hz
```

### Inline Amp-Voicing Alternative (Single Path)
If running the HM-2 **strictly in front** of a single Marshall JCM800 or Peavey Bandit: back `HM-2 Distortion` down slightly to **60–75%** (dimed `Dist` adds mostly mud while dimed `High` + `Low` already create the chainsaw tone!), keep `Amp Gain` moderate (**35–48%**), and use a **tight `V30` or `G12T-75` 4x12 IR** with a post-cab `85 Hz HPF`.

---

## Parameter Specifications

| Stage / Parameter | Classic Entombed Inline | Modern Parallel Blend (Nails/Trap Them) | Hardcore Crust / Bass Blend | Technical Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Input Gate** | $-44\text{ dB}$ (Fast) | $-42\text{ dB}$ (Fast) | $-46\text{ dB}$ | Silences extreme HM-2 self-oscillation/noise between chugs |
| **HM-2 Level / Dist** | `Level 100%` / `Dist 85–100%` | `Level 100%` / `Dist 65–85%` | `Level 100%` / `Dist 55–75%` | Lowering `Dist` slightly preserves note clarity inside dimed EQ |
| **HM-2 Low (`~85 Hz`)** | $100\%$ (`Dimed`) | $70\% - 100\%$ (`+130 Hz Pre-HPF`) | $85\%$ (or `Blend <200 Hz Clean`) | Injects massive Swedish chest bloom (`tame sub mud with pre-HPF`) |
| **HM-2 High (`~1.05 kHz`)** | $100\%$ (`Dimed`) | $95\% - 100\%$ (`Dimed`) | $85\% - 100\%$ | Delivers unmistakable tearing buzzsaw midrange peak |
| **Parallel Path A Mix** | — | $58\% - 68\%$ (`5150 / JCM800`) | $65\%$ (`Clean SVT Sub` for Bass) | Anchors tight pick attack and modern chord intelligibility |
| **Parallel Path B Mix** | $100\%$ Inline | $32\% - 42\%$ (`HM-2 Path`) | $35\%$ (`HM-2 Grit Path`) | Sprays chainsaw texture cleanly without burying riffs |
| **Amp Model & Gain** | `JCM800` / `Peavey Bandit` (`42%`) | `5150 / Recto Crunch` (`48%`) | `Orange / Ampeg SVT` (`40%`) | Prevents double-clipping mush when feeding hot HM-2 EQ |
| **Cab IR & LPF** | `1960A G12T-75` (`LPF 7.2 kHz`) | `V30 + G12T-75` (`LPF 7.4 kHz`) | `8x10 SVT` / `4x12 V30` (`6.5 kHz`) | Rounds upper-frequency grit while emphasizing $1\text{ kHz}$ roar |

---

## Curated Ultrarig Scenes

### 1. Sunlight Studios 1990 Entombed Inline Chainsaw (`Left Hand Path`)
- **Target Use:** Classic Stockholm death metal (`B-Standard` tuning), ferocious tremolo-picked riffs, and raw garage filth.
- **Chain:** `Fast Gate (-44 dB)` → `Boss HM-2 (Level 100%, Low 100%, High 100%, Dist 88%)` → `Peavey Bandit / Marshall JCM800 (Gain 38%, Bass 46%, Mid 52%, Treb 50%)` → `Marshall 1960A G12T-75 IR (SM57 + MD421, HPF 80 Hz, LPF 7.2 kHz)` → `Short Studio Room (0.8 s)`.
- **Character:** Authentic, cavernous early-90s Swedish buzzsaw roar straight from Stockholm.

### 2. Modern Kurt Ballou Parallel 5150 + HM-2 Hybrid
- **Target Use:** Ultra-tight modern death-grind, hardcore (`Nails`, `Black Breath`, `All Pigs Must Die`), and articulate chugs.
- **Chain:** *Path A (62%):* `TS Boost (Drive 0%)` → `Peavey 5150 Block Letter (Gain 48%)` | *Path B (38%):* `130 Hz Pre-HPF` → `HM-2 Dimed (Dist 72%, Polarity Verified)` → `Shared 4x12 V30 + G12T-75 IR` → `Sneap 90–210 Hz Dynamic Clamp (-4 dB)`.
- **Character:** Combines lethal modern 5150 palm-mute precision with tearing `$1.1\text{ kHz}$` chainsaw aggression.

### 3. Shoegaze & Post-Metal Dimed Wall of Sound
- **Target Use:** Massive slow minor chords (*My Bloody Valentine* / *Deafheaven* / *Cult of Luna* inspired), soaked in pre-distortion reverb.
- **Chain:** `Reverse Reverb / Early Plate (Pre-HM-2, 24% Mix)` → `HM-2 (Low 85%, High 80%, Dist 68%)` → `Hiwatt DR103 / Twin Clean Headroom` → `4x12 Greenback + Ribbon IR (LPF 6.8 kHz)` → `Lush Stereo Hall (3.6 s)`.
- **Character:** Huge, velvety, swirling wall of chainsaw overdrive with shimmering stereo depth.

### 4. Bi-Amp Chainsaw Bass (`Clean Sub <160 Hz` + `HM-2 >160 Hz`)
- **Target Use:** Aggressive crust-punk, death metal, and industrial bass guitar that slices through dual guitars.
- **Chain:** `165 Hz Crossover` → *Low:* `5:1 Comp + Noble Clean DI` | *High:* `HM-2 (Low 40%, High 95%, Dist 75%)` → `Ampeg 8x10 IR (LPF 6.2 kHz)` → `Phase-Aligned Sum`.
- **Character:** Devastating low-end punch untouched by fuzz, crowned by lethal midrange bass grind.

---

## Hardware Controller & Preset Mapping

### M-VAVE Tank-G / Tank-B (Inline Chainsaw Rig)
- **Slot A (Drive):** Engage the highest-saturation overdrive/fuzz slot (`DRIVE 75%`, `TONE 68%`) — or plug a physical Boss HM-2W ahead of Tank-G (`Slot B Clean/Crunch Marshall`).
- **Slot B (Amp):** Keep `AMP GAIN` relatively low (`32–42%`) on a British `JCM800` or Clean/Crunch model, and boost a parametric/graphic EQ band near **`1.0–1.2 kHz` (+6 to +8 dB)** if emulating the HM-2 gyrator peak cleanly.
- **Slot E (Cab IR):** Load a tight `1960A G12T-75` or `V30` IR (`HPF 82 Hz`, `LPF 7.2 kHz`).

### M-VAVE Black Box (Parallel Chainsaw Inside Ultrarig)
- **USB Routing:** Run Black Box as your dry/tight **Path A** (`5150 / JCM800` model) or send raw guitar DI over USB into **Ultrarig's Parallel HM-2 Splitter**, blending `35%` Chainsaw bite directly alongside your tight hardware crunch preset.
