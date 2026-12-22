# Preparation Guide — Smelting, Pre-Build & Labeller Reference (7-Bank Grid)

Use this guide to gather raw ores, smelt required alloys, pre-paint your color-coded cable stacks, and apply exact **Labeller** names before wiring the 7-bank grid.

---

## 1. Ingot & Alloy Requirements

Totals include the **3× Logic Writers**, **3× Logic Memories**, **9× Spray Paint cans**, and updated cable quantities, split into **Grid Infrastructure** and **Station Batteries** (per 1 battery and for a recommended **14-battery** 2-per-bank setup).

| Ingot / Alloy | Grid Infrastructure Only | Per Station Battery *(incl. 2× Iron Sheets)* | Full Build Total *(Infrastructure + 14 Batteries)* |
| :--- | :---: | :---: | :---: |
| **Copper** | `295 g` | `20 g` | **`575 g`** |
| **Gold** | `187 g` | `20 g` | **`467 g`** |
| **Iron** | `223 g` *(incl. 9× Paint cans)* | `4 g` *(for 2× Iron Sheets)* | **`279 g`** |
| **Steel** *(Alloy)* | `0 g` | `20 g` | **`280 g`** |
| **Electrum** *(Alloy)* | `35 g` | `0 g` | **`35 g`** |
| **Constantan** *(Alloy)* | `30 g` | `0 g` | **`30 g`** |
| **Silicon** *(incl. 7× Glass Sheets)* | `21 g` | `0 g` | **`21 g`** |

> **Printer Tier Check:** Crafting **Cable Coil (Super Heavy)** requires a **Tier Two Electronics Printer** (with the Tier 2 upgrade mod installed). All other kits craft at Tier One.

---

## 2. Raw Ore Smelting Totals

If starting from raw mined ores in your Furnace or Advanced Furnace, mine and smelt the following quantities:

| Raw Ore | Infrastructure Only | Full Build *(+ 14 Station Batteries)* | Smelting Allocation |
| :--- | :---: | :---: | :--- |
| **Copper Ore** | `310 g` | **`590 g`** | `575 g` pure Copper + `15 g` alloyed into Constantan |
| **Gold Ore** | `205 g` | **`485 g`** | `467 g` pure Gold + `18 g` alloyed into Electrum |
| **Iron Ore** | `223 g` | **`493 g`** | `279 g` pure Iron + `210 g` alloyed into Steel *(+ 4 g buffer)* |
| **Coal Ore** | `0 g` | **`70 g`** | Alloyed with `210 g` Iron to produce `280 g` Steel |
| **Silicon Ore** | `21 g` | **`21 g`** | `14 g` Silicon ingots + `7 g` smelted/printed into Glass Sheets |
| **Silver Ore** | `18 g` | **`18 g`** | Alloyed with `18 g` Gold to produce `36 g` Electrum *(1 g spare)* |
| **Nickel Ore** | `15 g` | **`15 g`** | Alloyed with `15 g` Copper to produce `30 g` Constantan |

---

## 3. Pre-Build Checklist (Before Laying Cable)

- [ ] **Room Atmosphere Check:** Place Station Batteries inside a pressurized, heated enclosure (`> 6.3 kPa` and `≥ 0 °C`) so passive battery leakage stays at **10 W** per battery instead of **50 W**.
- [ ] **Pre-Paint Full Cable Stacks:** Spray-paint whole stacks of cable before placing them (1 paint spray colors an entire stack of 50):
  - **Orange:** Super Heavy (solar trunk), Heavy (TX-to-battery), Regular (monitoring backbone)
  - **Silver:** Heavy (cross-feed bridges & Logic Writer outputs)
  - **Khaki:** Heavy & Regular (Atmospherics)
  - **Purple:** Heavy & Regular (Doors)
  - **Green:** Heavy & Regular (Greenhouse)
  - **Grey:** Heavy & Regular (Tooling)
  - **Red:** Heavy & Regular (Lights)
  - **Yellow:** Heavy & Regular (Furnaces)
  - **Blue:** Heavy & Regular (Trading)
- [ ] **Pre-Craft Finishing Sheets:** Print **2× Iron Sheets per Station Battery** (`28×` Iron Sheets for 14 batteries) and **7× Glass Sheets** (for the 7 Medium LED Displays).
- [ ] **Manual Small TX Dial:** After placing `TX-XFeed-Tooling`, `TX-XFeed-Furnaces`, and `TX-XFeed-Trading`, use a Screwdriver on each to set its wattage limit to **`4,950 W`**.

---

## 4. Exact Labeller Naming Reference

All three IC10 scripts use `lbn` / `sbn` (batch-by-name) instructions. Names are **case-sensitive** and must match character-for-character.

### Station Batteries (Group Names)
- [ ] Bank 1 (Atmospherics): `Bat-Atmos`
- [ ] Bank 2 (Doors): `Bat-Doors`
- [ ] Bank 3 (Greenhouse): `Bat-Greenhouse`
- [ ] Bank 4 (Tooling): `Bat-Tooling`
- [ ] Bank 5 (Lights): `Bat-Lights`
- [ ] Bank 6 (Furnaces): `Bat-Furnaces`
- [ ] Bank 7 (Trading): `Bat-Trading`

### Charging Gate Transformers — Large
- [ ] Bank 1 Gate: `TX-Charge-Atmos`
- [ ] Bank 2 Gate: `TX-Charge-Doors`
- [ ] Bank 3 Gate: `TX-Charge-Greenhouse`
- [ ] Bank 4 Gate: `TX-Charge-Tooling`
- [ ] Bank 5 Gate: `TX-Charge-Lights`
- [ ] Bank 6 Gate: `TX-Charge-Furnaces`
- [ ] Bank 7 Gate: `TX-Charge-Trading`

### Cross-Feed Channels (Memory + Writer + Small TX)
- [ ] **Tooling Channel:** `Mem-XFeed-Tooling` | `LW-XFeed-Tooling` | `TX-XFeed-Tooling`
- [ ] **Furnaces Channel:** `Mem-XFeed-Furnaces` | `LW-XFeed-Furnaces` | `TX-XFeed-Furnaces`
- [ ] **Trading Channel:** `Mem-XFeed-Trading` | `LW-XFeed-Trading` | `TX-XFeed-Trading`

### Logic Writer Screwdriver Configuration
- [ ] `LW-XFeed-Tooling`: **In** = `Mem-XFeed-Tooling` | **Out** = `TX-XFeed-Tooling` | **Out Var** = `On`
- [ ] `LW-XFeed-Furnaces`: **In** = `Mem-XFeed-Furnaces` | **Out** = `TX-XFeed-Furnaces` | **Out Var** = `On`
- [ ] `LW-XFeed-Trading`: **In** = `Mem-XFeed-Trading` | **Out** = `TX-XFeed-Trading` | **Out Var** = `On`

### Consoles & Housings
- [ ] LED Displays: `LED-Atmos`, `LED-Doors`, `LED-Greenhouse`, `LED-Tooling`, `LED-Lights`, `LED-Furnaces`, `LED-Trading`
- [ ] Logic APC: `APC-PowerLogic`
- [ ] IC10 Housings: `IC-ChargePriority`, `IC-CrossFeed`, `IC-DisplayDriver`
