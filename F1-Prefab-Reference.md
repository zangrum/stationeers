# Stationeers `F1`-Verified Prefab & Mode Reference

Values in this file were verified directly in-game using **`F1` (Stationpedia)**. Check here before asking the user to look up a prefab name or hash again.

## Structures & Devices
| Common Name | Prefab Name | Prefab Hash | Notes |
| :--- | :--- | :---: | :--- |
| **Pipe Analyzer** | `StructurePipeAnalysizer` | `435685051` | Note the in-game spelling (`Analysizer`). |
| **Pressure Regulator** | `StructurePressureRegulator` | `209854039` | Standard downstream pressure regulator (`PR_*`). |
| **Back-Pressure Regulator** | `StructureBackPressureRegulator` | `-1149857558` | Upstream pressure regulator (`BPR_*`). |
| **Turbo Volume Pump** | `StructureTurboVolumePump` | `1310794736` | High-flow `0–100 L/tick` pump (`VP_*`, `F_PUMP`, `PUMP_N2_OUT`, `PUMP_EXH_OUT`, `PUMP_RET`, `PUMP_N2_COLD`). |
| **Digital Valve** | `StructureDigitalValve` | `-1280984102` | Used for `VALVE_N2_TO_HOT`, `VALVE_N2_TO_RAW`, and manifold valves. |
| **Logic Button** | `StructureLogicButton` | `491845673` | Used for `BTN_CONFIRM` (replaced `StructureEmergencyButton` after rebuild). |
| **Important Button** | `StructureEmergencyButton` | `1668452680` | Heavy emergency button variant *(not currently used; `BTN_CONFIRM` now uses standard `StructureLogicButton`)*. |
| **Refrigerated Vending Machine** | `StructureRefrigeratedVendingMachine` | `-1577831321` | Used for `VEND_ICE`. |
| **Medium LED Display (Side / Mid / Back)** | `StructureConsoleLED1x2Side`, `StructureConsoleLED1x2`, `StructureConsoleLED1x2Back` | — | Target all 3 variants via `sbn` so any mounting orientation works. |
| **In-Line Tank Gas 1x3 (Insulated)** | `StructureInsulatedInLineTankGas1x3` | `-2106658858` | `360 L` passive insulated gas volume buffer (optional inside `COOLER_LOOP`). |
| **Passive Liquid Drain** | `StructurePassiveLiquidDrain` | — | Passive unwired liquid outlet (replaces `Condensation Valve` + liquid drain). Built from **`Kit (Liquid Drain)`** (`ItemLiquidDrain`, `5 Iron + 2 Copper`). |

## Items (Ices & Filters)
| Common Name | Prefab Name | Prefab Hash | Notes |
| :--- | :--- | :---: | :--- |
| **Nitrice** | `ItemNitrice` | `-1499471529` | Ice feed for `N2` / `N2O`. |
| **Oxite** | `ItemOxite` | `-1805394113` | Ice feed for `O2` / `N2`. |
| **Volatiles** | `ItemVolatiles` | `1253102035` | Ice feed for `H2` / `CH4`. |
| **Medium Nitrogen Filter** | `ItemGasFilterNitrogenM` | `-632657357` | Pattern: Medium = `ItemGasFilter<Gas>M`, Heavy/Large = `ItemGasFilter<Gas>L`. |

## Medium LED Display `Mode` Reference
| `Mode` | Display Format |
| :---: | :--- |
| **`0`** | Numeric (unitless — e.g. `K`, `kPa`, `Reagents`) |
| **`2`** | `kPa` |
| **`3`** | `K` (Kelvin) |
| **`4`** | `°C` |
| **`10`** | Packed ASCII string hash (`STR("...")`, max `6` chars) |
| **`13`** | `mol` (`TotalMoles`) |
| **`14`** | `Pa` (`Pressure` — expects **`Pa`**; multiply IC10 `l ... Pressure` [`kPa`] by **`1000`**!) |

## Also Confirmed
* **Alloy Recipe Windows:** Full `F1`-verified temperature and pressure windows live in [AlloyRecipes.md](./Advanced-Furnace/AlloyRecipes.md).
* **Adding New Entries:** Append any new `F1`-verified prefab hash/name here immediately after confirmation in-game.
