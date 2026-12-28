# Counterflow Heat Exchanger Sub-Assembly (`HX_Controller.ic10`)

* **Script File:** [HX_Controller.ic10](./HX_Controller.ic10)
* **Isolated Network:** Behind `XFMR_3` (`Transformer 3` — **Purple** domain) — see [New-Advanced-Furnace-Wiring.md](./New-Advanced-Furnace-Wiring.md)
* **Parent Subsystem:** [Subsystem 4: Nitrogen Thermal Conditioning](./Subsystem4-ThermalConditioning.md)

## Overview & Hardware Purpose
This sub-assembly recovers waste heat from the Advanced Furnace's `[Purple]` exhaust (`EXH_HOT`) into your `[Black/Red]` **`N2_HOT`** thermal battery (`≥ 2,447.5 K` / `44 MPa`) while cooling exhaust down to **`≤ 350 K`** before discharging into `[Brown]` `MIX_BUS`:
1. **`4,000 kPa` `N2_RAW` Reserve Buffer (`<u>PA_N2_RAW_HX</u>` + `PR_N2_RAW`):**
   * **`<u>PA_N2_RAW_HX</u>` (Batch `lbn` on `XFMR_3` Purple):** Duplicate Pipe Analyzer mounted on the `[Black]` `N2_RAW` supply line upstream of `PR_N2_RAW`. `HX_Controller.ic10` holds `PR_N2_RAW` closed (`On = 0`) until `N2_RAW` builds at least **`4,000 kPa` (`4.0 MPa`)** of base reserve so the Counterflow Heat Exchanger never starves your base Nitrogen supply at cold startup.
   * **`PR_N2_RAW` (`d3`, set to `3,500 kPa`):** Steps `N2_RAW` (`≥ 4,000 kPa`) down to `3,500 kPa` for fresh draws (`<u>PA_N2_HOT</u> < 44,000 kPa`), and switches `Off` (`On = 0`) when `<u>PA_N2_HOT</u>` is below **`2,447.5 K`** so `VALVE_REHEAT` (`d4`) can recirculate `N2_HOT` through the Counterflow Heat Exchanger (`HX`) until it reaches `≥ 2,447.5 K`.
2. **High-Dwell `10 L` Heating & Pipe-Analyzer Telemetry (`<u>PUMP_N2_OUT</u>` + `<u>PA_N2_HOT</u>`):**
   * **`<u>PUMP_N2_OUT</u>` (Regular `10 L` Volume Pump, Batch `sbn`):** Moves heated Nitrogen slowly through `HX` (`10 L` max flow) to maximize dwell time and heat transfer.
   * **`<u>PA_N2_HOT</u>` (Batch `lbn`):** Measures `N2_HOT` tank-line temperature (`≥ 2,447.5 K`) and pressure (`< 44,000 kPa`) directly on the pipe (zero passive tank reads).
3. **Deadhead-Free Cooled Exhaust Transfer (`PA_EXH_OUT` + `<u>PUMP_EXH_OUT</u>` + `<u>PA_MIX_BUS_HX</u>`):**
   * **`<u>PUMP_EXH_OUT</u>` (Turbo Volume Pump @ `20–50 L`, Batch `sbn`):** Discharges cooled exhaust from `PA_EXH_OUT` (`d2`) directly into `MIX_BUS` (no downstream valve so the pipe can never deadhead) whenever `PA_EXH_OUT ≤ 350 K` (`77 °C`), `PA_EXH_OUT > 5 kPa`, and duplicate analyzer **`<u>PA_MIX_BUS_HX</u>`** (`lbn`) reads `< 1,000 kPa`.

---

## Counterflow Heat Exchanger Build & Piping Diagram

```mermaid
flowchart LR
    IN_EXH(["From Subsystem 1:<br/>F_PUMP Hot Exhaust [Purple]"])
    EXH_HOT[("<b>EXH_HOT Tank</b><br/>[Purple] High-Temp Exhaust Buffer")]
    PA_EXH_IN["<b>PA_EXH_IN</b> (d0)<br/>(Hot Exhaust Inlet Analyzer)"]

    IN_N2(["From Subsystem 3:<br/>Ambient N2_RAW [Black]"])
    PA_RAW_HX["<b><u>PA_N2_RAW_HX</u></b> (Batch lbn)<br/>(N2_RAW Reserve Analyzer ≥ 4,000 kPa)"]
    PR_N2_RAW["<b>PR_N2_RAW</b> (d3 @ 3,500 kPa)<br/>(Pressure Reg / Reheat Isolator)"]
    VALVE_REHEAT["<b>VALVE_REHEAT</b> (d4)<br/>(Digital Valve — Reheat Loop)"]
    PA_N2_IN["<b>PA_N2_IN</b> (d1)<br/>(Cold/Reheat N2 Inlet Analyzer)"]

    HX["<b>HX</b><br/>(Kit: Counterflow Heat Exchanger)"]

    PUMP_N2_OUT["<b><u>PUMP_N2_OUT</u></b> (Batch sbn)<br/>(Regular Volume Pump @ 10 L)"]
    PA_N2_HOT["<b><u>PA_N2_HOT</u></b> (Batch lbn)<br/>(N2_HOT Line Analyzer ≥ 2,447.5 K)"]
    N2_HOT[("<b>N2_HOT Tank</b><br/>[Black/Red] ≥ 2,447.5 K | 44 MPa")]
    BPR_HOT["<b>BPR_N2_HOT</b> (50 MPa) -> Exterior Vent"]
    OUT_HOT(["To Subsystem 5:<br/>Tank Hot N2 [Black/Red]"])

    PA_EXH_OUT["<b>PA_EXH_OUT</b> (d2)<br/>(Cooled Exhaust Analyzer ≤ 350 K)"]
    PUMP_EXH_OUT["<b><u>PUMP_EXH_OUT</u></b> (Batch sbn)<br/>(Turbo Volume Pump @ 20-50 L)"]
    PA_BUS_HX["<b><u>PA_MIX_BUS_HX</u></b> (Batch lbn)<br/>(Duplicate Analyzer #2 on MIX_BUS)"]
    OUT_BUS(["To Subsystem 2:<br/>MIX_BUS (< 1,000 kPa) [Brown]"])

    %% Links 0-2: Hot Exhaust Side Inlet
    IN_EXH -- "[Purple]" --> EXH_HOT
    EXH_HOT -- "[Purple]" --> PA_EXH_IN
    PA_EXH_IN -- "Hot In (Top 1) [Purple]" --> HX

    %% Links 3-7: Cold / Reheat N2 Inlet
    IN_N2 -- "[Black]" --> PA_RAW_HX
    PA_RAW_HX -- "[Black]" --> PR_N2_RAW
    PR_N2_RAW -- "[Black]" --> PA_N2_IN
    VALVE_REHEAT -. "Reheat < 2,447.5 K [Black/Red]" .-> PA_N2_IN
    PA_N2_IN -- "Cold In (Bottom 1) [Black]" --> HX

    %% Links 8-13: Heated N2 Output & Reheat Return
    HX -- "Heated Out (Bottom 2) [Black/Red]" --> PUMP_N2_OUT
    PUMP_N2_OUT -- "[Black/Red]" --> PA_N2_HOT
    PA_N2_HOT -- "[Black/Red]" --> N2_HOT
    N2_HOT -. "Reheat Branch [Black/Red]" .-> VALVE_REHEAT
    N2_HOT -- "[Black/Red]" --> BPR_HOT
    N2_HOT -- "[Black/Red]" --> OUT_HOT

    %% Links 14-17: Cooled Exhaust Output -> MIX_BUS
    HX -- "Cooled Out (Top 2) [Brown]" --> PA_EXH_OUT
    PA_EXH_OUT -- "[Brown]" --> PUMP_EXH_OUT
    PUMP_EXH_OUT -- "Direct Feed [Brown]" --> PA_BUS_HX
    PA_BUS_HX -- "[Brown]" --> OUT_BUS

    %% Node Styling
    style IN_EXH fill:#2b1b36,stroke:#9b59b6,stroke-width:3px,color:#fff
    style EXH_HOT fill:#2b1b36,stroke:#9b59b6,stroke-width:3px,color:#fff
    style IN_N2 fill:#1c1c1c,stroke:#7f8c8d,stroke-width:3px,color:#fff
    style HX fill:#1b2838,stroke:#3498db,stroke-width:3px,color:#fff
    style N2_HOT fill:#2b1616,stroke:#e74c3c,stroke-width:3px,stroke-dasharray:6 4,color:#fff
    style OUT_HOT fill:#2b1616,stroke:#e74c3c,stroke-width:3px,stroke-dasharray:6 4,color:#fff
    style OUT_BUS fill:#332216,stroke:#a0522d,stroke-width:3px,color:#fff

    %% Pipe Colors
    linkStyle 0,1,2 stroke:#9b59b6,stroke-width:3px
    linkStyle 3,4,5,7 stroke:#7f8c8d,stroke-width:3px
    linkStyle 6,8,9,10,11,12,13 stroke:#e74c3c,stroke-width:3px,stroke-dasharray:6 4
    linkStyle 14,15,16,17 stroke:#a0522d,stroke-width:3px
```

---

## Pinout & Labeller Setup (`XFMR_3` — Purple Domain)

| Pin / Label | Diagram Tag | Device Type | Role |
| :--- | :--- | :--- | :--- |
| **`d0`** | `PA_EXH_IN` | Pipe Analyzer | Reads incoming exhaust temperature and pressure (`> 5 kPa`). |
| **`d1`** | `PA_N2_IN` | Pipe Analyzer | Reads incoming `N2` temperature and pressure entering `HX`. |
| **`d2`** | `PA_EXH_OUT` | Pipe Analyzer | Verifies cooled exhaust is `≤ 350 K` (`77 °C`) and `> 5 kPa` before pumping to `MIX_BUS`. |
| **`d3`** | `PR_N2_RAW` | Pressure Regulator (`3,500 kPa`) | Opens (`On = 1`) for fresh `N2_RAW` draw (`≥ 4,000 kPa` reserve); closes (`On = 0`) during closed-loop reheat. |
| **`d4`** | `VALVE_REHEAT` | Digital Valve | Opens (`On = 1`) to recirculate `N2_HOT` through `HX` whenever `<u>PA_N2_HOT</u> < 2,447.5 K`. |
| **Label `<u>PA_N2_RAW_HX</u>`** | `PA_N2_RAW_HX` | Pipe Analyzer *(on `N2_RAW` line upstream of `PR_N2_RAW`)* | Read via `lbn` to require `≥ 4,000 kPa` (`4.0 MPa`) `N2_RAW` reserve before drawing fresh Nitrogen. |
| **Label `<u>PA_N2_HOT</u>`** | `PA_N2_HOT` | Pipe Analyzer *(on `N2_HOT` tank line)* | Read via `lbn` for `N2_HOT` temperature (`2,447.5 K`) and tank-line pressure (`44 MPa`). |
| **Label `<u>PUMP_N2_OUT</u>`** | `PUMP_N2_OUT` | Volume Pump *(Regular `10 L`)* | Controlled via `sbn` to push heated `N2` through `HX` at `10 L` for maximum dwell time. |
| **Label `<u>PUMP_EXH_OUT</u>`** | `PUMP_EXH_OUT` | Turbo Volume Pump (`20–50 L`) | Controlled via `sbn` to transfer cooled exhaust (`≤ 350 K`) into `MIX_BUS` when `< 1,000 kPa`. |
| **Label `<u>PA_MIX_BUS_HX</u>`** | `PA_MIX_BUS_HX` | Pipe Analyzer *(Duplicate #2)* | Read via `lbn` to ensure `MIX_BUS` stays `< 1,000 kPa`. |

---

## IC10 Code (`HX_Controller.ic10`)

```ic10
# Docs: HeatExhangerSubDiagram.md | Network: XFMR_3 (Purple)
alias paExhIn d0
alias paN2In d1
alias paExhOut d2
alias prN2Raw d3
alias vReheat d4

define HASH_PA HASH("StructurePipeAnalysizer")
define NAME_PA_HOT HASH("PA_N2_HOT")
define NAME_PA_BUS HASH("PA_MIX_BUS_HX")
define NAME_PA_RAW HASH("PA_N2_RAW_HX")
define HASH_PUMP_REG HASH("StructureVolumePump")
define NAME_PUMP_N2 HASH("PUMP_N2_OUT")
define HASH_PUMP_TURBO HASH("StructureTurboVolumePump")
define NAME_PUMP_EXH HASH("PUMP_EXH_OUT")

define TARGET_HOT_K 2447.5
define MAX_HOT_KPA 44000.0
define MAX_EXH_OUT_K 350.0
define MAX_BUS_KPA 1000.0
define MIN_RAW_KPA 4000.0
define MIN_GAS_KPA 5.0
define MIN_DELTA_K 25.0

alias rExhInT r0
alias rExhInP r1
alias rN2InT r2
alias rN2InP r3
alias rExhOutT r4
alias rExhOutP r5
alias rHotT r6
alias rHotP r7
alias rBusP r8
alias rNeedHeat r9
alias rReheat r10
alias rDrawFresh r11
alias rPumpN2 r12
alias rPumpExh r13
alias rTmp r14

main:
yield
l rExhInT paExhIn Temperature
l rExhInP paExhIn Pressure
l rN2InT paN2In Temperature
l rN2InP paN2In Pressure
l rExhOutT paExhOut Temperature
l rExhOutP paExhOut Pressure
lbn rHotT HASH_PA NAME_PA_HOT Temperature Average
lbn rHotP HASH_PA NAME_PA_HOT Pressure Average
lbn rBusP HASH_PA NAME_PA_BUS Pressure Average

slt rReheat rHotT TARGET_HOT_K
sgt rTmp rHotP MIN_GAS_KPA
and rReheat rReheat rTmp

slt rDrawFresh rHotP MAX_HOT_KPA
seq rTmp rReheat 0
and rDrawFresh rDrawFresh rTmp

lbn rTmp HASH_PA NAME_PA_RAW Pressure Average
sge rTmp rTmp MIN_RAW_KPA
and rDrawFresh rDrawFresh rTmp

or rNeedHeat rReheat rDrawFresh

sgt rTmp rExhInP MIN_GAS_KPA
and rNeedHeat rNeedHeat rTmp
add rTmp rHotT MIN_DELTA_K
sgt rTmp rExhInT rTmp
and rNeedHeat rNeedHeat rTmp

and rReheat rReheat rNeedHeat
and rDrawFresh rDrawFresh rNeedHeat

sgt rTmp rN2InP MIN_GAS_KPA
and rPumpN2 rNeedHeat rTmp

sgt rPumpExh rExhOutP MIN_GAS_KPA
sle rTmp rExhOutT MAX_EXH_OUT_K
and rPumpExh rPumpExh rTmp
slt rTmp rBusP MAX_BUS_KPA
and rPumpExh rPumpExh rTmp

s prN2Raw On rDrawFresh
s vReheat On rReheat
sbn HASH_PUMP_REG NAME_PUMP_N2 On rPumpN2
sbn HASH_PUMP_TURBO NAME_PUMP_EXH On rPumpExh
j main
```
