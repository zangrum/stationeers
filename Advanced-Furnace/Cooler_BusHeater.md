# Thermal Conditioning & Bus Anti-Liquefaction Controller (`Cooler_BusHeater.ic10`)

* **Script File:** [Cooler_BusHeater.ic10](./Cooler_BusHeater.ic10)
* **Isolated Network:** Behind `XFMR_2` (`Transformer 2` — **Blue** domain) — see [New-Advanced-Furnace-Wiring.md](./New-Advanced-Furnace-Wiring.md)

## Overview & Purpose
This controller manages three thermal conditioning loops on the isolated `XFMR_2` (**Blue**) network (with Ice Crusher control isolated on `XFMR_5` / [IceDemandController.md](./IceDemandController.md)):
1. **Closed-Loop Batch Chiller (`COOLER` + `PR_COOLER` + `<u>PUMP_N2_COLD</u>` + `<u>PA_N2_COLD</u>`):** Because a Stationeers Air Conditioner lowers gas temperature incrementally per pass rather than in a single pass, `Cooler_BusHeater.ic10` switches **`PR_COOLER` (`d5`, set to `4,000 kPa`)** `On` to admit a `3,500 kPa` batch of Nitrogen into `COOLER_LOOP`, then switches `PR_COOLER` `Off` (`On = 0`, acting as a shutoff/check valve) while `COOLER` recirculates the trapped gas until `PA_COOL_LOOP` (`d0`) reaches **`≤ 291 K` (`18 °C`)**, and only then transfers the verified cold Nitrogen into `N2_COLD` via `<u>PUMP_N2_COLD</u>` until **`<u>PA_N2_COLD</u>`** reads `≥ 38,000 kPa` (`38 MPa`).
2. **`MIX_BUS` Anti-Liquefaction Heater (`HEATER_BUS`):** Warms `MIX_BUS` whenever gas is present (`> 5 kPa`) and temperature dips below `293 K` (`20 °C`), shutting off at `295 K` (`22 °C`) to prevent crushed-ice gas from condensing.
3. **Storage Heaters (`<u>HTR_N2O</u>` & `<u>HTR_CO2</u>`):** Keeps the `N2O` and `CO2` storage lines warm (`≥ 295 K`) via `sbn` whenever bus temperature is below `295 K`.

---

## Hardware Setup: `COOLER` Recirculation Loop & Waste Loop
* **Chilling Recirculation Loop (`COOLER_LOOP`):**
  * Connect `N2_RAW` (`[Black]`) → **`PA_N2_RAW`** (`d2`) → **`PR_COOLER`** (Pressure Regulator set to **`4,000 kPa`**, wired to **`d5`** on `XFMR_2` **Blue**) → **`COOLER` Input** (`[Black/Blue]`).
  * Connect **`COOLER` Output** (`[Black/Blue]`) → **`PA_COOL_LOOP`** (`d0`), then tee back into **`COOLER` Input** (forming the closed recirculation loop) and tee into **`<u>PUMP_N2_COLD</u>`** (Turbo Volume Pump @ `100 L`) → **`<u>PA_N2_COLD</u>`** (Pipe Analyzer on tank line) → **`N2_COLD`** insulated tank + **`BPR_N2_COLD`** (`45 MPa` → Exterior Passive Vent).
* **Waste Heat Rejection Loop (`RAD_COOLER`):**
  * Connect **`COOLER` Waste** port to a closed loop of plain (uninsulated) pipe (`[Black]`) attached to **3x `Kit (Medium Radiator)`** in Luna's exterior vacuum, pre-charged to **`500 – 1,000 kPa` pure Nitrogen (`N2`)**.

---

## Pinout & Labeller Setup (`XFMR_2` — Blue Domain)

| Pin / Label | Diagram Tag | Device Type | Role |
| :--- | :--- | :--- | :--- |
| **`d0`** | `PA_COOL_LOOP` | Pipe Analyzer | Monitors closed `COOLER` recirculation loop temperature (`≤ 291 K`) and batch pressure (`3,500 kPa`). |
| **`d1`** | `COOLER` | Medium Air Conditioner (`Kit (Atmospherics)`) | Recirculates and chills `COOLER_LOOP` until `≤ 291 K` (`18 °C`). |
| **`d2`** | `PA_N2_RAW` | Pipe Analyzer | Verifies `N2_RAW` buffer has `≥ 200 kPa` supply pressure before filling `COOLER_LOOP` *(skips if unwired)*. |
| **`d3`** | `PA_MIX_BUS` | Pipe Analyzer | Dedicated Analyzer #1 monitoring `MIX_BUS` temperature and pressure. |
| **`d4`** | `HEATER_BUS` | Pipe Heater | Warms `MIX_BUS` (`293–295 K`) when gas is present (`> 5 kPa`). |
| **`d5`** | `PR_COOLER` | Pressure Regulator (`4,000 kPa`) | Switches `On = 1` to charge `COOLER_LOOP` up to `3,500 kPa`, then `On = 0` to isolate the batch during chilling and transfer. |
| **Label `<u>PUMP_N2_COLD</u>`** | `PUMP_N2_COLD` | Turbo Volume Pump (`100 L`) | Transfers verified `≤ 291 K` (`18 °C`) Nitrogen from `COOLER_LOOP` into `N2_COLD` tank. |
| **Label `<u>PA_N2_COLD</u>`** | `PA_N2_COLD` | Pipe Analyzer *(on `N2_COLD` tank line)* | Read via `lb` so chilling stops once `N2_COLD` tank line reaches `38,000 kPa` (`38 MPa`). |
| **Label `<u>HTR_N2O</u>`** | `HTR_N2O` | Pipe Heater *(Batch `sbn`)* | Warms `N2O` storage line whenever bus gas is `< 295 K` (`22 °C`). |
| **Label `<u>HTR_CO2</u>`** | `HTR_CO2` | Pipe Heater *(Batch `sbn`)* | Warms `CO2` storage line whenever bus gas is `< 295 K` (`22 °C`). |

---

## IC10 Code (`Cooler_BusHeater.ic10`)

```ic10
# Closed-Loop Batch N2_COLD Chiller, MIX_BUS Heater & Storage Heater Controller
# Isolated Network: XFMR_2 (Blue Domain)
#
# Device Pins:
# d0: PA_COOL_LOOP (Pipe Analyzer inside closed COOLER recirculation loop)
# d1: COOLER       (Medium Air Conditioner chilling COOLER_LOOP)
# d2: PA_N2_RAW    (Pipe Analyzer on N2_RAW buffer line - skips if unwired)
# d3: PA_MIX_BUS   (Pipe Analyzer #1 on main MIX_BUS manifold)
# d4: HEATER_BUS   (Pipe Heater mounted directly on MIX_BUS)
# d5: PR_COOLER    (Pressure Regulator @ 4,000 kPa - fills & isolates COOLER_LOOP)
#
# Batch-Targeted Devices on XFMR_2 (Use Labeller for exact names):
# - "PUMP_N2_COLD" (StructureTurboVolumePump)
# - "PA_N2_COLD"   (StructurePipeAnalysizer on N2_COLD tank line)
# - "HTR_N2O"      (StructurePipeHeater)
# - "HTR_CO2"      (StructurePipeHeater)

alias paLoop      d0
alias cooler      d1
alias paRaw       d2
alias paBus       d3
alias heaterBus   d4
alias prCooler    d5

define HASH_HEATER     HASH("StructurePipeHeater")
define NAME_HTR_N2O    HASH("HTR_N2O")
define NAME_HTR_CO2    HASH("HTR_CO2")

define HASH_PUMP_TURBO HASH("StructureTurboVolumePump")
define NAME_PUMP_COLD  HASH("PUMP_N2_COLD")

define HASH_PA         HASH("StructurePipeAnalysizer")
define NAME_PA_COLD    HASH("PA_N2_COLD")

# Closed-Loop Chilling Thresholds
define TARGET_COLD_K   291.0    # Target chilled temperature (291 K = ~18°C)
define MAX_TANK_KPA    38000.0  # Stop chilling once N2_COLD reaches 38 MPa
define LOOP_CHARGE_KPA 3500.0   # Fill COOLER_LOOP to 3,500 kPa per batch
define LOOP_EMPTY_KPA  50.0     # Consider batch transferred when loop < 50 kPa
define MIN_RAW_KPA     200.0    # Minimum N2_RAW pressure to draw a new batch

# MIX_BUS Anti-Liquefaction Thresholds (20°C - 22°C)
define BUS_HEAT_ON_K   293.0
define BUS_HEAT_OFF_K  295.0
define MIN_BUS_KPA     5.0

# Registers
alias rLoopTemp    r0
alias rLoopPress   r1
alias rTankPress   r2
alias rBusTemp     r3
alias rBusPress    r4
alias rState       r5   # 0 = Idle/Fill, 1 = Recirculate & Chill, 2 = Pump to N2_COLD
alias rHeatState   r6
alias rTmp         r7

move rState 0
move rHeatState 0

main:
    yield

    # --- 1. Closed-Loop Batch Chiller State Machine ---
    l  rLoopTemp  paLoop Temperature
    l  rLoopPress paLoop Pressure
    lb rTankPress HASH_PA NAME_PA_COLD Pressure Average

    beq rState 1 state_chill
    beq rState 2 state_transfer

state_fill:
    # Idle/Fill: Stop if N2_COLD tank line is already >= 38 MPa
    s cooler On 0
    sbn HASH_PUMP_TURBO NAME_PUMP_COLD On 0
    bge rTankPress MAX_TANK_KPA fill_close

    # Check N2_RAW buffer pressure (>= 200 kPa) if PA_N2_RAW is wired
    bdns paRaw fill_check_loop
    l rTmp paRaw Pressure
    blt rTmp MIN_RAW_KPA fill_close

fill_check_loop:
    # Once loop reaches 3,500 kPa, switch PR_COOLER Off and enter Chill state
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
    # Recirculate inside closed loop with PR_COOLER & transfer pump off until <= 291 K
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
    # Pump chilled (<= 291 K) batch into N2_COLD tank until loop < 50 kPa
    s prCooler On 0
    s cooler On 0
    ble rLoopPress LOOP_EMPTY_KPA finish_transfer
    bge rTankPress MAX_TANK_KPA finish_transfer
    sbn HASH_PUMP_TURBO NAME_PUMP_COLD On 1
    j bus_heater

finish_transfer:
    sbn HASH_PUMP_TURBO NAME_PUMP_COLD On 0
    move rState 0

    # --- 2. MIX_BUS & Storage Line Anti-Liquefaction Heaters (293 K - 295 K) ---
bus_heater:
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
