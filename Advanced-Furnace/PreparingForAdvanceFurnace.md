# Preparing for the Advanced Furnace — Mining, Smelting & Routing Guide

## Overview
This pre-build checklist calculates every **ingot** you need to smelt and every **raw ore stack** you need to mine before starting construction on the **Advanced Furnace & Gas Conditioning System** (configured for a **Luna 1-cell welded Steel Frame chamber** pressurized to **`100–105 kPa` actively cooled Nitrogen**).

* **All-Insulated Piping, Exterior Radiator Headers & Tanks (`3×` Routing Multiplier):** Sums the minimum straight-line insulated pipe segments across all 6 subsystems including the N2 chamber regulator/cooling loops, closed-loop `COOLER` recirculation chiller, and `1-Pipe (10 L)` manifold metering stubs (**150 segments**) and triples it (**450 segments**) using **100% `Kit (Pipe Insulated)`**, adds **15x `Kit (Pipe)`** (plain uninsulated pipe for exterior vacuum radiator headers), and includes **12x `Kit (Tank Insulated)`** (`MIX_BUS_BUF`, `EXH_HOT`, `N2_CHAMBER`, and 9 process tanks).
* **Heavy Wiring (`3×` Routing Multiplier):** Sums the minimum power and data cable segments across all machines, pumps, heaters, analyzers, valves, transformers, vending machine, IC housings, and consoles (**130 segments**) and triples it (**390 segments**, or **39x `Cable Coil (Heavy)`**).
* **Complete Transformer-Isolated & Anti-Liquefaction Coverage:** Includes all machines, 1x Refrigerated Vending Machine (`VEND_ICE`), 12x Small Insulated Tanks (with Large Tank delta notes), 14x Medium Gas Filters, 17x Pressure/Back-Pressure Regulators (including `PR_COOLER` @ `4,000 kPa` on `d5` and 6 `PR_*` mounted at the manifold ahead of `1-Pipe (10 L)` stubs), **11x Turbo Volume Pumps + 1x Regular Volume Pump**, **8x Digital Valves** (`VALVE_COOL_IN` removed), 2x Condensation Valves (`COND_BUS` + `COND_VALVE`), **4x Medium Radiators**, 10x Passive Vents, **17x Pipe Analyzers** (including 4 `10 L` stub analyzers `<u>PA_STUB_*</u>`), 5x Small Transformers (`XFMR_1`–`XFMR_5`), consoles, 12x IC10 chips, 6-sided welded Steel Frame chamber, and chutes from [BillOfMaterials.md](./BillOfMaterials.md).

---

## 1. Raw Ores to Mine (Before Smelting)
*Check off each 50g mining stack as you gather it. Totals include all pure metals plus the raw **Iron Ore + Coal** needed for **Steel** (`3:1`) and **Gold Ore + Silver Ore** needed for **Electrum** (`1:1`).*

- [ ] **Iron Ore — 2,690 g (54 stacks of 50g)** *(Base metal for all kits, 450 insulated pipes `900 g`, 15 plain pipes `30 g`, 4 medium radiators `80 g`, 11 turbo pumps, 17 regulators, 17 analyzers `85 g`, 12 tanks, 5x transformers, vending machine, frames, plus `431 g` for Steel)*
  - [ ] Stack 1 | [ ] Stack 2 | [ ] Stack 3 | [ ] Stack 4 | [ ] Stack 5 | [ ] Stack 6 | [ ] Stack 7 | [ ] Stack 8 | [ ] Stack 9 | [ ] Stack 10
  - [ ] Stack 11 | [ ] Stack 12 | [ ] Stack 13 | [ ] Stack 14 | [ ] Stack 15 | [ ] Stack 16 | [ ] Stack 17 | [ ] Stack 18 | [ ] Stack 19 | [ ] Stack 20
  - [ ] Stack 21 | [ ] Stack 22 | [ ] Stack 23 | [ ] Stack 24 | [ ] Stack 25 | [ ] Stack 26 | [ ] Stack 27 | [ ] Stack 28 | [ ] Stack 29 | [ ] Stack 30
  - [ ] Stack 31 | [ ] Stack 32 | [ ] Stack 33 | [ ] Stack 34 | [ ] Stack 35 | [ ] Stack 36 | [ ] Stack 37 | [ ] Stack 38 | [ ] Stack 39 | [ ] Stack 40
  - [ ] Stack 41 | [ ] Stack 42 | [ ] Stack 43 | [ ] Stack 44 | [ ] Stack 45 | [ ] Stack 46 | [ ] Stack 47 | [ ] Stack 48 | [ ] Stack 49 | [ ] Stack 50
  - [ ] Stack 51 | [ ] Stack 52 | [ ] Stack 53 | [ ] Stack 54 (40g)

- [ ] **Copper Ore — 1,440 g (29 stacks of 50g)** *(Insulated pipes `450 g`, 11 turbo pumps, 12 insulated tanks `60 g`, 4 medium radiators `80 g`, 17 analyzers `85 g`, heavy cables `195 g`, 5x transformers, vending machine, and electronics)*
  - [ ] Stack 1 | [ ] Stack 2 | [ ] Stack 3 | [ ] Stack 4 | [ ] Stack 5 | [ ] Stack 6 | [ ] Stack 7 | [ ] Stack 8 | [ ] Stack 9 | [ ] Stack 10
  - [ ] Stack 11 | [ ] Stack 12 | [ ] Stack 13 | [ ] Stack 14 | [ ] Stack 15 | [ ] Stack 16 | [ ] Stack 17 | [ ] Stack 18 | [ ] Stack 19 | [ ] Stack 20
  - [ ] Stack 21 | [ ] Stack 22 | [ ] Stack 23 | [ ] Stack 24 | [ ] Stack 25 | [ ] Stack 26 | [ ] Stack 27 | [ ] Stack 28 | [ ] Stack 29 (40g)

- [ ] **Silicon Ore — 590 g (12 stacks of 50g)** *(Insulated pipe cladding `450 g`, 12 insulated tanks `60 g`, 12x IC10 chips, and display boards)*
  - [ ] Stack 1 | [ ] Stack 2 | [ ] Stack 3 | [ ] Stack 4 | [ ] Stack 5 | [ ] Stack 6
  - [ ] Stack 7 | [ ] Stack 8 | [ ] Stack 9 | [ ] Stack 10 | [ ] Stack 11 | [ ] Stack 12 (40g)

- [ ] **Gold Ore — 320 g (7 stacks of 50g)** *(4 medium radiators `40 g`, 12x IC10 chips `60 g`, display boards, 17x analyzers `34 g`, 5x transformers, heaters, plus `39 g` for Electrum cables)*
  - [ ] Stack 1 | [ ] Stack 2 | [ ] Stack 3 | [ ] Stack 4 | [ ] Stack 5 | [ ] Stack 6 | [ ] Stack 7 (20g)

- [ ] **Coal — 144 g (3 stacks of 50g)** *(Smelted `1:3` with Iron Ore in a standard Arc/Basic Furnace to produce **575 g Steel** — bring +1–2 extra stacks if using a coal-fired Basic Furnace)*
  - [ ] Stack 1 | [ ] Stack 2 | [ ] Stack 3 (44g)

- [ ] **Silver Ore — 109 g (3 stacks of 50g)** *(14x Medium Gas Filters `70 g` plus `39 g` alloyed with Gold for Electrum cables)*
  - [ ] Stack 1 | [ ] Stack 2 | [ ] Stack 3 (9g)

### Optional Upgrade Deltas
- [ ] **Large Insulated Tanks (`Kit (Tank Insulated)` Large instead of Small):** Add **+120 g Iron Ore** (`+3 stacks`), **+90 g Iron Ore + 30 g Coal** (`+120 g Steel`), **+60 g Copper Ore** (`+2 stacks`), and **+60 g Silicon Ore** (`+2 stacks`) total across the 12 tanks.
- [ ] **Heavy Gas Filters instead of Medium Gas Filters:** Add **+70 g Iron Ore**, **+70 g Copper Ore**, and **+70 g Silver Ore** (`+2 stacks` each).
- [ ] **Hydrocarbons / Biomass (for ~25 Plastic Sheets):** Gather **~25–50 g Charcoal / Biomass** (or Hydrocarbons) to print **Plastic Sheets** for finishing adjacent framing.

---

## 2. Ingots to Smelt & Alloy (Before Printing Kits)
*Smelt these exact ingot quantities first so your Autolathe, Electronics Printer, and Hydraulic Pipe Bender can run uninterrupted. Stack counts use standard **500g ingot stacks**.*

- [ ] **Iron Ingots — 2,259 g (4.6 stacks of 500g)** *(Structural frames, pipe linings, 8 valves, 11 turbo + 1 regular pump, regulators, 17 analyzers, 4 medium radiators, transformers, vending machine, and housings)*
  - [ ] Stack 1 (500g) | [ ] Stack 2 (500g) | [ ] Stack 3 (500g) | [ ] Stack 4 (500g) | [ ] Stack 5 (259g)

- [ ] **Copper Ingots — 1,440 g (2.9 stacks of 500g)** *(Insulated pipe shells, 11 turbo pumps, 12 insulated tanks, 17 analyzers, 4 medium radiators, heavy cable cores, transformers, vending machine, and electronics)*
  - [ ] Stack 1 (500g) | [ ] Stack 2 (500g) | [ ] Stack 3 (440g)

- [ ] **Silicon Ingots — 590 g (1.2 stacks of 500g)** *(Insulated pipe thermal jackets, 12 insulated tanks, 12x IC10 chips, and display boards)*
  - [ ] Stack 1 (500g) | [ ] Stack 2 (90g)

- [ ] **Steel Ingots (`3 Fe + 1 C`) — 575 g (1.2 stacks of 500g)** *(Advanced Furnace `50 g`, 4 medium radiators `40 g`, Ice Crusher, Refrigerated Vending Machine, 8x Atmospherics, 12x Insulated Tanks, and 50x Steel Sheets)*
  - [ ] Stack 1 (500g) | [ ] Stack 2 (75g)

- [ ] **Gold Ingots — 281 g (0.6 stacks of 500g)** *(4 medium radiators `40 g`, 12x IC10 chips `60 g`, 4x Display boards `20 g`, 39x Heavy Cables `78 g`, transformers, and 17x analyzers `34 g`)*
  - [ ] Stack 1 (281g)

- [ ] **Silver Ingots — 70 g (0.2 stacks of 500g)** *(14x Medium Gas Filters `5 g` each)*
  - [ ] Stack 1 (70g)

- [ ] **Electrum Ingots (`1 Au + 1 Ag`) — 78 g (0.2 stacks of 500g)** *(390 segments of **Cable Coil (Heavy)** `0.2 g` per segment)*
  - [ ] Stack 1 (78g)

---

## 3. Pipe & Heavy Wiring Distance Breakdown (`1×` Minimum vs. `3×` Build Stock)

Every pipe connection in the Master Diagram, 5 Subsystem Diagrams, and Counterflow HX Sub-Assembly is converted to **`Kit (Pipe Insulated)`** and tripled (`3×`) to account for vertical risers, corner elbows, manifold headers, and exterior vent runs, plus **15x plain `Kit (Pipe)`** for the exterior `RAD_COOLER` and `RAD_CHAMBER` vacuum radiator headers.

| Subsystem | `1×` Min Pipes | **`3×` Insulated Pipes** | `1×` Min Cables | **`3×` Heavy Cables** | Routing Notes |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **1. Cooled 100 kPa N2 Furnace Chamber** | 16 | **48** | 15 | **45** | `AF_IN` entry, `F_PUMP` turbo exhaust run, `N2_CHAMBER` `PR`/`BPR` (`100–105 kPa`), and `VP_CHAMBER` turbo + `1x Medium Radiator` (`RAD_CHAMBER`) loop. |
| **2. Filtration Spine & Ice Vending** | 26 | **78** | 35 | **105** | `VEND_ICE` -> `ICE_CRUSHER` + `HX` -> `MIX_BUS` -> 7x Filtration + `WASTE_BUS` + `XFMR_5` sensors. |
| **3. Pure Gas Storage System** | 48 | **144** | 25 | **75** | 7x `100 L` filter-to-turbo-pump stubs (`VP_*`), 7x tank headers, and 7x `BPR_*` exterior vent lines (long walkway runs go upstream of `PR_*`). |
| **4. Nitrogen Thermal Conditioning** | 24 | **72** | 25 | **75** | `N2_RAW` splits, `PR_COOLER` (`d5`) -> `COOLER_LOOP` (`PA_N2_COLD` + `PUMP_N2_COLD`) -> `N2_COLD`, plus `15x` plain `Kit (Pipe)` exterior waste loop (`500–1,000 kPa` `N2`) + `3x Medium Radiators` (`RAD_COOLER`). |
| **5. Furnace Injection Manifold** | 18 | **54** | 30 | **90** | 6x `PR_*` mounted at manifold -> **strictly `1-Pipe (10 L)` stubs** (`PA_STUB_*`) -> `VALVE_*` -> `AF_IN` manifold, `COND_VALVE`, 5x transformers, 5x IC housings, 4x LEDs, and Dial. |
| **6. Counterflow HX Sub-Assembly** | 18 | **54** | *(incl. above)* | *(incl. above)* | `EXH_HOT` buffer, `VALVE_N2_RAW`, `VALVE_REHEAT` loop, `HX` ports, `PUMP_N2_OUT` (`10 L`), and `PUMP_EXH_OUT` turbo pump. |
| **TOTAL** | **150** | **450 insulated** *(+15 plain)* | **130** | **390 cables** | **450x `Kit (Pipe Insulated)`** *(90 crafts of 5)* + **15x `Kit (Pipe)`** + **39x `Cable Coil (Heavy)`**. |

---

## 4. Printer-by-Printer Fabrication Queue

### Hydraulic Pipe Bender
- [ ] **450x `Kit (Pipe Insulated)`** *(90 crafts of 5 pipes)* — `900 g Iron`, `450 g Copper`, `450 g Silicon`
  - [ ] Stack 1 (1–50) | [ ] Stack 2 (51–100) | [ ] Stack 3 (101–150) | [ ] Stack 4 (151–200) | [ ] Stack 5 (201–250)
  - [ ] Stack 6 (251–300) | [ ] Stack 7 (301–350) | [ ] Stack 8 (351–400) | [ ] Stack 9 (401–450)
- [ ] **15x `Kit (Pipe)`** *(Plain uninsulated pipe for exterior vacuum radiator headers)* — `30 g Iron`
- [ ] **12x `Kit (Tank Insulated)`** *(Small — all 9 main tanks + `MIX_BUS_BUF` + `EXH_HOT` + `N2_CHAMBER`)* — `120 g Iron`, `120 g Steel`, `60 g Copper`, `60 g Silicon`
- [ ] **17x `Kit (Pressure Regulator)`** *(9x Back-Pressure + 8x Pressure Regulator, including `PR_COOLER` on `d5` and 6 manifold `PR_*` at `1-Pipe (10 L)` stubs)* — `170 g Iron`, `85 g Copper`
- [ ] **11x `Kit (Turbo Volume Pump)`** *(7x `VP_*` + `F_PUMP` + `VP_CHAMBER` + `PUMP_EXH_OUT` + `PUMP_N2_COLD`)* — `154 g Iron`, `110 g Copper`
- [ ] **1x `Kit (Volume Pump)`** *(Regular `10 L` max pump for `PUMP_N2_OUT`)* — `10 g Iron`, `5 g Copper`
- [ ] **8x `Kit (Pipe Valve)`** *(Digital Valve — `6x` manifold valves + `2x` Counterflow HX valves)* — `80 g Iron`, `16 g Copper`
- [ ] **2x `Kit (Condensation Valve)`** (`COND_BUS` + `COND_VALVE`) — `20 g Iron`, `4 g Copper`
- [ ] **4x `Kit (Medium Radiator)`** *(3x `RAD_COOLER` on `COOLER` waste loop + 1x `RAD_CHAMBER` on Luna chamber cooling loop)* — `80 g Iron`, `80 g Copper`, `40 g Gold`, `40 g Steel`
- [ ] **10x `Kit (Passive Vent)`** — `50 g Iron`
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
- [ ] **17x `Kit (Pipe Analyzer)`** *(Includes 4x `10 L` stub analyzers `PA_STUB_*`, `PA_MIX_BUS_HX`, `PA_MIX_BUS_ICE`, and 4x storage line analyzers)* — `85 g Iron`, `85 g Copper`, `34 g Gold`
- [ ] **4x `Kit (Console)`** + **4x `Circuitboard (Display)`** — `20 g Iron`, `40 g Copper`, `28 g Gold`, `20 g Silicon`
- [ ] **1x `Kit (Sensor)`** *(Gas Sensor)* — `5 g Iron`, `5 g Copper`, `2 g Gold`
- [ ] **1x `Kit (Logic I/O)`** *(Logic Dial)* — `5 g Iron`, `2 g Copper`, `1 g Gold`

### Autolathe
- [ ] **1x `Kit (Advanced Furnace)`** — `50 g Iron`, `50 g Steel`, `20 g Copper`, `10 g Gold`
- [ ] **1x `Kit (Ice Crusher)`** — `20 g Iron`, `10 g Copper`, `10 g Steel`
- [ ] **1x `Kit (Vending Machine)`** *(Place as Refrigerated Vending Machine `VEND_ICE`)* — `40 g Iron`, `30 g Copper`, `15 g Steel`
- [ ] **~30x `Kit (Steel Frames)`** *(6x fully welded Steel Frames enclosing the 1-cell Luna chamber)* — `250 g Iron`
  - [ ] Stack 1 (1–10) | [ ] Stack 2 (11–20) | [ ] Stack 3 (21–30)
- [ ] **~50x `Steel Sheets`** *(for welding frames airtight)* — `250 g Steel`
  - [ ] Stack 1 (1–25) | [ ] Stack 2 (26–50)
- [ ] **~12x `Kit (Chutes)`** *(ore/ingot chutes exiting welded frame wall + `VEND_ICE` -> `ICE_CRUSHER` feed)* — `60 g Iron`
  - [ ] Stack 1 (1–12)
