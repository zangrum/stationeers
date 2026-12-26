# Thermal Conditioning & Bus Anti-Liquefaction Controller (`Cooler_BusHeater.ic10`)

* **Script File:** [Cooler_BusHeater.ic10](./Cooler_BusHeater.ic10)
* **Isolated Network:** Behind `XFMR_2` (`Transformer 2` — **Blue** domain) — see [New-Advanced-Furnace-Wiring.md](./New-Advanced-Furnace-Wiring.md)
* **Build Diagrams:** [Subsystem 3: Pure Gas Storage](./Subsystem3-PureGasStorage.md) & [Subsystem 4: Nitrogen Thermal Conditioning](./Subsystem4-ThermalConditioning.md)

## Overview & Purpose
This controller manages four independent thermal conditioning loops on the isolated `XFMR_2` (**Blue**) network using dedicated **Pipe Analyzers** on every controlled line (zero passive tank measurements):
1. **Closed-Loop Batch Chiller with `4,000 kPa` `N2_RAW` Reserve Buffer (`COOLER` + `PR_COOLER` + `PA_N2_RAW` + `<u>PUMP_N2_COLD</u>` + `<u>PA_N2_COLD</u>`):** Holds `PR_COOLER` closed until `PA_N2_RAW` (`d2`) reaches **`≥ 4,000 kPa` (`4.0 MPa`)** so your base Nitrogen store builds a solid buffer before chilling begins. Once `N2_RAW ≥ 4,000 kPa`, switches **`PR_COOLER` (`d5`, set to `4,000 kPa`)** `On` to admit a `3,500 kPa` batch of Nitrogen into `COOLER_LOOP`, then switches `PR_COOLER` `Off` (`On = 0`) while `COOLER` recirculates the trapped gas until `PA_COOL_LOOP` (`d0`) reaches **`≤ 291 K` (`18 °C`)**, and then transfers the chilled Nitrogen into `N2_COLD` via `<u>PUMP_N2_COLD</u>` until **`<u>PA_N2_COLD</u>`** reads `≥ 38,000 kPa` (`38 MPa`).
2. **`MIX_BUS` Anti-Liquefaction Heater (`HEATER_BUS` + `PA_MIX_BUS`):** Warms `MIX_BUS` whenever gas is present (`> 5 kPa`) and `PA_MIX_BUS` (`d3`) dips below `293 K` (`20 °C`), shutting off at `295 K` (`22 °C`).
3. **Dedicated `N2O` Storage Line Heater (`<u>HTR_N2O</u>` + `<u>PA_HTR_N2O</u>`):** Measures the `[Green]` `N2O` storage header directly via **`<u>PA_HTR_N2O</u>`** (`lbn`)—turning `<u>HTR_N2O</u>` `On` when `N2O` pressure is `> 5 kPa` and temperature dips below **`295 K` (`22 °C`)**, and shutting off at **`298 K` (`25 °C`)**.
4. **Dedicated `CO2` Storage Line Heater (`<u>HTR_CO2</u>` + `<u>PA_HTR_CO2</u>`):** Measures the `[Grey]` `CO2` storage header directly via **`<u>PA_HTR_CO2</u>`** (`lbn`)—turning `<u>HTR_CO2</u>` `On` when `CO2` pressure is `> 5 kPa` and temperature dips below **`295 K` (`22 °C`)**, and shutting off at **`298 K` (`25 °C`)**.

---

## Pinout & Labeller Setup (`XFMR_2` — Blue Domain)

| Pin / Label | Diagram Tag | Device Type | Role |
| :--- | :--- | :--- | :--- |
| **`d0`** | `PA_COOL_LOOP` | Pipe Analyzer | Monitors closed `COOLER` recirculation loop temperature (`≤ 291 K`) and batch pressure (`3,500 kPa`). |
| **`d1`** | `COOLER` | Medium Air Conditioner (`Kit (Atmospherics)`) | Recirculates and chills `COOLER_LOOP` until `≤ 291 K` (`18 °C`). |
| **`d2`** | `PA_N2_RAW` | Pipe Analyzer | Enforces **`≥ 4,000 kPa` (`4.0 MPa`)** `N2_RAW` reserve buffer before opening `PR_COOLER` to fill `COOLER_LOOP`. |
| **`d3`** | `PA_MIX_BUS` | Pipe Analyzer | Dedicated Analyzer #1 monitoring `MIX_BUS` temperature and pressure. |
| **`d4`** | `HEATER_BUS` | Pipe Heater | Warms `MIX_BUS` (`293–295 K`) when gas is present (`> 5 kPa`). |
| **`d5`** | `PR_COOLER` | Pressure Regulator (`4,000 kPa`) | Switches `On = 1` to charge `COOLER_LOOP` up to `3,500 kPa`, then `On = 0` to isolate the batch during chilling and transfer. |
| **Label `<u>PUMP_N2_COLD</u>`** | `PUMP_N2_COLD` | Turbo Volume Pump (`100 L`) | Transfers verified `≤ 291 K` (`18 °C`) Nitrogen from `COOLER_LOOP` into `N2_COLD` tank (controlled via `sbn`). |
| **Label `<u>PA_N2_COLD</u>`** | `PA_N2_COLD` | Pipe Analyzer *(on `N2_COLD` tank line)* | Read via `lbn` so chilling stops once `N2_COLD` tank line reaches `38,000 kPa` (`38 MPa`). |
| **Label `<u>PA_HTR_N2O</u>`** | `PA_HTR_N2O` | Pipe Analyzer *(on `[Green]` `N2O` storage pipe)* | Read via `lbn` to measure `N2O` storage line temperature (`295–298 K`) and pressure (`> 5 kPa`). |
| **Label `<u>HTR_N2O</u>`** | `HTR_N2O` | Pipe Heater *(Batch `sbn`)* | Warms `[Green]` `N2O` storage line independently when `< 295 K` (`22 °C`). |
| **Label `<u>PA_HTR_CO2</u>`** | `PA_HTR_CO2` | Pipe Analyzer *(on `[Grey]` `CO2` storage pipe)* | Read via `lbn` to measure `CO2` storage line temperature (`295–298 K`) and pressure (`> 5 kPa`). |
| **Label `<u>HTR_CO2</u>`** | `HTR_CO2` | Pipe Heater *(Batch `sbn`)* | Warms `[Grey]` `CO2` storage line independently when `< 295 K` (`22 °C`). |

---

## IC10 Code (`Cooler_BusHeater.ic10`)

```ic10
# Docs: Cooler_BusHeater.md | Network: XFMR_2 (Blue)
alias paLoop d0
alias cooler d1
alias paRaw d2
alias paBus d3
alias heaterBus d4
alias prCooler d5

define HASH_HEATER HASH("StructurePipeHeater")
define NAME_HTR_N2O HASH("HTR_N2O")
define NAME_HTR_CO2 HASH("HTR_CO2")
define HASH_PUMP_TURBO HASH("StructureTurboVolumePump")
define NAME_PUMP_COLD HASH("PUMP_N2_COLD")
define HASH_PA HASH("StructurePipeAnalysizer")
define NAME_PA_COLD HASH("PA_N2_COLD")
define NAME_PA_N2O HASH("PA_HTR_N2O")
define NAME_PA_CO2 HASH("PA_HTR_CO2")

define TARGET_COLD_K 291.0
define MAX_TANK_KPA 38000.0
define LOOP_CHARGE_KPA 3500.0
define LOOP_EMPTY_KPA 50.0
define MIN_RAW_KPA 4000.0
define BUS_HEAT_ON_K 293.0
define BUS_HEAT_OFF_K 295.0
define MIN_GAS_KPA 5.0
define STORE_HEAT_ON_K 295.0
define STORE_HEAT_OFF_K 298.0

alias rLoopTemp r0
alias rLoopPress r1
alias rTankPress r2
alias rLineTemp r3
alias rLinePress r4
alias rState r5
alias rBusHeat r6
alias rN2OHeat r7
alias rCO2Heat r8
alias rTmp r9

move rState 0
move rBusHeat 0
move rN2OHeat 0
move rCO2Heat 0

main:
yield
l rLoopTemp paLoop Temperature
l rLoopPress paLoop Pressure
lbn rTankPress HASH_PA NAME_PA_COLD Pressure Average

beq rState 1 state_chill
beq rState 2 state_transfer

state_fill:
s cooler On 0
sbn HASH_PUMP_TURBO NAME_PUMP_COLD On 0
bge rTankPress MAX_TANK_KPA fill_close
bdns paRaw fill_check_loop
l rTmp paRaw Pressure
blt rTmp MIN_RAW_KPA fill_close

fill_check_loop:
bge rLoopPress LOOP_CHARGE_KPA start_chill
s prCooler On 1
j bus_heater

fill_close:
s prCooler On 0
j bus_heater

start_chill:
s prCooler On 0
move rState 1
j bus_heater

state_chill:
s prCooler On 0
sbn HASH_PUMP_TURBO NAME_PUMP_COLD On 0
ble rLoopTemp TARGET_COLD_K start_transfer
s cooler On 1
j bus_heater

start_transfer:
s cooler On 0
move rState 2
j bus_heater

state_transfer:
s prCooler On 0
s cooler On 0
ble rLoopPress LOOP_EMPTY_KPA finish_transfer
bge rTankPress MAX_TANK_KPA finish_transfer
sbn HASH_PUMP_TURBO NAME_PUMP_COLD On 1
j bus_heater

finish_transfer:
sbn HASH_PUMP_TURBO NAME_PUMP_COLD On 0
move rState 0

bus_heater:
l rLineTemp paBus Temperature
l rLinePress paBus Pressure
slt rTmp rLineTemp BUS_HEAT_ON_K
or rBusHeat rBusHeat rTmp
sge rTmp rLineTemp BUS_HEAT_OFF_K
beqz rTmp check_bus_press
move rBusHeat 0
check_bus_press:
sgt rTmp rLinePress MIN_GAS_KPA
and rBusHeat rBusHeat rTmp
s heaterBus On rBusHeat

lbn rLineTemp HASH_PA NAME_PA_N2O Temperature Average
lbn rLinePress HASH_PA NAME_PA_N2O Pressure Average
slt rTmp rLineTemp STORE_HEAT_ON_K
or rN2OHeat rN2OHeat rTmp
sge rTmp rLineTemp STORE_HEAT_OFF_K
beqz rTmp check_n2o_press
move rN2OHeat 0
check_n2o_press:
sgt rTmp rLinePress MIN_GAS_KPA
and rN2OHeat rN2OHeat rTmp
sbn HASH_HEATER NAME_HTR_N2O On rN2OHeat

lbn rLineTemp HASH_PA NAME_PA_CO2 Temperature Average
lbn rLinePress HASH_PA NAME_PA_CO2 Pressure Average
slt rTmp rLineTemp STORE_HEAT_ON_K
or rCO2Heat rCO2Heat rTmp
sge rTmp rLineTemp STORE_HEAT_OFF_K
beqz rTmp check_co2_press
move rCO2Heat 0
check_co2_press:
sgt rTmp rLinePress MIN_GAS_KPA
and rCO2Heat rCO2Heat rTmp
sbn HASH_HEATER NAME_HTR_CO2 On rCO2Heat
j main
```
