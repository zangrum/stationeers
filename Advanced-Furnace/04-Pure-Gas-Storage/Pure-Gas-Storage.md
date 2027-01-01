# 04 — Pure Gas Storage & Dedicated Heater Analyzers

* **Back to Master Architecture:** [Advanced-Furnace.md](../Advanced-Furnace.md)
* **Upstream:** [03-Filtration-Spine](../03-Filtration-Spine/Filtration-Spine.md) (7x filtered gas outputs)
* **Downstream:** [05-Bus-Storage-Heaters](../05-Bus-Storage-Heaters/Bus-Storage-Heaters.md), [06-Cold-Chiller](../06-Cold-Chiller/Cold-Chiller.md), [09-Injection-Manifold-Furnace](../09-Injection-Manifold-Furnace/Injection-Manifold-Furnace.md), and optionally [12-Heat-Exchanger](../12-Heat-Exchanger/HeatExhangerSubDiagram.md)
* **Safety Power (`BPR_*` relief):** [01-Safety-Power](../01-Safety-Power/Safety-Power.md)

## Overview & Hardware Purpose
* **High-Flow Turbo Volume Pumps (`VP_*` @ `100 L` on `XFMR_1` Orange):**
  * Seven `Kit (Turbo Volume Pump)` units (`VP_N2`, `VP_O2`, `VP_H2`, `VP_CH4`, `VP_N2O`, `VP_CO2`, `VP_POL` set to `100 L`) pull pure gas off each Filtration Unit's output stub, keeping filter output stubs near `~0 kPa` for maximum filtration throughput.
* **Dedicated Storage Line Pipe Analyzers & Heaters (`XFMR_2` Blue):**
  * **`<u>PA_HTR_N2O</u>` + `<u>HTR_N2O</u>`:** Dedicated Pipe Analyzer and Pipe Heater on the `[Green]` `N2O` storage header keeping `N2O` between **`295–298 K`** (`22–25 °C`) so it never liquefies inside pipes.
  * **`<u>PA_HTR_CO2</u>` + `<u>HTR_CO2</u>`:** Dedicated Pipe Analyzer and Pipe Heater on the `[Grey]` `CO2` storage header keeping `CO2` between **`295–298 K`** (`22–25 °C`) so it never liquefies inside pipes.
* **Dual Isolated `N2_RAW` Reserve Analyzers (`PA_N2_RAW` on `XFMR_2` Blue + `<u>PA_N2_RAW_HX</u>` on `XFMR_3` Purple):**
  * Both thermal controllers enforce a **`2,000 kPa` (`2.0 MPa`) `N2_RAW` reserve floor** before drawing fresh Nitrogen into `COOLER_LOOP` or `HX` so your base Nitrogen reserve never starves at cold startup—using two separate Pipe Analyzers so `XFMR_2` (**Blue**) and `XFMR_3` (**Purple**) remain 100% isolated.
* **Non-Blocking Tank Overfill Relief (`BPR_*` → Exterior Passive Vents):**
  * `BPR_N2`, `BPR_O2`, `BPR_H2`, `BPR_CH4` set to **`40,000 kPa` (`40 MPa`)**; `BPR_CO2` set to **`5,000 kPa` (`5.0 MPa`)**; `BPR_N2O` and `BPR_POL` set to **`1,500 kPa` (`1.5 MPa`)**.
* **Ice-Demand Storage Analyzers (`PA_STORE_*` on `XFMR_5` Yellow):**
  * `PA_STORE_N2` (`d1`), `PA_STORE_O2` (`d2`), `PA_STORE_CH4` (`d3`), and `PA_STORE_H2` (`d4`) feed live storage line pressures (`0–38 MPa`) to `Ice_Demand_Controller.ic10`.

---

## Subsystem 3 Build & Piping Diagram

```mermaid
flowchart LR
    IN_N2(["From Subsystem 2: N2 [Black]"])
    IN_O2(["From Subsystem 2: O2 [White]"])
    IN_H2(["From Subsystem 2: H2 [Red/Silver]"])
    IN_CH4(["From Subsystem 2: CH4 [Red]"])
    IN_N2O(["From Subsystem 2: N2O [Green]"])
    IN_CO2(["From Subsystem 2: CO2 [Grey]"])
    IN_POL(["From Subsystem 2: Pol [Yellow]"])

    VP_N2["<b>VP_N2</b> (Turbo 100 L | XFMR_1)"]
    VP_O2["<b>VP_O2</b> (Turbo 100 L | XFMR_1)"]
    VP_H2["<b>VP_H2</b> (Turbo 100 L | XFMR_1)"]
    VP_CH4["<b>VP_CH4</b> (Turbo 100 L | XFMR_1)"]
    VP_N2O["<b>VP_N2O</b> (Turbo 100 L | XFMR_1)"]
    VP_CO2["<b>VP_CO2</b> (Turbo 100 L | XFMR_1)"]
    VP_POL["<b>VP_POL</b> (Turbo 100 L | XFMR_1)"]

    PA_HTR_N2O["<b><u>PA_HTR_N2O</u></b> (XFMR_2 Batch lbn)"]
    HTR_N2O["<b><u>HTR_N2O</u></b> (Pipe Heater | XFMR_2)"]
    PA_HTR_CO2["<b><u>PA_HTR_CO2</u></b> (XFMR_2 Batch lbn)"]
    HTR_CO2["<b><u>HTR_CO2</u></b> (Pipe Heater | XFMR_2)"]

    T_N2[("<b>N2_RAW Tank</b> [Black] | 40 MPa")]
    T_O2[("<b>T_O2 Tank</b> [White] | 40 MPa")]
    T_H2[("<b>T_H2 Tank</b> [Red/Silver] | 40 MPa")]
    T_CH4[("<b>T_CH4 Tank</b> [Red] | 40 MPa")]
    T_N2O[("<b>T_N2O Tank</b> [Green] | 1.5 MPa")]
    T_CO2[("<b>T_CO2 Tank</b> [Grey] | 5.0 MPa")]
    T_POL[("<b>T_POL Tank</b> [Yellow] | 1.5 MPa")]

    BPR_N2["<b>BPR_N2</b> (40 MPa) -> Vent"]
    BPR_O2["<b>BPR_O2</b> (40 MPa) -> Vent"]
    BPR_H2["<b>BPR_H2</b> (40 MPa) -> Vent"]
    BPR_CH4["<b>BPR_CH4</b> (40 MPa) -> Vent"]
    BPR_N2O["<b>BPR_N2O</b> (1.5 MPa) -> Vent"]
    BPR_CO2["<b>BPR_CO2</b> (5.0 MPa) -> Vent"]
    BPR_POL["<b>BPR_POL</b> (1.5 MPa) -> Vent"]

    PA_N2["<b>PA_STORE_N2</b> (XFMR_5 d1)<br/>+ <b>PA_N2_RAW</b> (XFMR_2 d2)<br/>+ <b><u>PA_N2_RAW_HX</u></b> (XFMR_3 lbn)"]
    PA_O2["<b>PA_STORE_O2</b> (XFMR_5 d2)"]
    PA_H2["<b>PA_STORE_H2</b> (XFMR_5 d4)"]
    PA_CH4["<b>PA_STORE_CH4</b> (XFMR_5 d3)"]

    OUT_N2(["To Subsystem 4 & HX:<br/>N2_RAW ≥ 4,000 kPa [Black]"])
    OUT_O2(["To Subsystem 5: O2 [White]"])
    OUT_H2(["To Subsystem 5: H2 [Red/Silver]"])
    OUT_CH4(["To Subsystem 5: CH4 [Red]"])
    OUT_N2O(["To Subsystem 5: N2O [Green]"])

    %% Links 0-6: Filter Outputs -> Turbo Volume Pumps
    IN_N2 -- "[Black]" --> VP_N2
    IN_O2 -- "[White]" --> VP_O2
    IN_H2 -- "[Red/Silver]" --> VP_H2
    IN_CH4 -- "[Red]" --> VP_CH4
    IN_N2O -- "[Green]" --> VP_N2O
    IN_CO2 -- "[Grey]" --> VP_CO2
    IN_POL -- "[Yellow]" --> VP_POL

    %% Links 7-15: Pumps -> Tanks (with dedicated Analyzers + Heaters on N2O & CO2)
    VP_N2 -- "[Black]" --> T_N2
    VP_O2 -- "[White]" --> T_O2
    VP_H2 -- "[Red/Silver]" --> T_H2
    VP_CH4 -- "[Red]" --> T_CH4
    VP_N2O -- "[Green]" --> PA_HTR_N2O
    PA_HTR_N2O -- "[Green]" --> HTR_N2O
    HTR_N2O -- "[Green]" --> T_N2O
    VP_CO2 -- "[Grey]" --> PA_HTR_CO2
    PA_HTR_CO2 -- "[Grey]" --> HTR_CO2
    HTR_CO2 -- "[Grey]" --> T_CO2
    VP_POL -- "[Yellow]" --> T_POL

    %% Links 18-24: Tanks -> Overfill BPRs
    T_N2 -- "[Black]" --> BPR_N2
    T_O2 -- "[White]" --> BPR_O2
    T_H2 -- "[Red/Silver]" --> BPR_H2
    T_CH4 -- "[Red]" --> BPR_CH4
    T_N2O -- "[Green]" --> BPR_N2O
    T_CO2 -- "[Grey]" --> BPR_CO2
    T_POL -- "[Yellow]" --> BPR_POL

    %% Links 25-33: Tanks -> Demand Sensors & Downstream Subsystems
    T_N2 -- "[Black]" --> PA_N2
    PA_N2 -- "[Black]" --> OUT_N2
    T_O2 -- "[White]" --> PA_O2
    PA_O2 -- "[White]" --> OUT_O2
    T_H2 -- "[Red/Silver]" --> PA_H2
    PA_H2 -- "[Red/Silver]" --> OUT_H2
    T_CH4 -- "[Red]" --> PA_CH4
    PA_CH4 -- "[Red]" --> OUT_CH4
    T_N2O -- "[Green]" --> OUT_N2O

    %% Node Styling
    style T_N2 fill:#1c1c1c,stroke:#7f8c8d,stroke-width:3px,color:#fff
    style T_O2 fill:#3a3f44,stroke:#ecf0f1,stroke-width:3px,color:#fff
    style T_H2 fill:#382628,stroke:#bdc3c7,stroke-width:3px,stroke-dasharray:6 4,color:#fff
    style T_CH4 fill:#3d1c1c,stroke:#e74c3c,stroke-width:3px,color:#fff
    style T_N2O fill:#1b3826,stroke:#2ecc71,stroke-width:3px,color:#fff
    style T_CO2 fill:#2c3034,stroke:#95a5a6,stroke-width:3px,color:#fff
    style T_POL fill:#3d3518,stroke:#f1c40f,stroke-width:3px,color:#fff

    %% Pipe Colors
    linkStyle 0,7,18,25,26 stroke:#7f8c8d,stroke-width:3px
    linkStyle 1,8,19,27,28 stroke:#ecf0f1,stroke-width:3px
    linkStyle 2,9,20,29,30 stroke:#bdc3c7,stroke-width:3px,stroke-dasharray:6 4
    linkStyle 3,10,21,31,32 stroke:#e74c3c,stroke-width:3px
    linkStyle 4,11,12,13,22,33 stroke:#2ecc71,stroke-width:3px
    linkStyle 5,14,15,16,23 stroke:#95a5a6,stroke-width:3px
    linkStyle 6,17,24 stroke:#f1c40f,stroke-width:3px
```

---

## Wiring Domain Map (Shared Physical Tank Farm)
*Never join different colored wire buses together at the tank farm — each device connects only to its own transformer domain:*

| Wire Color / Domain | Devices Mounted Here | Reference |
| :--- | :--- | :--- |
| **`XFMR_1` (Orange)** | `VP_N2`, `VP_O2`, `VP_H2`, `VP_CH4`, `VP_N2O`, `VP_CO2`, `VP_POL` (`100 L` Turbo) | [03-Filtration-Spine](../03-Filtration-Spine/Filtration-Spine.md) |
| **`XFMR_2` (Blue)** | `PA_N2_RAW`, `PA_HTR_N2O`, `HTR_N2O`, `PA_HTR_CO2`, `HTR_CO2` | [05-Bus-Storage-Heaters](../05-Bus-Storage-Heaters/Bus-Storage-Heaters.md) / [06-Cold-Chiller](../06-Cold-Chiller/Cold-Chiller.md) |
| **`XFMR_3` (Purple)** *(optional HX)* | `PA_N2_RAW_HX` | [12-Heat-Exchanger](../12-Heat-Exchanger/HeatExhangerSubDiagram.md) |
| **`XFMR_4` (Green)** | Duplicate `PA_DISP_HOT`, `PA_DISP_COLD` *(for `IC_FURN` `PR_HOT`/`PR_COLD` gating)* | [09-Injection-Manifold-Furnace](../09-Injection-Manifold-Furnace/Injection-Manifold-Furnace.md) |
| **`XFMR_5` (Yellow)** | `PA_STORE_N2`, `PA_STORE_O2`, `PA_STORE_CH4`, `PA_STORE_H2` | [02-Ice-And-Base-Waste](../02-Ice-And-Base-Waste/Ice-And-Base-Waste.md) |
| **`XFMR_6` (Pink)** | All 9x `PA_DISP_*` + 18 tank-farm LEDs (`9x LED_GAS_*` + `9x LED_PRESS_*`) | [10-Gas-Telemetry](../10-Gas-Telemetry/Gas_Telemetry_Displays.md) |
| **Safety APC (Bronze)** | All 7x overfill `BPR_*` regulators *(no Labeller names required)* | [01-Safety-Power](../01-Safety-Power/Safety-Power.md) |
