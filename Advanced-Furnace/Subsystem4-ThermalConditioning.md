# Subsystem 4: Nitrogen Thermal Conditioning (`N2_HOT` & `N2_COLD` Thermal Battery)

* **Back to Master Architecture:** [New-Advanced-Furnace.md](./New-Advanced-Furnace.md)
* **Wiring Reference:** [New-Advanced-Furnace-Wiring.md](./New-Advanced-Furnace-Wiring.md) (`XFMR_2` **Blue** for `<u>IC_COLD</u>` batch chiller & `<u>IC_STORAGE_TEMP</u>` heaters; `XFMR_3` **Purple** for Counterflow HX)
* **Automation Scripts:** [Cold_Tank_Chiller.ic10](./Cold_Tank_Chiller.ic10) (`<u>IC_COLD</u>`), [Storage_Bus_Heaters.ic10](./Storage_Bus_Heaters.ic10) (`<u>IC_STORAGE_TEMP</u>`), [Cooler_BusHeater.md](./Cooler_BusHeater.md), and [HeatExhangerSubDiagram.md](./HeatExhangerSubDiagram.md) (`<u>IC_HX</u>` / [HX_Controller.ic10](./HX_Controller.ic10) + `<u>IC_HX_RESET</u>` / [HX_Reset.ic10](./HX_Reset.ic10))

## Overview & Hardware Purpose
* **Dual `N2_RAW` Reserve Buffer Analyzers (`<u>PA_N2_RAW</u>` on `XFMR_2` Blue + `<u>PA_N2_RAW_HX</u>` on `XFMR_3` Purple):**
  * Both thermal branches read their own isolated Pipe Analyzer on the `[Black]` `N2_RAW` header (`<u>PA_N2_RAW</u>` on `XFMR_2` **Blue** for `<u>IC_COLD</u>`, and `<u>PA_N2_RAW_HX</u>` on `XFMR_3` **Purple** for `<u>IC_HX</u>`).
  * Both scripts hold fresh Nitrogen draws closed until `N2_RAW` builds at least **`2,000 kPa` (`2 MPa`)** so neither thermal tank drains your `N2_RAW` reserve at cold startup.
* **Tank `TotalMoles` Caps (Relative `10%` of `N2_RAW` up to Hard Caps):**
  * **Cold Tank (`N2_COLD` — `6,000 L` Small Insulated Tank + `4 × 10 L` pipes = `6,040 L`):** `<u>IC_COLD</u>` ([Cold_Tank_Chiller.ic10](./Cold_Tank_Chiller.ic10)) caps charging at **`min(9,920 mol, 10% × N2_RAW)`** (`COLD_RAW_RATIO 0.10`, `~3,973 kPa` max at `291 K`)—up to **4 full `60 MPa` furnace runs** of `18 °C` (`291 K`) Nitrogen without draining `N2_RAW`.
  * **Hot Tank (`N2_HOT` — `6,000 L` Small Insulated Tank + `4 × 10 L` pipes = `6,040 L`):** `<u>IC_HX</u>` ([HX_Controller.ic10](./HX_Controller.ic10)) caps fresh-draw charging (and `PR_N2_RAW_FILL` unless `EXH_HOT ≥ 40 MPa`) at **`min(6,040 mol, 10% × N2_RAW)`** (`HOT_RAW_RATIO 0.10`, `8.3 MPa @ 1,000 K`, `12.5 MPa @ 1,500 K`, `19.3 MPa @ 2,325 K`)—storing the best achievable exhaust temperature with zero super-hot burner tank.
* **Zero-Screw-Pin Closed-Loop Batch Chiller (`<u>IC_COLD</u>` on `XFMR_2` Blue):**
  * `<u>IC_COLD</u>` addresses all 6 Blue chiller devices strictly by exact Labeller name (`lbn` / `sbn` — zero `d0`–`d5` screw pins):
    1. **Fill (`state_fill`):** When `<u>PA_N2_RAW</u> ≥ 2,000 kPa` and `<u>PA_N2_COLD</u> < min(9,920 mol, 10% × N2_RAW)`, opens **`<u>PR_COOLER</u>`** (`4,000 kPa`) until `<u>PA_COOL_LOOP</u>` *(includes `360 L` `StructureInsulatedInLineTankGas1x3`)* reaches **`min(3,500 kPa, PA_N2_RAW − 200 kPa)`**, then closes `<u>PR_COOLER</u>` (`On = 0`) to isolate the batch.
    2. **Chill (`state_chill`):** Runs **`<u>COOLER</u>`** (`Mode = 1`, `Setting = 290.0 K`, `Medium Air Conditioner` with **`3x Kit (Medium Radiator)`** on a **`500–1,000 kPa` pure `N2`** closed waste loop) until `<u>PA_COOL_LOOP</u>` drops to **`≤ 291 K` (`18 °C`)**.
    3. **Transfer (`state_transfer`):** Runs **`<u>PUMP_N2_COLD</u>`** (`100 L` Turbo) to move the verified `≤ 291 K` batch into `N2_COLD` until `<u>PA_COOL_LOOP</u> ≤ 50 kPa` or `<u>PA_N2_COLD</u> ≥ min(9,920 mol, 10% × N2_RAW)`.
  * **`BPR_N2_COLD` (`45,000 kPa` / `45 MPa`):** Back-Pressure Regulator venting to an exterior Passive Vent as an over-pressure failsafe.
* **High-Temperature Nitrogen (`N2_HOT` — Best-Effort Exhaust Heat, Zero-Gas-Loss Relief):**
  * Heated via the **3-stage continuous-flow Counterflow Heat Exchanger** ([HeatExhangerSubDiagram.md](./HeatExhangerSubDiagram.md)) with inline **`N2_HX_BUF`** (`6,000 L`, **`<u>PA_N2_RAW_BUF</u>`**, **`<u>PR_N2_RAW_FILL</u>`** @ `3,500 kPa`), **4 Turbo `100 L` pumps** (`<u>PUMP_EXH_IN</u>`/`OUT` @ `4.0 mol/tick`, `<u>PUMP_N2_IN</u>`/`OUT` @ `4.4 mol/tick` — zero regulators in active HX loops, no `REHEAT`), and **both output diverters** (`<u>VALVE_EXH_TO_BUS</u>`/`LOOP` + `<u>VALVE_N2_TO_HOT</u>`/`RAW`) so gas never stops moving.
  * **`BPR_N2_HOT` (`45,000 kPa` / `45 MPa`)** and `<u>VALVE_N2_TO_RAW</u>` both return through a **Luna vacuum radiator line (`RAD_N2_RET`, `≤ 350 K`)** back into **`N2_RAW`** so zero gas is lost.

---

## Subsystem 4 Build Diagram

```mermaid
flowchart LR
    IN_N2(["From Subsystem 3: N2_RAW [Black]"])

    PA_N2_RAW["<b><u>PA_N2_RAW</u></b><br/>(Analyzer | IC_COLD Batch lbn >= 2 MPa)"]
    PA_N2_RAW_HX["<b><u>PA_N2_RAW_HX</u></b><br/>(Analyzer | IC_HX Batch lbn >= 2 MPa)"]

    PR_COOL["<b><u>PR_COOLER</u></b> (4,000 kPa)<br/>(IC_COLD Batch sbn)"]
    COOLER["<b><u>COOLER</u></b><br/>(Medium Air Conditioner | IC_COLD sbn)"]
    PA_LOOP["<b><u>PA_COOL_LOOP</u></b><br/>(Analyzer <= 291 K | IC_COLD lbn)"]
    P_COLD["<b><u>PUMP_N2_COLD</u></b> (100 L)<br/>(Turbo Pump | IC_COLD Batch sbn)"]
    PA_COLD["<b><u>PA_N2_COLD</u></b><br/>(Analyzer <= 9,920 mol | IC_COLD lbn)"]
    RAD_COOL["<b>RAD_COOLER</b><br/>(500-1,000 kPa N2 + 3x Med Radiators)"]
    N2_COLD["<b>N2_COLD</b><br/>(Small Tank | 9,920 mol @ 18 C)"]
    BPR_COLD["<b>BPR_N2_COLD</b> (45 MPa)<br/>(Back-Pressure Reg -> Vent)"]

    HX_SUB["<b>3-Stage Continuous-Flow HX</b><br/>(N2_HX_BUF + HX1-3 + 4x Turbo 4.0/4.4 mol/t<br/>+ EXH & N2 Diverters + IC_HX_RESET)"]
    PA_HOT["<b><u>PA_N2_HOT</u></b><br/>(Analyzer <= 6,040 mol | IC_HX lbn)"]
    N2_HOT["<b>N2_HOT</b><br/>(Small Tank | 6,040 mol Best-Effort)"]
    BPR_HOT["<b>BPR_N2_HOT</b> (45 MPa)<br/>(-> RAD_N2_RET -> N2_RAW)"]

    OUT_COLD(["To Subsystem 5: Cold N2 [Black/Blue]"])
    OUT_HOT(["To Subsystem 5: Hot N2 [Black/Red]"])

    %% Links 0-16: N2 Thermal Split
    IN_N2 -- "[Black]" --> PA_N2_RAW
    IN_N2 -- "[Black]" --> PA_N2_RAW_HX

    PA_N2_RAW -- "[Black]" --> PR_COOL
    PR_COOL -- "[Black]" --> PA_LOOP
    PA_LOOP -- "[Black]" --> COOLER
    COOLER -- "Recirculate [Black]" --> PA_LOOP
    COOLER -. "Closed Waste Loop [Black]" .-> RAD_COOL
    PA_LOOP -- "[Black/Blue]" --> P_COLD
    P_COLD -- "[Black/Blue]" --> PA_COLD
    PA_COLD -- "[Black/Blue]" --> N2_COLD
    N2_COLD -- "[Black/Blue]" --> BPR_COLD
    N2_COLD -- "[Black/Blue]" --> OUT_COLD

    PA_N2_RAW_HX -- "[Black]" --> HX_SUB
    HX_SUB -- "[Black/Red]" --> PA_HOT
    PA_HOT -- "[Black/Red]" --> N2_HOT
    N2_HOT -- "[Black/Red]" --> BPR_HOT
    N2_HOT -- "[Black/Red]" --> OUT_HOT

    %% Pipe & Tank Node Styling
    style IN_N2 fill:#1a1c20,stroke:#95a5a6,stroke-width:3px,color:#fff
    style N2_COLD fill:#16222f,stroke:#3498db,stroke-width:3px,stroke-dasharray:6 4,color:#fff
    style N2_HOT fill:#2b1616,stroke:#e74c3c,stroke-width:3px,stroke-dasharray:6 4,color:#fff
    style OUT_COLD fill:#16222f,stroke:#3498db,stroke-width:3px,stroke-dasharray:6 4,color:#fff
    style OUT_HOT fill:#2b1616,stroke:#e74c3c,stroke-width:3px,stroke-dasharray:6 4,color:#fff

    %% Pipe Color Coding
    linkStyle 0,1,2,3,4,5,6,12 stroke:#95a5a6,stroke-width:3px
    linkStyle 7,8,9,10,11 stroke:#3498db,stroke-width:3px,stroke-dasharray:6 4
    linkStyle 13,14,15,16 stroke:#e74c3c,stroke-width:3px,stroke-dasharray:6 4
```
