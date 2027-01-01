# Stationeers Advanced Furnace & Gas Conditioning — Bill of Materials

## 0. Master Fabrication Totals (Combined Main System + HX Sub-Assembly)
*Check off each item as you fabricate it at your Autolathe, Electronics Printer, and Hydraulic Pipe Bender. Multi-stack items include individual stack checkboxes underneath.*

### Hydraulic Pipe Bender
- [ ] **456x `Kit (Pipe Insulated)`** *(100% insulated piping across all 6 subsystems + N2 chamber, cooler loop, thermal tank BPR lines & 1-pipe `10 L` manifold stubs — `3×` routing buffer)*
  - [ ] Stack 1 (1–50) | [ ] Stack 2 (51–100) | [ ] Stack 3 (101–150) | [ ] Stack 4 (151–200) | [ ] Stack 5 (201–250)
  - [ ] Stack 6 (251–300) | [ ] Stack 7 (301–350) | [ ] Stack 8 (351–400) | [ ] Stack 9 (401–456)
- [ ] **15x `Kit (Pipe)`** *(Plain uninsulated pipe for exterior `RAD_COOLER` & `RAD_CHAMBER` vacuum radiator headers)*
- [ ] **5x `Kit (In-Line Tank Gas 1x3 (Insulated))`** *(`StructureInsulatedInLineTankGas1x3`, `-2106658858`, `360 L` — 1x inside `COOLER_LOOP` + 4x HX: `EXH_BATCH`, `EXH_RES`, `N2_BATCH`, `N2_RES`)*
- [ ] **14x `Kit (Tank Insulated)`** *(Small or Large — all 9 main tanks + `MIX_BUS_BUF` + `EXH_HOT` + `N2_BUFF` + `N2_WARM` + `N2_CHAMBER`)*
- [ ] **22x `Kit (Pressure Regulator)`** *(Place **12x as Back-Pressure Regulator** `BPR_*` incl. **`BPR_EXH_HOT` @ `45 MPa`** + **10x as Pressure Regulator** `PR_*` incl. `PR_N2_RAW_FILL` @ `3,500 kPa`, `MIX_BUS` guard `PR`, `<u>PR_COOLER</u>` @ `4,000 kPa`, and 6 manifold `PR_*` at `1-Pipe (10 L)` stubs)*
- [ ] **20x `Kit (Turbo Volume Pump)`** *(7x `VP_*` + `<u>F_PUMP</u>` + `VP_CHAMBER` + `<u>PUMP_N2_COLD</u>` + **10x HX pumps**: `EXH`/`N2` `LOAD`/`IN`/`OUT`/`ROUTE`, `WARM_TO_RAD`, `HOT_TO_WARM`)*
- [ ] **1x `Kit (Volume Pump)`** *(Regular `10 L` max pump: `<u>PUMP_BASE_WASTE</u>` transferring base `Pol` + `N2O` into `MIX_BUS`)*
- [ ] **14x `Kit (Pipe Valve)`** *(Place all **14x as Digital Valve** `VALVE_*` — `6x` manifold valves + `8x` HX valves: `V_SRC_BUF`/`WARM`/`HOT`, `V_EXH_TO_BUS`/`BATCH`, `V_DST_RAD`/`WARM`/`HOT`)*
- [ ] **3x `Kit (Liquid Drain)`** *(`ItemLiquidDrain` → `StructurePassiveLiquidDrain`, unwired/passive: `MIX_BUS`, `AF_IN`, & `EXH_HOT` — `5 Iron, 2 Copper` each)*
- [ ] **5–6x `Kit (Medium Radiator)`** *(**3x `RAD_COOLER`** on `<u>COOLER</u>` waste loop + **1x `RAD_CHAMBER`** on Luna chamber loop + **1–2x `RAD_N2_RET`** on zero-gas-loss `N2_HOT`/`VALVE_N2_TO_RAW` return to `N2_RAW`)*
- [ ] **13x `Kit (Passive Vent)`** *(2x inside N2 chamber + 1x `BPR_BUS` + 7x storage `BPR_*` + `BPR_N2_COLD` + **`BPR_EXH_HOT`** + optional `55 MPa` burst vent)*
- [ ] **3x `Kit (Counterflow Heat Exchanger)`** *(3-stage series chain: `HX1 → HX2 → HX3`)*
- [ ] **3x `Kit (Pipe Heater)`** *(`<u>HEATER_BUS</u>`, `<u>HTR_N2O</u>`, and `<u>HTR_CO2</u>`)*

### Electronics Printer
- [ ] **45x `Cable Coil (Heavy)`** *(450 heavy cable segments — `3×` routing buffer across `XFMR_1`–`XFMR_5`, chamber wiring & tank-farm twin LED bus)*
  - [ ] Coils 1–10 (1–100 cables) | [ ] Coils 11–20 (101–200 cables) | [ ] Coils 21–30 (201–300 cables)
  - [ ] Coils 31–40 (301–400 cables) | [ ] Coils 41–45 (401–450 cables)
- [ ] **8x `Kit (Atmospherics)`** *(**7x Filtration Units** + **1x Medium Air Conditioner** `<u>COOLER</u>`)*
- [ ] **14x `Gas Filter`** *(Medium `...M` or Heavy `...L` — 2x each: `N2`, `O2`, `Hydrogen`, `Methane`, `N2O`, `CO2`, `Pollutants`)*
  - [ ] 2x Nitrogen (`N2`) | [ ] 2x Oxygen (`O2`) | [ ] 2x Hydrogen (`H2`) | [ ] 2x Methane (`CH4`)
  - [ ] 2x Nitrous Oxide (`N2O`) | [ ] 2x Carbon Dioxide (`CO2`) | [ ] 2x Pollutants (`X`)
- [ ] **21x `Integrated Circuit (IC10)`** *(14x in `Kit (IC Housing)` + 7x slotted directly inside the 7 Filtration Units)*
- [ ] **14x `Kit (IC Housing)`** *(`<u>IC_COLD</u>`, `<u>IC_STORAGE_TEMP</u>`, `<u>IC_HX_FLOW</u>`, `<u>IC_HX_LOAD</u>`, `<u>IC_HX_ROUTE</u>`, `<u>IC_HX_RESET</u>`, `<u>IC_UI</u>`, `<u>IC_FURN</u>`, `<u>IC_AF_LED</u>`, `<u>IC_AF_STATUS</u>`, `<u>IC_TELEM</u>`, `<u>IC_GRD</u>`, `<u>IC_WASTE</u>`, `<u>IC_ICE</u>`)*
- [ ] **6x `Kit (Transformer)`** *(Place as **Small Transformer** `XFMR_1`–`XFMR_6` — `XFMR_6` **Pink** isolates storage & room telemetry)*
- [ ] **39x `Kit (Pipe Analyzer)`** *(28x core/HX analyzers + **9x `<u>PA_DISP_*</u>`** on `XFMR_6` Pink + **2x duplicate `PA_DISP_HOT`/`COLD`** kept on `XFMR_4` Green for `IC_FURN`)*
- [ ] **90x `Kit (Console)`** *(Place all **90x as 45x Medium LED Display** [`2x` consoles each]: **27 in Control Room** [`54x`: `<u>LED_PREVIEW</u>`, `<u>LED_PREP</u>`, `<u>LED_TEMP</u>`, `<u>LED_PRESS</u>`, `<u>LED_FURN_STATE</u>`, `<u>LED_REAGENTS</u>`, `<u>LED_CHUTE</u>`, `<u>LED_ROOM_PRESS</u>` (`Mode = 14` `Pa`), `<u>LED_ROOM_TEMP</u>` (`Mode = 4` `°C`), `9x` `<u>LED_GAS_*</u>` (`Mode = 13` `mol`), `9x` `<u>LED_PRESS_*</u>` (`Mode = 14` `Pa`)] + **18 Tank-Farm Duplicates** [`36x`: `9x` `<u>LED_GAS_*</u>` + `9x` `<u>LED_PRESS_*</u>`])*
  - [ ] Stack 1 (1–10) | [ ] Stack 2 (11–20) | [ ] Stack 3 (21–30) | [ ] Stack 4 (31–40) | [ ] Stack 5 (41–50)
  - [ ] Stack 6 (51–60) | [ ] Stack 7 (61–70) | [ ] Stack 8 (71–80) | [ ] Stack 9 (81–90)
- [ ] **7x `Kit (Logic Memory)`** *(3x `XFMR_4` Green + 2x `XFMR_5` Yellow + 2x `XFMR_3` Purple: `<u>MEM_HX_STATE</u>`, `<u>MEM_HX_PROC</u>`)*
- [ ] **2x `Kit (Logic I/O)`** *(Place **1x as Logic Dial** `DIAL_RECIPE`, **`Mode = 11`** + **1x Logic Button** `<u>BTN_CONFIRM</u>`, `StructureLogicButton` `491845673`)*
- [ ] **1x `Kit (Logic Switch)`** *(Place as **Lever** `SW_EJECT` on `IC_FURN` `d5` — ejects ingots without purging gas)*
- [ ] **1x `Kit (Sensor)`** *(Place as **Gas Sensor** `GAS_SENSOR_CHAMBER` inside N2 chamber for `100–105 kPa` & `°C` verification)*

### Autolathe
- [ ] **1x `Kit (Advanced Furnace)`** *(Installed inside 1-cell welded Steel Frame chamber)*
- [ ] **1x `Kit (Ice Crusher)`** *(Melts `ItemOxite`, `ItemVolatiles`, and `ItemNitrice`)*
- [ ] **1x `Kit (Vending Machine)`** *(Place as **Refrigerated Vending Machine** `<u>VEND_ICE</u>` feeding Ice Crusher chute)*
- [ ] **~30x `Kit (Steel Frames)`** *(6x fully welded Steel Frames enclosing the 1-cell Luna furnace chamber + base framing)*
  - [ ] Stack 1 (1–10) | [ ] Stack 2 (11–20) | [ ] Stack 3 (21–30)
- [ ] **~50x `Steel Sheets`** *(For welding the 6 enclosing Steel Frames airtight)*
  - [ ] Stack 1 (1–25) | [ ] Stack 2 (26–50)
- [ ] **~25x `Plastic Sheets`** *(For finishing/sealing adjacent framing)*
  - [ ] Stack 1 (1–25)
- [ ] **1x `Kit (Chute Digital Flip Flop Splitter)`** *(Label `CHUTE_DIV`, wired to `IC_AF_STATUS` `d1` — diverts unloaded ore to output chute on `EXPEL` and reports `Occupied`)*
- [ ] **~12x `Kit (Chutes)`** *(Airtight ore/ingot chutes exiting welded frame wall + `<u>VEND_ICE</u>` -> `<u>ICE_CRUSHER</u>` feed chute)*
  - [ ] Stack 1 (1–12)
- [ ] **35x `Kit (Sign)`** *(or **38x** with 3 optional control signs — Control Room rebuild: **27** LED signs + **4** Dial Choice signs [3/sign] + **4** Required Ore signs; see [ControlRoom.md](./ControlRoom.md))*
  - [ ] Stack 1 (1–10) | [ ] Stack 2 (11–20) | [ ] Stack 3 (21–30) | [ ] Stack 4 (31–38)

---

## 1. Core Machines & Enclosures (Main System)
- [ ] **1x `Kit (Advanced Furnace)`** — Main smelting unit (mounted flush inside the 1-cell welded Steel Frame chamber).
- [ ] **1x `Kit (Ice Crusher)`** *(Label `<u>ICE_CRUSHER</u>`)* — Melts `ItemOxite`, `ItemVolatiles`, and `ItemNitrice` into `MIX_BUS`.
- [ ] **1x `Kit (Vending Machine)`** *(Placed as Refrigerated Vending Machine, Label `<u>VEND_ICE</u>`)* — Stores ice stacks frozen and dispenses them on demand into the Ice Crusher chute.
- [ ] **8x `Kit (Atmospherics)`** — Build **7x Filtration Units** (`N2`, `O2`, `H2`, `CH4`, `N2O`, `CO2`, `Pol`) + **1x Medium Air Conditioner** (`<u>COOLER</u>` for closed-loop `N2_COLD` chilling).
- [ ] **~30x `Kit (Steel Frames)`** — Builds the 6-sided fully welded `8,000 L` insulated chamber around the Advanced Furnace.
  - [ ] Stack 1 (1–10) | [ ] Stack 2 (11–20) | [ ] Stack 3 (21–30)
- [ ] **~12x `Kit (Chutes)`** — Inlet/outlet chutes exiting the welded frame wall + `<u>VEND_ICE</u>` to `<u>ICE_CRUSHER</u>` transfer chute.
  - [ ] Stack 1 (1–12)

## 2. Tanks & Filters (Main System)
- [ ] **11x `Kit (Tank Insulated)`** *(Small or Large)* — 1x `N2_CHAMBER` (`2,000–5,000 kPa` @ `20 °C`), 1x `MIX_BUS_BUF` (absorbs Ice Crusher pressure spikes), 1x Raw N2 Buffer (`N2_RAW`), 1x Hot N2 (`N2_HOT`, `6,040 mol` cap), 1x Cold N2 (`N2_COLD`, `9,920 mol` cap), and 1x each for `O2`, Hydrogen (`H2`), Methane (`CH4`), `N2O`, `CO2`, and Pollutants (`X`).
  - [ ] `N2_CHAMBER` | [ ] `MIX_BUS_BUF` | [ ] `N2_RAW` | [ ] `N2_HOT` | [ ] `N2_COLD` | [ ] `O2`
  - [ ] `H2` | [ ] `CH4` | [ ] `N2O` | [ ] `CO2` | [ ] `Pol (X)`
- [ ] **14x `Gas Filter`** *(Medium `...M` or Heavy `...L`)* — 2x of each gas type for the 7 Filtration Units.
  - [ ] 2x `N2` | [ ] 2x `O2` | [ ] 2x `Hydrogen` | [ ] 2x `Methane` | [ ] 2x `N2O` | [ ] 2x `CO2` | [ ] 2x `Pollutants`

## 3. Pipes, Heaters & Radiators (Main System)
- [ ] **402x `Kit (Pipe Insulated)`** — 100% insulated piping across all main subsystems + N2 chamber, cooler recirculation, thermal tank BPR lines, and `1-Pipe (10 L)` manifold stubs (`3×` routing buffer).
  - [ ] Stack 1 (1–50) | [ ] Stack 2 (51–100) | [ ] Stack 3 (101–150) | [ ] Stack 4 (151–200)
  - [ ] Stack 5 (201–250) | [ ] Stack 6 (251–300) | [ ] Stack 7 (301–350) | [ ] Stack 8 (351–402)
- [ ] **15x `Kit (Pipe)`** — Plain uninsulated pipe for exterior `RAD_COOLER` (`500–1,000 kPa` `N2` waste loop) and `RAD_CHAMBER` vacuum radiator headers.
- [ ] **3x `Kit (Pipe Heater)`** — 1x `<u>HEATER_BUS</u>` mounted on `MIX_BUS` (`293–295 K`), 1x `<u>HTR_N2O</u>` on the `[Green]` `N2O` storage line (`295–298 K`), and 1x `<u>HTR_CO2</u>` on the `[Grey]` `CO2` storage line (`295–298 K`).
- [ ] **4x `Kit (Medium Radiator)`** — **3x `RAD_COOLER`** on `<u>COOLER</u>`'s **Waste** pipe loop (`500–1,000 kPa` `N2`) + **1x `RAD_CHAMBER`** on `VP_CHAMBER`'s Luna vacuum heat rejection loop.

## 4. Pumps, Regulators, Valves & Vents (Main System)
- [ ] **10x `Kit (Turbo Volume Pump)`** — 7x on filtered outputs (`VP_N2`, `VP_O2`, `VP_H2`, `VP_CH4`, `VP_N2O`, `VP_CO2`, `VP_POL` @ `100 L` keeping filter stubs at `~0 kPa`) + 1x `<u>F_PUMP</u>` (`100 L`) on AF exhaust + 1x `VP_CHAMBER` (`20–30 L` continuous chamber radiator circulation) + 1x `<u>PUMP_N2_COLD</u>` (`100 L` transferring `≤ 291 K` batches from `COOLER_LOOP` into `N2_COLD`).
- [ ] **1x `Kit (Volume Pump)`** — Regular `10 L` max pump (`<u>PUMP_BASE_WASTE</u>` on `XFMR_5` **Yellow**) transferring `Pol` + `N2O` from your base atmospherics waste pipe into `MIX_BUS` (`ON ≥ 15 kPa`, `OFF ≤ 2 kPa`).
- [ ] **11x `Kit (Pressure Regulator)`** *(Placed as Back-Pressure Regulator)* — 1x `BPR_CHAMBER` (`105 kPa` chamber thermal relief) + 1x `BPR_BUS` (`1,500 kPa` emergency relief on `MIX_BUS`) + 7x storage tank overflow relief regulators (`BPR_N2`, `BPR_O2`, `BPR_H2`, `BPR_CH4` @ `40 MPa`; `BPR_CO2` @ `5.0 MPa`; `BPR_N2O`, `BPR_POL` @ `1.5 MPa`) + 2x thermal tank expansion relief regulators (`BPR_N2_HOT` @ `50 MPa`, `BPR_N2_COLD` @ `45 MPa`).
- [ ] **8x `Kit (Pressure Regulator)`** *(Placed as Standard Pressure Regulator)* — 1x `PR_CHAMBER` (`100 kPa` chamber fill from `N2_CHAMBER`) + 1x `<u>PR_COOLER</u>` (`4,000 kPa`, controlled via `sbn` on `XFMR_2` to fill & isolate `COOLER_LOOP` batches) + 6x manifold feed regulators (`PR_O2`, `PR_CH4`, `PR_H2`, `PR_N2O`, `PR_HOT`, `PR_COLD`) mounted directly at the Furnace Injection Manifold (`2,500–5,000 kPa` for `O2`/`CH4`/`H2`/`HOT`/`COLD`; `1,200 kPa` for `N2O`), each separated from its `VALVE_*` by **strictly `1-Pipe (10 L)`**.
- [ ] **6x `Kit (Pipe Valve)`** *(Placed as Digital Valve)* — 6x manifold valves (`VALVE_O2`, `VALVE_CH4`, `VALVE_H2`, `VALVE_N2O`, `VALVE_N2_HOT`, `VALVE_N2_COLD`) controlling gas injection into `AF_IN`.
- [ ] **2x `Kit (Liquid Drain)`** — 1x `COND_BUS` at the lowest point of `MIX_BUS` + 1x `COND_VALVE` at the lowest point of `AF_IN` (`StructurePassiveLiquidDrain`, zero power/wires) as failsafes against transient droplet formation.
- [ ] **12x `Kit (Passive Vent)`** — 2x inside the N2 chamber (`P_VENT_IN` + `P_VENT_OUT`) + 1x exterior vent on `BPR_BUS` + 7x exterior vents on the outlets of the 7 storage overflow Back-Pressure Regulators + 2x exterior vents on `BPR_N2_HOT` and `BPR_N2_COLD`.

## 5. Sensors, Analyzers, Consoles, Memory & Automation (Main System)
- [ ] **28x `Kit (Pipe Analyzer)`** — 1x `PA_AF_IN`, **4x `10 L` metering stub analyzers** (`<u>PA_STUB_O2</u>`, `<u>PA_STUB_CH4</u>`, `<u>PA_STUB_HOT</u>`, `<u>PA_STUB_COLD</u>` on `XFMR_4`), **2x Green copies of `PA_DISP_HOT`/`COLD`** (for `IC_FURN`), **9x `<u>PA_DISP_*</u>` on `XFMR_6` Pink** (`N2`, `HOT`, `COLD`, `O2`, `H2`, `CH4`, `N2O`, `CO2`, `POL`), 1x `<u>PA_MIX_BUS</u>`, 1x `<u>PA_COOL_LOOP</u>`, 1x `<u>PA_N2_COLD</u>` (`9,920 mol` cap on `XFMR_2`), 1x `<u>PA_N2_RAW</u>` (enforcing `≥ 2,000 kPa` reserve on `XFMR_2`), 2x dedicated storage heater analyzers (`<u>PA_HTR_N2O</u>` & `<u>PA_HTR_CO2</u>` on `XFMR_2`), plus **6x on `XFMR_5`** (`PA_STORE_N2`, `PA_STORE_O2`, `PA_STORE_CH4`, `PA_STORE_H2`, duplicate `PA_MIX_BUS_ICE`, and `<u>PA_BASE_WASTE</u>` upstream of `<u>PUMP_BASE_WASTE</u>`).
- [ ] **1x `Kit (Sensor)`** *(Placed as Gas Sensor)* — `GAS_SENSOR_CHAMBER` installed inside the N2 chamber (wired to `<u>IC_TELEM</u>` `d0` on `XFMR_4` **Green**) to verify `100–105 kPa` (`Mode = 14` `Pa`) and `20–40 °C` (`Mode = 4` `°C`).
- [ ] **2x `Kit (Logic I/O)`** — Place **1x as Logic Dial** (`DIAL_RECIPE`, **`Mode = 11`** for `0`–`11`: `0` = Expel, `1` = Purge, `2`–`11` = Alloys including Astroloy `10` & Stellite `11`) + **1x Logic Button** (`<u>BTN_CONFIRM</u>`, `StructureLogicButton` `491845673`).
- [ ] **1x `Kit (Logic Switch)`** — Place as **Lever** (`SW_EJECT`, wired to `IC_FURN` `d5` on `XFMR_4` **Green**) to dump finished ingots without purging hot furnace gas.
- [ ] **5x `Kit (Logic Memory)`** — 3x on `XFMR_4` **Green** (`<u>MEM_TGT_TEMP</u>`, `<u>MEM_TGT_PRESS</u>`, `<u>MEM_SEL_RECIPE</u>`) + 2x on `XFMR_5` **Yellow** (`<u>MEM_WASTE_ACTIVE</u>`, `<u>MEM_CRUSHER_BUSY</u>`).
- [ ] **90x `Kit (Console)`** — Place all **90x as 45x Medium LED Display** (`2x` consoles each -> `StructureConsoleLED1x2Side` / `StructureConsoleLED1x2` / `StructureConsoleLED1x2Back`): **27 in Control Room (`54x`)** — `<u>LED_PREVIEW</u>` (`Mode = 10`), `<u>LED_PREP</u>` (`Mode = 10` + Ready Color), `<u>LED_TEMP</u>` (`Mode = 3` `K` + Tolerance Color), `<u>LED_PRESS</u>` (`Mode = 14` `Pa` + Tolerance Color), `<u>LED_FURN_STATE</u>` (`Mode = 10`), `<u>LED_REAGENTS</u>` (`Mode = 0`), `<u>LED_CHUTE</u>` (`Mode = 10`), `<u>LED_ROOM_PRESS</u>` (`Mode = 14` `Pa`), `<u>LED_ROOM_TEMP</u>` (`Mode = 4` `°C`), `9x` `<u>LED_GAS_*</u>` (`Mode = 13` `mol`), and `9x` `<u>LED_PRESS_*</u>` (`Mode = 14` `Pa`) — plus **18 Tank-Farm Duplicates (`36x`)** (`9x` `<u>LED_GAS_*</u>` + `9x` `<u>LED_PRESS_*</u>`).
- [ ] **35x `Kit (Sign)`** *(or **38x** with 3 optional control signs)* — Control Room wall signs (Autolathe): **27** LED signs (1 per control-room LED), **4** Dial Choice signs (`0–2`, `3–5`, `6–8`, `9–11`), and **4** paired Required Ore signs *(+3 optional for `DIAL_RECIPE`, `BTN_CONFIRM`, `SW_EJECT`)* — see [ControlRoom.md](./ControlRoom.md).
- [ ] **5x `Kit (Transformer)`** *(Place as Small Transformer)* — `XFMR_1`, `XFMR_2`, `XFMR_4`, `XFMR_5`, and **`XFMR_6` (Pink telemetry)** to create hard data firewalls between IC10 networks.
- [ ] **10x `Kit (IC Housing)`** — `<u>IC_COLD</u>`, `<u>IC_STORAGE_TEMP</u>`, `<u>IC_GRD</u>`, `<u>IC_UI</u>`, `<u>IC_FURN</u>`, `<u>IC_AF_LED</u>`, `<u>IC_AF_STATUS</u>`, `<u>IC_TELEM</u>`, `<u>IC_WASTE</u>`, and `<u>IC_ICE</u>`.
- [ ] **17x `Integrated Circuit (IC10)`** — 10x installed in the `Kit (IC Housing)` units above + 7x slotted directly inside the 7 Filtration Units (`Filtration_7Unit.ic10`).
- [ ] **39x `Cable Coil (Heavy)`** — 390 heavy cable segments (`3×` routing buffer) for main system power, chamber wiring, control room wall, and tank-farm twin LED bus.
  - [ ] Coils 1–10 (1–100 cables) | [ ] Coils 11–20 (101–200 cables) | [ ] Coils 21–30 (201–300 cables) | [ ] Coils 31–39 (301–390 cables)

---

## 6. Sub-BOM: 3-Stage Counterflow Heat Exchanger Sub-Assembly
*Components dedicated to the 3-stage series Counterflow HX loop shown in `HeatExhangerSubDiagram.md`.*

- [ ] **3x `Kit (Counterflow Heat Exchanger)`** (`HX1 → HX2 → HX3`) — Connected pipe-to-pipe in series (1 insulated pipe between stages, zero inter-stage pumps).
- [ ] **3x `Kit (Tank Insulated)`** (**`EXH_HOT` Large `50,000 L`**, `N2_BUFF`, `N2_WARM` Small `6,000 L`) + **4x `Kit (In-Line Tank Gas 1x3 (Insulated))`** (`EXH_BATCH`, `EXH_RES`, `N2_BATCH`, `N2_RES`, `360 L` each).
- [ ] **11x `Kit (Pipe Analyzer)`** (`PA_EXH_IN`/`BATCH`/`OUT`/`RES`, `PA_N2_RAW_HX`/`BUF`/`BATCH`/`OUT`/`RES`/`WARM`/`HOT`).
- [ ] **3x `Kit (Pressure Regulator)`** — `<u>PR_N2_RAW_FILL</u>` (`3,500 kPa`) + `MIX_BUS` hardware guard `PR` (with inline tank) + **`BPR_EXH_HOT` (`45 MPa` → exterior Passive Vent on dedicated safety APC)**.
- [ ] **1x `Kit (Liquid Drain)`** (`ItemLiquidDrain` → `StructurePassiveLiquidDrain` on bottom of `EXH_HOT`, zero power/wires).
- [ ] **8x `Kit (Pipe Valve)`** *(Digital Valve `StructureDigitalValve`)* — `V_SRC_BUF`/`WARM`/`HOT`, `V_EXH_TO_BUS`/`BATCH`, `V_DST_RAD`/`WARM`/`HOT`.
- [ ] **10x `Kit (Turbo Volume Pump)`** (`EXH`/`N2` `LOAD`/`IN`/`OUT`/`ROUTE`, `PUMP_WARM_TO_RAD`, `PUMP_HOT_TO_WARM`).
- [ ] **1–2x `Kit (Medium Radiator)`** (`RAD_N2_RET`) — Plain-pipe vacuum radiator cooling `BPR_N2_HOT` (`45 MPa`) and `VALVE_N2_TO_RAW` return to `N2_RAW` (`≤ 350 K`).
- [ ] **54x `Kit (Pipe Insulated)`** — Isolates high-temp exhaust (`EXH_HOT`), reheat loop, and `N2_HOT` output (`3×` routing buffer).
  - [ ] Stack 1 (1–50) | [ ] Stack 2 (51–54)
- [ ] **1x `Kit (Transformer)`** *(Placed as Small Transformer `XFMR_3`)* — Isolates the HX Controller data network from neighboring IC10 blocks.
- [ ] **4x `Kit (IC Housing)`** (`IC_HX_FLOW`, `IC_HX_LOAD`, `IC_HX_ROUTE`, `IC_HX_RESET` with `d0 = IC_HX_FLOW`) + **4x `Integrated Circuit (IC10)`** + **2x `Kit (Logic Memory)`** (`MEM_HX_STATE`, `MEM_HX_PROC`).
- [ ] **6x `Cable Coil (Heavy)`** — 60 heavy cable segments (`3×` routing buffer) for HX pumps, valves, regulators, and analyzers.
  - [ ] Coils 1–6 (1–60 cables)

---

## 7. Complete Repository File Checklist (All 16 Markdown Files + 15 `.ic10` Scripts)
*Use this checklist to verify your repository directory contains all 16 current, up-to-date Markdown files (plus all 15 `.ic10` script files).*

- [ ] **`README.md`** — Master repository index, pipe/wire color legend, 64-item Labeller reference, and commissioning troubleshooting guide.
- [ ] **`New-Advanced-Furnace.md`** — Master Overview & Navigation Hub linking the cross-subsystem diagram to all 5 modular subsystem build pages.
- [ ] **`Subsystem1-FurnaceChamber.md`** — Build diagram & setup for the `100–105 kPa` Actively Cooled Luna Nitrogen Furnace Chamber (`AF`, `F_PUMP`, `N2_CHAMBER`, `PR_CHAMBER`, `BPR_CHAMBER`, `VP_CHAMBER`, `RAD_CHAMBER`, `GAS_SENSOR_CHAMBER`).
- [ ] **`Subsystem2-FiltrationSpine.md`** — Build diagram & setup for the Refrigerated Ice Feed, Base Waste Recovery (`PA_BASE_WASTE` + `PUMP_BASE_WASTE`) & 7-Gas Filtration Spine (`VEND_ICE`, `ICE_CRUSHER`, `MIX_BUS`, `MIX_BUS_BUF`, `HEATER_BUS`, 3x `PA_MIX_BUS*`, `COND_BUS`, `BPR_BUS`, 7x Filtration Units, `WASTE_BUS`).
- [ ] **`Subsystem3-PureGasStorage.md`** — Build diagram & setup for Pure Gas Storage, Dedicated Heater Analyzers & Dual `N2_RAW` Reserve Analyzers (`VP_*`, `BPR_*`, `PA_STORE_*`, `PA_HTR_N2O` + `HTR_N2O`, `PA_HTR_CO2` + `HTR_CO2`, 7x tanks, `PA_N2_RAW`, `PA_N2_RAW_HX`).
- [ ] **`Subsystem4-ThermalConditioning.md`** — Build diagram & setup for Nitrogen Thermal Conditioning (`IC_COLD`, `PA_N2_RAW`, `PA_N2_RAW_HX`, `PR_COOLER`, `COOLER`, `PA_COOL_LOOP`, `PUMP_N2_COLD`, `PA_N2_COLD` @ `9,920 mol`, `N2_COLD`, `BPR_N2_COLD`, `RAD_COOLER`, `PA_N2_HOT` @ `6,040 mol`, `N2_HOT`, `BPR_N2_HOT`).
- [ ] **`Subsystem5-InjectionManifold.md`** — Build diagram & setup for the `1-Pipe (10 L)` Uniform Metering Stubs, Manifold Safety, Logic Memory Interface, `CHUTE_DIV` diverter & 27-Screen Medium LED Telemetry Wall (`PR_*`, `PA_STUB_*`, `VALVE_*`, `AF_IN`, `PA_AF_IN`, `COND_VALVE`, `DIAL_RECIPE`, `BTN_CONFIRM`, `SW_EJECT`, `CHUTE_DIV`, 3x `MEM_*`, 9x `PA_DISP_*`, 27x Medium LED Displays).
- [ ] **`New-Advanced-Furnace-Wiring.md`** — Transformer-isolated wiring diagrams (`XFMR_1`–`XFMR_5`), domain-based wire colors, and 64-item Labeller checklist.
- [ ] **`HeatExhangerSubDiagram.md`** — 3-stage continuous-flow Counterflow HX Mermaid diagram (`HX1 → HX2 → HX3`, `N2_HX_BUF`, `PA_N2_RAW_BUF`, 4x Turbo `4.0`/`4.4 mol/t` pumps, exhaust & `N2` diverters + `RAD_N2_RET`), `HX_Controller.ic10`, and `HX_Reset.ic10`.
- [ ] **`FiltrationSpineController.md`** — Pinout and `Filtration_7Unit.ic10` script (`On = 1`, `Mode = 1` Active / `0` Idle, Medium `...M` & Heavy `...L` filters) for the 7 Filtration Units.
- [ ] **`Cooler_BusHeater.md`** — Zero-screw-pin Labeller setup and two-script split (`Cold_Tank_Chiller.ic10` on `IC_COLD` + `Storage_Bus_Heaters.ic10` on `IC_STORAGE_TEMP`).
- [ ] **`IceDemandController.md`** — Pinouts, Labeller setup (`VEND_ICE`, `ICE_CRUSHER`, `PA_BASE_WASTE`, `PUMP_BASE_WASTE`, `MEM_WASTE_ACTIVE`, `MEM_CRUSHER_BUSY`), `Bus_Crusher_Waste_Controller.ic10`, and `Ice_Demand_Controller.ic10`.
- [ ] **`InputManifoldProtection.md`** — Pinout and `AF_Manifold_Guard.ic10` auto-ignition protection script.
- [ ] **`AF_Recipe_Controller.md`** — Furnace Control, Memory, Status Display & Safety Guard reference, `AF_UI_Controller.ic10`, `AF_Furnace_Controller.ic10`, `AF_Status_Displays.ic10`, `AF_Manifold_Guard.ic10`, and non-furnace `Gas_Telemetry_Displays.ic10`.
- [ ] **`AlloyRecipes.md`** — `F1`-verified alloy smelting windows, controller targets (`0`–`11`), ore ratios, and `± 25 K` / `± 250 kPa` color bands.
- [ ] **`PreparingForAdvanceFurnace.md`** — Mining stack counts, ingot smelting list, `3×` pipe/cable distance calculations, and printer fabrication queues.
