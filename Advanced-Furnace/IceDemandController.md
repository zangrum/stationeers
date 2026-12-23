# Storage-Balanced Refrigerated Ice Dispenser & Crusher Controller (`Ice_Demand_Controller.ic10`)

* **Script File:** [Ice_Demand_Controller.ic10](./Ice_Demand_Controller.ic10)
* **Isolated Network:** Behind `XFMR_5` (`Transformer 5` — **Yellow** domain) — see [New-Advanced-Furnace-Wiring.md](./New-Advanced-Furnace-Wiring.md)

## Overview & Purpose
`Ice_Demand_Controller.ic10` manages both the **Refrigerated Vending Machine (`VEND_ICE`)** and the **Ice Crusher (`<u>ICE_CRUSHER</u>`)** on the isolated `XFMR_5` (**Yellow**) network:

* **Lowest-Fill-Ratio Priority:** Compares current fill percentages (`Pressure / 38,000 kPa`) across **Nitrogen (`N2_RAW`)**, **Oxygen (`T_O2`)**, and **Fuel (`max(T_CH4, T_H2)`)**, dispensing one stack of whichever gas is lowest via `RequestHash`.
* **Zero Vent Waste (`38 MPa` Soft Cap):** Halts requests at **`38,000 kPa` (`38 MPa`)**, leaving a `2,000 kPa` safety margin below your `40,000 kPa` storage `BPR_*` vents. Tracking `max(CH4, H2)` ensures Volatiles dispensing stops before *either* fuel tank hits `40 MPa`.
* **Ice Crusher Auto-Shutoff & Over-Pressure Throttle (`<u>ICE_CRUSHER</u>`):** Powers on `<u>ICE_CRUSHER</u>` whenever `MIX_BUS` is safe (`< 1,000 kPa` and `≥ 285 K`) **and** either demand is active (`< 98%` full) or the crusher has an imported stack (`ImportCount > 0`), shutting it down automatically once all storage targets are met to eliminate idle power draw.

---

## Pinout & Labeller Setup (`XFMR_5` — Yellow Domain)

| Pin / Label | Diagram Tag | Device Type | Role |
| :--- | :--- | :--- | :--- |
| **`d0`** | `VEND_ICE` | Refrigerated Vending Machine | Dispenses 1 stack of `ItemIceNitrogen`, `ItemIceOxite`, or `ItemIceVolatiles` into Ice Crusher chute. |
| **`d1`** | `PA_STORE_N2` | Pipe Analyzer | Reads `N2_RAW` storage pressure (`38,000 kPa` target cap). |
| **`d2`** | `PA_STORE_O2` | Pipe Analyzer | Reads `T_O2` storage pressure (`38,000 kPa` target cap). |
| **`d3`** | `PA_STORE_CH4` | Pipe Analyzer | Reads `T_CH4` storage pressure (`38,000 kPa` target cap). |
| **`d4`** | `PA_STORE_H2` | Pipe Analyzer | Reads `T_H2` storage pressure (`38,000 kPa` target cap). |
| **`d5`** | `PA_MIX_BUS_ICE` | Pipe Analyzer *(Duplicate #3)* | Dedicated analyzer on `MIX_BUS` gating ice drops (`< 500 kPa`, `≥ 288 K`) and crusher safety (`< 1,000 kPa`, `≥ 285 K`). |
| **Label `<u>ICE_CRUSHER</u>`** | `ICE_CRUSHER` | Ice Crusher *(2-Port: Yellow Power + White Data)* | Controlled via `sbn` for over-pressure/freeze protection and idle auto-shutoff. |

---

## IC10 Code (`Ice_Demand_Controller.ic10`)

```ic10
# Storage-Balanced Refrigerated Ice Dispenser & Ice Crusher Controller
# Isolated Network: XFMR_5 (Yellow Domain)
#
# Device Pins:
# d0: VEND_ICE       (Refrigerated Vending Machine feeding Ice Crusher chute)
# d1: PA_STORE_N2    (Pipe Analyzer on N2_RAW tank line)
# d2: PA_STORE_O2    (Pipe Analyzer on T_O2 tank line)
# d3: PA_STORE_CH4   (Pipe Analyzer on T_CH4 tank line)
# d4: PA_STORE_H2    (Pipe Analyzer on T_H2 tank line)
# d5: PA_MIX_BUS_ICE (Duplicate Pipe Analyzer #3 on MIX_BUS)
#
# Batch-Targeted Device (Use Labeller for exact name):
# Label "ICE_CRUSHER" on Ice Crusher (StructureIceCrusher)

alias vendIce   d0
alias paN2      d1
alias paO2      d2
alias paCH4     d3
alias paH2      d4
alias paBus     d5

# Batch-Targeted Ice Crusher
define HASH_CRUSHER   HASH("StructureIceCrusher")
define NAME_CRUSHER   HASH("ICE_CRUSHER")

# Ice Item Prefab Hashes
define HASH_ICE_N2    HASH("ItemIceNitrogen")
define HASH_ICE_O2    HASH("ItemIceOxite")
define HASH_ICE_VOL   HASH("ItemIceVolatiles")

# Storage Target Caps (kPa) - 2 MPa safety margin below 40 MPa BPR relief vents
define CAP_N2_KPA     38000.0
define CAP_O2_KPA     38000.0
define CAP_FUEL_KPA   38000.0

# MIX_BUS Dispense & Crusher Safety Thresholds
define MAX_BUS_DISP_KPA  500.0    # Wait until MIX_BUS < 500 kPa before next stack
define MIN_BUS_DISP_K    288.0    # Wait until MIX_BUS >= 15°C before next stack
define MAX_CRUSH_KPA     1000.0   # Hard pause Ice Crusher above 1,000 kPa
define MIN_CRUSH_K       285.0    # Hard pause Ice Crusher below 12°C
define MIN_FILL_STEP     0.98     # Stop dispensing & idle crusher once >= 98% full

# Registers
alias rFracN2     r0
alias rFracO2     r1
alias rFracFuel   r2
alias rMinFrac    r3
alias rReqHash    r4
alias rBusPress   r5
alias rBusTemp    r6
alias rNeedCrush  r7
alias rTmp        r8

main:
    yield
    sleep 2   # Give chutes & Ice Crusher time to ingest each dispensed stack

    # 1. Read MIX_BUS pressure and temperature
    l rBusPress paBus Pressure
    l rBusTemp  paBus Temperature

    # 2. Compute Fill Ratios (0.0 to 1.0+) for N2, O2, and Fuel (max of CH4 & H2)
    l rTmp paN2 Pressure
    div rFracN2 rTmp CAP_N2_KPA

    l rTmp paO2 Pressure
    div rFracO2 rTmp CAP_O2_KPA

    l rTmp paCH4 Pressure
    l r8   paH2  Pressure
    max rTmp rTmp r8              # Use HIGHER of CH4/H2 so neither tank overfills
    div rFracFuel rTmp CAP_FUEL_KPA

    # 3. Find the lowest fill ratio among N2, O2, and Fuel
    move rMinFrac rFracN2
    move rReqHash HASH_ICE_N2

    bge rFracO2 rMinFrac check_fuel
    move rMinFrac rFracO2
    move rReqHash HASH_ICE_O2

check_fuel:
    bge rFracFuel rMinFrac evaluate_crusher
    move rMinFrac rFracFuel
    move rReqHash HASH_ICE_VOL

evaluate_crusher:
    # Need crusher running if storage < 98% full OR crusher still has ice inside
    slt rNeedCrush rMinFrac MIN_FILL_STEP
    lb rTmp HASH_CRUSHER NAME_CRUSHER ImportCount Average
    sgt rTmp rTmp 0
    or rNeedCrush rNeedCrush rTmp

    # Enforce MIX_BUS safety limits (< 1,000 kPa and >= 285 K)
    slt rTmp rBusPress MAX_CRUSH_KPA
    and rNeedCrush rNeedCrush rTmp
    sge rTmp rBusTemp MIN_CRUSH_K
    and rNeedCrush rNeedCrush rTmp

    sbn HASH_CRUSHER NAME_CRUSHER On rNeedCrush

evaluate_dispense:
    # Verify Refrigerated Vending Machine is powered
    l rTmp vendIce On
    beqz rTmp main

    # Stop dispensing once all three core storage groups are >= 98% full
    bge rMinFrac MIN_FILL_STEP main

    # Only drop a new ice stack when MIX_BUS is warm & clear (< 500 kPa, >= 288 K)
    bgt rBusPress MAX_BUS_DISP_KPA main
    blt rBusTemp  MIN_BUS_DISP_K   main

    # Dispense 1 stack of the lowest-ratio ice into the Ice Crusher chute
    s vendIce RequestHash rReqHash
    j main
```
