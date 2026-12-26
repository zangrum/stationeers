# Subsystem 4: Nitrogen Thermal Conditioning (Closed-Loop Batch Chiller & Tank Burst Protection)

* **Back to Master Architecture:** [New-Advanced-Furnace.md](./New-Advanced-Furnace.md)
* **Counterflow HX Sub-Assembly:** [HeatExhangerSubDiagram.md](./HeatExhangerSubDiagram.md) (`EXH_HOT`, `PA_EXH_IN`, `<u>PA_N2_RAW_HX</u>`, `PR_N2_RAW`, `VALVE_REHEAT`, `PA_N2_IN`, `HX`, `<u>PUMP_N2_OUT</u>`, `<u>PA_N2_HOT</u>`, `PA_EXH_OUT`, `<u>PUMP_EXH_OUT</u>`, `<u>PA_MIX_BUS_HX</u>`)
* **Wiring Reference:** [New-Advanced-Furnace-Wiring.md](./New-Advanced-Furnace-Wiring.md) (`XFMR_2` **Blue** for Batch Chiller; `XFMR_3` **Purple** for Counterflow HX)
* **Automation Scripts:** [Cooler_BusHeater.md](./Cooler_BusHeater.md) (`Cooler_BusHeater.ic10`) and [HeatExhangerSubDiagram.md](./HeatExhangerSubDiagram.md) (`HX_Controller.ic10`)

## Overview & Hardware Purpose
* **Closed-Loop Batch Chiller (`PA_N2_RAW` + `PR_COOLER` + `COOLER` + `PA_COOL_LOOP` + `<u>PUMP_N2_COLD</u>` + `<u>PA_N2_COLD</u>`):**
  * **`PA_N2_RAW` (`d2` on `XFMR_2` Blue):** Mounted on the `[Black]` `N2_RAW` supply line upstream of `PR_COOLER` (see also [Subsystem 3](./Subsystem3-PureGasStorage.md)), enforcing at least **`4,000 kPa` (`4.0 MPa`)** of `N2_RAW` reserve before admitting a batch.
  * **`PR_COOLER` (`d5` on `XFMR_2` Blue, set to `4,000 kPa`):** Switches `On = 1` to charge **`COOLER_LOOP`** to `3,500 kPa`, then switches `On = 0` (acting as a shutoff/check valve) while **`COOLER`** recirculates the trapped gas (`COOLER` Output → **`PA_COOL_LOOP`** `d0` → `COOLER` Input) until `PA_COOL_LOOP ≤ 291 K` (`18 °C`).
  * **`<u>PUMP_N2_COLD</u>` (Turbo Volume Pump @ `100 L`, Batch `sbn`):** Transfers the verified `≤ 291 K` batch past **`<u>PA_N2_COLD</u>`** (Batch `lbn` on `XFMR_2` Blue) into **`N2_COLD`** until `<u>PA_N2_COLD</u>` reads `≥ 38,000 kPa` (`38 MPa`).
  * **`RAD_COOLER` (`3x Medium Radiators`):** Closed plain-pipe loop connected to `COOLER`'s Waste port, pre-charged to **`500–1,000 kPa` pure `N2`** in Luna's exterior vacuum.
* **Counterflow Heat Exchanger Link & Hardware Burst Protection (`<u>PA_N2_RAW_HX</u>`, `BPR_N2_HOT` & `BPR_N2_COLD`):**
  * **`<u>PA_N2_RAW_HX</u>` (Batch `lbn` on `XFMR_3` Purple):** Duplicate Pipe Analyzer on the `[Black]` `N2_RAW` line ahead of `PR_N2_RAW`, enforcing the **`4,000 kPa` (`4.0 MPa`)** `N2_RAW` reserve before drawing fresh Nitrogen into `HX` (see [HeatExhangerSubDiagram.md](./HeatExhangerSubDiagram.md)).
  * **`BPR_N2_HOT` (`50 MPa` → Exterior Vent) & `BPR_N2_COLD` (`45 MPa` → Exterior Vent):** Passive Back-Pressure Regulators protecting both thermal tanks against thermal expansion pressure spikes.

---

## Subsystem 4 Build & Piping Diagram

```mermaid
flowchart LR
    IN_EXH(["From Subsystem 1:<br/>Hot Exhaust [Purple]"])
    IN_N2(["From Subsystem 3:<br/>Ambient N2 [Black]"])

    PA_RAW_HX["<b><u>PA_N2_RAW_HX</u></b><br/>(Reserve Analyzer | XFMR_3 Batch lbn ≥ 4,000 kPa)"]
    HX["<b>Counterflow HX Sub-Assembly</b><br/>(See HeatExhangerSubDiagram.md)"]
    PA_N2_HOT["<b><u>PA_N2_HOT</u></b><br/>(Tank Line Analyzer | XFMR_3 Batch lbn)"]
    N2_HOT[("<b>N2_HOT Tank</b><br/>[Black/Red] ≥ 2,160 K | 44 MPa")]
    BPR_HOT["<b>BPR_N2_HOT</b> (50 MPa) -> Exterior Vent"]
    OUT_HOT(["To Subsystem 5:<br/>Tank Hot N2 [Black/Red]"])

    PA_N2_RAW["<b>PA_N2_RAW</b><br/>(Supply Analyzer | XFMR_2 d2 ≥ 4,000 kPa)"]
    PR_COOLER["<b>PR_COOLER</b><br/>(Pressure Reg @ 4,000 kPa | XFMR_2 d5)"]
    COOLER["<b>COOLER</b><br/>(Medium Air Conditioner | XFMR_2 d1)"]
    PA_COOL_LOOP["<b>PA_COOL_LOOP</b><br/>(Loop Analyzer | XFMR_2 d0 ≤ 291 K)"]
    PUMP_N2_COLD["<b><u>PUMP_N2_COLD</u></b><br/>(Turbo Volume Pump @ 100 L | XFMR_2 Batch sbn)"]
    PA_N2_COLD["<b><u>PA_N2_COLD</u></b><br/>(Tank Line Analyzer | XFMR_2 Batch lbn)"]
    RAD_COOLER["<b>RAD_COOLER</b><br/>(3x Medium Radiators | Waste: 500-1,000 kPa N2)"]
    N2_COLD[("<b>N2_COLD Tank</b><br/>[Black/Blue] ~18°C | 38 MPa")]
    BPR_COLD["<b>BPR_N2_COLD</b> (45 MPa) -> Exterior Vent"]
    OUT_COLD(["To Subsystem 5:<br/>Tank Cold N2 [Black/Blue]"])

    OUT_BUS(["To Subsystem 2:<br/>Cooled Exhaust ≤ 350 K [Brown]"])

    %% Links 0-19
    IN_EXH -- "[Purple]" --> HX
    HX -- "≤ 350 K [Brown]" --> OUT_BUS
    IN_N2 -- "[Black]" --> PA_RAW_HX
    PA_RAW_HX -- "[Black]" --> HX
    HX -- "[Black/Red]" --> PA_N2_HOT
    PA_N2_HOT -- "[Black/Red]" --> N2_HOT
    N2_HOT -- "[Black/Red]" --> BPR_HOT
    N2_HOT -- "[Black/Red]" --> OUT_HOT

    IN_N2 -- "[Black]" --> PA_N2_RAW
    PA_N2_RAW -- "[Black]" --> PR_COOLER
    PR_COOLER -- "Fill 3,500 kPa [Black/Blue]" --> COOLER
    COOLER -- "[Black/Blue]" --> PA_COOL_LOOP
    PA_COOL_LOOP -. "Recirculate until ≤ 291 K [Black/Blue]" .-> COOLER
    PA_COOL_LOOP -- "Transfer ≤ 291 K [Black/Blue]" --> PUMP_N2_COLD
    PUMP_N2_COLD -- "[Black/Blue]" --> PA_N2_COLD
    PA_N2_COLD -- "[Black/Blue]" --> N2_COLD
    N2_COLD -- "[Black/Blue]" --> BPR_COLD
    COOLER -- "Waste Out [Black]" --> RAD_COOLER
    RAD_COOLER -- "Cooled Waste Return [Black]" --> COOLER
    N2_COLD -- "[Black/Blue]" --> OUT_COLD

    %% Boundary & Tank Node Styling
    style IN_EXH fill:#2b1b36,stroke:#9b59b6,stroke-width:3px,color:#fff
    style IN_N2 fill:#1c1c1c,stroke:#7f8c8d,stroke-width:3px,color:#fff
    style OUT_BUS fill:#332216,stroke:#a0522d,stroke-width:3px,color:#fff

    style N2_HOT fill:#2b1616,stroke:#e74c3c,stroke-width:3px,stroke-dasharray:6 4,color:#fff
    style OUT_HOT fill:#2b1616,stroke:#e74c3c,stroke-width:3px,stroke-dasharray:6 4,color:#fff

    style RAD_COOLER fill:#16222f,stroke:#3498db,stroke-width:3px,color:#fff
    style N2_COLD fill:#16222f,stroke:#3498db,stroke-width:3px,stroke-dasharray:6 4,color:#fff
    style OUT_COLD fill:#16222f,stroke:#3498db,stroke-width:3px,stroke-dasharray:6 4,color:#fff

    %% Pipe Link Colors
    linkStyle 0 stroke:#9b59b6,stroke-width:3px
    linkStyle 1 stroke:#a0522d,stroke-width:3px
    linkStyle 2,3,8,9,17,18 stroke:#7f8c8d,stroke-width:3px
    linkStyle 4,5,6,7 stroke:#e74c3c,stroke-width:3px,stroke-dasharray:6 4
    linkStyle 10,11,12,13,14,15,16,19 stroke:#3498db,stroke-width:3px,stroke-dasharray:6 4
```
