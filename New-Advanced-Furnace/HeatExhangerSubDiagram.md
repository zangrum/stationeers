# Managed Counterflow Heat Exchanger Sub-Assembly

## Overview & Purpose
This sub-assembly recovers waste heat from the **Advanced Furnace** exhaust (`EXH_HOT`) and transfers it into the **Hot Nitrogen (`N2_HOT`)** thermal battery without mixing the two gas streams. 

* **High-Temperature Target (`≥ 2,160 K`):** Uses a managed reheat loop (`VALVE_REHEAT`) to recirculate `N2_HOT` through the Counterflow Heat Exchanger whenever tank temperature drops below `2,160 K`, switching back to fresh buffer gas (`VALVE_N2_RAW`) once the target temperature is reached.
* **Filtration Spine Protection (`≤ 350 K`):** Holds cooled exhaust upstream of `VALVE_BUS` until `PA_EXH_OUT` confirms the gas temperature is at or below `350 K` (`~77 °C`), preventing high-temperature damage or unwanted pressure spikes in the `500 kPa` filtration spine (`MIX_BUS`).
* **Over-Pressure Safety (`< 45 MPa`):** Halts Nitrogen charging automatically if `N2_HOT` reaches `44,000 kPa` (`44 MPa`), maintaining a safe margin below the `45 MPa` tank burst limit.

---

## Sub-Assembly Diagram

```mermaid
flowchart LR
    subgraph EXHAUST_IN["1. Hot Exhaust Buffer"]
        F_PUMP["F_PUMP<br/>(Furnace Exhaust)"] --> EXH_HOT[("EXH_HOT Tank<br/>(Insulated)")]
        EXH_HOT --> PA_EXH_IN["PA_EXH_IN<br/>(Pipe Analyzer)"]
    end

    subgraph N2_SOURCE["2. Nitrogen Feed & Reheat"]
        N2_RAW[("N2_RAW<br/>(Buffer Tank)")] --> VALVE_N2_RAW["VALVE_N2_RAW<br/>(Digital Valve)"]
        N2_HOT[("N2_HOT Tank<br/>(Target ≥ 2,160 K<br/>Max 45 MPa)")] -. "Reheat Loop<br/>(When T < 2,160 K)" .-> VALVE_REHEAT["VALVE_REHEAT<br/>(Digital Valve)"]
        VALVE_N2_RAW --> PA_N2_IN["PA_N2_IN<br/>(Pipe Analyzer)"]
        VALVE_REHEAT --> PA_N2_IN
    end

    subgraph HX_CORE["3. Managed Counterflow HX"]
        PA_EXH_IN -- "Hot Inlet (Top 1)" --> HX["<b>Counterflow Heat Exchanger</b><br/>(No Logic Port)"]
        PA_N2_IN -- "Cold Inlet (Bottom 1)" --> HX
        HX -- "Cooled Outlet (Top 2)" --> PA_EXH_OUT["PA_EXH_OUT<br/>(Pipe Analyzer)"]
        HX -- "Heated Outlet (Bottom 2)" --> PUMP_N2_OUT["PUMP_N2_OUT<br/>(Volume Pump)"]
    end

    subgraph OUTPUTS["4. Regulated Outputs"]
        PA_EXH_OUT --> PUMP_EXH_OUT["PUMP_EXH_OUT<br/>(Volume Pump)"]
        PUMP_EXH_OUT --> VALVE_BUS["VALVE_BUS<br/>(Safety Cutoff > 350 K)"]
        VALVE_BUS --> MIX_BUS["MIX_BUS<br/>(500 kPa Filtration Spine)"]
        PUMP_N2_OUT --> N2_HOT
    end
```

---

## Special Setup & Labeller Instructions

### 1. Labeller Names for Batch-Targeted (`lb` / `sbn`) Devices
Because a standard **IC Housing** only provides **6 device screw pins (`d0`–`d5`)**, `HX_Controller.ic10` reads `N2_HOT` and controls `PUMP_N2_OUT` and `PUMP_EXH_OUT` via **Named Batch Instructions (`lb` and `sbn`)**. 

Use a **Labeller** on these three devices with the **exact** case-sensitive names below:

| Device Type | Exact Labeller Name | Recommended Dial / Variant Notes |
| :--- | :--- | :--- |
| **Insulated Tank** | `N2_HOT` | Must be `StructureTankInsulated`. *(If using a standard tank, change line 24 in the IC10 script to `HASH("StructureTank")`).* |
| **Volume Pump** *(N2 Outlet)* | `PUMP_N2_OUT` | Set flow dial to **10 L – 15 L**. Slower flow increases dwell time inside the Counterflow HX to hit `2,160 K`. |
| **Volume Pump** *(Exhaust Outlet)* | `PUMP_EXH_OUT` | Set flow dial to **20 L – 50 L** to clear cooled exhaust into `MIX_BUS` once `PA_EXH_OUT ≤ 350 K`. |

> **Important:** Do not give any other tank or volume pump on the same data network these exact names, or `lb`/`sbn` will read/write across all matching devices.

### 2. IC Housing Pinout (`d0`–`d5`)
Wire the 6 screw pins on the **IC Housing** to the following devices:

| Pin | Diagram Tag | Device Type | Role |
| :--- | :--- | :--- | :--- |
| **`d0`** | `PA_EXH_IN` | Pipe Analyzer | Reads incoming hot exhaust temperature and pressure from `EXH_HOT`. |
| **`d1`** | `PA_N2_IN` | Pipe Analyzer | Monitors combined N2 feed temperature/pressure entering the HX cold inlet. |
| **`d2`** | `PA_EXH_OUT` | Pipe Analyzer | Verifies cooled exhaust is `≤ 350 K` before opening `VALVE_BUS`. |
| **`d3`** | `VALVE_N2_RAW` | Digital Valve | Feeds fresh room-temperature Nitrogen from `N2_RAW` when `N2_HOT ≥ 2,160 K`. |
| **`d4`** | `VALVE_REHEAT` | Digital Valve | Recirculates `N2_HOT` back through the HX when `N2_HOT < 2,160 K`. |
| **`d5`** | `VALVE_BUS` | Digital Valve | Safety isolation valve protecting `MIX_BUS` from exhaust hotter than `350 K`. |

### 3. Piping & Orientation Notes
* **Counterflow Plumbing:** Connect the hot exhaust stream to the **Top** ports (`Top 1` Inlet -> `Top 2` Outlet) and the Nitrogen stream in the opposite direction on the **Bottom** ports (`Bottom 1` Inlet -> `Bottom 2` Outlet) so heat exchange runs countercurrent.
* **Insulation:** Use **Insulated Pipes** on all runs between `F_PUMP`, `EXH_HOT`, `HX`, `VALVE_REHEAT`, `PUMP_N2_OUT`, and `N2_HOT` so thermal energy is not lost to the room or vacuum.

---

## Automation Script (`HX_Controller.ic10`)

```ic10
# Managed Counterflow Heat Exchanger Controller
# Matches HeatExhangerSubDiagram.md
#
# Device Pins:
# d0: PA_EXH_IN    (Pipe Analyzer - Hot Exhaust Inlet)
# d1: PA_N2_IN     (Pipe Analyzer - Cold N2 Inlet)
# d2: PA_EXH_OUT   (Pipe Analyzer - Cooled Exhaust Outlet)
# d3: VALVE_N2_RAW (Digital Valve - Fresh N2 Buffer Feed)
# d4: VALVE_REHEAT (Digital Valve - N2_HOT Reheat Loop)
# d5: VALVE_BUS    (Digital Valve - Safety Cutoff to MIX_BUS)

alias paExhIn    d0
alias paN2In     d1
alias paExhOut   d2
alias vN2Raw     d3
alias vReheat    d4
alias vBus       d5

# Device Prefab & Name Hashes for Batch Control (sbn / lb)
define HASH_PUMP   HASH("StructureVolumePump")
define NAME_N2_OUT HASH("PUMP_N2_OUT")
define NAME_EX_OUT HASH("PUMP_EXH_OUT")
define HASH_TANK   HASH("StructureTankInsulated")
define NAME_N2_HOT HASH("N2_HOT")

# Operating Thresholds
define TARGET_N2_K     2160.0   # Target N2_HOT temperature (K)
define MAX_N2_KPA      44000.0  # Max safe N2_HOT pressure (< 45 MPa)
define MAX_BUS_TEMP_K  350.0    # Safety cutoff temperature before MIX_BUS
define MIN_EXH_KPA     5.0      # Minimum exhaust pressure to run HX
define MIN_DELTA_T     25.0     # Minimum temperature gradient (T_exh > T_n2 + 25 K)

alias rExhTemp   r0
alias rExhPress  r1
alias rN2Temp    r2
alias rN2Press   r3
alias rOutTemp   r4
alias rOutPress  r5
alias rRunHX     r6
alias rTmp       r7

main:
    yield

    # 1. Read Exhaust Inlet, Cooled Exhaust Outlet, and N2_HOT Tank State
    l rExhTemp  paExhIn  Temperature
    l rExhPress paExhIn  Pressure
    l rOutTemp  paExhOut Temperature
    l rOutPress paExhOut Pressure

    # Batch-read N2_HOT insulated tank temperature & pressure
    lb rN2Temp  HASH_TANK NAME_N2_HOT Temperature Average
    lb rN2Press HASH_TANK NAME_N2_HOT Pressure    Average

    # 2. Safety Cutoff: VALVE_BUS opens ONLY if cooled exhaust <= 350 K and pressure > 1 kPa
    sle rTmp rOutTemp MAX_BUS_TEMP_K
    sgt r7   rOutPress 1.0
    and rTmp rTmp r7
    s vBus On rTmp

    # Run PUMP_EXH_OUT whenever exhaust outlet has gas and is safe to pass to MIX_BUS
    sbn HASH_PUMP NAME_EX_OUT On rTmp

    # 3. Determine if usable heat is available from EXH_HOT
    # Must have exhaust pressure >= 5 kPa AND exhaust hotter than N2_HOT + 25 K
    sgt rRunHX rExhPress MIN_EXH_KPA
    sub rTmp   rExhTemp rN2Temp
    sgt r7     rTmp MIN_DELTA_T
    and rRunHX rRunHX r7

    # Abort N2 heating if N2_HOT is already near 45 MPa limit
    slt r7     rN2Press MAX_N2_KPA
    and rRunHX rRunHX r7

    beqz rRunHX idle_n2

    # 4. Select N2 Feed Mode (Reheat Loop vs. Fresh N2_RAW)
    # If N2_HOT < 2,160 K and has gas (> 500 kPa), recirculate through VALVE_REHEAT
    slt rTmp rN2Temp  TARGET_N2_K
    sgt r7   rN2Press 500.0
    and rTmp rTmp r7
    bnez rTmp mode_reheat

mode_raw:
    s vReheat On 0
    s vN2Raw  On 1
    sbn HASH_PUMP NAME_N2_OUT On 1
    j main

mode_reheat:
    s vN2Raw  On 0
    s vReheat On 1
    sbn HASH_PUMP NAME_N2_OUT On 1
    j main

idle_n2:
    s vN2Raw  On 0
    s vReheat On 0
    sbn HASH_PUMP NAME_N2_OUT On 0
    j main
```
