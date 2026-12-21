# Preparing for the Advanced Furnace — Mining, Smelting & Routing Guide

## Overview
This pre-build checklist calculates every **ingot** you need to smelt and every **raw ore stack** you need to mine before starting construction on the **Advanced Furnace & Gas Conditioning System**.

* **All-Insulated Piping & Tanks (`3×` Routing Multiplier):** Sums the minimum straight-line pipe segments across all 6 subsystems (**144 segments**) and triples it (**432 segments**) using **100% `Kit (Pipe Insulated)`** alongside **11x `Kit (Tank Insulated)`** (including `MIX_BUS_BUF` and `EXH_HOT`) so hot, cold, and high-boiling-point gases remain thermally isolated from ambient room swings.
* **Heavy Wiring (`3×` Routing Multiplier):** Sums the minimum power and data cable segments across all machines, pumps, heaters, analyzers, valves, IC housings, and consoles (**120 segments**) and triples it (**360 segments**, or **36x `Cable Coil (Heavy)`**).
* **Complete Anti-Liquefaction Hardware Coverage:** Includes all machines, 11x Small Insulated Tanks (with Large Tank delta notes), 14x Medium Gas Filters, 15x Pressure/Back-Pressure Regulators, 9x Digital Valves, 2x Condensation Valves (`COND_BUS` + `COND_VALVE`), 9x Passive Vents, sensors, consoles, IC10 chips, vacuum room frames/sheets, and chutes from `BillOfMaterials.md`.

---

## 1. Raw Ores to Mine (Before Smelting)
*Includes all pure metals plus the raw **Iron Ore + Coal** needed for **Steel** (`3:1`) and **Gold Ore + Silver Ore** needed for **Electrum** (`1:1`). Stack counts use standard **50g ore stacks**.*

| Raw Ore / Fuel | Total Grams (`g`) | 50g Mining Stacks | Primary Use in Build |
| :--- | :---: | :---: | :--- |
| **Iron Ore** | **2,387 g** | **48 stacks** *(47.7)* | Base metal for all kits, 432 insulated pipes (`864 g`), frames, plus `383 g` for Steel. |
| **Copper Ore** | **1,234 g** | **25 stacks** *(24.7)* | Insulated pipes (`432 g`), 11 insulated tanks (`55 g`), heavy cables (`180 g`), atmospherics, and electronics. |
| **Silicon Ore** | **562 g** | **12 stacks** *(11.2)* | Insulated pipe cladding (`432 g`), 11 insulated tanks (`55 g`), IC10 chips, and display boards. |
| **Gold Ore** | **236 g** | **5 stacks** *(4.7)* | IC10 chips, display boards, analyzers, heaters, plus `36 g` for Electrum cables. |
| **Coal** *(Smelting Fuel / Alloy)* | **128 g** | **3 stacks** *(2.6)* | Smelted `1:3` with Iron Ore in a standard Arc/Basic Furnace to produce **510 g Steel** *(bring +1–2 extra stacks if using a coal-fired Basic Furnace)*. |
| **Silver Ore** | **106 g** | **3 stacks** *(2.1)* | 14x Medium Gas Filters (`70 g`) plus `36 g` alloyed with Gold for Electrum cables. |

> **Optional Upgrade Deltas:**
> * **Large Insulated Tanks (`Kit (Tank Insulated)` Large instead of Small):** Add **+110 g Iron Ore** (`+3 stacks`), **+83 g Iron Ore + 28 g Coal** (`+110 g Steel`), **+55 g Copper Ore** (`+2 stacks`), and **+55 g Silicon Ore** (`+2 stacks`) total across the 11 tanks.
> * **Heavy Gas Filters instead of Medium Gas Filters:** Add **+70 g Iron Ore**, **+70 g Copper Ore**, and **+70 g Silver Ore** (`+2 stacks` each).
> * **Hydrocarbons / Biomass (for ~25 Plastic Sheets):** Gather **~25–50 g Charcoal / Biomass** (or Hydrocarbons) to print **Plastic Sheets** for sealing your vacuum room **Kit (Wall)** / **Kit (Steel Frames)** enclosures.

---

## 2. Ingots to Smelt & Alloy (Before Printing Kits)
*Smelt these exact ingot quantities first so your Autolathe, Electronics Printer, and Hydraulic Pipe Bender can run uninterrupted. Stack counts use standard **500g ingot stacks**.*

| Ingot Type | Category | Total Grams (`g`) | 500g Ingot Stacks | Notes |
| :--- | :--- | :---: | :---: | :--- |
| **Iron** | Pure Metal | **2,004 g** | **4.1 stacks** | Structural frames, pipe linings, valves, pumps, regulators, and housings. |
| **Copper** | Pure Metal | **1,234 g** | **2.5 stacks** | Insulated pipe shells, 11 insulated tanks, heavy cable cores, and electronics. |
| **Silicon** | Pure Metal | **562 g** | **1.2 stacks** | Insulated pipe thermal jackets, 11 insulated tanks, IC10 chips, and display boards. |
| **Steel** | Alloy (`3 Fe + 1 C`) | **510 g** | **1.1 stacks** | Advanced Furnace (`50 g`), Ice Crusher, 8x Atmospherics, 11x Insulated Tanks, and 50x Steel Sheets. |
| **Gold** | Pure Metal | **200 g** | **0.4 stacks** | 11x IC10 chips (`55 g`), 4x Display boards (`20 g`), 36x Heavy Cables (`72 g`), and sensors. |
| **Silver** | Pure Metal | **70 g** | **0.2 stacks** | 14x Medium Gas Filters (`5 g` each). |
| **Electrum** | Alloy (`1 Au + 1 Ag`) | **72 g** | **0.2 stacks** | 360 segments of **Cable Coil (Heavy)** (`0.2 g` per segment). |

---

## 3. Pipe & Heavy Wiring Distance Breakdown (`1×` Minimum vs. `3×` Build Stock)

Every pipe connection in the Master Diagram, 5 Subsystem Diagrams, and Counterflow HX Sub-Assembly is converted to **`Kit (Pipe Insulated)`** and tripled (`3×`) to account for vertical risers, corner elbows, manifold headers, and exterior radiator/vent runs.

| Subsystem | `1×` Min Pipes | **`3×` Insulated Pipes** | `1×` Min Cables | **`3×` Heavy Cables** | Routing Notes |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **1. Vacuum Furnace Room** | 12 | **36** | 15 | **45** | `AF_IN` entry, `F_PUMP` exhaust run, and `VP_VAC` room evacuation line. |
| **2. Filtration Spine** | 26 | **78** | 25 | **75** | `ICE` + `HX` → `MIX_BUS` (`MIX_BUS_BUF`, `HEATER_BUS`, `COND_BUS`, `BPR_BUS`) → 7x Filtration + `WASTE_BUS`. |
| **3. Pure Gas Storage System** | 48 | **144** | 25 | **75** | 7x `10 L` filter-to-pump stubs (`VP_*`), 7x tank headers, 7x `BPR_*` exterior vent lines, and 2x heater runs. |
| **4. Nitrogen Thermal Conditioning** | 22 | **66** | 25 | **75** | `N2_RAW` splits, `PR_COOLER` → `COOLER` → `N2_COLD`, and ~15-segment exterior vacuum radiator loop. |
| **5. Furnace Injection Manifold** | 18 | **54** | 30 | **90** | 6x `PR_*` → `VALVE_*` → `AF_IN` manifold, `COND_VALVE` liquid drain, 4x IC housings, 4x LEDs, and Dial. |
| **6. Counterflow HX Sub-Assembly** | 18 | **54** | *(incl. above)* | *(incl. above)* | `EXH_HOT` buffer, `VALVE_N2_RAW`, `VALVE_REHEAT` loop, `HX` ports, `PUMP_N2_OUT`, and `VALVE_BUS`. |
| **TOTAL** | **144** | **432 pipes** | **120** | **360 cables** | **432x `Kit (Pipe Insulated)`** *(87 printer crafts of 5)* + **36x `Cable Coil (Heavy)`** *(10 cables/coil)*. |

---

## 4. Printer-by-Printer Fabrication Queue

### Hydraulic Pipe Bender
1. **432x `Kit (Pipe Insulated)`** *(87 crafts of 5 pipes)* — `864 g Iron`, `432 g Copper`, `432 g Silicon`
2. **11x `Kit (Tank Insulated)`** *(Small — all 9 main tanks + `MIX_BUS_BUF` + `EXH_HOT`)* — `110 g Iron`, `110 g Steel`, `55 g Copper`, `55 g Silicon`
3. **15x `Kit (Pressure Regulator)`** *(8x Back-Pressure + 7x Pressure Regulator)* — `150 g Iron`, `75 g Copper`
4. **11x `Kit (Volume Pump)`** — `110 g Iron`, `55 g Copper`
5. **9x `Kit (Pipe Valve)`** *(Digital Valve)* — `90 g Iron`, `18 g Copper`
6. **2x `Kit (Condensation Valve)`** (`COND_BUS` + `COND_VALVE`) — `20 g Iron`, `4 g Copper`
7. **15x `Kit (Pipe Radiator)`** *(or `Kit (Wall Cooler)`)* — `75 g Iron`, `75 g Copper`
8. **9x `Kit (Passive Vent)`** — `45 g Iron`
9. **1x `Kit (Counterflow Heat Exchanger)`** — `20 g Iron`, `20 g Copper`, `10 g Steel`
10. **3x `Kit (Pipe Heater)`** (`HEATER_BUS`, `HTR_N2O`, `HTR_CO2`) — `30 g Iron`, `15 g Copper`, `6 g Gold`

### Electronics Printer
1. **36x `Cable Coil (Heavy)`** *(360 cable segments)* — `180 g Copper`, `72 g Gold`, `72 g Electrum`
2. **8x `Kit (Atmospherics)`** *(7x Filtration Units + 1x Medium Air Conditioner)* — `160 g Iron`, `80 g Copper`, `80 g Steel`
3. **14x `Gas Filter` (Medium)** *(2x each: `N2`, `O2`, `H2`, `CH4`, `N2O`, `CO2`, `Pol`)* — `140 g Iron`, `70 g Copper`, `70 g Silver`
4. **11x `Integrated Circuit (IC10)`** *(7x internal filter chips + 4x IC Housing chips)* — `55 g Copper`, `55 g Gold`, `55 g Silicon`
5. **4x `Kit (IC Housing)`** — `20 g Iron`, `20 g Copper`, `8 g Gold`
6. **7x `Kit (Pipe Analyzer)`** — `35 g Iron`, `35 g Copper`, `14 g Gold`
7. **4x `Kit (Console)`** + **4x `Circuitboard (Display)`** — `20 g Iron`, `40 g Copper`, `28 g Gold`, `20 g Silicon`
8. **1x `Kit (Sensor)`** *(Gas Sensor)* — `5 g Iron`, `5 g Copper`, `2 g Gold`
9. **1x `Kit (Logic I/O)`** *(Logic Dial)* — `5 g Iron`, `2 g Copper`, `1 g Gold`

### Autolathe
1. **1x `Kit (Advanced Furnace)`** — `50 g Iron`, `50 g Steel`, `20 g Copper`, `10 g Gold`
2. **1x `Kit (Ice Crusher)`** — `20 g Iron`, `10 g Copper`, `10 g Steel`
3. **~25x `Kit (Steel Frames)`** *(or `Kit (Wall)`)* — `250 g Iron`
4. **~50x `Steel Sheets`** *(for welding frames/walls airtight)* — `250 g Steel`
5. **~8x `Kit (Chutes)`** *(ore inlet + ingot outlet through vacuum wall)* — `40 g Iron`
