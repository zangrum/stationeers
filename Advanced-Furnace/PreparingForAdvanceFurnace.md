# Preparing for the Advanced Furnace — Mining, Smelting & Routing Guide

## Overview
This pre-build checklist calculates every **ingot** you need to smelt and every **raw ore stack** you need to mine before starting construction on the **Advanced Furnace & Gas Conditioning System** (configured for a **Luna 1-cell welded Steel Frame chamber** pressurized to **`100–105 kPa` actively cooled Nitrogen**).

* **All-Insulated Piping, Exterior Radiator Headers & Tanks (`3×` Routing Multiplier):** Sums the minimum straight-line insulated pipe segments across all 6 subsystems including the N2 chamber regulator/cooling loops, closed-loop `COOLER` recirculation chiller, thermal tank overflow BPR lines, and `1-Pipe (10 L)` manifold metering stubs (**152 segments**) and triples it (**456 segments**) using **100% `Kit (Pipe Insulated)`**, adds **15x `Kit (Pipe)`** (plain uninsulated pipe for exterior vacuum radiator headers), and includes **12x `Kit (Tank Insulated)`** (`MIX_BUS_BUF`, `EXH_HOT`, `N2_CHAMBER`, and 9 process tanks).
* **Heavy Wiring (`3×` Routing Multiplier):** Sums the minimum power and data cable segments across all machines, pumps, heaters, analyzers, valves, transformers, vending machine, IC housings, memory chips, control room wall, and tank-farm twin LED displays (**150 segments**) and triples it (**450 segments**, or **45x `Cable Coil (Heavy)`**).
* **Complete Transformer-Isolated, Anti-Liquefaction & Twin-Telemetry Coverage:** Includes all machines, 1x Refrigerated Vending Machine (`<u>VEND_ICE</u>`), 13x Small Insulated Tanks (incl. `N2_HX_BUF`), 14x Medium/Heavy Gas Filters, **20x Pressure/Back-Pressure Regulators** (including `PR_N2_RAW_FILL` @ `3,500 kPa`, `<u>PR_COOLER</u>` @ `4,000 kPa`, `BPR_N2_HOT` @ `45 MPa`, `BPR_N2_COLD` @ `45 MPa`, and 6 `PR_*` mounted at the manifold ahead of `1-Pipe (10 L)` stubs), **14x Turbo Volume Pumps + 1x Regular Volume Pump** (`<u>PUMP_BASE_WASTE</u>`), **10x Digital Valves** (`6x` manifold + `<u>VALVE_EXH_TO_BUS</u>`/`LOOP` + `<u>VALVE_N2_TO_HOT</u>`/`RAW`), 3x Passive Liquid Drains (`COND_BUS`, `COND_VALVE`, `EXH_HOT`), **5–6x Medium Radiators** (incl. `1–2x RAD_N2_RET`), **12x Passive Vents**, **3x Counterflow Heat Exchangers** (`HX1`–`HX3`), **32x Pipe Analyzers** (including `<u>PA_N2_RAW_HX</u>`, `PA_N2_OUT`, `<u>PA_N2_HOT</u>` @ `6,040 mol`, `<u>PA_N2_COLD</u>` @ `9,920 mol`, `<u>PA_HTR_N2O</u>`, `<u>PA_HTR_CO2</u>`, `<u>PA_BASE_WASTE</u>`, 4 `10 L` stub analyzers `<u>PA_STUB_*</u>`, and 9 `<u>PA_DISP_*</u>` Green-network tank inventory analyzers), 5x Small Transformers (`XFMR_1`–`XFMR_5`), **54x `Kit (Console)`** (`27x Medium LED Display`, zero circuitboards), **5x `Kit (Logic Memory)`**, **2x `Kit (Logic I/O)`**, **12x `Kit (IC Housing)`**, **19x IC10 chips**, 6-sided welded Steel Frame chamber, and chutes from [BillOfMaterials.md](./BillOfMaterials.md).

---

## 1. Raw Ores to Mine (Before Smelting)
*Check off each 50g mining stack as you gather it. Totals include all pure metals plus the raw **Iron Ore + Coal** needed for **Steel** (`3:1`) and **Gold Ore + Silver Ore** needed for **Electrum** (`1:1`).*

- [ ] **Iron Ore — 3,092 g (62 stacks of 50g)** *(Base metal for all kits, 456 insulated pipes `912 g`, 15 plain pipes `30 g`, 4 medium radiators `80 g`, 11 turbo + 2 regular pumps, 20 regulators `200 g`, 32 analyzers `160 g`, 12 vents `60 g`, 48 consoles `240 g`, 10 IC housings `50 g`, 5 logic memory `25 g`, 2 logic I/O `10 g`, 12 tanks, 5x transformers, vending machine, frames, plus `431 g` for Steel)*
  - [ ] Stack 1 | [ ] Stack 2 | [ ] Stack 3 | [ ] Stack 4 | [ ] Stack 5 | [ ] Stack 6 | [ ] Stack 7 | [ ] Stack 8 | [ ] Stack 9 | [ ] Stack 10
  - [ ] Stack 11 | [ ] Stack 12 | [ ] Stack 13 | [ ] Stack 14 | [ ] Stack 15 | [ ] Stack 16 | [ ] Stack 17 | [ ] Stack 18 | [ ] Stack 19 | [ ] Stack 20
  - [ ] Stack 21 | [ ] Stack 22 | [ ] Stack 23 | [ ] Stack 24 | [ ] Stack 25 | [ ] Stack 26 | [ ] Stack 27 | [ ] Stack 28 | [ ] Stack 29 | [ ] Stack 30
  - [ ] Stack 31 | [ ] Stack 32 | [ ] Stack 33 | [ ] Stack 34 | [ ] Stack 35 | [ ] Stack 36 | [ ] Stack 37 | [ ] Stack 38 | [ ] Stack 39 | [ ] Stack 40
  - [ ] Stack 41 | [ ] Stack 42 | [ ] Stack 43 | [ ] Stack 44 | [ ] Stack 45 | [ ] Stack 46 | [ ] Stack 47 | [ ] Stack 48 | [ ] Stack 49 | [ ] Stack 50
  - [ ] Stack 51 | [ ] Stack 52 | [ ] Stack 53 | [ ] Stack 54 | [ ] Stack 55 | [ ] Stack 56 | [ ] Stack 57 | [ ] Stack 58 | [ ] Stack 59 | [ ] Stack 60
  - [ ] Stack 61 | [ ] Stack 62 (37g)

- [ ] **Copper Ore — 1,831 g (37 stacks of 50g)** *(Insulated pipes `456 g`, 11 turbo + 2 regular pumps, 12 insulated tanks `60 g`, 4 medium radiators `80 g`, 20 regulators `100 g`, 32 analyzers `160 g`, 48 consoles `240 g`, 17 IC10 chips `85 g`, 10 IC housings `50 g`, 5 logic memory `10 g`, 2 logic I/O `4 g`, heavy cables `225 g`, 5x transformers, vending machine, and electronics)*
  - [ ] Stack 1 | [ ] Stack 2 | [ ] Stack 3 | [ ] Stack 4 | [ ] Stack 5 | [ ] Stack 6 | [ ] Stack 7 | [ ] Stack 8 | [ ] Stack 9 | [ ] Stack 10
  - [ ] Stack 11 | [ ] Stack 12 | [ ] Stack 13 | [ ] Stack 14 | [ ] Stack 15 | [ ] Stack 16 | [ ] Stack 17 | [ ] Stack 18 | [ ] Stack 19 | [ ] Stack 20
  - [ ] Stack 21 | [ ] Stack 22 | [ ] Stack 23 | [ ] Stack 24 | [ ] Stack 25 | [ ] Stack 26 | [ ] Stack 27 | [ ] Stack 28 | [ ] Stack 29 | [ ] Stack 30
  - [ ] Stack 31 | [ ] Stack 32 | [ ] Stack 33 | [ ] Stack 34 | [ ] Stack 35 | [ ] Stack 36 | [ ] Stack 37 (21g)

- [ ] **Silicon Ore — 601 g (13 stacks of 50g)** *(Insulated pipe cladding `456 g`, 12 insulated tanks `60 g`, and 17x IC10 chips `85 g`)*
  - [ ] Stack 1 | [ ] Stack 2 | [ ] Stack 3 | [ ] Stack 4 | [ ] Stack 5 | [ ] Stack 6
  - [ ] Stack 7 | [ ] Stack 8 | [ ] Stack 9 | [ ] Stack 10 | [ ] Stack 11 | [ ] Stack 12 | [ ] Stack 13 (1g)

- [ ] **Gold Ore — 377 g (8 stacks of 50g)** *(4 medium radiators `40 g`, 17x IC10 chips `85 g`, 32x analyzers `64 g`, 10 IC housings `20 g`, 5 logic memory `5 g`, 2 logic I/O `2 g`, 5x transformers, heaters, plus `45 g` for Electrum cables)*
  - [ ] Stack 1 | [ ] Stack 2 | [ ] Stack 3 | [ ] Stack 4 | [ ] Stack 5 | [ ] Stack 6 | [ ] Stack 7 | [ ] Stack 8 (20g)

- [ ] **Coal — 144 g (3 stacks of 50g)** *(Smelted `1:3` with Iron Ore in a standard Arc/Basic Furnace to produce **575 g Steel** — bring +1–2 extra stacks if using a coal-fired Basic Furnace)*
  - [ ] Stack 1 | [ ] Stack 2 | [ ] Stack 3 (44g)

- [ ] **Silver Ore — 115 g (3 stacks of 50g)** *(14x Medium Gas Filters `70 g` plus `45 g` alloyed with Gold for Electrum cables)*
  - [ ] Stack 1 | [ ] Stack 2 | [ ] Stack 3 (15g)

### Optional Upgrade Deltas
- [ ] **Large Insulated Tanks (`Kit (Tank Insulated)` Large instead of Small):** Add **+10 g Iron Ore**, **+8 g Iron Ore + 2 g Coal** (`+10 g Steel`), **+5 g Copper Ore**, and **+5 g Silicon Ore** per Large Tank you substitute (for example, upgrading `N2_RAW` to Large adds `+10 g Fe`, `+10 g Steel`, `+5 g Cu`, `+5 g Si`).
- [ ] **Heavy Gas Filters (`...L`) instead of Medium Gas Filters (`...M`):** Add **+70 g Iron Ore**, **+70 g Copper Ore**, and **+70 g Silver Ore** (`+2 stacks` each).
- [ ] **Hydrocarbons / Biomass (for ~25 Plastic Sheets):** Gather **~25–50 g Charcoal / Biomass** (or Hydrocarbons) to print **Plastic Sheets** for finishing adjacent framing.

---

## 2. Ingots to Smelt & Alloy (Before Printing Kits)
*Smelt these exact ingot quantities first so your Autolathe, Electronics Printer, and Hydraulic Pipe Bender can run uninterrupted. Stack counts use standard **500g ingot stacks**.*

- [ ] **Iron Ingots — 2,661 g (5.4 stacks of 500g)** *(Structural frames, pipe linings, 7 valves, 11 turbo + 2 regular pumps, 20 regulators, 32 analyzers, 12 vents, 48 consoles, 10 IC housings, 5 logic memory, 2 logic I/O, 4 medium radiators, transformers, and vending machine)*
  - [ ] Stack 1 (500g) | [ ] Stack 2 (500g) | [ ] Stack 3 (500g) | [ ] Stack 4 (500g) | [ ] Stack 5 (500g) | [ ] Stack 6 (161g)

- [ ] **Copper Ingots — 1,831 g (3.7 stacks of 500g)** *(Insulated pipe shells, 11 turbo + 2 regular pumps, 12 insulated tanks, 20 regulators, 32 analyzers, 48 consoles, 17 IC10 chips, 10 IC housings, 5 logic memory, 2 logic I/O, 4 medium radiators, heavy cable cores, transformers, and vending machine)*
  - [ ] Stack 1 (500g) | [ ] Stack 2 (500g) | [ ] Stack 3 (500g) | [ ] Stack 4 (331g)

- [ ] **Silicon Ingots — 601 g (1.3 stacks of 500g)** *(Insulated pipe thermal jackets, 12 insulated tanks, and 17x IC10 chips)*
  - [ ] Stack 1 (500g) | [ ] Stack 2 (101g)

- [ ] **Steel Ingots (`3 Fe + 1 C`) — 575 g (1.2 stacks of 500g)** *(Advanced Furnace `50 g`, 4 medium radiators `40 g`, Ice Crusher, Refrigerated Vending Machine, 8x Atmospherics, 12x Insulated Tanks, and 50x Steel Sheets)*
  - [ ] Stack 1 (500g) | [ ] Stack 2 (75g)

- [ ] **Gold Ingots — 332 g (0.7 stacks of 500g)** *(4 medium radiators `40 g`, 17x IC10 chips `85 g`, 45x Heavy Cables `90 g`, transformers, 10 IC housings `20 g`, 5 logic memory `5 g`, 2 logic I/O `2 g`, and 32x analyzers `64 g`)*
  - [ ] Stack 1 (332g)

- [ ] **Silver Ingots — 70 g (0.2 stacks of 500g)** *(14x Medium Gas Filters `5 g` each)*
  - [ ] Stack 1 (70g)

- [ ] **Electrum Ingots (`1 Au + 1 Ag`) — 90 g (0.2 stacks of 500g)** *(450 segments of **Cable Coil (Heavy)** `0.2 g` per segment)*
  - [ ] Stack 1 (90g)

---

## 3. Pipe & Heavy Wiring Distance Breakdown (`1×` Minimum vs. `3×` Build Stock)

Every pipe connection across all 5 Subsystem Build Pages and the Counterflow HX Sub-Assembly is converted to **`Kit (Pipe Insulated)`** and tripled (`3×`) to account for vertical risers, corner elbows, manifold headers, and exterior vent runs, plus **15x plain `Kit (Pipe)`** for the exterior `RAD_COOLER` and `RAD_CHAMBER` vacuum radiator headers.

| Subsystem Page | `1×` Min Pipes | **`3×` Insulated Pipes** | `1×` Min Cables | **`3×` Heavy Cables** | Routing Notes |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **[07-Furnace-Chamber](./07-Furnace-Chamber/Furnace-Chamber.md)** | 16 | **48** | 15 | **45** | `AF_IN` entry, `F_PUMP` turbo exhaust run, `N2_CHAMBER` `PR`/`BPR` (`100–105 kPa`), `GAS_SENSOR_CHAMBER`, and `VP_CHAMBER` + `RAD_CHAMBER` loop. |
| **[02-Ice-And-Base-Waste](./02-Ice-And-Base-Waste/Ice-And-Base-Waste.md) & [03-Filtration-Spine](./03-Filtration-Spine/Filtration-Spine.md)** | 26 | **78** | 35 | **105** | `VEND_ICE` -> `ICE_CRUSHER`, `PA_BASE_WASTE` -> `PUMP_BASE_WASTE` (`10 L`), `HX` -> `MIX_BUS` -> 7x Filtration + `WASTE_BUS` + `XFMR_5` sensors & 2 memory chips. |
| **[04-Pure-Gas-Storage](./04-Pure-Gas-Storage/Pure-Gas-Storage.md)** | 48 | **144** | 35 | **105** | 7x `100 L` filter-to-turbo-pump stubs (`VP_*`), 7x tank headers, `PA_HTR_*` + `HTR_*`, `PA_N2_RAW` + `PA_N2_RAW_HX`, 9x `PA_DISP_*` analyzers, 9x tank-farm `LED_GAS_*` displays, and 7x `BPR_*` vents. |
| **[05-Bus-Storage-Heaters](./05-Bus-Storage-Heaters/Bus-Storage-Heaters.md) & [06-Cold-Chiller](./06-Cold-Chiller/Cold-Chiller.md)** | 26 | **78** | 25 | **75** | `PA_N2_RAW` (≥ `2 MPa`), `PR_COOLER` -> `COOLER_LOOP` (`PA_COOL_LOOP` + `PUMP_N2_COLD`) -> `PA_N2_COLD` (`9,920 mol`) -> `N2_COLD` + `BPR_N2_COLD` (`45 MPa` vent), plus `15x` plain `Kit (Pipe)` exterior waste loop (`500–1,000 kPa` `N2`) + `3x Medium Radiators` (`RAD_COOLER`). |
| **[09-Injection-Manifold-Furnace](./09-Injection-Manifold-Furnace/Injection-Manifold-Furnace.md)** | 18 | **54** | 40 | **120** | 6x `PR_*` mounted at manifold -> **strictly `1-Pipe (10 L)` stubs** (`PA_STUB_*`) -> `VALVE_*` -> `AF_IN` manifold, `COND_VALVE`, 5x transformers, 5x `XFMR_4` IC housings, 3x Logic Memory, `DIAL_RECIPE`, `BTN_CONFIRM`, and 15x control room Medium LED Displays. |
| **[Counterflow HX Sub-Assembly](./HeatExhangerSubDiagram.md)** | 18 | **54** | *(incl. above)* | *(incl. above)* | `EXH_HOT` buffer, `PA_N2_RAW_HX` (≥ `2 MPa`), `PR_N2_RAW_FILL` → `N2_HX_BUF` → `PA_N2_RAW_BUF`, **`HX1 → HX2 → HX3`** series chain, **4x Turbo** `PUMP_EXH_IN`/`OUT` (`4.0 mol/t`) & `PUMP_N2_IN`/`OUT` (`4.4 mol/t`), `VALVE_EXH_TO_BUS`/`LOOP`, `VALVE_N2_TO_HOT`/`RAW` + `RAD_N2_RET` return, `PA_N2_HOT` (`≤ min(6,040, 10% N2_RAW)`). |
| **TOTAL** | **152** | **456 insulated** *(+15 plain)* | **150** | **450 cables** | **456x `Kit (Pipe Insulated)`** *(92 crafts of 5)* + **15x `Kit (Pipe)`** + **45x `Cable Coil (Heavy)`**. |

---

## 4. Printer-by-Printer Fabrication Queue

### Hydraulic Pipe Bender
- [ ] **456x `Kit (Pipe Insulated)`** *(92 crafts of 5 pipes)* — `912 g Iron`, `456 g Copper`, `456 g Silicon`
  - [ ] Stack 1 (1–50) | [ ] Stack 2 (51–100) | [ ] Stack 3 (101–150) | [ ] Stack 4 (151–200) | [ ] Stack 5 (201–250)
  - [ ] Stack 6 (251–300) | [ ] Stack 7 (301–350) | [ ] Stack 8 (351–400) | [ ] Stack 9 (401–456)
- [ ] **15x `Kit (Pipe)`** *(Plain uninsulated pipe for exterior vacuum radiator headers)* — `30 g Iron`
- [ ] **1x `Kit (In-Line Tank Gas 1x3 (Insulated))`** *(`360 L` inside `COOLER_LOOP`)*
- [ ] **13x `Kit (Tank Insulated)`** *(Small or Large — all 9 main tanks + `MIX_BUS_BUF` + `EXH_HOT` + `N2_HX_BUF` + `N2_CHAMBER`)* — `130 g Iron`, `130 g Steel`, `65 g Copper`, `65 g Silicon`
- [ ] **20x `Kit (Pressure Regulator)`** *(11x Back-Pressure + 9x Pressure Regulator incl. `PR_N2_RAW_FILL` @ `3,500 kPa`, `<u>PR_COOLER</u>` @ `4,000 kPa`, `BPR_N2_HOT` @ `45 MPa`, `BPR_N2_COLD` @ `45 MPa`, and 6 manifold `PR_*` at `1-Pipe (10 L)` stubs)* — `200 g Iron`, `100 g Copper`
- [ ] **14x `Kit (Turbo Volume Pump)`** *(7x `VP_*` + `F_PUMP` + `VP_CHAMBER` + `PUMP_EXH_IN`/`OUT` + `PUMP_N2_IN`/`OUT` + `PUMP_N2_COLD`)* — `196 g Iron`, `140 g Copper`
- [ ] **1x `Kit (Volume Pump)`** *(Regular `10 L` max pump: `<u>PUMP_BASE_WASTE</u>`)* — `10 g Iron`, `5 g Copper`
- [ ] **10x `Kit (Pipe Valve)`** *(Digital Valve — `6x` manifold valves + `VALVE_EXH_TO_BUS`/`LOOP` + `VALVE_N2_TO_HOT`/`RAW`)* — `100 g Iron`, `20 g Copper`
- [ ] **3x `Kit (Liquid Drain)`** (`COND_BUS`, `COND_VALVE`, `EXH_HOT` — `ItemLiquidDrain`, zero power/wires) — `15 g Iron`, `6 g Copper`
- [ ] **5–6x `Kit (Medium Radiator)`** *(3x `RAD_COOLER` + 1x `RAD_CHAMBER` + 1–2x `RAD_N2_RET`)* — `100–120 g Iron`, `100–120 g Copper`, `50–60 g Gold`, `50–60 g Steel`
- [ ] **12x `Kit (Passive Vent)`** — `60 g Iron`
- [ ] **3x `Kit (Counterflow Heat Exchanger)`** *(3-stage series chain: `HX1 → HX2 → HX3`)* — `60 g Iron`, `60 g Copper`, `30 g Steel`
- [ ] **3x `Kit (Pipe Heater)`** (`<u>HEATER_BUS</u>`, `<u>HTR_N2O</u>`, `<u>HTR_CO2</u>`) — `30 g Iron`, `15 g Copper`, `6 g Gold`

### Electronics Printer
- [ ] **45x `Cable Coil (Heavy)`** *(450 cable segments)* — `225 g Copper`, `90 g Gold`, `90 g Electrum`
  - [ ] Coils 1–10 (1–100 cables) | [ ] Coils 11–20 (101–200 cables) | [ ] Coils 21–30 (201–300 cables)
  - [ ] Coils 31–40 (301–400 cables) | [ ] Coils 41–45 (401–450 cables)
- [ ] **8x `Kit (Atmospherics)`** *(7x Filtration Units + 1x Medium Air Conditioner)* — `160 g Iron`, `80 g Copper`, `80 g Steel`
- [ ] **14x `Gas Filter` (Medium `...M` or Heavy `...L`)** *(2x each: `N2`, `O2`, `H2`, `CH4`, `N2O`, `CO2`, `Pol`)* — `140 g Iron`, `70 g Copper`, `70 g Silver`
- [ ] **19x `Integrated Circuit (IC10)`** *(7x internal filter chips + 12x IC Housing chips)* — `95 g Copper`, `95 g Gold`, `95 g Silicon`
- [ ] **12x `Kit (IC Housing)`** *(`<u>IC_COLD</u>`, `<u>IC_STORAGE_TEMP</u>`, `<u>IC_HX</u>`, `<u>IC_HX_RESET</u>`, `<u>IC_UI</u>`, `<u>IC_FURN</u>`, `<u>IC_AF_LED</u>`, `<u>IC_AF_STATUS</u>`, `<u>IC_TELEM</u>`, `<u>IC_GRD</u>`, `<u>IC_WASTE</u>`, `<u>IC_ICE</u>`)* — `60 g Iron`, `60 g Copper`, `24 g Gold`
- [ ] **6x `Kit (Transformer)`** *(Place as Small Transformer: `XFMR_1`–`XFMR_6`; `XFMR_6` **Pink** isolates telemetry)* — `30 g Iron`, `30 g Copper`, `12 g Gold`
- [ ] **35x `Kit (Pipe Analyzer)`** *(24x core analyzers + 9x `<u>PA_DISP_*</u>` on `XFMR_6` Pink + 2x Green copies of `PA_DISP_HOT`/`COLD` for `IC_FURN`)* — `175 g Iron`, `175 g Copper`, `70 g Gold`
- [ ] **54x `Kit (Console)`** *(Place all **54x as 27x Medium LED Display** [`2x` each]: `<u>LED_PREVIEW</u>`, `<u>LED_PREP</u>`, `<u>LED_TEMP</u>`, `<u>LED_PRESS</u>`, `<u>LED_FURN_STATE</u>`, `<u>LED_REAGENTS</u>`, `<u>LED_CHUTE</u>`, `<u>LED_ROOM_PRESS</u>` [`Mode = 14` `Pa`], `<u>LED_ROOM_TEMP</u>` [`Mode = 4` `°C`], plus **18x twin `<u>LED_GAS_*</u>` [`Mode = 13` `mol`]** — zero circuitboards required)* — `270 g Iron`, `270 g Copper`
  - [ ] Stack 1 (1–10) | [ ] Stack 2 (11–20) | [ ] Stack 3 (21–30) | [ ] Stack 4 (31–40) | [ ] Stack 5 (41–48)
- [ ] **5x `Kit (Logic Memory)`** *(`<u>MEM_TGT_TEMP</u>`, `<u>MEM_TGT_PRESS</u>`, `<u>MEM_SEL_RECIPE</u>`, `<u>MEM_WASTE_ACTIVE</u>`, `<u>MEM_CRUSHER_BUSY</u>`)* — `25 g Iron`, `10 g Copper`, `5 g Gold`
- [ ] **2x `Kit (Logic I/O)`** *(1x Logic Dial `DIAL_RECIPE`, **`Mode = 11`** + 1x Logic Button `<u>BTN_CONFIRM</u>`, `StructureLogicButton` `491845673`)* — `10 g Iron`, `4 g Copper`, `2 g Gold`
- [ ] **1x `Kit (Logic Switch)`** *(Lever `SW_EJECT` on `IC_FURN` `d5` — ejects ingots without purging gas)*
- [ ] **1x `Kit (Sensor)`** *(Gas Sensor `GAS_SENSOR_CHAMBER`)* — `5 g Iron`, `5 g Copper`, `2 g Gold`

### Autolathe
- [ ] **1x `Kit (Advanced Furnace)`** — `50 g Iron`, `50 g Steel`, `20 g Copper`, `10 g Gold`
- [ ] **1x `Kit (Ice Crusher)`** — `20 g Iron`, `10 g Copper`, `10 g Steel`
- [ ] **1x `Kit (Vending Machine)`** *(Place as Refrigerated Vending Machine `<u>VEND_ICE</u>`)* — `40 g Iron`, `30 g Copper`, `15 g Steel`
- [ ] **~30x `Kit (Steel Frames)`** *(6x fully welded Steel Frames enclosing the 1-cell Luna chamber)* — `250 g Iron`
  - [ ] Stack 1 (1–10) | [ ] Stack 2 (11–20) | [ ] Stack 3 (21–30)
- [ ] **~50x `Steel Sheets`** *(for welding frames airtight)* — `250 g Steel`
  - [ ] Stack 1 (1–25) | [ ] Stack 2 (26–50)
- [ ] **1x `Kit (Chute Digital Flip Flop Splitter)`** *(Label `CHUTE_DIV` on `IC_AF_STATUS` `d1` — diverts unloaded ore on `EXPEL` and reports `Occupied`)*
- [ ] **~12x `Kit (Chutes)`** *(ore/ingot chutes exiting welded frame wall + `<u>VEND_ICE</u>` -> `<u>ICE_CRUSHER</u>` feed)* — `60 g Iron`
  - [ ] Stack 1 (1–12)
