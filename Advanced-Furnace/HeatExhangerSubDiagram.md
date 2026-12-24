# Counterflow Heat Exchanger Sub-Assembly (`HX_Controller.ic10`)

* **Script File:** [HX_Controller.ic10](./HX_Controller.ic10)
* **Isolated Network:** Behind `XFMR_3` (`Transformer 3` — **Purple** domain) — see [New-Advanced-Furnace-Wiring.md](./New-Advanced-Furnace-Wiring.md)

## Overview & Purpose
This sub-assembly recovers waste heat from the Advanced Furnace's exhaust (`EXH_HOT`) into your high-temperature Nitrogen thermal battery (`N2_HOT`) without mixing exhaust gases into your clean Nitrogen supply.

* **Controlled Cold-Side Inlet Pressure (`PR_N2_RAW` @ `3,500 kPa`, `d3`):** Replaces a raw Digital Valve with a **Pressure Regulator (`PR_N2_RAW`, set to `3,500 kPa`)** wired to `d3`. When `On = 1`, it steps `40 MPa` `N2_RAW` down to `3,500 kPa` so `PUMP_N2_OUT` (`10 L` regular pump) gets steady, high-dwell heat transfer inside `HX`. When `On = 0`, `PR_N2_RAW` acts as a shutoff/check valve to isolate the reheat loop.
* **Pipe-Analyzer Tank Telemetry (`<u>PA_N2_HOT</u>`):** Because Insulated Tanks have no data port in Stationeers, **`<u>PA_N2_HOT</u>`** sits on the `[Black/Red]` pipe between `<u>PUMP_N2_OUT</u>` and the `N2_HOT` tank—providing both the **`< 2,160 K`** reheat loop trigger and the **`44,000 kPa` (`44 MPa`)** overfill cutoff, backed by **`BPR_N2_HOT` (`50 MPa` → Exterior Passive Vent)** for thermal expansion burst protection.
* **Active Reheat Loop (`< 2,160 K`):** Whenever `<u>PA_N2_HOT</u>` is below `2,160 K` (`1,887 °C`) and hot exhaust is available (`PA_EXH_IN` at least `25 K` hotter than `PA_N2_HOT`), `PR_N2_RAW` turns `Off` (`On = 0`) and `VALVE_REHEAT` opens—recirculating `N2_HOT` back through the Counterflow Heat Exchanger until `N2_HOT` reaches `≥ 2,160 K`.
* **Exhaust Over-Temperature Protection (`≤ 350 K`):** `<u>PUMP_EXH_OUT</u>` (**Turbo Volume Pump**, `20–50 L`) only transfers cooled exhaust out of the heat exchanger into `MIX_BUS` once `PA_EXH_OUT` drops to `≤ 350 K` (`77 °C`) and `<u>PA_MIX_BUS_HX</u>` is below `1,000 kPa` (`1.0 MPa`), discharging directly into `MIX_BUS` without a downstream valve so the pipe can never deadhead and burst.

---

## Counterflow Heat Exchanger Sub-Assembly Diagram

```mermaid
flowchart LR
    %% External Subsystem Boundaries
    IN_F_PUMP(["From Sub-System 1:<br/>F_PUMP Exhaust [Purple]"])
    IN_N2_RAW(["From Sub-System 3:<br/>Ambient N2_RAW [Black]"])

    %% Hot Exhaust Path (Purple)
    EXH_HOT[("<b>EXH_HOT Tank</b><br/>(High-Temp Exhaust Buffer)")]
    PA_EXH_IN["<b>PA_EXH_IN</b> (d0)<br/>(Hot Inlet Analyzer)"]

    %% Cold/Reheat N2 Path (Black & Black/Red)
    PR_N2_RAW["<b>PR_N2_RAW</b> (d3)<br/>(Pressure Reg @ 3,500 kPa)"]
    VALVE_REHEAT["<b>VALVE_REHEAT</b> (d4)<br/>(Digital Valve - Reheat Loop)"]
    PA_N2_IN["<b>PA_N2_IN</b> (d1)<br/>(N2 Inlet Analyzer)"]

    %% Counterflow Heat Exchanger Core
    HX["<b>Counterflow Heat Exchanger (HX)</b><br/>Top 1: Hot In | Top 2: Cooled Out<br/>Bottom 1: N2 In | Bottom 2: Heated Out"]

    %% Heated N2 Output & Thermal Battery Tank
    PUMP_N2_OUT["<b><u>PUMP_N2_OUT</u></b> (Batch sbn)<br/>(Regular Volume Pump @ 10 L)"]
    PA_N2_HOT["<b><u>PA_N2_HOT</u></b> (Batch lb)<br/>(Tank Line Analyzer)"]
    N2_HOT[("<b>N2_HOT Tank</b><br/>[Black/Red] ≥ 2,160 K | 44 MPa")]
    BPR_HOT["<b>BPR_N2_HOT</b> (50 MPa) -> Vent"]
    OUT_PR_HOT(["To Sub-System 5:<br/>Tank Hot N2 [Black/Red]"])

    %% Cooled Exhaust Discharge to MIX_BUS
    PA_EXH_OUT["<b>PA_EXH_OUT</b> (d2)<br/>(Cooled Exhaust ≤ 350 K)"]
    PUMP_EXH_OUT["<b><u>PUMP_EXH_OUT</u></b> (Batch sbn)<br/>(Turbo Volume Pump @ 20-50 L)"]
    PA_MIX_BUS_HX["<b><u>PA_MIX_BUS_HX</u></b> (Batch lb)<br/>(Duplicate Analyzer #2)"]
    OUT_MIX_BUS(["To Sub-System 2:<br/>Direct to MIX_BUS [Brown]"])

    %% Hot Exhaust Connections (Purple)
    IN_F_PUMP -- "[Purple]" --> EXH_HOT
    EXH_HOT -- "[Purple]" --> PA_EXH_IN
    PA_EXH_IN -- "Top 1 (Hot In) [Purple]" --> HX

    %% Cold & Reheat N2 Connections
    IN_N2_RAW -- "[Black]" --> PR_N2_RAW
    PR_N2_RAW -- "Regulated 3,500 kPa [Black]" --> PA_N2_IN
    N2_HOT -. "Reheat (< 2,160 K) [Black/Red]" .-> VALVE_REHEAT
    VALVE_REHEAT -. "[Black/Red]" .-> PA_N2_IN
    PA_N2_IN -- "Bottom 1 (N2 In) [Black]" --> HX

    %% Heated N2 Out -> PUMP_N2_OUT -> PA_N2_HOT -> N2_HOT + BPR_N2_HOT
    HX -- "Bottom 2 (Heated Out) [Black/Red]" --> PUMP_N2_OUT
    PUMP_N2_OUT -- "[Black/Red]" --> PA_N2_HOT
    PA_N2_HOT -- "[Black/Red]" --> N2_HOT
    N2_HOT -- "[Black/Red]" --> BPR_HOT
    N2_HOT -- "[Black/Red]" --> OUT_PR_HOT

    %% Cooled Exhaust Out -> Direct to MIX_BUS (Brown)
    HX -- "Top 2 (Cooled Out) [Brown]" --> PA_EXH_OUT
    PA_EXH_OUT -- "[Brown]" --> PUMP_EXH_OUT
    PUMP_EXH_OUT -- "[Brown]" --> PA_MIX_BUS_HX
    PA_MIX_BUS_HX -- "Direct (< 1,000 kPa) [Brown]" --> OUT_MIX_BUS

    %% Node Styling
    style IN_F_PUMP fill:#2b1b36,stroke:#9b59b6,stroke-width:3px,color:#fff
    style EXH_HOT fill:#2b1b36,stroke:#9b59b6,stroke-width:3px,color:#fff
    style IN_N2_RAW fill:#1c1c1c,stroke:#7f8c8d,stroke-width:3px,color:#fff
    style HX fill:#1b2838,stroke:#3498db,stroke-width:3px,color:#fff
    style N2_HOT fill:#2b1616,stroke:#e74c3c,stroke-width:3px,stroke-dasharray:6 4,color:#fff
    style OUT_PR_HOT fill:#2b1616,stroke:#e74c3c,stroke-width:3px,stroke-dasharray:6 4,color:#fff
    style OUT_MIX_BUS fill:#332216,stroke:#a0522d,stroke-width:3px,color:#fff

    %% Pipe Link Colors (1-to-1 Indexed 0 to 16)
    linkStyle 0,1,2 stroke:#9b59b6,stroke-width:3px
    linkStyle 3,4,7 stroke:#7f8c8d,stroke-width:3px
    linkStyle 5,6,8,9,10,11,12 stroke:#e74c3c,stroke-width:3px,stroke-dasharray:6 4
    linkStyle 13,14,15,16 stroke:#a0522d,stroke-width:3px
```

---

## Special Setup & Labeller Instructions (`XFMR_3` — Purple Network)

### 1. IC Housing Pinout (`d0`–`d5`)
Wire the 6 screw pins on the **IC Housing** (`XFMR_3` **Purple** network) to the following devices:

| Pin | Diagram Tag | Device Type | Role |
| :--- | :--- | :--- | :--- |
| **`d0`** | `PA_EXH_IN` | Pipe Analyzer | Reads hot exhaust pressure and temperature entering `HX` (`Top 1`). |
| **`d1`** | `PA_N2_IN` | Pipe Analyzer | Reads N2 inlet temperature entering `HX` (`Bottom 1`). |
| **`d2`** | `PA_EXH_OUT` | Pipe Analyzer | Reads cooled exhaust temperature & pressure leaving `HX` (`Top 2`). |
| **`d3`** | `PR_N2_RAW` | Pressure Regulator (`3,500 kPa`) | Steps `40 MPa` `N2_RAW` down to `3,500 kPa` and switches `On`/`Off` to admit fresh N2 or isolate the reheat loop. |
| **`d4`** | `VALVE_REHEAT` | Digital Valve | Recirculates `N2_HOT` back into `HX` whenever `<u>PA_N2_HOT</u> < 2,160 K`. |
| **`d5`** | *(Spare / Unwired)* | — | Left spare to preserve transformer isolation (`PUMP_N2_OUT`, `PUMP_EXH_OUT`, `PA_N2_HOT`, and `PA_MIX_BUS_HX` use batch `lb`/`sbn`). |

### 2. Labeller Names for Batch-Controlled (`lb` / `sbn`) Devices
Use a **Labeller** with the **exact** case-sensitive strings below on the `XFMR_3` (**Purple**) network:

| Device Type | Exact Labeller Name | Role |
| :--- | :--- | :--- |
| **Pipe Analyzer** | `<u>PA_N2_HOT</u>` | Mounted on the `[Black/Red]` pipe between `<u>PUMP_N2_OUT</u>` and `N2_HOT`; provides tank temperature (`< 2,160 K` reheat) and pressure (`< 44 MPa` cap). |
| **Volume Pump** *(Regular `10 L` max)* | `<u>PUMP_N2_OUT</u>` | Must be **`StructureVolumePump`** (`Kit (Volume Pump)`, `10 L` dial) so Nitrogen dwells inside `HX` long enough to absorb maximum heat. |
| **Turbo Volume Pump** *(`100 L` max)* | `<u>PUMP_EXH_OUT</u>` | Must be **`StructureTurboVolumePump`** (`Kit (Turbo Volume Pump)`, `20–50 L` dial) to evacuate cooled exhaust (`≤ 350 K`) rapidly into `MIX_BUS`. |
| **Pipe Analyzer** *(Duplicate #2)* | `<u>PA_MIX_BUS_HX</u>` | Dedicated Pipe Analyzer on `MIX_BUS` wired only to `XFMR_3` (**Purple**), allowing `HX_Controller.ic10` to check `MIX_BUS < 1,000 kPa` without bridging data networks. |

---

## IC10 Code (`HX_Controller.ic10`)

```ic10
# Counterflow Heat Exchanger Controller (Managed N2_HOT Reheat & Exhaust Cooling)
# Matches New-Advanced-Furnace-Wiring.md (XFMR_3) & HeatExhangerSubDiagram.md
#
# Device Pins:
# d0: PA_EXH_IN    (Pipe Analyzer on EXH_HOT -> HX Top 1 Inlet)
# d1: PA_N2_IN     (Pipe Analyzer on N2 -> HX Bottom 1 Inlet)
# d2: PA_EXH_OUT   (Pipe Analyzer on HX Top 2 Cooled Exhaust Outlet)
# d3: PR_N2_RAW    (Pressure Regulator @ 3,500 kPa on N2_RAW -> HX Inlet)
# d4: VALVE_REHEAT (Digital Valve on N2_HOT -> HX Reheat Loop)
# d5: (Spare)
#
# Batch-Targeted Devices on XFMR_3 (Use Labeller for exact names):
# - "PA_N2_HOT"     (StructurePipeAnalysizer on N2_HOT tank header)
# - "PUMP_N2_OUT"   (StructureVolumePump - Regular 10L pump)
# - "PUMP_EXH_OUT"  (StructureTurboVolumePump - Turbo pump @ 20-50L)
# - "PA_MIX_BUS_HX" (StructurePipeAnalysizer - Duplicate #2 on MIX_BUS)

alias paExhIn    d0
alias paN2In     d1
alias paExhOut   d2
alias prN2Raw    d3
alias vReheat    d4

define HASH_PA         HASH("StructurePipeAnalysizer")
define NAME_PA_HOT     HASH("PA_N2_HOT")
define NAME_BUS_HX     HASH("PA_MIX_BUS_HX")

define HASH_PUMP_REG   HASH("StructureVolumePump")
define NAME_PUMP_N2    HASH("PUMP_N2_OUT")

define HASH_PUMP_TURBO HASH("StructureTurboVolumePump")
define NAME_PUMP_EXH   HASH("PUMP_EXH_OUT")

# Thresholds
define TARGET_HOT_K    2160.0   # Minimum N2_HOT target temperature (2,160 K)
define MAX_HOT_KPA     44000.0  # Stop adding fresh N2_RAW above 44 MPa
define MIN_EXH_KPA     5.0      # Minimum EXH_HOT pressure to run HX
define MIN_DELTA_K     25.0     # Exhaust must be at least 25 K hotter than N2_HOT
define MAX_DISCH_K     350.0    # Max cooled exhaust temperature allowed into MIX_BUS
define MAX_BUS_KPA     1000.0   # Throttle discharge if MIX_BUS > 1,000 kPa
define MIN_EXH_OUT_KPA 1.0      # Minimum pressure in PA_EXH_OUT to run discharge pump

# Registers
alias rExhTemp   r0
alias rExhPress  r1
alias rHotTemp   r2
alias rHotPress  r3
alias rOutTemp   r4
alias rOutPress  r5
alias rBusPress  r6
alias rCanHeat   r7
alias rNeedReht  r8
alias rRawOpen   r9
alias rRehtOpen  r10
alias rN2Pump    r11
alias rExhPump   r12
alias rTmp       r13

main:
    yield
    move rRawOpen  0
    move rRehtOpen 0
    move rN2Pump   0
    move rExhPump  0

    # Read sensors
    l  rExhTemp  paExhIn  Temperature
    l  rExhPress paExhIn  Pressure
    l  rOutTemp  paExhOut Temperature
    l  rOutPress paExhOut Pressure
    lb rHotTemp  HASH_PA NAME_PA_HOT Temperature Average
    lb rHotPress HASH_PA NAME_PA_HOT Pressure    Average
    lb rBusPress HASH_PA NAME_BUS_HX Pressure    Average

    # 1. Check if hot exhaust is available and meaningfully hotter than N2_HOT
    sgt rCanHeat rExhPress MIN_EXH_KPA
    add rTmp rHotTemp MIN_DELTA_K
    sgt rTmp rExhTemp rTmp
    and rCanHeat rCanHeat rTmp

    beqz rCanHeat check_exhaust_discharge

    # 2. Decide between Reheat Loop (< 2,160 K) and Fresh N2_RAW Charging (>= 2,160 K)
    slt rNeedReht rHotTemp TARGET_HOT_K
    bnez rNeedReht run_reheat

    # Fresh N2_RAW charging mode (N2_HOT >= 2,160 K and < 44 MPa)
    slt rTmp rHotPress MAX_HOT_KPA
    beqz rTmp check_exhaust_discharge
    move rRawOpen 1
    move rN2Pump  1
    j check_exhaust_discharge

run_reheat:
    # Recirculate N2_HOT through HX until >= 2,160 K (requires > 100 kPa in N2_HOT)
    sgt rTmp rHotPress 100.0
    beqz rTmp check_exhaust_discharge
    move rRehtOpen 1
    move rN2Pump   1

check_exhaust_discharge:
    # 3. Discharge cooled exhaust to MIX_BUS only when <= 350 K and MIX_BUS < 1,000 kPa
    sle rExhPump rOutTemp  MAX_DISCH_K
    slt rTmp     rBusPress MAX_BUS_KPA
    and rExhPump rExhPump  rTmp
    sgt rTmp     rOutPress MIN_EXH_OUT_KPA
    and rExhPump rExhPump  rTmp

    # Apply actuator states
    s   prN2Raw On rRawOpen
    s   vReheat On rRehtOpen
    sbn HASH_PUMP_REG   NAME_PUMP_N2  On rN2Pump
    sbn HASH_PUMP_TURBO NAME_PUMP_EXH On rExhPump

    j main
```
