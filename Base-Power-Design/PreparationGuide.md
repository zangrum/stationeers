# Preparation Guide — Smelting, Pre-Build & Labeller Reference (7-Bank Grid)

Use this guide to gather raw ores, smelt required alloys, pre-craft sub-components, and apply exact **Labeller** names before wiring the 7-bank grid.

---

## 1. Ingot & Alloy Requirements

Totals are split into **Grid Infrastructure** (transformers, cables, housings, consoles, APC) and **Station Batteries** (shown per 1 battery and for a recommended **14-battery** 2-per-bank setup), based on standard [Stationeers Community Wiki](https://stationeers-wiki.com "stationeers electronics printer recipes") recipes.

| Ingot / Alloy | Grid Infrastructure Only | Per Station Battery *(incl. 2× Iron Sheets)* | Full Build Total *(Infrastructure + 14 Batteries)* |
| :--- | :---: | :---: | :---: |
| **Copper** | `266 g` | `20 g` | **`546 g`** |
| **Gold** | `172 g` | `20 g` | **`452 g`** |
| **Iron** | `179 g` | `4 g` *(for 2× Iron Sheets)* | **`235 g`** |
| **Steel** *(Alloy)* | `0 g` | `20 g` | **`280 g`** |
| **Electrum** *(Alloy)* | `35 g` | `0 g` | **`35 g`** |
| **Constantan** *(Alloy)* | `30 g` | `0 g` | **`30 g`** |
| **Silicon** *(incl. 7× Glass Sheets)* | `21 g` | `0 g` | **`21 g`** |

> **Printer Tier Check:** Crafting **Cable Coil (Super Heavy)** requires a **Tier Two Electronics Printer** (with the Tier 2 upgrade mod installed). All other kits craft at Tier One.

---

## 2. Raw Ore Smelting Totals

If you are starting from raw mined ores in your Furnace or Advanced Furnace (using standard [Stationeers Furnace Recipes](https://stationeers-wiki.com "stationeers furnace recipes")), mine and smelt the following quantities:

| Raw Ore | Infrastructure Only | Full Build *(+ 14 Station Batteries)* | Smelting Allocation |
| :--- | :---: | :---: | :--- |
| **Copper Ore** | `281 g` | **`561 g`** | `546 g` pure Copper + `15 g` alloyed into Constantan |
| **Gold Ore** | `190 g` | **`470 g`** | `452 g` pure Gold + `18 g` alloyed into Electrum |
| **Iron Ore** | `179 g` | **`449 g`** | `235 g` pure Iron + `210 g` alloyed into Steel *(+ 4 g buffer)* |
| **Coal Ore** | `0 g` | **`70 g`** | Alloyed with `210 g` Iron to produce `280 g` Steel |
| **Silicon Ore** | `21 g` | **`21 g`** | `14 g` Silicon ingots + `7 g` smelted/printed into Glass Sheets |
| **Silver Ore** | `18 g` | **`18 g`** | Alloyed with `18 g` Gold to produce `36 g` Electrum *(1 g spare)* |
| **Nickel Ore** | `15 g` | **`15 g`** | Alloyed with `15 g` Copper to produce `30 g` Constantan |

### Furnace Alloy Target Windows
- **Steel (`3× Iron + 1× Coal` → `4× Steel`):** `1.0 – 100 MPa` | `900 K – 100 kK` (`627 °C+`)
- **Electrum (`1× Gold + 1× Silver` → `2× Electrum`):** `0.8 – 2.4 MPa` | `600 K – 100 kK` (`327 °C+`)
- **Constantan (`1× Copper + 1× Nickel` → `2× Constantan`):** `20 – 100 MPa` | `1,000 K – 10 kK` (`727 °C+`)

---

## 3. Pre-Build Checklist (Before Laying Cable)

- [ ] **Room Atmosphere Check:** Place Station Batteries inside a pressurized, heated enclosure (`> 6.3 kPa` and `≥ 0 °C`). In a vacuum or below the Armstrong limit (`6.3 kPa`), every Station Battery passively leaks **50 W**; in a warm pressurized room, leakage drops to **10 W** per battery.
- [ ] **Pre-Paint Cable Stacks:** Spray-paint stacks of **Regular Cable** **Orange** before placing them (painting a full stack of 50 uses only 1 paint charge). Use Orange exclusively for the isolated IC10 data network so you never accidentally bridge it to Heavy/Super Heavy power lines.
- [ ] **Pre-Craft Finishing Sheets:** Print **2× Iron Sheets per Station Battery** (`28×` Iron Sheets for 14 batteries) in your Autolathe and **7× Glass Sheets** (for the 7 LED Displays) in your Furnace/Autolathe so construction isn't interrupted.
- [ ] **Verify Stationpedia Prefab Hashes (`F1`):** Confirm these prefab hashes match your current game build before flashing the IC10 chips:
  - `StructureBattery` (Station Battery): `-400115994`
  - `StructureTransformer` (Large Transformer): `757761522`
  - `StructureTransformerSmall` (Small Transformer): `-1694473495`
  - `StructureConsoleLED5` (Medium LED Display): `-815193061`

---

## 4. Exact Labeller Naming Reference

All three IC10 scripts use `lbn` / `sbn` (batch-by-name) instructions. Names are **case-sensitive** and must match character-for-character. Every battery inside a given bank shares the exact same group name.

### Station Batteries (Group Names)
- [ ] All batteries in Bank 1 (Atmospherics): `Bat-Atmos`
- [ ] All batteries in Bank 2 (Doors & Airlocks): `Bat-Doors`
- [ ] All batteries in Bank 3 (Greenhouse): `Bat-Greenhouse`
- [ ] All batteries in Bank 4 (Tooling & Printers): `Bat-Tooling`
- [ ] All batteries in Bank 5 (Base Lighting): `Bat-Lights`
- [ ] All batteries in Bank 6 (Furnaces): `Bat-Furnaces`
- [ ] All batteries in Bank 7 (Trading): `Bat-Trading`

### Charging Gate Transformers — Large
- [ ] Bank 1 Charging Gate: `TX-Charge-Atmos`
- [ ] Bank 2 Charging Gate: `TX-Charge-Doors`
- [ ] Bank 3 Charging Gate: `TX-Charge-Greenhouse`
- [ ] Bank 4 Charging Gate: `TX-Charge-Tooling`
- [ ] Bank 5 Charging Gate: `TX-Charge-Lights`
- [ ] Bank 6 Charging Gate: `TX-Charge-Furnaces`
- [ ] Bank 7 Charging Gate: `TX-Charge-Trading`

### Emergency Cross-Feed Transformers — Small *(Lights Excluded)*
- [ ] Bank 4 → Bank 1 Emergency Bridge: `TX-XFeed-Tooling`
- [ ] Bank 6 → Bank 1 Emergency Bridge: `TX-XFeed-Furnaces`
- [ ] Bank 7 → Bank 1 Emergency Bridge: `TX-XFeed-Trading`

### Consoles & Housings
- [ ] LED Display 1 (Atmospherics): `LED-Atmos`
- [ ] LED Display 2 (Doors): `LED-Doors`
- [ ] LED Display 3 (Greenhouse): `LED-Greenhouse`
- [ ] LED Display 4 (Tooling): `LED-Tooling`
- [ ] LED Display 5 (Lights): `LED-Lights`
- [ ] LED Display 6 (Furnaces): `LED-Furnaces`
- [ ] LED Display 7 (Trading): `LED-Trading`
- [ ] Logic APC: `APC-PowerLogic`
- [ ] IC10 Housing 1: `IC-ChargePriority`
- [ ] IC10 Housing 2: `IC-CrossFeed`
- [ ] IC10 Housing 3: `IC-DisplayDriver`
