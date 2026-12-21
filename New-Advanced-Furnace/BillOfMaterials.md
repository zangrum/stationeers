# Stationeers Advanced Furnace & Gas Conditioning — Bill of Materials

## 0. Master Fabrication Totals (Combined Main System + HX Sub-Assembly)
*Use this consolidated list at your Autolathe, Electronics Printer, and Hydraulic Pipe Bender to fabricate everything in one batch.*

| In-Game Item / Kit Name | Printer | Main Qty | HX Sub Qty | **Total Qty** | Placement Variant / Notes |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **Kit (Advanced Furnace)** | Autolathe | 1 | 0 | **1** | Installed inside vacuum room. |
| **Kit (Ice Crusher)** | Autolathe | 1 | 0 | **1** | Melts Oxite, Volatiles (`CH4` + `H2`), and N2 ice. |
| **Kit (Atmospherics)** | Electronics Printer | 8 | 0 | **8** | **7x Filtration Units** + **1x Medium Air Conditioner** (`COOLER`). |
| **Kit (Counterflow Heat Exchanger)** | Hydraulic Pipe Bender | 0 | 1 | **1** | Gas-to-gas counterflow HX (`HX`). |
| **Kit (Tank Insulated)** *(Small / Large)* | Hydraulic Pipe Bender | 10 | 1 | **11** | All 9 main tanks + `MIX_BUS_BUF` + `EXH_HOT`. |
| **Gas Filter** *(Medium or Heavy)* | Electronics Printer | 14 | 0 | **14** | 2x each: `N2`, `O2`, `Hydrogen`, `Methane`, `N2O`, `CO2`, `Pollutants`. |
| **Kit (Pipe Insulated)** | Hydraulic Pipe Bender | 378 | 54 | **432** | 100% insulated piping across all 6 subsystems (`3×` routing buffer). |
| **Kit (Pipe Heater)** | Hydraulic Pipe Bender | 3 | 0 | **3** | `HEATER_BUS` (`MIX_BUS`), `HTR_N2O`, and `HTR_CO2`. |
| **Kit (Pipe Radiator)** | Hydraulic Pipe Bender | ~10–15 | 0 | **~10–15** | Exterior vacuum waste-heat loop on `COOLER` *(or `Kit (Wall Cooler)`)*. |
| **Kit (Volume Pump)** | Hydraulic Pipe Bender | 9 | 2 | **11** | 7x `VP_*` filter outputs + 1x `F_PUMP` + 1x vacuum pump + 2x HX pumps. |
| **Kit (Pressure Regulator)** | Hydraulic Pipe Bender | 15 | 0 | **15** | Place **8x as Back-Pressure Regulator** (`BPR_*`) + **7x as Pressure Regulator** (`PR_*`). |
| **Kit (Pipe Valve)** | Hydraulic Pipe Bender | 6 | 3 | **9** | Place all **9x as Digital Valve** (`VALVE_*`) *(+1 optional `VALVE_COLD`)*. |
| **Kit (Condensation Valve)** | Hydraulic Pipe Bender | 2 | 0 | **2** | 1x `COND_BUS` on `MIX_BUS` + 1x `COND_VALVE` on `AF_IN` liquid drains. |
| **Kit (Passive Vent)** | Hydraulic Pipe Bender | 9 | 0 | **9** | 1x interior vacuum room + 1x `BPR_BUS` relief + 7x storage `BPR_*` vents. |
| **Kit (Pipe Analyzer)** | Electronics Printer | 4 | 3 | **7** | `PA_AF_IN`, `PA_MIX_BUS`, `PA_N2_COLD`, `PA_N2_RAW`, `PA_EXH_IN`, `PA_N2_IN`, `PA_EXH_OUT`. |
| **Kit (Sensor)** | Electronics Printer | 1 | 0 | **1** | Place as **Gas Sensor** inside vacuum room (`0 kPa` verification). |
| **Kit (Logic I/O)** | Electronics Printer | 1 | 0 | **1** | Place as **Logic Dial** (`DIAL_RECIPE`, `Mode = 9`). |
| **Kit (Console)** | Electronics Printer | 4 | 0 | **4** | Pair with **4x Circuitboard (Display)** (`LED_RECIPE`, `LED_STATUS`, `LED_TEMP`, `LED_PRESS`). |
| **Circuitboard (Display)** | Electronics Printer | 4 | 0 | **4** | Installed inside the 4 `Kit (Console)` telemetry displays. |
| **Kit (IC Housing)** | Electronics Printer | 3 | 1 | **4** | `Cooler_BusHeater`, `AF_Manifold_Guard`, `AF_Recipe_Controller`, `HX_Controller`. |
| **Integrated Circuit (IC10)** | Electronics Printer | 10 | 1 | **11** | 4x in `Kit (IC Housing)` + 7x slotted directly inside the 7 Filtration Units. |
| **Kit (Steel Frames)** / **Kit (Wall)** | Autolathe | ~20–30 | 0 | **~20–30** | Airtight insulated vacuum room enclosure + **Steel Sheets** / **Plastic Sheets**. |
| **Kit (Chutes)** | Autolathe | ~6–10 | 0 | **~6–10** | Airtight ore input and ingot output chutes through vacuum wall. |
| **Cable Coil (Heavy)** | Electronics Printer | ~30 | ~6 | **36** | 360 heavy cable segments (`3×` routing buffer). |

---

## 1. Core Machines & Enclosures (Main System)
| In-Game Item / Kit Name | Qty | Purpose |
| :--- | :---: | :--- |
| **Kit (Advanced Furnace)** | 1 | Main smelting unit (installed inside the airtight vacuum room). |
| **Kit (Ice Crusher)** | 1 | Melts Oxite, Volatiles (Methane + Hydrogen), and Nitrogen ice into `MIX_BUS`. |
| **Kit (Atmospherics)** | 8 | Build **7x Filtration Units** (`N2`, `O2`, `H2`, `CH4`, `N2O`, `CO2`, `Pol`) + **1x Medium Air Conditioner** (`COOLER` for `N2_COLD`). |
| **Kit (Steel Frames)** / **Kit (Wall)** | ~20–30 | Builds the airtight vacuum enclosure around the Advanced Furnace. |
| **Kit (Chutes)** | ~6–10 | Inlet/outlet chutes through the vacuum room wall for ore input and ingot output without breaking the vacuum seal. |

## 2. Tanks & Filters (Main System)
| In-Game Item / Kit Name | Qty | Purpose |
| :--- | :---: | :--- |
| **Kit (Tank Insulated)** *(Small or Large)* | 10 | 1x `MIX_BUS_BUF` (absorbs Ice Crusher pressure spikes), 1x Raw N2 Buffer (`N2_RAW`), 1x Hot N2 (`N2_HOT`), 1x Cold N2 (`N2_COLD`), and 1x each for `O2`, Hydrogen (`H2`), Methane (`CH4`), `N2O`, `CO2`, and Pollutants (`X`). |
| **Gas Filter** *(Medium or Heavy)* | 14 | 2x of each gas type (`N2`, `O2`, `Hydrogen`, `Methane`, `N2O`, `CO2`, `Pollutants`) for the 7 Filtration Units. |

## 3. Pipes, Heaters & Radiators (Main System)
| In-Game Item / Kit Name | Qty | Purpose |
| :--- | :---: | :--- |
| **Kit (Pipe Insulated)** | 378 | 100% insulated piping across all main subsystems (`3×` routing buffer) to prevent heat loss, freezing, or condensation. |
| **Kit (Pipe Heater)** | 3 | 1x `HEATER_BUS` mounted on `MIX_BUS` (`293–295 K`), 1x `HTR_N2O` on the N2O storage line (`≥ 295 K`), and 1x `HTR_CO2` on the CO2 storage line (`≥ 295 K`). |
| **Kit (Pipe Radiator)** | ~10–15 | Attached to `COOLER`'s **Waste** pipe loop (placed in exterior vacuum) to dump waste heat *(or use `Kit (Wall Cooler)`)*. |

## 4. Pumps, Regulators, Valves & Vents (Main System)
| In-Game Item / Kit Name | Qty | Placement Variant & Purpose |
| :--- | :---: | :--- |
| **Kit (Volume Pump)** | 9 | 7x on filtered outputs (`VP_N2`, `VP_O2`, `VP_H2`, `VP_CH4`, `VP_N2O`, `VP_CO2`, `VP_POL` keeping filter stubs at `~0 kPa`) + 1x `F_PUMP` on AF exhaust + 1x connected to a Passive Vent to evacuate the furnace room. |
| **Kit (Pressure Regulator)** *(Back-Pressure)* | 8 | Place as **Back-Pressure Regulator**: 1x `BPR_BUS` (`1,500 kPa` emergency relief on `MIX_BUS`) + 7x storage tank overflow relief regulators (`BPR_N2`, `BPR_O2`, `BPR_H2`, `BPR_CH4` @ `40 MPa`; `BPR_CO2` @ `5.0 MPa`; `BPR_N2O`, `BPR_POL` @ `1.5 MPa`) venting excess gas outdoors so `MIX_BUS` never chokes. |
| **Kit (Pressure Regulator)** *(Standard)* | 7 | Place as **Pressure Regulator**: 1x `PR_COOLER` feeding `COOLER` from `N2_RAW` + 6x feed regulators (`PR_O2`, `PR_CH4`, `PR_H2`, `PR_N2O`, `PR_HOT`, `PR_COLD`) stepping tank pressure down to `2,000–5,000 kPa` upstream of `AF_IN`. |
| **Kit (Pipe Valve)** *(Digital Valve)* | 6 | Place as **Digital Valve**: Controls gas injection from `O2`, Methane (`CH4`), Hydrogen (`H2`), `N2O`, Hot N2, and Cold N2 into `AF_IN` *(+1 optional `VALVE_COLD` if isolating `COOLER` feed)*. |
| **Kit (Condensation Valve)** | 2 | 1x `COND_BUS` at the lowest point of `MIX_BUS` + 1x `COND_VALVE` at the lowest point of `AF_IN` piped to liquid drains as failsafes against transient droplet formation. |
| **Kit (Passive Vent)** | 9 | 1x inside the vacuum room (for room evacuation) + 1x exterior vent on `BPR_BUS` + 7x exterior vents on the outlets of the 7 storage overflow Back-Pressure Regulators (`BPR_*`). |

## 5. Sensors, Analyzers, Consoles & Automation (Main System)
| In-Game Item / Kit Name | Qty | Placement Variant & Purpose |
| :--- | :---: | :--- |
| **Kit (Pipe Analyzer)** | 4 | 1x `PA_AF_IN` (auto-ignition guard), 1x `PA_MIX_BUS` (labelled `PA_MIX_BUS` for bus heater & HX pressure gate), 1x `PA_N2_COLD`, and 1x `PA_N2_RAW`. |
| **Kit (Sensor)** | 1 | Place as **Gas Sensor** inside the furnace room to verify **0 kPa** vacuum and detect accidental gas leaks. |
| **Kit (Logic I/O)** | 1 | Place as **Logic Dial** (`DIAL_RECIPE`, `Mode = 9`) wired to `d0` of `AF_Recipe_Controller.ic10` for selecting alloy recipes `0`–`9`. |
| **Kit (Console)** + **Circuitboard (Display)** | 4 | Telemetry wall displays batch-named `LED_RECIPE`, `LED_STATUS`, `LED_TEMP`, and `LED_PRESS`. |
| **Kit (IC Housing)** | 3 | 1x `Cooler_BusHeater.ic10`, 1x `AF_Manifold_Guard.ic10`, and 1x `AF_Recipe_Controller.ic10`. |
| **Integrated Circuit (IC10)** | 10 | 3x installed in the `Kit (IC Housing)` units above + 7x slotted directly inside the 7 Filtration Units (`Filtration_7Unit.ic10`). |
| **Cable Coil (Heavy)** | ~30 | ~300 heavy cable segments (`3×` routing buffer) for main system power and data networks. |

---

## 6. Sub-BOM: Counterflow Heat Exchanger Sub-Assembly
*Components dedicated to the managed Counterflow HX loop shown in `HeatExhangerSubDiagram.md`.*

| In-Game Item / Kit Name | Qty | Diagram Tag(s) | Placement Variant & Purpose |
| :--- | :---: | :--- | :--- |
| **Kit (Counterflow Heat Exchanger)** | 1 | `HX` | Transfers heat from `EXH_HOT` into `N2_RAW` / reheat loop without mixing gases. |
| **Kit (Tank Insulated)** | 1 | `EXH_HOT` | High-temperature exhaust buffer tank stabilizing flow from `F_PUMP` into the HX Hot Inlet. |
| **Kit (Pipe Analyzer)** | 3 | `PA_EXH_IN`, `PA_N2_IN`, `PA_EXH_OUT` | Monitors exhaust inlet temp/pressure, N2 inlet temp/pressure, and cooled exhaust temp before `MIX_BUS`. |
| **Kit (Pipe Valve)** | 3 | `VALVE_N2_RAW`, `VALVE_REHEAT`, `VALVE_BUS` | Place as **Digital Valve**: Meters fresh `N2_RAW`, routes `N2_HOT` reheat loop when `< 2,160 K`, and acts as a `> 350 K` / `MIX_BUS < 1,000 kPa` safety cutoff. |
| **Kit (Volume Pump)** | 2 | `PUMP_N2_OUT`, `PUMP_EXH_OUT` | `PUMP_N2_OUT` drives heated N2 into `N2_HOT`; `PUMP_EXH_OUT` evacuates cooled exhaust toward `VALVE_BUS`. |
| **Kit (Pipe Insulated)** | 54 | All HX runs | Isolates high-temp exhaust (`EXH_HOT`), reheat loop, and `N2_HOT` output (`3×` routing buffer). |
| **Kit (IC Housing)** | 1 | *(HX Controller)* | Automates `VALVE_N2_RAW`, `VALVE_REHEAT`, `PUMP_N2_OUT`, `PUMP_EXH_OUT`, and `VALVE_BUS` cutoff logic (`HX_Controller.ic10`). |
| **Integrated Circuit (IC10)** | 1 | *(HX Controller)* | Installed in the HX Controller `Kit (IC Housing)`. |
| **Cable Coil (Heavy)** | ~6 | HX power/data | ~60 heavy cable segments (`3×` routing buffer) for HX pumps, valves, and analyzers. |

---

## 7. Complete Repository File & Script Summary
| File Name | Hardware Target | Role |
| :--- | :--- | :--- |
| **`New-Advanced-Furnace.md`** | Master System | Master Overview + 5 color-coded Subsystem Diagrams, storage overflow BPR/vent relief, pinouts, `Filtration_7Unit.ic10`, `Cooler_BusHeater.ic10`, and `AF_Manifold_Guard.ic10`. |
| **`HeatExhangerSubDiagram.md`** | HX Sub-Assembly | Counterflow HX Mermaid diagram, Labeller setup (`N2_HOT`, `PUMP_N2_OUT`, `PUMP_EXH_OUT`, `PA_MIX_BUS`), and `HX_Controller.ic10`. |
| **`AF_Recipe_Controller.md`** | Furnace Smelting | Alloy Dial (`0`–`9`) lookup table, 4-LED telemetry setup, and `AF_Recipe_Controller.ic10`. |
| **`BillOfMaterials.md`** | Full Build | Consolidated Master Fabrication Totals and itemized in-game kit, tank, filter, pipe, pump, regulator, heater, vent, sensor, console, and IC10 chip count. |
| **`PreparingForAdvanceFurnace.md`** | Pre-Build Prep | Mining stack counts, ingot smelting list, `3×` pipe/cable distance calculations, and printer fabrication queues. |
