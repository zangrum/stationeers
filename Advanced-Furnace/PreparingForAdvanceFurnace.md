# Preparing for the Advanced Furnace — Mining, Smelting & Routing Guide

## Overview
This pre-build checklist calculates every **ingot** you need to smelt and every **raw ore stack** you need to mine before starting construction on the **Advanced Furnace & Gas Conditioning System**.

* **All-Insulated Piping & Tanks (`3×` Routing Multiplier):** Sums the minimum straight-line pipe segments across all 6 subsystems (**144 segments**) and triples it (**432 segments**) using **100% `Kit (Pipe Insulated)`** alongside **11x `Kit (Tank Insulated)`** (including `MIX_BUS_BUF` and `EXH_HOT`) so hot, cold, and high-boiling-point gases remain thermally isolated from ambient room swings.
* **Heavy Wiring (`3×` Routing Multiplier):** Sums the minimum power and data cable segments across all machines, pumps, heaters, analyzers, valves, transformers, vending machine, IC housings, and consoles (**130 segments**) and triples it (**390 segments**, or **39x `Cable Coil (Heavy)`**).
* **Complete Transformer-Isolated & Anti-Liquefaction Coverage:** Includes all machines, 1x Refrigerated Vending Machine (`VEND_ICE`), 11x Small Insulated Tanks (with Large Tank delta notes), 14x Medium Gas Filters, 15x Pressure/Back-Pressure Regulators, 9x Digital Valves, 2x Condensation Valves (`COND_BUS` + `COND_VALVE`), 9x Passive Vents, 13x Pipe Analyzers, 5x Small Transformers (`XFMR_1`–`XFMR_5`), consoles, 12x IC10 chips, vacuum room frames/sheets, and chutes from [BillOfMaterials.md](./BillOfMaterials.md).

---

## 1. Raw Ores to Mine (Before Smelting)
*Check off each 50g mining stack as you gather it. Totals include all pure metals plus the raw **Iron Ore + Coal** needed for **Steel** (`3:1`) and **Gold Ore + Silver Ore** needed for **Electrum** (`1:1`).*

- [ ] **Iron Ore — 2,487 g (50 stacks of 50g)** *(Base metal for all kits, 432 insulated pipes `864 g`, 5x transformers, vending machine, frames, plus `394 g` for Steel)*
  - [ ] Stack 1 | [ ] Stack 2 | [ ] Stack 3 | [ ] Stack 4 | [ ] Stack 5 | [ ] Stack 6 | [ ] Stack 7 | [ ] Stack 8 | [ ] Stack 9 | [ ] Stack 10
  - [ ] Stack 11 | [ ] Stack 12 | [ ] Stack 13 | [ ] Stack 14 | [ ] Stack 15 | [ ] Stack 16 | [ ] Stack 17 | [ ] Stack 18 | [ ] Stack 19 | [ ] Stack 20
  - [ ] Stack 21 | [ ] Stack 22 | [ ] Stack 23 | [ ] Stack 24 | [ ] Stack 25 | [ ] Stack 26 | [ ] Stack 27 | [ ] Stack 28 | [ ] Stack 29 | [ ] Stack 30
  - [ ] Stack 31 | [ ] Stack 32 | [ ] Stack 33 | [ ] Stack 34 | [ ] Stack 35 | [ ] Stack 36 | [ ] Stack 37 | [ ] Stack 38 | [ ] Stack 39 | [ ] Stack 40
  - [ ] Stack 41 | [ ] Stack 42 | [ ] Stack 43 | [ ] Stack 44 | [ ] Stack 45 | [ ] Stack 46 | [ ] Stack 47 | [ ] Stack 48 | [ ] Stack 49 | [ ] Stack 50 (37g)

- [ ] **Copper Ore — 1,324 g (27 stacks of 50g)** *(Insulated pipes `432 g`, 11 insulated tanks `55 g`, heavy cables `195 g`, 5x transformers, vending machine, and electronics)*
  - [ ] Stack 1 | [ ] Stack 2 | [ ] Stack 3 | [ ] Stack 4 | [ ] Stack 5 | [ ] Stack 6 | [ ] Stack 7 | [ ] Stack 8 | [ ] Stack 9 | [ ] Stack 10
  - [ ] Stack 11 | [ ] Stack 12 | [ ] Stack 13 | [ ] Stack 14 | [ ] Stack 15 | [ ] Stack 16 | [ ] Stack 17 | [ ] Stack 18 | [ ] Stack 19 | [ ] Stack 20
  - [ ] Stack 21 | [ ] Stack 22 | [ ] Stack 23 | [ ] Stack 24 | [ ] Stack 25 | [ ] Stack 26 | [ ] Stack 27 (24g)

- [ ] **Silicon Ore — 567 g (12 stacks of 50g)** *(Insulated pipe cladding `432 g`, 11 insulated tanks `55 g`, 12x IC10 chips, and display boards)*
  - [ ] Stack 1 | [ ] Stack 2 | [ ] Stack 3 | [ ] Stack 4 | [ ] Stack 5 | [ ] Stack 6
  - [ ] Stack 7 | [ ] Stack 8 | [ ] Stack 9 | [ ] Stack 10 | [ ] Stack 11 | [ ] Stack 12 (17g)

- [ ] **Gold Ore — 272 g (6 stacks of 50g)** *(12x IC10 chips, display boards, 13x analyzers, 5x transformers, heaters, plus `39 g` for Electrum cables)*
  - [ ] Stack 1 | [ ] Stack 2 | [ ] Stack 3 | [ ] Stack 4 | [ ] Stack 5 | [ ] Stack 6 (22g)

- [ ] **Coal — 132 g (3 stacks of 50g)** *(Smelted `1:3` with Iron Ore in a standard Arc/Basic Furnace to produce **525 g Steel** — bring +1–2 extra stacks if using a coal-fired Basic Furnace)*
  - [ ] Stack 1 | [ ] Stack 2 | [ ] Stack 3 (32g)

- [ ] **Silver Ore — 109 g (3 stacks of 50g)** *(14x Medium Gas Filters `70 g` plus `39 g` alloyed with Gold for Electrum cables)*
  - [ ] Stack 1 | [ ] Stack 2 | [ ] Stack 3 (9g)

### Optional Upgrade Deltas
- [ ] **Large Insulated Tanks (`Kit (Tank Insulated)` Large instead of Small):** Add **+110 g Iron Ore** (`+3 stacks`), **+83 g Iron Ore + 28 g Coal** (`+110 g Steel`), **+55 g Copper Ore** (`+2 stacks`), and **+55 g Silicon Ore** (`+2 stacks`) total across the 11 tanks.
- [ ] **Heavy Gas Filters instead of Medium Gas Filters:** Add **+70 g Iron Ore**, **+70 g Copper Ore**, and **+70 g Silver Ore** (`+2 stacks` each).
- [ ] **Hydrocarbons / Biomass (for ~25 Plastic Sheets):** Gather **~25–50 g Charcoal / Biomass** (or Hydrocarbons) to print **Plastic Sheets** for sealing your vacuum room **Kit (Wall)** / **Kit (Steel Frames)** enclosures.

---

## 2. Ingots to Smelt & Alloy (Before Printing Kits)
*Smelt these exact ingot quantities first so your Autolathe, Electronics Printer, and Hydraulic Pipe Bender can run uninterrupted. Stack counts use standard **500g ingot stacks**.*

- [ ] **Iron Ingots — 2,093 g (4.2 stacks of 500g)** *(Structural frames, pipe linings, valves, pumps, regulators, transformers, vending machine, and housings)*
  - [ ] Stack 1 (500g) | [ ] Stack 2 (500g) | [ ] Stack 3 (500g) | [ ] Stack 4 (500g) | [ ] Stack 5 (93g)

- [ ] **Copper Ingots — 1,324 g (2.7 stacks of 500g)** *(Insulated pipe shells, 11 insulated tanks, heavy cable cores, transformers, vending machine, and electronics)*
  - [ ] Stack 1 (500g) | [ ] Stack 2 (500g) | [ ] Stack 3 (324g)

- [ ] **Silicon Ingots — 567 g (1.2 stacks of 500g)** *(Insulated pipe thermal jackets, 11 insulated tanks, 12x IC10 chips, and display boards)*
  - [ ] Stack 1 (500g) | [ ] Stack 2 (67g)

- [ ] **Steel Ingots (`3 Fe + 1 C`) — 525 g (1.1 stacks of 500g)** *(Advanced Furnace `50 g`, Ice Crusher, Refrigerated Vending Machine, 8x Atmospherics, 11x Insulated Tanks, and 50x Steel Sheets)*
  - [ ] Stack 1 (500g) | [ ] Stack 2 (25g)

- [ ] **Gold Ingots — 233 g (0.5 stacks of 500g)** *(12x IC10 chips `60 g`, 4x Display boards `20 g`, 39x Heavy Cables `78 g`, transformers, and 13x analyzers)*
  - [ ] Stack 1 (233g)

- [ ] **Silver Ingots — 70 g (0.2 stacks of 500g)** *(14x Medium Gas Filters `5 g` each)*
  - [ ] Stack 1 (70g)

- [ ] **Electrum Ingots (`1 Au + 1 Ag`) — 78 g (0.2 stacks of 500g)** *(390 segments of **Cable Coil (Heavy)** `0.2 g` per segment)*
  - [ ] Stack 1 (78g)

---

## 3. Pipe & Heavy Wiring Distance Breakdown (`1×` Minimum vs. `3×` Build Stock)

Every pipe connection in the Master Diagram, 5 Subsystem Diagrams, and Counterflow HX Sub-Assembly is converted to **`Kit (Pipe Insulated)`** and tripled (`3×`) to account for vertical risers, corner elbows, manifold headers, and exterior radiator/vent runs.

| Subsystem | `1×` Min Pipes | **`3×` Insulated Pipes** | `1×` Min Cables | **`3×` Heavy Cables** | Routing Notes |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **1. Vacuum Furnace Room** | 12 | **36** | 15 | **45** | `AF_IN` entry, `F_PUMP` exhaust run, and `VP_VAC` room evacuation line. |
| **2. Filtration Spine & Ice Vending** | 26 | **78** | 35 | **105** | `VEND_ICE` -> `ICE` + `HX` -> `MIX_BUS` -> 7x Filtration + `WASTE_BUS` + `XFMR_5` sensors. |
| **3. Pure Gas Storage System** | 48 | **144** | 25 | **75** | 7x `10 L` filter-to-pump stubs (`VP_*`), 7x tank headers, 7x `BPR_*` exterior vent lines, and 2x heater runs. |
| **4. Nitrogen Thermal Conditioning** | 22 | **66** | 25 | **75** | `N2_RAW` splits, `PR_COOLER` -> `COOLER` -> `N2_COLD`, and ~15-segment exterior vacuum radiator loop. |
| **5. Furnace Injection Manifold** | 18 | **54** | 30 | **90** | 6x `PR_*` -> `VALVE_*` -> `AF_IN` manifold, `COND_VALVE` liquid drain, 5x transformers, 5x IC housings, 4x LEDs, and Dial. |
| **6. Counterflow HX Sub-Assembly** | 18 | **54** | *(incl. above)* | *(incl. above)* | `EXH_HOT` buffer, `VALVE_N2_RAW`, `VALVE_REHEAT` loop, `HX` ports, `PUMP_N2_OUT`, and `VALVE_BUS`. |
| **TOTAL** | **144** | **432 pipes** | **130** | **390 cables** | **432x `Kit (Pipe Insulated)`** *(87 printer crafts of 5)* + **39x `Cable Coil (Heavy)`** *(10 cables/coil)*. |

---

## 4. Printer-by-Printer Fabrication Queue

### Hydraulic Pipe Bender
- [ ] **432x `Kit (Pipe Insulated)`** *(87 crafts of 5 pipes)* — `864 g Iron`, `432 g Copper`, `432 g Silicon`
  - [ ] Stack 1 (1–50) | [ ] Stack 2 (51–100) | [ ] Stack 3 (101–150) | [ ] Stack 4 (151–200) | [ ] Stack 5 (201–250)
  - [ ] Stack 6 (251–300) | [ ] Stack 7 (301–350) | [ ] Stack 8 (351–400) | [ ] Stack 9 (401–432)
- [ ] **11x `Kit (Tank Insulated)`** *(Small — all 9 main tanks + `MIX_BUS_BUF` + `EXH_HOT`)* — `110 g Iron`, `110 g Steel`, `55 g Copper`, `55 g Silicon`
- [ ] **15x `Kit (Pressure Regulator)`** *(8x Back-Pressure + 7x Pressure Regulator)* — `150 g Iron`, `75 g Copper`
- [ ] **11x `Kit (Volume Pump)`** — `110 g Iron`, `55 g Copper`
- [ ] **9x `Kit (Pipe Valve)`** *(Digital Valve)* — `90 g Iron`, `18 g Copper`
- [ ] **2x `Kit (Condensation Valve)`** (`COND_BUS` + `COND_VALVE`) — `20 g Iron`, `4 g Copper`
- [ ] **15x `Kit (Pipe Radiator)`** *(or `Kit (Wall Cooler)`)* — `75 g Iron`, `75 g Copper`
- [ ] **9x `Kit (Passive Vent)`** — `45 g Iron`
- [ ] **1x `Kit (Counterflow Heat Exchanger)`** — `20 g Iron`, `20 g Copper`, `10 g Steel`
- [ ] **3x `Kit (Pipe Heater)`** (`HEATER_BUS`, `HTR_N2O`, `HTR_CO2`) — `30 g Iron`, `15 g Copper`, `6 g Gold`

### Electronics Printer
- [ ] **39x `Cable Coil (Heavy)`** *(390 cable segments)* — `195 g Copper`, `78 g Gold`, `78 g Electrum`
  - [ ] Coils 1–10 (1–100 cables) | [ ] Coils 11–20 (101–200 cables) | [ ] Coils 21–30 (201–300 cables) | [ ] Coils 31–39 (301–390 cables)
- [ ] **8x `Kit (Atmospherics)`** *(7x Filtration Units + 1x Medium Air Conditioner)* — `160 g Iron`, `80 g Copper`, `80 g Steel`
- [ ] **14x `Gas Filter` (Medium)** *(2x each: `N2`, `O2`, `H2`, `CH4`, `N2O`, `CO2`, `Pol`)* — `140 g Iron`, `70 g Copper`, `70 g Silver`
- [ ] **12x `Integrated Circuit (IC10)`** *(7x internal filter chips + 5x IC Housing chips)* — `60 g Copper`, `60 g Gold`, `60 g Silicon`
- [ ] **5x `Kit (IC Housing)`** — `25 g Iron`, `25 g Copper`, `10 g Gold`
- [ ] **5x `Kit (Transformer)`** *(Place as Small Transformer: `XFMR_1`–`XFMR_5`)* — `25 g Iron`, `25 g Copper`, `10 g Gold`
- [ ] **13x `Kit (Pipe Analyzer)`** *(Includes `PA_MIX_BUS_HX`, `PA_MIX_BUS_ICE`, and 4x storage line analyzers)* — `65 g Iron`, `65 g Copper`, `26 g Gold`
- [ ] **4x `Kit (Console)`** + **4x `Circuitboard (Display)`** — `20 g Iron`, `40 g Copper`, `28 g Gold`, `20 g Silicon`
- [ ] **1x `Kit (Sensor)`** *(Gas Sensor)* — `5 g Iron`, `5 g Copper`, `2 g Gold`
- [ ] **1x `Kit (Logic I/O)`** *(Logic Dial)* — `5 g Iron`, `2 g Copper`, `1 g Gold`

### Autolathe
- [ ] **1x `Kit (Advanced Furnace)`** — `50 g Iron`, `50 g Steel`, `20 g Copper`, `10 g Gold`
- [ ] **1x `Kit (Ice Crusher)`** — `20 g Iron`, `10 g Copper`, `10 g Steel`
- [ ] **1x `Kit (Vending Machine)`** *(Place as Refrigerated Vending Machine `VEND_ICE`)* — `40 g Iron`, `30 g Copper`, `15 g Steel`
- [ ] **~30x `Kit (Steel Frames)`** *(or `Kit (Wall)`)* — `250 g Iron`
  - [ ] Stack 1 (1–10) | [ ] Stack 2 (11–20) | [ ] Stack 3 (21–30)
- [ ] **~50x `Steel Sheets`** *(for welding frames/walls airtight)* — `250 g Steel`
  - [ ] Stack 1 (1–25) | [ ] Stack 2 (26–50)
- [ ] **~12x `Kit (Chutes)`** *(ore/ingot chutes through vacuum wall + `VEND_ICE` -> `Ice Crusher` feed)* — `60 g Iron`
  - [ ] Stack 1 (1–12)
