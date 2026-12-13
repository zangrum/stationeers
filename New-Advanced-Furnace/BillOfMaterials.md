# Stationeers Advanced Furnace & Gas Conditioning — Bill of Materials

## 1. Core Machines & Enclosures
| Item / Kit | Qty | Purpose |
| :--- | :---: | :--- |
| **Kit (Advanced Furnace)** | 1 | Main smelting unit (installed inside the airtight vacuum room). |
| **Kit (Ice Crusher)** | 1 | Melts Oxite, Volatiles (Methane + Hydrogen), and Nitrogen ice into `MIX_BUS`. |
| **Kit (Atmospherics)** | 8 | Build **7x Filtration Units** (N2, O2, H2, CH4, N2O, CO2, Pol) + **1x Medium Air Conditioner** (`COOLER` for `N2_COLD`). |
| **Steel Frames / Insulated Walls** | ~20–30 | Builds the airtight vacuum enclosure around the Advanced Furnace. |
| **Kit (Chute)** | ~6–10 | Inlet/outlet chutes through the vacuum room wall for ore input and ingot output without breaking the vacuum seal. |

## 2. Tanks & Filters (Main System)
| Item / Kit | Qty | Purpose |
| :--- | :---: | :--- |
| **Kit (Tank)** *(Small or Large)* | 9 | 1x Raw N2 Buffer (`N2_RAW`), 1x Hot N2 (`N2_HOT`, Insulated), 1x Cold N2 (`N2_COLD`), and 1x each for O2, Hydrogen (H2), Methane (CH4), N2O, CO2, and Pollutants. |
| **Gas Filters** *(Medium or Heavy)* | 14 | 2x of each gas type (N2, O2, Hydrogen, Methane, N2O, CO2, Pollutants) for the 7 Filtration Units. |

## 3. Pipes, Heaters & Radiators (Main System)
| Item / Kit | Qty | Purpose |
| :--- | :---: | :--- |
| **Insulated Pipes** | ~90–110 | Used on `N2_HOT`, AF exhaust line, `MIX_BUS`, `N2O`/`CO2` storage lines, and `AF_IN` manifold to prevent unwanted heat loss or condensation. |
| **Standard Gas Pipes** | ~90–110 | Used for ambient storage tank connections, 7-unit filtration pass-throughs, overflow vent lines, and general plumbing. |
| **Pipe Heater** | 3 | 1x `HEATER_BUS` on `MIX_BUS` (`≥ 280 K` / `7 °C`), 1x `HTR_N2O` on the N2O storage line (`≥ 295 K` / `22 °C`), and 1x `HTR_CO2` on the CO2 storage line (`≥ 295 K` / `22 °C`). |
| **Pipe Radiators** *(or Wall Coolers)* | ~10–15 | Attached to `COOLER`'s **Waste** pipe loop (placed in exterior vacuum) to dump waste heat. |

## 4. Pumps, Regulators, Valves & Vents (Main System)
| Item / Kit | Qty | Purpose |
| :--- | :---: | :--- |
| **Volume Pump** | 9 | 7x on filtered outputs (`VP_N2`, `VP_O2`, `VP_H2`, `VP_CH4`, `VP_N2O`, `VP_CO2`, `VP_POL` keeping filter stubs at `~0 kPa` for peak throughput) + 1x `F_PUMP` on AF exhaust + 1x connected to a Passive Vent to evacuate the furnace room. |
| **Back-Pressure Regulator** | 8 | 1x `BPR_BUS` (`500 kPa`) + 7x storage tank overflow relief regulators (`BPR_N2`, `BPR_O2`, `BPR_H2`, `BPR_CH4` @ `40 MPa`; `BPR_CO2` @ `5.0 MPa`; `BPR_N2O`, `BPR_POL` @ `1.5 MPa`) venting excess gas outdoors so `MIX_BUS` never chokes. |
| **Pressure Regulator** | 7 | 1x `PR_COOLER` feeding `COOLER` from `N2_RAW` + 6x feed regulators (`PR_O2`, `PR_CH4`, `PR_H2`, `PR_N2O`, `PR_HOT`, `PR_COLD`) stepping tank pressure down to `2,000–5,000 kPa` upstream of `AF_IN`. |
| **Digital Valve** | 6 | Controls gas injection from O2, Methane (CH4), Hydrogen (H2), N2O, Hot N2, and Cold N2 into `AF_IN` *(+1 optional `VALVE_COLD` if isolating `COOLER` feed)*. |
| **Condensation Valve** | 1 | Installed at the lowest point of `AF_IN` as a liquid drain failsafe if `N2_COLD` temporarily chills `N2O` during mixing. |
| **Passive Vent** | 8 | 1x inside the vacuum room (for room evacuation) + 7x exterior vents on the outlets of the 7 storage overflow Back-Pressure Regulators (`BPR_*`). |

## 5. Sensors, Analyzers, Consoles & Automation (Main System)
| Item / Kit | Qty | Purpose |
| :--- | :---: | :--- |
| **Pipe Analyzer** | 4 | 1x `PA_AF_IN` (auto-ignition guard), 1x `PA_MIX_BUS` (bus heater control), 1x `PA_N2_COLD`, and 1x `PA_N2_RAW`. *(Optional: add 7x on storage tanks if you also want telemetry readouts).* |
| **Gas Sensor** | 1 | Installed inside the furnace room to verify **0 kPa** vacuum and detect accidental gas leaks. |
| **Kit (Logic I/O) — Logic Dial** | 1 | `DIAL_RECIPE` (`Mode = 9`) wired to `d0` of `AF_Recipe_Controller.ic10` for selecting alloy recipes `0`–`9`. |
| **Kit (Console) + LED Display (1x1)** | 4 | Telemetry wall displays batch-named `LED_RECIPE`, `LED_STATUS`, `LED_TEMP`, and `LED_PRESS`. |
| **Kit (IC Housing) + IC10 Chip** | 3 | 1x `Cooler_BusHeater.ic10`, 1x `AF_Manifold_Guard.ic10`, and 1x `AF_Recipe_Controller.ic10`. |
| **IC10 Chip** *(Standalone)* | 7 | Installed directly inside the 7 Filtration Units (`Filtration_7Unit.ic10`), each wired to `d0` (`VP_*`). |
| **Cable Coils (Heavy)** | ~2–3 stacks | Handles high power draw from the Advanced Furnace, 7 Filtration Units, 9 Volume Pumps, Pipe Heaters, and Medium Air Conditioner. |

---

## 6. Sub-BOM: Counterflow Heat Exchanger Sub-Assembly
*Components dedicated to the managed Counterflow HX loop shown in `HeatExhangerSubDiagram.md`.*

| Item / Kit | Qty | Diagram Tag(s) | Purpose |
| :--- | :---: | :--- | :--- |
| **Kit (Counterflow Heat Exchanger)** | 1 | `HX` | Transfers heat from `EXH_HOT` into `N2_RAW` / reheat loop without mixing gases. |
| **Kit (Tank)** *(Insulated)* | 1 | `EXH_HOT` | High-temperature exhaust buffer tank stabilizing flow from `F_PUMP` into the HX Hot Inlet. |
| **Pipe Analyzer** | 3 | `PA_EXH_IN`, `PA_N2_IN`, `PA_EXH_OUT` | Monitors exhaust inlet temp/pressure, N2 inlet temp/pressure, and cooled exhaust temp before `MIX_BUS`. |
| **Digital Valve** | 3 | `VALVE_N2_RAW`, `VALVE_REHEAT`, `VALVE_BUS` | Meters fresh `N2_RAW`, routes `N2_HOT` reheat loop when `< 2,160 K`, and acts as a `> 350 K` safety cutoff before `MIX_BUS`. |
| **Volume Pump** | 2 | `PUMP_N2_OUT`, `PUMP_EXH_OUT` | `PUMP_N2_OUT` drives heated N2 into `N2_HOT`; `PUMP_EXH_OUT` evacuates cooled exhaust toward `VALVE_BUS`. |
| **Insulated Pipes** | ~25–35 | All HX runs | Isolates high-temp exhaust (`EXH_HOT`), reheat loop, and `N2_HOT` output from ambient heat loss. |
| **Kit (IC Housing) + IC10 Chip** | 1 | *(HX Controller)* | Automates `VALVE_N2_RAW`, `VALVE_REHEAT`, `PUMP_N2_OUT`, `PUMP_EXH_OUT`, and `VALVE_BUS` cutoff logic (`HX_Controller.ic10`). |

---

## 7. Complete Repository File & Script Summary
| File Name | Hardware Target | Role |
| :--- | :--- | :--- |
| **`New-Advanced-Furnace.md`** | Master System | Color-coded Mermaid diagram, storage overflow BPR/vent relief, pinouts, `Filtration_7Unit.ic10`, `Cooler_BusHeater.ic10`, and `AF_Manifold_Guard.ic10`. |
| **`HeatExhangerSubDiagram.md`** | HX Sub-Assembly | Counterflow HX Mermaid diagram, Labeller setup (`N2_HOT`, `PUMP_N2_OUT`, `PUMP_EXH_OUT`), and `HX_Controller.ic10`. |
| **`AF_Recipe_Controller.md`** | Furnace Smelting | Alloy Dial (`0`–`9`) lookup table, 4-LED telemetry setup, and `AF_Recipe_Controller.ic10`. |
| **`BillOfMaterials.md`** | Full Build | Complete itemized kit, tank, filter, pipe, pump, regulator, heater, vent, sensor, console, and IC10 chip count. |
