# Thermal Conditioning & Bus Anti-Liquefaction Controller (`Cooler_BusHeater.ic10`)

* **Script File:** [Cooler_BusHeater.ic10](./Cooler_BusHeater.ic10)
* **Isolated Network:** Behind `XFMR_2` (`Transformer 2` — **Blue** domain) — see [New-Advanced-Furnace-Wiring.md](./New-Advanced-Furnace-Wiring.md)

## Overview & Purpose
This controller manages three thermal conditioning loops on the isolated `XFMR_2` (**Blue**) network (with Ice Crusher control moved cleanly to `XFMR_5` / [IceDemandController.md](./IceDemandController.md)):
1. **`N2_COLD` Chiller (`COOLER`):** Chills regulated Nitrogen into `N2_COLD` (`289–293 K` / `16–20 °C`) with hysteresis, halting automatically if `N2_COLD` reaches `40,000 kPa` (`40 MPa`) or `N2_RAW` drops below `200 kPa`.
2. **`MIX_BUS` Anti-Liquefaction Heater (`HEATER_BUS`):** Warms `MIX_BUS` whenever gas is present (`> 5 kPa`) and temperature dips below `293 K` (`20 °C`), shutting off at `295 K` (`22 °C`) to prevent crushed-ice gas from condensing.
3. **Storage Heaters (`<u>HTR_N2O</u>` & `<u>HTR_CO2</u>`):** Keeps the `N2O` and `CO2` storage lines warm (`≥ 295 K`) via `sbn` whenever bus temperature is below `295 K`.

---

## Pinout & Labeller Setup (`XFMR_2` — Blue Domain)

| Pin / Label | Diagram Tag | Device Type | Role |
| :--- | :--- | :--- | :--- |
| **`d0`** | `PA_N2_COLD` | Pipe Analyzer | Reads `N2_COLD` tank line temperature and pressure (`≤ 40 MPa` cap). |
| **`d1`** | `COOLER` | Medium Air Conditioner | Chills regulated `N2_RAW` feed into `N2_COLD` (`16–20 °C`). |
| **`d2`** | `PA_N2_RAW` | Pipe Analyzer | Verifies `N2_RAW` buffer has `≥ 200 kPa` supply pressure before running `COOLER` *(skips if unwired)*. |
| **`d3`** | `PA_MIX_BUS` | Pipe Analyzer | Dedicated Analyzer #1 monitoring `MIX_BUS` temperature and pressure. |
| **`d4`** | `HEATER_BUS` | Pipe Heater | Warms `MIX_BUS` (`293–295 K`) when gas is present (`> 5 kPa`). |
| **`d5`** | *(Spare / Unwired)* | — | Left spare so `XFMR_2` never bridges to the Ice Crusher on `XFMR_5`. |
| **Label `<u>HTR_N2O</u>`** | `HTR_N2O` | Pipe Heater *(Batch `sbn`)* | Warms `N2O` storage line whenever bus gas is `< 295 K` (`22 °C`). |
| **Label `<u>HTR_CO2</u>`** | `HTR_CO2` | Pipe Heater *(Batch `sbn`)* | Warms `CO2` storage line whenever bus gas is `< 295 K` (`22 °C`). |

---

## IC10 Code (`Cooler_BusHeater.ic10`)

```ic10
# Cold Nitrogen (N2_COLD), MIX_BUS Anti-Liquefaction & Storage Line Heater Controller
# Isolated Network: XFMR_2 (Blue Domain)
#
# Device Pins:
# d0: PA_N2_COLD   (Pipe Analyzer on N2_COLD tank line)
# d1: COOLER       (Medium Air Conditioner chilling N2_COLD)
# d2: PA_N2_RAW    (Pipe Analyzer on N2_RAW buffer line - skips if unwired)
# d3: PA_MIX_BUS   (Pipe Analyzer #1 on main MIX_BUS manifold)
# d4: HEATER_BUS   (Pipe Heater mounted directly on MIX_BUS)
# d5: (Spare)

alias paCold      d0
alias cooler      d1
alias paRaw       d2
alias paBus       d3
alias heaterBus   d4

define HASH_HEATER    HASH("StructurePipeHeater")
define NAME_HTR_N2O   HASH("HTR_N2O")
define NAME_HTR_CO2   HASH("HTR_CO2")

# N2_COLD Thresholds (16°C - 20°C)
define COLD_OFF_K      289.0
define COLD_ON_K       293.0
define MAX_COLD_KPA    40000.0
define MIN_RAW_KPA     200.0

# MIX_BUS Anti-Liquefaction Thresholds (20°C - 22°C)
define BUS_HEAT_ON_K   293.0
define BUS_HEAT_OFF_K  295.0
define MIN_BUS_KPA     5.0

alias rColdTemp   r0
alias rColdPress  r1
alias rRawPress   r2
alias rBusTemp    r3
alias rBusPress   r4
alias rCoolState  r5
alias rHeatState  r6
alias rTmp        r7

move rCoolState 0
move rHeatState 0

main:
    yield

    # --- 1. N2_COLD Chiller Control ---
    l rColdTemp  paCold Temperature
    l rColdPress paCold Pressure

    sgt rTmp rColdTemp COLD_ON_K
    or  rCoolState rCoolState rTmp
    sle rTmp rColdTemp COLD_OFF_K
    beqz rTmp check_cold_limits
    move rCoolState 0

check_cold_limits:
    slt rTmp rColdPress MAX_COLD_KPA
    and rCoolState rCoolState rTmp

    bdns paRaw apply_cooler
    l rRawPress paRaw Pressure
    sge rTmp rRawPress MIN_RAW_KPA
    and rCoolState rCoolState rTmp

apply_cooler:
    s cooler On rCoolState

    # --- 2. MIX_BUS & Storage Line Anti-Liquefaction Heaters (293 K - 295 K) ---
    l rBusTemp  paBus Temperature
    l rBusPress paBus Pressure

    slt rTmp rBusTemp BUS_HEAT_ON_K
    or  rHeatState rHeatState rTmp
    sge rTmp rBusTemp BUS_HEAT_OFF_K
    beqz rTmp check_bus_press
    move rHeatState 0

check_bus_press:
    sgt rTmp rBusPress MIN_BUS_KPA
    and rHeatState rHeatState rTmp
    s heaterBus On rHeatState

    # Warm N2O & CO2 storage lines when bus < 295 K
    sbn HASH_HEATER NAME_HTR_N2O On rHeatState
    sbn HASH_HEATER NAME_HTR_CO2 On rHeatState

    j main
```
