# Storage-Balanced Ice Demand, Crusher & Base Waste Controller (`Ice_Demand_Controller.ic10`)

* **Script File:** [Ice_Demand_Controller.ic10](./Ice_Demand_Controller.ic10)
* **Isolated Network:** Behind `XFMR_5` (`Transformer 5` — **Yellow** domain + **White** Data-Only port for `<u>ICE_CRUSHER</u>`) — see [New-Advanced-Furnace-Wiring.md](./New-Advanced-Furnace-Wiring.md)
* **Build Diagram:** [Subsystem 2: Main Gas Filtration Spine & Automated Ice Feed](./Subsystem2-FiltrationSpine.md)

## Overview & Purpose
This controller manages your **Refrigerated Vending Machine (`VEND_ICE`)**, **Ice Crusher (`<u>ICE_CRUSHER</u>`)**, and **Base Atmospherics Waste Transfer (`<u>PA_BASE_WASTE</u>` + `<u>PUMP_BASE_WASTE</u>`)** on the isolated `XFMR_5` (**Yellow**) network:
1. **Base Atmospherics Waste Recovery (`<u>PA_BASE_WASTE</u>` + `<u>PUMP_BASE_WASTE</u>`):** Transfers `Pol` + `N2O` (and any base `N2` carryover) from your base's single filtration waste pipe into `MIX_BUS` via a regular `10 L` Volume Pump (`<u>PUMP_BASE_WASTE</u>`), running **only** when upstream pressure (`<u>PA_BASE_WASTE</u>`) is `> 10 kPa`, `PA_MIX_BUS_ICE < 800 kPa`, and `PA_MIX_BUS_ICE ≥ 285 K`.
2. **Storage-Balanced Ice Selection (`VEND_ICE`):** Reads `PA_STORE_N2` (`d1`), `PA_STORE_O2` (`d2`), `PA_STORE_CH4` (`d3`), and `PA_STORE_H2` (`d4`)—dispensing whichever ice stack (**Nitrogen**, **Oxite**, or **Volatiles**) corresponds to the lowest-pressure storage tank, and halting automatically at **`37,240 kPa` (`98%` of `38 MPa`)**.
3. **`MIX_BUS` Condensation & Overpressure Interlock (`<u>ICE_CRUSHER</u>`):** Pauses `<u>ICE_CRUSHER</u>` whenever `PA_MIX_BUS_ICE` exceeds `1,000 kPa` or dips below `285 K` (`12 °C`), and shuts `<u>ICE_CRUSHER</u>` completely `Off` once all tanks reach `≥ 98%` and import slot `0` (`lbns ... 0 Occupied`) is empty.

---

## Pinout & Labeller Setup (`XFMR_5` — Yellow Domain)

| Pin / Label | Diagram Tag | Device Type | Role |
| :--- | :--- | :--- | :--- |
| **`d0`** | `VEND_ICE` | Refrigerated Vending Machine | Keeps ice stacks frozen and dispenses requested ice via `RequestHash`. |
| **`d1`** | `PA_STORE_N2` | Pipe Analyzer | Reads `N2_RAW` storage line pressure (`0–38 MPa`). |
| **`d2`** | `PA_STORE_O2` | Pipe Analyzer | Reads `T_O2` storage line pressure (`0–38 MPa`). |
| **`d3`** | `PA_STORE_CH4` | Pipe Analyzer | Reads `T_CH4` storage line pressure (`0–38 MPa`). |
| **`d4`** | `PA_STORE_H2` | Pipe Analyzer | Reads `T_H2` storage line pressure (`0–38 MPa`). |
| **`d5`** | `PA_MIX_BUS_ICE` | Pipe Analyzer *(Duplicate #3)* | Monitors `MIX_BUS` pressure (`< 500 kPa` dispense / `< 800 kPa` waste pump / `< 1,000 kPa` crusher) and temperature (`≥ 285 K`). |
| **Label `<u>ICE_CRUSHER</u>`** | `ICE_CRUSHER` | Ice Crusher *(2-Port)* | Melts dispensed ice into `MIX_BUS` (`Yellow` Power + `White` Data-Only port; slot `0` read via `lbns ... 0 Occupied`, controlled via `sbn`). |
| **Label `<u>PA_BASE_WASTE</u>`** | `PA_BASE_WASTE` | Pipe Analyzer *(Upstream of waste pump)* | Verifies base atmospherics waste pipe has `> 10 kPa` before running `<u>PUMP_BASE_WASTE</u>` (read via `lbn`). |
| **Label `<u>PUMP_BASE_WASTE</u>`** | `PUMP_BASE_WASTE` | Volume Pump *(Regular `10 L`)* | Transfers `Pol` + `N2O` from base atmospherics waste line into `MIX_BUS` when bus pressure `< 800 kPa` and temp `≥ 285 K` (controlled via `sbn`). |

---

## IC10 Code (`Ice_Demand_Controller.ic10`)

```ic10
# Docs: IceDemandController.md | Network: XFMR_5 (Yellow + White Data)
alias vendIce d0
alias paStoreN2 d1
alias paStoreO2 d2
alias paStoreCH4 d3
alias paStoreH2 d4
alias paBus d5

define HASH_CRUSHER HASH("StructureIceCrusher")
define NAME_CRUSHER HASH("ICE_CRUSHER")
define HASH_PA HASH("StructurePipeAnalysizer")
define NAME_PA_WASTE HASH("PA_BASE_WASTE")
define HASH_PUMP_REG HASH("StructureVolumePump")
define NAME_PUMP_WASTE HASH("PUMP_BASE_WASTE")

define HASH_ICE_N2 HASH("ItemIceNitrogen")
define HASH_ICE_OXITE HASH("ItemIceOxite")
define HASH_ICE_VOL HASH("ItemIceVolatiles")

define MAX_STORE_KPA 37240.0
define VEND_MAX_BUS_KPA 500.0
define VEND_MIN_BUS_K 288.0
define CRUSH_MAX_KPA 1000.0
define CRUSH_MIN_K 285.0
define WASTE_MAX_KPA 800.0
define WASTE_MIN_SRC 10.0
define VEND_COOLDOWN 12

alias rPressN2 r0
alias rPressO2 r1
alias rPressCH4 r2
alias rPressH2 r3
alias rPressVol r4
alias rBusPress r5
alias rBusTemp r6
alias rMinPress r7
alias rTargetIce r8
alias rTimer r9
alias rHasIce r10
alias rCrushOn r11
alias rWasteOn r12
alias rTmp r13

move rTimer 0

main:
yield
sub rTimer rTimer 1
max rTimer rTimer 0

l rPressN2 paStoreN2 Pressure
l rPressO2 paStoreO2 Pressure
l rPressCH4 paStoreCH4 Pressure
l rPressH2 paStoreH2 Pressure
l rBusPress paBus Pressure
l rBusTemp paBus Temperature

lbn rTmp HASH_PA NAME_PA_WASTE Pressure Average
sgt rWasteOn rTmp WASTE_MIN_SRC
slt rTmp rBusPress WASTE_MAX_KPA
and rWasteOn rWasteOn rTmp
sge rTmp rBusTemp CRUSH_MIN_K
and rWasteOn rWasteOn rTmp
sbn HASH_PUMP_REG NAME_PUMP_WASTE On rWasteOn

min rPressVol rPressCH4 rPressH2
move rMinPress rPressN2
move rTargetIce HASH_ICE_N2

bge rPressO2 rMinPress check_vol
move rMinPress rPressO2
move rTargetIce HASH_ICE_OXITE

check_vol:
bge rPressVol rMinPress check_dispense
move rMinPress rPressVol
move rTargetIce HASH_ICE_VOL

check_dispense:
bgtz rTimer check_crusher
bge rMinPress MAX_STORE_KPA check_crusher
bge rBusPress VEND_MAX_BUS_KPA check_crusher
blt rBusTemp VEND_MIN_BUS_K check_crusher
s vendIce RequestHash rTargetIce
move rTimer VEND_COOLDOWN

check_crusher:
lbns rHasIce HASH_CRUSHER NAME_CRUSHER 0 Occupied Maximum
slt rTmp rMinPress MAX_STORE_KPA
or rCrushOn rHasIce rTmp
slt rTmp rBusPress CRUSH_MAX_KPA
and rCrushOn rCrushOn rTmp
sge rTmp rBusTemp CRUSH_MIN_K
and rCrushOn rCrushOn rTmp
sbn HASH_CRUSHER NAME_CRUSHER On rCrushOn
j main
```
