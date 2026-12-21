# Managed Counterflow Heat Exchanger Sub-Assembly

* **Script File:** [HX_Controller.ic10](./HX_Controller.ic10)
* **Isolated Network:** Behind `XFMR_3` (`Transformer 3`) — see [New-Advanced-Furnace-Wiring.md](./New-Advanced-Furnace-Wiring.md)

## Overview & Purpose
This sub-assembly recovers waste heat from the **Advanced Furnace** exhaust (`EXH_HOT`, **Purple**) and transfers it into the **Hot Nitrogen (`N2_HOT`, Black / Red)** thermal battery without mixing the two gas streams.

* **High-Temperature Target (`≥ 2,160 K`):** Uses a managed reheat loop (`VALVE_REHEAT`) to recirculate `N2_HOT` through the Counterflow Heat Exchanger whenever tank temperature drops below `2,160 K`, switching back to fresh buffer gas (`VALVE_N2_RAW`, **Black**) once the target temperature is reached.
* **Filtration Spine Protection (`≤ 350 K` & `< 1,000 kPa`):** Holds cooled exhaust upstream of `VALVE_BUS` until `PA_EXH_OUT` confirms temperature is **`≤ 350 K` (`~77 °C`)** and duplicate analyzer **`PA_MIX_BUS_HX`** confirms downstream `MIX_BUS` pressure is **`< 1,000 kPa`**.
* **Over-Pressure Safety (`< 45 MPa`):** Halts Nitrogen charging automatically if `N2_HOT` reaches `44,000 kPa` (`44 MPa`), maintaining a safe margin below the `45 MPa` tank burst limit.

---

## Sub-Assembly Diagram (Color-Coded to Pipe Standard)

```mermaid
flowchart LR
    subgraph EXHAUST_IN["1. Hot Exhaust Buffer"]
        F_PUMP["<b><u>F_PUMP</u></b><br/>(Furnace Exhaust)"]
        EXH_HOT[("<b>EXH_HOT Tank</b><br/>[Purple] Insulated")]
        PA_EXH_IN["<b>PA_EXH_IN</b><br/>(Pipe Analyzer)"]
    end

    subgraph N2_SOURCE["2. Nitrogen Feed & Reheat"]
        N2_RAW[("<b>N2_RAW</b><br/>[Black] Buffer Tank")]
        VALVE_N2_RAW["<b>VALVE_N2_RAW</b><br/>(Digital Valve)"]
        N2_HOT[("<b><u>N2_HOT</u> Tank</b><br/>[Black/Red] ≥ 2,160 K | 44 MPa")]
        VALVE_REHEAT["<b>VALVE_REHEAT</b><br/>(Digital Valve)"]
        PA_N2_IN["<b>PA_N2_IN</b><br/>(Pipe Analyzer)"]
    end

    subgraph HX_CORE["3. Managed Counterflow HX"]
        HX["<b>Counterflow Heat Exchanger</b><br/>(No Logic Port)"]
        PA_EXH_OUT["<b>PA_EXH_OUT</b><br/>(Pipe Analyzer)"]
        PUMP_N2_OUT["<b><u>PUMP_N2_OUT</u></b><br/>(Volume Pump)"]
    end

    subgraph OUTPUTS["4. Regulated Outputs"]
        PUMP_EXH_OUT["<b><u>PUMP_EXH_OUT</u></b><br/>(Volume Pump)"]
        VALVE_BUS["<b>VALVE_BUS</b><br/>(Safety Cutoff > 350 K)"]
        MIX_BUS["<b>MIX_BUS</b><br/>[Brown] + <u>PA_MIX_BUS_HX</u>"]
    end

    %% Explicit 1-to-1 Links (Indexed 0 to 13)
    F_PUMP -- "[Purple]" --> EXH_HOT
    EXH_HOT -- "[Purple]" --> PA_EXH_IN
    N2_RAW -- "[Black]" --> VALVE_N2_RAW
    N2_HOT -. "Reheat < 2,160 K [Black/Red]" .-> VALVE_REHEAT
    VALVE_N2_RAW -- "[Black]" --> PA_N2_IN
    VALVE_REHEAT -- "[Black/Red]" --> PA_N2_IN
    PA_EXH_IN -- "Hot Inlet Top 1 [Purple]" --> HX
    PA_N2_IN -- "Cold Inlet Bottom 1 [Black/Red]" --> HX
    HX -- "Cooled Outlet Top 2 [Brown]" --> PA_EXH_OUT
    HX -- "Heated Outlet Bottom 2 [Black/Red]" --> PUMP_N2_OUT
    PA_EXH_OUT -- "[Brown]" --> PUMP_EXH_OUT
    PUMP_EXH_OUT -- "[Brown]" --> VALVE_BUS
    VALVE_BUS -- "≤ 350 K [Brown]" --> MIX_BUS
    PUMP_N2_OUT -- "[Black/Red]" --> N2_HOT

    %% Tank Node Colors
    style EXH_HOT fill:#2b1b36,stroke:#9b59b6,stroke-width:3px,color:#fff
    style N2_RAW fill:#1c1c1c,stroke:#7f8c8d,stroke-width:3px,color:#fff
    style N2_HOT fill:#2b1616,stroke:#e74c3c,stroke-width:3px,stroke-dasharray:6 4,color:#fff
    style MIX_BUS fill:#332216,stroke:#a0522d,stroke-width:3px,color:#fff

    %% Pipe Line Colors Matching Stationeers Pipe Color Standard
    linkStyle 0,1,6 stroke:#9b59b6,stroke-width:3px
    linkStyle 2,4 stroke:#7f8c8d,stroke-width:3px
    linkStyle 3,5,7,9,13 stroke:#e74c3c,stroke-width:3px,stroke-dasharray:6 4
    linkStyle 8,10,11,12 stroke:#a0522d,stroke-width:3px
```

---

## Special Setup & Labeller Instructions (`XFMR_3` Network)

### 1. Labeller Names for Batch-Targeted (`lb` / `sbn`) Devices
Because a standard **IC Housing** only provides **6 device screw pins (`d0`–`d5`)**, `HX_Controller.ic10` reads `N2_HOT` and `PA_MIX_BUS_HX` and controls `PUMP_N2_OUT` and `PUMP_EXH_OUT` via **Named Batch Instructions (`lb` and `sbn`)**.

Use a **Labeller** on these four devices on the `XFMR_3` network with the **exact** case-sensitive names below:

| Device Type | Exact Labeller Name | Recommended Dial / Variant Notes |
| :--- | :--- | :--- |
| **Insulated Tank** | `<u>N2_HOT</u>` | Must be `StructureTankInsulated`. *(If using a standard tank, change line 24 in `HX_Controller.ic10` to `HASH("StructureTank")`).* |
| **Volume Pump** *(N2 Outlet)* | `<u>PUMP_N2_OUT</u>` | Set flow dial to **10 L – 15 L**. Slower flow increases dwell time inside the Counterflow HX to hit `2,160 K`. |
| **Volume Pump** *(Exhaust Outlet)* | `<u>PUMP_EXH_OUT</u>` | Set flow dial to **20 L – 50 L** to clear cooled exhaust into `MIX_BUS` once `PA_EXH_OUT ≤ 350 K` and `PA_MIX_BUS_HX < 1,000 kPa`. |
| **Pipe Analyzer** *(Duplicate #2)* | `<u>PA_MIX_BUS_HX</u>` | Dedicated duplicate analyzer mounted on `MIX_BUS` wired to `XFMR_3` so Block 3 never bridges data networks with Block 2 (`PA_MIX_BUS`). |

### 2. IC Housing Pinout (`d0`–`d5`)

| Pin | Diagram Tag | Device Type | Role |
| :--- | :--- | :--- | :--- |
| **`d0`** | `PA_EXH_IN` | Pipe Analyzer | Reads incoming hot exhaust temperature and pressure from `EXH_HOT`. |
| **`d1`** | `PA_N2_IN` | Pipe Analyzer | Monitors combined N2 feed temperature/pressure entering the HX cold inlet. |
| **`d2`** | `PA_EXH_OUT` | Pipe Analyzer | Verifies cooled exhaust is `≤ 350 K` before opening `VALVE_BUS`. |
| **`d3`** | `VALVE_N2_RAW` | Digital Valve | Feeds fresh room-temperature Nitrogen from `N2_RAW` when `N2_HOT ≥ 2,160 K`. |
| **`d4`** | `VALVE_REHEAT` | Digital Valve | Recirculates `N2_HOT` back through the HX when `N2_HOT < 2,160 K`. |
| **`d5`** | `VALVE_BUS` | Digital Valve | Safety isolation valve protecting `MIX_BUS` from exhaust `> 350 K` or bus pressure `≥ 1,000 kPa`. |

### 3. Piping & Orientation Notes
* **Counterflow Plumbing:** Connect the hot exhaust stream to the **Top** ports (`Top 1` Inlet -> `Top 2` Outlet) and the Nitrogen stream in the opposite direction on the **Bottom** ports (`Bottom 1` Inlet -> `Bottom 2` Outlet) so heat exchange runs countercurrent.
* **Insulation:** Use **Insulated Pipes** on all runs between `F_PUMP`, `EXH_HOT`, `HX`, `VALVE_REHEAT`, `PUMP_N2_OUT`, and `N2_HOT` so thermal energy is not lost to the room or vacuum.

---

## IC10 Code (`HX_Controller.ic10`)

```ic10
# Managed Counterflow Heat Exchanger Controller (With MIX_BUS Pressure Gate)
# Matches HeatExhangerSubDiagram.md & New-Advanced-Furnace-Wiring.md (XFMR_3)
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

# Batch-Targeted Devices on XFMR_3 Network (Use Labeller for exact names)
define HASH_PUMP     HASH("StructureVolumePump")
define NAME_N2_OUT   HASH("PUMP_N2_OUT")
define NAME_EX_OUT   HASH("PUMP_EXH_OUT")
define HASH_TANK     HASH("StructureTankInsulated")
define NAME_N2_HOT   HASH("N2_HOT")
define HASH_PA       HASH("StructurePipeAnalysizer")
define NAME_PA_BUS   HASH("PA_MIX_BUS_HX")

# Operating Thresholds
define TARGET_N2_K     2160.0   # Target N2_HOT temperature (K)
define MAX_N2_KPA      44000.0  # Max safe N2_HOT pressure (< 45 MPa)
define MAX_BUS_TEMP_K  350.0    # Safety cutoff temperature before MIX_BUS
define MAX_BUS_KPA     1000.0   # Hold exhaust until MIX_BUS < 1,000 kPa
define MIN_EXH_KPA     5.0      # Minimum exhaust pressure to run HX
define MIN_DELTA_T     25.0     # Minimum temperature gradient (T_exh > T_n2 + 25 K)

alias rExhTemp   r0
alias rExhPress  r1
alias rN2Temp    r2
alias rN2Press   r3
alias rOutTemp   r4
alias rOutPress  r5
alias rBusPress  r6
alias rTmp       r7

main:
    yield

    # 1. Read Exhaust Inlet, Cooled Exhaust Outlet, N2_HOT, and PA_MIX_BUS_HX
    l rExhTemp  paExhIn  Temperature
    l rExhPress paExhIn  Pressure
    l rOutTemp  paExhOut Temperature
    l rOutPress paExhOut Pressure

    lb rN2Temp   HASH_TANK NAME_N2_HOT Temperature Average
    lb rN2Press  HASH_TANK NAME_N2_HOT Pressure    Average
    lb rBusPress HASH_PA   NAME_PA_BUS Pressure    Average

    # 2. Exhaust Transfer Gate:
    # Open VALVE_BUS & PUMP_EXH_OUT ONLY if:
    #   PA_EXH_OUT <= 350 K AND PA_EXH_OUT > 1 kPa AND PA_MIX_BUS_HX < 1,000 kPa
    sle rTmp rOutTemp  MAX_BUS_TEMP_K
    sgt r7   rOutPress 1.0
    and rTmp rTmp r7
    slt r7   rBusPress MAX_BUS_KPA
    and rTmp rTmp r7

    s vBus On rTmp
    sbn HASH_PUMP NAME_EX_OUT On rTmp

    # 3. Determine if usable heat is available from EXH_HOT
    sgt r7   rExhPress MIN_EXH_KPA
    sub rTmp rExhTemp  rN2Temp
    sgt r6   rTmp      MIN_DELTA_T
    and r6   r6 r7

    slt r7   rN2Press  MAX_N2_KPA
    and r6   r6 r7
    beqz r6 idle_n2

    # 4. Select N2 Feed Mode (Reheat Loop vs. Fresh N2_RAW)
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
