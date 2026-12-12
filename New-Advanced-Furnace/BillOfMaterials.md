# Stationeers Advanced Furnace & Gas Conditioning — Bill of Materials

## 1. Core Machines & Enclosures
| Item / Kit | Qty | Purpose |
| :--- | :--- | :--- |
| **Kit (Advanced Furnace)** | 1 | Main smelting unit (installed inside the airtight vacuum room). |
| **Kit (Ice Crusher)** | 1 | Melts Oxite, Volatiles (Methane + Hydrogen), and Nitrogen ice into the unfiltered gas bus. |
| **Kit (Atmospherics)** | 8 | Build **7x Filtration Units** (N2, O2, H2, CH4, N2O, CO2, Pol) + **1x Medium Air Conditioner** (for the Cold N2 tank). |
| **Steel Frames / Insulated Walls** | ~20–30 | Builds the airtight vacuum enclosure around the Advanced Furnace. |
| **Kit (Chute)** | ~6–10 | Inlet/outlet chutes through the vacuum room wall for ore input and ingot output without breaking the vacuum seal. |

## 2. Tanks & Filters (Main System)
| Item / Kit | Qty | Purpose |
| :--- | :--- | :--- |
| **Kit (Tank)** *(Small or Large)* | 9 | 1x Raw N2 Buffer, 1x Hot N2, 1x Cold N2, and 1x each for O2, Hydrogen (H2), Methane (CH4), N2O, CO2, and Pollutants. |
| **Gas Filters** *(Medium or Heavy)* | 14 | 2x of each gas type (N2, O2, Hydrogen, Methane, N2O, CO2, Pollutants) for the 7 Filtration Units. |

## 3. Pipes & Radiators (Main System)
| Item / Kit | Qty | Purpose |
| :--- | :--- | :--- |
| **Insulated Pipes** | ~80–100 | Used on the Hot N2 line, AF exhaust line, Ice Crusher output, and AF input manifold to prevent unwanted heat loss or freezing. |
| **Standard Gas Pipes** | ~90–110 | Used for room-temperature storage tank connections, 7-unit filtration pass-throughs, and general plumbing. |
| **Pipe Radiators** *(or Wall Coolers)* | ~10–15 | Attached to the Medium Air Conditioner's **Waste** pipe loop (placed in exterior vacuum) to dump waste heat. |

## 4. Pumps, Regulators & Valves (Main System)
| Item / Kit | Qty | Purpose |
| :--- | :--- | :--- |
| **Volume Pump** | 2 | 1x on the Advanced Furnace exhaust port (`F_PUMP` feeding the HX sub-assembly); 1x connected to a Passive Vent to evacuate the furnace room. |
| **Back-Pressure Regulator** | 8 | 1x on the main unfiltered bus (~500 kPa) + 7x on pure tank inlets (**10–15 MPa** max for N2O/Pollutants; **40 MPa** max for O2, H2, CH4, CO2, and N2 to prevent condensation). |
| **Pressure Regulator** | 1 | Feeds regulated pressure from the Raw N2 Buffer into the Medium Air Conditioner (Cold N2). *(Hot N2 feed is handled by the HX Sub-Assembly).* |
| **Digital Valve** | 6 | Controls gas injection from O2, Methane (CH4), Hydrogen (H2), N2O, Hot N2, and Cold N2 into the Advanced Furnace input manifold. |
| **Passive Vent** | 1 | Installed inside the vacuum room and connected to the vacuum Volume Pump. |

## 5. Sensors, Analyzers & Automation (Main System)
| Item / Kit | Qty | Purpose |
| :--- | :--- | :--- |
| **Pipe Analyzer** | 9–11 | 1x on the AF input manifold (safety check against auto-ignition), 1x on Hot N2, 1x on Cold N2, and 1x on each pure storage tank line. |
| **Gas Sensor** | 1 | Installed inside the furnace room to verify **0 kPa** vacuum and detect accidental gas leaks. |
| **Kit (IC Housing) + IC10 Chip** | 3 | 1x Filtration Spine auto-shutoff (7 units), 1x Hot/Cold N2 thermal control, and 1x Advanced Furnace recipe/manifold controller. |
| **Cable Coils (Heavy)** | ~2–3 stacks | Handles high power draw from the Advanced Furnace, 7 Filtration Units, and Medium Air Conditioner. |

---

## 6. Sub-BOM: Counterflow Heat Exchanger Sub-Assembly
*Components dedicated to the managed Counterflow HX loop shown in `HeatExchangerSubDiagram.md`.*

| Item / Kit | Qty | Diagram Tag(s) | Purpose |
| :--- | :--- | :--- | :--- |
| **Kit (Counterflow Heat Exchanger)** | 1 | `HX` | Transfers heat from `EXH_HOT` into `N2_RAW` / reheat loop without mixing gases. |
| **Kit (Tank)** *(Insulated)* | 1 | `EXH_HOT` | High-temperature exhaust buffer tank stabilizing flow from `F_PUMP` into the HX Hot Inlet. |
| **Pipe Analyzer** | 3 | `PA_EXH_IN`, `PA_N2_IN`, `PA_EXH_OUT` | Monitors exhaust inlet temp/pressure, N2 inlet temp/pressure, and cooled exhaust temp before `MIX_BUS`. |
| **Digital Valve** | 3 | `VALVE_N2_RAW`, `VALVE_REHEAT`, `VALVE_BUS` | Meters fresh `N2_RAW`, routes `N2_HOT` reheat loop when `< 2,160 K`, and acts as a `> 350 K` safety cutoff before `MIX_BUS`. |
| **Volume Pump** | 2 | `PUMP_N2_OUT`, `PUMP_EXH_OUT` | `PUMP_N2_OUT` drives heated N2 into `N2_HOT`; `PUMP_EXH_OUT` evacuates cooled exhaust toward `VALVE_BUS`. |
| **Insulated Pipes** | ~25–35 | All HX runs | Isolates high-temp exhaust (`EXH_HOT`), reheat loop, and `N2_HOT` output from ambient heat loss. |
| **Kit (IC Housing) + IC10 Chip** | 1 | *(HX Controller)* | Automates `VALVE_N2_RAW`, `VALVE_REHEAT`, `PUMP_N2_OUT`, `PUMP_EXH_OUT`, and `VALVE_BUS` cutoff logic. |
