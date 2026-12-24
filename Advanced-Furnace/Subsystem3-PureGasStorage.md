# Subsystem 3: Pure Gas Storage & Dedicated Heater Analyzers

* **Back to Master Architecture:** [New-Advanced-Furnace.md](./New-Advanced-Furnace.md)
* **Wiring Reference:** [New-Advanced-Furnace-Wiring.md](./New-Advanced-Furnace-Wiring.md) (`XFMR_1` **Orange** for `VP_*` Turbo Pumps; `XFMR_2` **Blue** for `PA_N2_RAW`, `<u>PA_HTR_N2O</u>`, `<u>HTR_N2O</u>`, `<u>PA_HTR_CO2</u>`, `<u>HTR_CO2</u>`; `XFMR_5` **Yellow** for `PA_STORE_*`)
* **Automation Scripts:** [FiltrationSpineController.md](./FiltrationSpineController.md), [Cooler_BusHeater.md](./Cooler_BusHeater.md), and [IceDemandController.md](./IceDemandController.md)

## Overview & Hardware Purpose
* **Zero-Backpressure Filtered Output Pumps (`VP_N2`–`VP_POL` @ `100 L`):** Each filtered gas line connects immediately to a dedicated **Turbo Volume Pump** (`100 L`, controlled by `d0` of its paired Filtration Unit on `XFMR_1` **Orange**) so the short stub between the Filtration Unit and pump stays near `0 kPa` for maximum filtration throughput.
* **Dedicated Storage Heater Analyzers (`<u>PA_HTR_N2O</u>` & `<u>PA_HTR_CO2</u>`):**
  * **`<u>PA_HTR_N2O</u>` + `<u>HTR_N2O</u>` (on `[Green]` `N2O` line, `XFMR_2` Blue):** Measures the `N2O` storage pipe directly—turning `<u>HTR_N2O</u>` `On` when `N2O > 5 kPa` and `< 295 K` (`22 °C`), and `Off` at `298 K` (`25 °C`).
  * **`<u>PA_HTR_CO2</u>` + `<u>HTR_CO2</u>` (on `[Grey]` `CO2` line, `XFMR_2` Blue):** Measures the `CO2` storage pipe directly—turning `<u>HTR_CO2</u>` `On` when `CO2 > 5 kPa` and `< 295 K` (`22 °C`), and `Off` at `298 K` (`25 °C`).
* **Ice Demand Storage Analyzers (`PA_STORE_N2`, `PA_STORE_O2`, `PA_STORE_H2`, `PA_STORE_CH4`):** Wired to `d1`–`d4` on `XFMR_5` (**Yellow**) so `Ice_Demand_Controller.ic10` reads exact line/tank fill pressure (`0–38 MPa`) without touching passive tanks.
* **Supply Analyzer on `N2_RAW` Exit (`PA_N2_RAW`):** Mounted on the `[Black]` `N2_RAW` outlet (`d2` on `XFMR_2` **Blue**) to verify `≥ 200 kPa` supply pressure before charging `COOLER_LOOP` in [Subsystem 4](./Subsystem4-ThermalConditioning.md).
* **Walkway Trunk Rule:** High-pressure trunks (`T_O2`, `T_H2`, `T_CH4`, `T_N2O`) run at full tank pressure across your walkway directly to [Subsystem 5](./Subsystem5-InjectionManifold.md), where all `PR_*` regulators mount right ahead of the `1-Pipe (10 L)` metering stubs.

---

## Subsystem 3 Build & Piping Diagram

```mermaid
flowchart LR
    %% Incoming Filtered Lines from Subsystem 2
    IN_N2(["From Subsystem 2: N2 [Black]"])
    IN_O2(["From Subsystem 2: O2 [White]"])
    IN_H2(["From Subsystem 2: H2 [Red/Silver]"])
    IN_CH4(["From Subsystem 2: CH4 [Red]"])
    IN_N2O(["From Subsystem 2: N2O [Green]"])
    IN_CO2(["From Subsystem 2: CO2 [Grey]"])
    IN_POL(["From Subsystem 2: Pol [Yellow]"])

    %% N2 Line
    VP_N2["<b>VP_N2</b> (Turbo Pump @ 100 L | XFMR_1)"]
    BPR_N2["<b>BPR_N2</b> (40 MPa) -> Exterior Vent"]
    PA_S_N2["<b>PA_STORE_N2</b> (XFMR_5 d1)"]
    N2_RAW[("<b>N2_RAW Tank</b><br/>[Black] 40 MPa")]
    PA_N2_RAW["<b>PA_N2_RAW</b> (XFMR_2 d2 ≥ 200 kPa)"]
    OUT_N2_TC(["To Subsystem 4: Ambient N2 [Black]"])

    %% O2 Line
    VP_O2["<b>VP_O2</b> (Turbo Pump @ 100 L | XFMR_1)"]
    BPR_O2["<b>BPR_O2</b> (40 MPa) -> Exterior Vent"]
    PA_S_O2["<b>PA_STORE_O2</b> (XFMR_5 d2)"]
    T_O2[("<b>T_O2 Tank</b><br/>[White] 40 MPa")]
    OUT_O2_AF(["To Subsystem 5: Tank O2 [White]"])

    %% H2 Line
    VP_H2["<b>VP_H2</b> (Turbo Pump @ 100 L | XFMR_1)"]
    BPR_H2["<b>BPR_H2</b> (40 MPa) -> Exterior Vent"]
    PA_S_H2["<b>PA_STORE_H2</b> (XFMR_5 d4)"]
    T_H2[("<b>T_H2 Tank</b><br/>[Red/Silver] 40 MPa")]
    OUT_H2_AF(["To Subsystem 5: Tank H2 [Red/Silver]"])

    %% CH4 Line
    VP_CH4["<b>VP_CH4</b> (Turbo Pump @ 100 L | XFMR_1)"]
    BPR_CH4["<b>BPR_CH4</b> (40 MPa) -> Exterior Vent"]
    PA_S_CH4["<b>PA_STORE_CH4</b> (XFMR_5 d3)"]
    T_CH4[("<b>T_CH4 Tank</b><br/>[Red] 40 MPa")]
    OUT_CH4_AF(["To Subsystem 5: Tank CH4 [Red]"])

    %% N2O Line (Dedicated PA_HTR_N2O + HTR_N2O)
    VP_N2O["<b>VP_N2O</b> (Turbo Pump @ 100 L | XFMR_1)"]
    PA_HTR_N2O["<b><u>PA_HTR_N2O</u></b> (Analyzer | XFMR_2 Batch lb)"]
    HTR_N2O["<b><u>HTR_N2O</u></b> (Heater 295-298 K | XFMR_2 Batch sbn)"]
    BPR_N2O["<b>BPR_N2O</b> (1.5 MPa) -> Exterior Vent"]
    T_N2O[("<b>T_N2O Tank</b><br/>[Green] 1.5 MPa")]
    OUT_N2O_AF(["To Subsystem 5: Tank N2O [Green]"])

    %% CO2 Line (Dedicated PA_HTR_CO2 + HTR_CO2)
    VP_CO2["<b>VP_CO2</b> (Turbo Pump @ 100 L | XFMR_1)"]
    PA_HTR_CO2["<b><u>PA_HTR_CO2</u></b> (Analyzer | XFMR_2 Batch lb)"]
    HTR_CO2["<b><u>HTR_CO2</u></b> (Heater 295-298 K | XFMR_2 Batch sbn)"]
    BPR_CO2["<b>BPR_CO2</b> (5.0 MPa) -> Exterior Vent"]
    T_CO2[("<b>T_CO2 Tank</b><br/>[Grey] 5.0 MPa")]

    %% Pol Line
    VP_POL["<b>VP_POL</b> (Turbo Pump @ 100 L | XFMR_1)"]
    BPR_POL["<b>BPR_POL</b> (1.5 MPa) -> Exterior Vent"]
    T_POL[("<b>T_POL Tank</b><br/>[Yellow] 1.5 MPa")]

    %% 0-5: N2 Connections
    IN_N2 -- "[Black]" --> VP_N2
    VP_N2 -- "[Black]" --> BPR_N2
    VP_N2 -- "[Black]" --> PA_S_N2
    PA_S_N2 -- "[Black]" --> N2_RAW
    N2_RAW -- "[Black]" --> PA_N2_RAW
    PA_N2_RAW -- "[Black]" --> OUT_N2_TC

    %% 6-10: O2 Connections
    IN_O2 -- "[White]" --> VP_O2
    VP_O2 -- "[White]" --> BPR_O2
    VP_O2 -- "[White]" --> PA_S_O2
    PA_S_O2 -- "[White]" --> T_O2
    T_O2 -- "[White]" --> OUT_O2_AF

    %% 11-15: H2 Connections
    IN_H2 -- "[Red/Silver]" --> VP_H2
    VP_H2 -- "[Red/Silver]" --> BPR_H2
    VP_H2 -- "[Red/Silver]" --> PA_S_H2
    PA_S_H2 -- "[Red/Silver]" --> T_H2
    T_H2 -- "[Red/Silver]" --> OUT_H2_AF

    %% 16-20: CH4 Connections
    IN_CH4 -- "[Red]" --> VP_CH4
    VP_CH4 -- "[Red]" --> BPR_CH4
    VP_CH4 -- "[Red]" --> PA_S_CH4
    PA_S_CH4 -- "[Red]" --> T_CH4
    T_CH4 -- "[Red]" --> OUT_CH4_AF

    %% 21-26: N2O Connections
    IN_N2O -- "[Green]" --> VP_N2O
    VP_N2O -- "[Green]" --> PA_HTR_N2O
    PA_HTR_N2O -- "[Green]" --> HTR_N2O
    HTR_N2O -- "[Green]" --> BPR_N2O
    HTR_N2O -- "[Green]" --> T_N2O
    T_N2O -- "[Green]" --> OUT_N2O_AF

    %% 27-31: CO2 Connections
    IN_CO2 -- "[Grey]" --> VP_CO2
    VP_CO2 -- "[Grey]" --> PA_HTR_CO2
    PA_HTR_CO2 -- "[Grey]" --> HTR_CO2
    HTR_CO2 -- "[Grey]" --> BPR_CO2
    HTR_CO2 -- "[Grey]" --> T_CO2

    %% 32-34: Pol Connections
    IN_POL -- "[Yellow]" --> VP_POL
    VP_POL -- "[Yellow]" --> BPR_POL
    VP_POL -- "[Yellow]" --> T_POL

    %% Boundary & Tank Node Styling
    style IN_N2 fill:#1c1c1c,stroke:#7f8c8d,stroke-width:3px,color:#fff
    style N2_RAW fill:#1c1c1c,stroke:#7f8c8d,stroke-width:3px,color:#fff
    style OUT_N2_TC fill:#1c1c1c,stroke:#7f8c8d,stroke-width:3px,color:#fff

    style IN_O2 fill:#3a3f44,stroke:#ecf0f1,stroke-width:3px,color:#fff
    style T_O2 fill:#3a3f44,stroke:#ecf0f1,stroke-width:3px,color:#fff
    style OUT_O2_AF fill:#3a3f44,stroke:#ecf0f1,stroke-width:3px,color:#fff

    style IN_H2 fill:#382628,stroke:#bdc3c7,stroke-width:3px,stroke-dasharray:6 4,color:#fff
    style T_H2 fill:#382628,stroke:#bdc3c7,stroke-width:3px,stroke-dasharray:6 4,color:#fff
    style OUT_H2_AF fill:#382628,stroke:#bdc3c7,stroke-width:3px,stroke-dasharray:6 4,color:#fff

    style IN_CH4 fill:#3d1c1c,stroke:#e74c3c,stroke-width:3px,color:#fff
    style T_CH4 fill:#3d1c1c,stroke:#e74c3c,stroke-width:3px,color:#fff
    style OUT_CH4_AF fill:#3d1c1c,stroke:#e74c3c,stroke-width:3px,color:#fff

    style IN_N2O fill:#1b3826,stroke:#2ecc71,stroke-width:3px,color:#fff
    style T_N2O fill:#1b3826,stroke:#2ecc71,stroke-width:3px,color:#fff
    style OUT_N2O_AF fill:#1b3826,stroke:#2ecc71,stroke-width:3px,color:#fff

    style IN_CO2 fill:#2c3034,stroke:#95a5a6,stroke-width:3px,color:#fff
    style T_CO2 fill:#2c3034,stroke:#95a5a6,stroke-width:3px,color:#fff

    style IN_POL fill:#3d3518,stroke:#f1c40f,stroke-width:3px,color:#fff
    style T_POL fill:#3d3518,stroke:#f1c40f,stroke-width:3px,color:#fff

    %% Pipe Link Colors
    linkStyle 0,1,2,3,4,5 stroke:#7f8c8d,stroke-width:3px
    linkStyle 6,7,8,9,10 stroke:#ecf0f1,stroke-width:3px
    linkStyle 11,12,13,14,15 stroke:#bdc3c7,stroke-width:3px,stroke-dasharray:6 4
    linkStyle 16,17,18,19,20 stroke:#e74c3c,stroke-width:3px
    linkStyle 21,22,23,24,25,26 stroke:#2ecc71,stroke-width:3px
    linkStyle 27,28,29,30,31 stroke:#95a5a6,stroke-width:3px
    linkStyle 32,33,34 stroke:#f1c40f,stroke-width:3px
```
