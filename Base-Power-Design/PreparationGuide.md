# Preparation Guide — Smelting, Pre-Build & Labeller Reference

Use this guide to gather raw ores, smelt required alloys, pre-craft sub-components, and apply exact **Labeller** names before wiring the grid.

---

## 1. Ingot & Alloy Requirements

Totals are split into **Grid Infrastructure** (transformers, cables, housings, consoles, APC) and **Station Batteries** (shown per 1 battery and for a recommended **12-battery** 2-per-bank setup), based on standard [Stationeers Community Wiki](https://stationeers-wiki.com "stationeers electronics printer recipes") recipes.

| Ingot / Alloy | Grid Infrastructure Only | Per Station Battery *(incl. 2× Steel Sheets)* | Full Build Total *(Infrastructure + 12 Batteries)* |
| :--- | :---: | :---: | :---: |
| **Copper** | `252 g` | `20 g` | **`492 g`** |
| **Gold** | `160 g` | `20 g` | **`400 g`** |
| **Iron** | `167 g` | `4 g` *(for 2× Iron Sheets)* | **`215 g`** |
| **Steel** *(Alloy)* | `0 g` | `20 g` | **`240 g`** |
| **Electrum** *(Alloy)* | `30 g` | `0 g` | **`30 g`** |
| **Constantan** *(Alloy)* | `30 g` | `0 g` | **`30 g`** |
| **Silicon** *(incl. 6× Glass Sheets)* | `18 g` | `0 g` | **`18 g`** |

> **Printer Tier Check:** Crafting **Cable Coil (Super Heavy)** requires a **Tier Two Electronics Printer** (with the Tier 2 upgrade mod installed) [1.5.1]. All other kits craft at Tier One [1.2.1].

---

## 2. Raw Ore Smelting Totals

If you are starting from raw mined ores in your Furnace or Advanced Furnace (using standard [Stationeers Furnace Recipes](https://stationeers-wiki.com "stationeers furnace recipes")), mine and smelt the following quantities:

| Raw Ore | Infrastructure Only | Full Build *(+ 12 Station Batteries)* | Smelting Allocation |
| :--- | :---: | :---: | :--- |
| **Copper Ore** | `267 g` | **`507 g`** | `492 g` pure Copper + `15 g` alloyed into Constantan |
| **Gold Ore** | `175 g` | **`415 g`** | `400 g` pure Gold + `15 g` alloyed into Electrum |
| **Iron Ore** | `167 g` | **`395 g`** | `215 g` pure Iron + `180 g` alloyed into Steel |
| **Coal Ore** | `0 g` | **`60 g`** | Alloyed with `180 g` Iron to produce `240 g` Steel |
| **Silicon Ore** | `18 g` | **`18 g`** | `12 g` Silicon ingots + `6 g` smelted/printed into Glass Sheets |
| **Silver Ore** | `15 g` | **`15 g`** | Alloyed with `15 g` Gold to produce `30 g` Electrum |
| **Nickel Ore** | `15 g` | **`15 g`** | Alloyed with `15 g` Copper to produce `30 g` Constantan |

### Furnace Alloy Target Windows
- **Steel (`3× Iron + 1× Coal` → `4× Steel`):** `1.0 – 100 MPa` | `900 K – 100 kK` (`627 °C+`) [1.5.4]
- **Electrum (`1× Gold + 1× Silver` → `2× Electrum`):** `0.8 – 2.4 MPa` | `600 K – 100 kK` (`327 °C+`) [1.5.4]
- **Constantan (`1× Copper + 1× Nickel` → `2× Constantan`):** `20 – 100 MPa` | `1,000 K – 10 kK` (`727 °C+`) [1.5.4]

---

## 3. Pre-Build Checklist (Before Laying Cable)

- [ ] **Room Atmosphere Check:** Place Station Batteries inside a pressurized, heated enclosure (`> 6.3 kPa` and `≥ 0 °C`). In a vacuum or below the Armstrong limit (`6.3 kPa`), every Station Battery passively leaks **50 W**; in a warm pressurized room, leakage drops to **10 W** per battery [1.3.4].
- [ ] **Pre-Paint Cable Stacks:** Spray-paint stacks of **Regular Cable** **Orange** before placing them (painting a full stack of 50 uses only 1 paint charge) [1.5.2]. Use Orange exclusively for the isolated IC10 data network so you never accidentally bridge it to Heavy/Super Heavy power lines.
- [ ] **Pre-Craft Finishing Sheets:** Print **2× Iron Sheets per Station Battery** (`24×` Iron Sheets for 12 batteries) in your Autolathe and **6× Glass Sheets** (for the 6 LED Displays) in your Furnace/Autolathe so construction isn't interrupted.
- [ ] **Verify Stationpedia Prefab Hashes (`F1`):** Confirm these three prefab hashes match your current game build before flashing the IC10 chips:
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
- [ ] All batteries in Bank 5 (Furnaces): `Bat-Furnaces`
- [ ] All batteries in Bank 6 (Trading): `Bat-Trading`

### Charging Gate Transformers — Large
- [ ] Bank 1 Charging Gate: `TX-Charge-Atmos`
- [ ] Bank 2 Charging Gate: `TX-Charge-Doors`
- [ ] Bank 3 Charging Gate: `TX-Charge-Greenhouse`
- [ ] Bank 4 Charging Gate: `TX-Charge-Tooling`
- [ ] Bank 5 Charging Gate: `TX-Charge-Furnaces`
- [ ] Bank 6 Charging Gate: `TX-Charge-Trading`

### Emergency Cross-Feed Transformers — Small
- [ ] Bank 4 → Bank 1 Emergency Bridge: `TX-XFeed-Tooling`
- [ ] Bank 5 → Bank 1 Emergency Bridge: `TX-XFeed-Furnaces`
- [ ] Bank 6 → Bank 1 Emergency Bridge: `TX-XFeed-Trading`

### Consoles & Housings
- [ ] LED Display 1 (Atmospherics): `LED-Atmos`
- [ ] LED Display 2 (Doors): `LED-Doors`
- [ ] LED Display 3 (Greenhouse): `LED-Greenhouse`
- [ ] LED Display 4 (Tooling): `LED-Tooling`
- [ ] LED Display 5 (Furnaces): `LED-Furnaces`
- [ ] LED Display 6 (Trading): `LED-Trading`
- [ ] Logic APC: `APC-PowerLogic`
- [ ] IC10 Housing 1: `IC-ChargePriority`
- [ ] IC10 Housing 2: `IC-CrossFeed`
- [ ] IC10 Housing 3: `IC-DisplayDriver`
