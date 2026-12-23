# Storage-Balanced Refrigerated Ice Dispenser (`Ice_Demand_Controller.ic10`)

* **Script File:** [Ice_Demand_Controller.ic10](./Ice_Demand_Controller.ic10)
* **Isolated Network:** Behind `XFMR_5` (`Transformer 5` — **Yellow** domain) — see [New-Advanced-Furnace-Wiring.md](./New-Advanced-Furnace-Wiring.md)

## Overview & Purpose
`Ice_Demand_Controller.ic10` automates ice feeding from a **Refrigerated Vending Machine (`VEND_ICE`)** into the **Ice Crusher** chute so your furnace gets operational as fast as possible without over-pressurizing `MIX_BUS` or venting pure gas through your `40 MPa` storage `BPR_*` relief valves.

* **Lowest-Fill-Ratio Priority:** Compares current fill percentages (`Pressure / 38,000 kPa`) across **Nitrogen (`N2_RAW`)**, **Oxygen (`T_O2`)**, and **Fuel (`max(T_CH4, T_H2)`)**, dispensing one stack of whichever gas is lowest via `RequestHash`.
* **Zero Vent Waste (`38 MPa` Soft Cap):** Halts requests at **`38,000 kPa` (`38 MPa`)**, leaving a `2,000 kPa` safety margin below your `40,000 kPa` storage `BPR_*` vents. Tracking `max(CH4, H2)` ensures Volatiles dispensing stops before *either* fuel tank hits `40 MPa`.
* **`MIX_BUS` Ingestion Gate (`< 500 kPa` & `≥ 288 K`):** Waits until `PA_MIX_BUS_ICE` confirms bus pressure is below `500 kPa` and temperature is at least `288 K` (`15 °C`) before ejecting the next stack into the crusher chute.

---

## Pinout Setup (`XFMR_5` — Yellow Domain)
No Labeller names are required for `Ice_Demand_Controller.ic10`—all 6 connections use direct screw pins (`d0`–`d5`) on the `XFMR_5` **Yellow** network:

| Pin | Diagram Tag | Device Type | Role |
| :--- | :--- | :--- | :--- |
| **`d0`** | `VEND_ICE` | Refrigerated Vending Machine | Dispenses 1 stack of `ItemIceNitrogen`, `ItemIceOxite`, or `ItemIceVolatiles` into Ice Crusher chute. |
| **`d1`** | `PA_STORE_N2` | Pipe Analyzer | Reads `N2_RAW` storage pressure (`38,000 kPa` target cap). |
| **`d2`** | `PA_STORE_O2` | Pipe Analyzer | Reads `T_O2` storage pressure (`38,000 kPa` target cap). |
| **`d3`** | `PA_STORE_CH4` | Pipe Analyzer | Reads `T_CH4` storage pressure (`38,000 kPa` target cap). |
| **`d4`** | `PA_STORE_H2` | Pipe Analyzer | Reads `T_H2` storage pressure (`38,000 kPa` target cap). |
| **`d5`** | `PA_MIX_BUS_ICE` | Pipe Analyzer *(Duplicate #3)* | Dedicated analyzer on `MIX_BUS` gating new ice drops (`< 500 kPa`, `≥ 288 K`). |

---

## IC10 Code (`Ice_Demand_Controller.ic10`)

```ic10
# Storage-Balanced Refrigerated Ice Dispenser Controller
# Isolated Network: XFMR_5 (Yellow Domain)
#
# Device Pins:
# d0: VEND_ICE       (Refrigerated Vending Machine feeding Ice Crusher chute)
# d1: PA_STORE_N2    (Pipe Analyzer on N2_RAW tank line)
# d2: PA_STORE_O2    (Pipe Analyzer on T_O2 tank line)
# d3: PA_STORE_CH4   (Pipe Analyzer on T_CH4 tank line)
# d4: PA_STORE_H2    (Pipe Analyzer on T_H2 tank line)
# d5: PA_MIX_BUS_ICE (Duplicate Pipe Analyzer #3 on MIX_BUS)

alias vendIce   d0
alias paN2      d1
alias paO2      d2
alias paCH4     d3
alias paH2      d4
alias paBus     d5

# Ice Item Prefab Hashes
define HASH_ICE_N2   HASH("ItemIceNitrogen")
define HASH_ICE_O2   HASH("ItemIceOxite")
define HASH_ICE_VOL  HASH("ItemIceVolatiles")

# Storage Target Caps (kPa) - 2 MPa safety margin below 40 MPa BPR relief vents
define CAP_N2_KPA    38000.0
define CAP_O2_KPA    38000.0
define CAP_FUEL_KPA  38000.0

# MIX_BUS Dispense Gate (Only drop a new ice stack when bus is warm & clear)
define MAX_BUS_DISP_KPA  500.0    # Wait until MIX_BUS < 500 kPa before next stack
define MIN_BUS_DISP_K    288.0    # Wait until MIX_BUS >= 15°C before next stack
define MIN_FILL_STEP     0.98     # Stop dispensing once lowest tank >= 98% of cap

# Registers
alias rFracN2    r0
alias rFracO2    r1
alias rFracFuel  r2
alias rMinFrac   r3
alias rReqHash   r4
alias rTmp1      r5
alias rTmp2      r6

main:
    yield
    sleep 2   # Give chutes & Ice Crusher time to ingest each dispensed stack

    # 1. Verify Refrigerated Vending Machine is powered
    l rTmp1 vendIce On
    beqz rTmp1 main

    # 2. Check MIX_BUS readiness (< 500 kPa and >= 288 K)
    l rTmp1 paBus Pressure
    bgt rTmp1 MAX_BUS_DISP_KPA main
    l rTmp1 paBus Temperature
    blt rTmp1 MIN_BUS_DISP_K main

    # 3. Compute Fill Ratios (0.0 to 1.0+) for N2, O2, and Fuel (max of CH4 & H2)
    l rTmp1 paN2 Pressure
    div rFracN2 rTmp1 CAP_N2_KPA

    l rTmp1 paO2 Pressure
    div rFracO2 rTmp1 CAP_O2_KPA

    l rTmp1 paCH4 Pressure
    l rTmp2 paH2  Pressure
    max rTmp1 rTmp1 rTmp2         # Use HIGHER of CH4/H2 so neither tank overfills
    div rFracFuel rTmp1 CAP_FUEL_KPA

    # 4. Find the lowest fill ratio among N2, O2, and Fuel
    move rMinFrac rFracN2
    move rReqHash HASH_ICE_N2

    bge rFracO2 rMinFrac check_fuel
    move rMinFrac rFracO2
    move rReqHash HASH_ICE_O2

check_fuel:
    bge rFracFuel rMinFrac evaluate_dispense
    move rMinFrac rFracFuel
    move rReqHash HASH_ICE_VOL

evaluate_dispense:
    # Do not dispense if all three core storage groups are >= 98% full
    bge rMinFrac MIN_FILL_STEP main

    # Dispense 1 stack of the lowest-ratio ice into the Ice Crusher chute
    s vendIce RequestHash rReqHash
    j main
```
