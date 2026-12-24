# Stationeers Advanced Furnace & Gas Conditioning System

## Overview & Documentation Index
This document covers the **piping topology**, **gas color coding**, and **subsystem architecture** for the **Advanced Furnace & Gas Conditioning System** (post-Gases Update: **Methane + Hydrogen**).

* **Wiring & Transformer Isolation:** See [New-Advanced-Furnace-Wiring.md](./New-Advanced-Furnace-Wiring.md) for data/power isolation transformers (`XFMR_1`–`XFMR_5`), duplicate Pipe Analyzers, and pinouts.
* **Bill of Materials & Pre-Build Prep:** See [BillOfMaterials.md](./BillOfMaterials.md) and [PreparingForAdvanceFurnace.md](./PreparingForAdvanceFurnace.md).
* **IC10 Automation Scripts & Sub-Assembly Guides:**
  * **Filtration Spine Controller:** [FiltrationSpineController.md](./FiltrationSpineController.md) (`Filtration_7Unit.ic10`)
  * **Thermal Conditioning & Bus Anti-Liquefaction Controller:** [Cooler_BusHeater.md](./Cooler_BusHeater.md) (`Cooler_BusHeater.ic10`)
  * **Storage-Balanced Ice Demand & Crusher Controller:** [IceDemandController.md](./IceDemandController.md) (`Ice_Demand_Controller.ic10`)
  * **Counterflow Heat Exchanger Sub-Assembly:** [HeatExhangerSubDiagram.md](./HeatExhangerSubDiagram.md) (`HX_Controller.ic10`)
  * **Input Manifold Safety Guard:** [InputManifoldProtection.md](./InputManifoldProtection.md) (`AF_Manifold_Guard.ic10`)
  * **Alloy Recipe & 4-LED Telemetry Controller:** [AF_Recipe_Controller.md](./AF_Recipe_Controller.md) (`AF_Recipe_Controller.ic10`)

> **Diagram Convention:** Any component name **<u>underlined</u>** in the diagrams below **must** be named with a **Labeller** using that exact case-sensitive string so IC10 batch instructions (`lb` / `sbn`) can target it.

---

## Master System Overview Diagram (Cross-Subsystem Pipe Runs)

```mermaid
flowchart TD
    SYS_1["<b>1. Actively Cooled 100 kPa N2 Furnace Chamber</b><br/>(Advanced Furnace, PR/BPR 100-105 kPa, VP_CHAMBER + 1x Medium Radiator & <u>F_PUMP</u>)"]
    SYS_2["<b>2. Filtration Spine & Ice Feed</b><br/>(VEND_ICE + <u>ICE_CRUSHER</u> + MIX_BUS + 7x Filtration)"]
    SYS_3["<b>3. Pure Gas Storage System</b><br/>(7x Turbo Volume Pumps, Overflow BPRs, Heaters & High-Pressure Tanks)"]
    SYS_4["<b>4. Nitrogen Thermal Conditioning</b><br/>(Counterflow HX Sub-Assembly, Closed-Loop Batch Cooler, <u>PA_N2_HOT</u> & <u>PA_N2_COLD</u>)"]
    SYS_5["<b>5. Furnace Injection Manifold</b><br/>(6x PR_* -> 1-Pipe 10L Stubs + <u>PA_STUB_*</u> -> 6x Valves -> AF_IN)"]

    %% 0: Furnace Exhaust -> Thermal Conditioning (Purple)
    SYS_1 -- "Hot Exhaust [Purple]" --> SYS_4

    %% 1: Cooled Exhaust -> Filtration Spine (Brown)
    SYS_4 -- "Cooled Exhaust ≤ 350 K [Brown]" --> SYS_2

    %% 2-8: 7 Filtered Gas Lines -> Pure Gas Storage (Individual Gas Colors)
    SYS_2 -- "Filtered N2 [Black]" --> SYS_3
    SYS_2 -- "Filtered O2 [White]" --> SYS_3
    SYS_2 -- "Filtered H2 [Red/Silver]" --> SYS_3
    SYS_2 -- "Filtered CH4 [Red]" --> SYS_3
    SYS_2 -- "Filtered N2O [Green]" --> SYS_3
    SYS_2 -- "Filtered CO2 [Grey]" --> SYS_3
    SYS_2 -- "Filtered Pol (X) [Yellow]" --> SYS_3

    %% 9: Ambient N2 Buffer -> Thermal Conditioning (Black)
    SYS_3 -- "Ambient N2 Buffer Feed [Black]" --> SYS_4

    %% 10-13: 4 Tank-Pressure Process Gases -> Furnace Injection Manifold PR_*
    SYS_3 -- "Tank O2 [White]" --> SYS_5
    SYS_3 -- "Tank CH4 [Red]" --> SYS_5
    SYS_3 -- "Tank H2 [Red/Silver]" --> SYS_5
    SYS_3 -- "Tank N2O [Green]" --> SYS_5

    %% 14-15: 2 Tank-Pressure Thermal N2 Feeds -> Furnace Injection Manifold PR_*
    SYS_4 -- "Tank Hot N2 [Black/Red]" --> SYS_5
    SYS_4 -- "Tank Cold N2 [Black/Blue]" --> SYS_5

    %% 16: Combined Injection Charge -> Furnace Chamber (Orange)
    SYS_5 -- "Injected Charge [Orange]" --> SYS_1

    %% Subsystem Block Styling
    style SYS_1 fill:#1e242b,stroke:#6c7a89,stroke-width:3px,color:#fff
    style SYS_2 fill:#25221e,stroke:#e67e22,stroke-width:3px,color:#fff
    style SYS_3 fill:#1e2b22,stroke:#2ecc71,stroke-width:3px,color:#fff
    style SYS_4 fill:#1b2838,stroke:#3498db,stroke-width:3px,color:#fff
    style SYS_5 fill:#2d1f14,stroke:#e67e22,stroke-width:3px,color:#fff

    %% Cross-System Pipe Line Colors (1-to-1 Indexed 0 to 16)
    linkStyle 0 stroke:#9b59b6,stroke-width:3px
    linkStyle 1 stroke:#a0522d,stroke-width:3px
    linkStyle 2 stroke:#7f8c8d,stroke-width:3px
    linkStyle 3 stroke:#ecf0f1,stroke-width:3px
    linkStyle 4 stroke:#bdc3c7,stroke-width:3px,stroke-dasharray:6 4
    linkStyle 5 stroke:#e74c3c,stroke-width:3px
    linkStyle 6 stroke:#2ecc71,stroke-width:3px
    linkStyle 7 stroke:#95a5a6,stroke-width:3px
    linkStyle 8 stroke:#f1c40f,stroke-width:3px
    linkStyle 9 stroke:#7f8c8d,stroke-width:3px
    linkStyle 10 stroke:#ecf0f1,stroke-width:3px
    linkStyle 11 stroke:#e74c3c,stroke-width:3px
    linkStyle 12 stroke:#bdc3c7,stroke-width:3px,stroke-dasharray:6 4
    linkStyle 13 stroke:#2ecc71,stroke-width:3px
    linkStyle 14 stroke:#e74c3c,stroke-width:3px,stroke-dasharray:6 4
    linkStyle 15 stroke:#3498db,stroke-width:3px,stroke-dasharray:6 4
    linkStyle 16 stroke:#e67e22,stroke-width:3px
```

---

## Subsystem 1: Actively Cooled `100–105 kPa` Nitrogen Furnace Chamber (Luna)

* **Why `100 kPa` Cooled Nitrogen Protects Chutes & Wires:** In a `0 kPa` vacuum, convection is zero—so chutes and wires inside the cell cannot shed radiant heat absorbed from the `1,900 K` Advanced Furnace. Pressurizing the welded 1-cell steel frame cavity (`8,000 L`) to **`100 kPa` (`~330 mol`) of continuously cooled Nitrogen (`20–40 °C`)** gives chutes and cables active convective heat transfer into the cool Nitrogen blanket, preventing thermal meltdowns indefinitely.
* **Pressure & Thermal Expansion Regulation (`100–105 kPa` Deadband):**
  * **Exterior Buffer Tank (`N2_CHAMBER`):** Small Insulated Tank pre-charged to **`2,000–5,000 kPa`** with `20 °C` (`293 K`) Nitrogen (`[Black]`).
  * **Fill Regulator (`PR_CHAMBER`):** Pressure Regulator set to **`100 kPa`** feeding from `N2_CHAMBER` into `P_VENT_IN`.
  * **Thermal Relief Regulator (`BPR_CHAMBER`):** Back-Pressure Regulator set to **`105 kPa`** bleeding expanded warm Nitrogen from `P_VENT_OUT` back into `N2_CHAMBER` (`5 kPa` deadband prevents regulator oscillation).
* **Continuous Active Heat Rejection (`VP_CHAMBER` Turbo Pump + `1x Medium Radiator`):**
  * **Circulation Turbo Pump (`VP_CHAMBER`):** **Turbo Volume Pump** (`Kit (Turbo Volume Pump)`, `100 L` max) set to **`20–30 L`** (wired to constant power on `Red`) continuously drawing warm Nitrogen out of `P_VENT_OUT`, pushing it through **`RAD_CHAMBER` (`1x Kit (Medium Radiator)` in Luna's `0 kPa` vacuum)**, and returning chilled `~20 °C` Nitrogen into `P_VENT_IN`.
  * **Hardware Hardening:** Mount the **Advanced Furnace** flush against the welded steel frame wall so chutes exit the cell immediately, and use **`Cable Coil (Heavy)`** exclusively inside the cell.

```mermaid
flowchart LR
    IN_MANIFOLD(["From Sub-System 5:<br/>Injected Charge [Orange]"])
    AF["<b>Advanced Furnace</b><br/>(Inside 1-Cell Welded Steel Frame)"]
    F_PUMP["<b><u>F_PUMP</u></b><br/>(Turbo Volume Pump @ 100 L)"]
    OUT_HX(["To Sub-System 4:<br/>Hot Exhaust [Purple]"])

    P_VENT_IN["<b>P_VENT_IN</b><br/>(Cool N2 Return Vent)"]
    P_VENT_OUT["<b>P_VENT_OUT</b><br/>(Warm N2 Extraction Vent)"]
    N2_CHAMBER[("<b>N2_CHAMBER Tank</b><br/>[Black] 2,000-5,000 kPa @ 20°C")]
    PR_CHAMBER["<b>PR_CHAMBER</b><br/>(Pressure Reg @ 100 kPa)"]
    BPR_CHAMBER["<b>BPR_CHAMBER</b><br/>(Back-Pressure Reg @ 105 kPa)"]
    VP_CHAMBER["<b>VP_CHAMBER</b><br/>(Turbo Volume Pump @ 20-30 L)"]
    RAD_CHAMBER["<b>RAD_CHAMBER</b><br/>(1x Medium Radiator in Luna Vacuum)"]

    %% Links 0-2: Furnace Charge & Exhaust
    IN_MANIFOLD -- "[Orange]" --> AF
    AF -- "[Purple]" --> F_PUMP
    F_PUMP -- "[Purple]" --> OUT_HX

    %% Links 3-6: Closed-Loop 100-105 kPa Pressure Regulation
    N2_CHAMBER -- "[Black]" --> PR_CHAMBER
    PR_CHAMBER -- "Fill @ 100 kPa [Black]" --> P_VENT_IN
    P_VENT_OUT -- "Expand > 105 kPa [Black]" --> BPR_CHAMBER
    BPR_CHAMBER -- "[Black]" --> N2_CHAMBER

    %% Links 7-9: Continuous Active Radiator Cooling Loop
    P_VENT_OUT -- "Warm N2 [Black]" --> VP_CHAMBER
    VP_CHAMBER -- "[Black]" --> RAD_CHAMBER
    RAD_CHAMBER -- "Chilled ~20°C N2 [Black]" --> P_VENT_IN

    %% Boundary & Machine Node Styling
    style IN_MANIFOLD fill:#3d2817,stroke:#e67e22,stroke-width:3px,color:#fff
    style AF fill:#1e242b,stroke:#e67e22,stroke-width:3px,color:#fff
    style OUT_HX fill:#2b1b36,stroke:#9b59b6,stroke-width:3px,color:#fff
    style N2_CHAMBER fill:#1c1c1c,stroke:#7f8c8d,stroke-width:3px,color:#fff
    style RAD_CHAMBER fill:#16222f,stroke:#3498db,stroke-width:3px,color:#fff

    %% Pipe Link Colors
    linkStyle 0 stroke:#e67e22,stroke-width:3px
    linkStyle 1,2 stroke:#9b59b6,stroke-width:3px
    linkStyle 3,4,5,6,7,8,9 stroke:#7f8c8d,stroke-width:3px
```

---

## Subsystem 2: Main Gas Filtration Spine & Automated Ice Feed (`MIX_BUS`)

Includes `VEND_ICE` (Refrigerated Vending Machine feeding `<u>ICE_CRUSHER</u>` via chute), `MIX_BUS_BUF` (absorbs Ice Crusher molar spikes), `HEATER_BUS` (`293–295 K`), three isolated duplicate Pipe Analyzers (`PA_MIX_BUS`, `<u>PA_MIX_BUS_HX</u>`, `PA_MIX_BUS_ICE`), `COND_BUS` (liquid drain), `BPR_BUS` (`1,500 kPa` emergency relief vent), and plain `WASTE_BUS` circulation.

```mermaid
flowchart TD
    VEND_ICE["<b>VEND_ICE</b><br/>(Refrigerated Vending Machine)"]
    ICE["<b><u>ICE_CRUSHER</u></b><br/>(Auto-Idle & Throttled > 1,000 kPa)"]
    IN_HX(["From Sub-System 4:<br/>Cooled Exhaust ≤ 350 K [Brown]"])

    MIX_BUS["<b>MIX_BUS</b><br/>([Brown] Parallel Insulated Header)"]
    MIX_BUS_BUF[("<b>MIX_BUS_BUF</b><br/>(Small Insulated Buffer Tank)")]
    HEATER_BUS["<b>HEATER_BUS</b><br/>(Pipe Heater 293-295 K)"]
    PA_MIX_BUS["<b>PA_MIX_BUS</b><br/>(Analyzer #1 - XFMR_2)"]
    PA_MIX_BUS_HX["<b><u>PA_MIX_BUS_HX</u></b><br/>(Analyzer #2 - XFMR_3)"]
    PA_MIX_BUS_ICE["<b>PA_MIX_BUS_ICE</b><br/>(Analyzer #3 - XFMR_5)"]
    COND_BUS["<b>COND_BUS</b><br/>(Condensation Valve -> Liquid Drain)"]
    BPR_BUS["<b>BPR_BUS</b><br/>(Emergency Relief @ 1,500 kPa -> Vent)"]
    WASTE_BUS["<b>WASTE_BUS</b><br/>([Yellow] Plain Unfiltered Return Loop)"]

    F_N2["<b>Filtration 1: N2</b>"]
    F_O2["<b>Filtration 2: O2</b>"]
    F_H2["<b>Filtration 3: H2</b>"]
    F_CH4["<b>Filtration 4: CH4</b>"]
    F_N2O["<b>Filtration 5: N2O</b>"]
    F_CO2["<b>Filtration 6: CO2</b>"]
    F_POL["<b>Filtration 7: Pol (X)</b>"]

    OUT_N2(["To Sub-System 3: N2 [Black]"])
    OUT_O2(["To Sub-System 3: O2 [White]"])
    OUT_H2(["To Sub-System 3: H2 [Red/Silver]"])
    OUT_CH4(["To Sub-System 3: CH4 [Red]"])
    OUT_N2O(["To Sub-System 3: N2O [Green]"])
    OUT_CO2(["To Sub-System 3: CO2 [Grey]"])
    OUT_POL(["To Sub-System 3: Pol [Yellow]"])

    %% Link 0: Chute Feed from Refrigerated Vending Machine
    VEND_ICE -. "Ice Chute" .-> ICE

    %% Links 1-9: Bus Conditioning, Buffer & Failsafes
    ICE -- "[Brown]" --> MIX_BUS
    IN_HX -- "[Brown]" --> MIX_BUS
    MIX_BUS -- "[Brown]" --> MIX_BUS_BUF
    MIX_BUS -- "[Brown]" --> HEATER_BUS
    MIX_BUS -- "[Brown]" --> PA_MIX_BUS
    MIX_BUS -- "[Brown]" --> PA_MIX_BUS_HX
    MIX_BUS -- "[Brown]" --> PA_MIX_BUS_ICE
    MIX_BUS -- "[Brown]" --> COND_BUS
    MIX_BUS -- "[Brown]" --> BPR_BUS

    %% Links 10-16: Parallel MIX_BUS Feeds -> All 7 Intakes
    MIX_BUS -- "[Brown]" --> F_N2
    MIX_BUS -- "[Brown]" --> F_O2
    MIX_BUS -- "[Brown]" --> F_H2
    MIX_BUS -- "[Brown]" --> F_CH4
    MIX_BUS -- "[Brown]" --> F_N2O
    MIX_BUS -- "[Brown]" --> F_CO2
    MIX_BUS -- "[Brown]" --> F_POL

    %% Links 17-24: All 7 Unfiltered Exhausts -> Plain WASTE_BUS -> MIX_BUS
    F_N2 -- "Unfiltered [Yellow]" --> WASTE_BUS
    F_O2 -- "Unfiltered [Yellow]" --> WASTE_BUS
    F_H2 -- "Unfiltered [Yellow]" --> WASTE_BUS
    F_CH4 -- "Unfiltered [Yellow]" --> WASTE_BUS
    F_N2O -- "Unfiltered [Yellow]" --> WASTE_BUS
    F_CO2 -- "Unfiltered [Yellow]" --> WASTE_BUS
    F_POL -- "Unfiltered [Yellow]" --> WASTE_BUS
    WASTE_BUS -- "Direct Loop [Yellow]" --> MIX_BUS

    %% Links 25-31: Filtered Outputs -> Storage Turbo Volume Pumps
    F_N2 -- "[Black]" --> OUT_N2
    F_O2 -- "[White]" --> OUT_O2
    F_H2 -- "[Red/Silver]" --> OUT_H2
    F_CH4 -- "[Red]" --> OUT_CH4
    F_N2O -- "[Green]" --> OUT_N2O
    F_CO2 -- "[Grey]" --> OUT_CO2
    F_POL -- "[Yellow]" --> OUT_POL

    %% Boundary & Pipe Node Styling
    style VEND_ICE fill:#16222f,stroke:#3498db,stroke-width:3px,color:#fff
    style IN_HX fill:#332216,stroke:#a0522d,stroke-width:3px,color:#fff
    style MIX_BUS fill:#332216,stroke:#a0522d,stroke-width:3px,color:#fff
    style MIX_BUS_BUF fill:#332216,stroke:#a0522d,stroke-width:3px,color:#fff
    style WASTE_BUS fill:#3d3518,stroke:#f1c40f,stroke-width:3px,color:#fff
    style OUT_N2 fill:#1c1c1c,stroke:#7f8c8d,stroke-width:3px,color:#fff
    style OUT_O2 fill:#3a3f44,stroke:#ecf0f1,stroke-width:3px,color:#fff
    style OUT_H2 fill:#382628,stroke:#bdc3c7,stroke-width:3px,stroke-dasharray:6 4,color:#fff
    style OUT_CH4 fill:#3d1c1c,stroke:#e74c3c,stroke-width:3px,color:#fff
    style OUT_N2O fill:#1b3826,stroke:#2ecc71,stroke-width:3px,color:#fff
    style OUT_CO2 fill:#2c3034,stroke:#95a5a6,stroke-width:3px,color:#fff
    style OUT_POL fill:#3d3518,stroke:#f1c40f,stroke-width:3px,color:#fff

    %% Pipe Link Colors (1-to-1 Indexed 0 to 31)
    linkStyle 0 stroke:#3498db,stroke-width:3px,stroke-dasharray:5 5
    linkStyle 1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16 stroke:#a0522d,stroke-width:3px
    linkStyle 17,18,19,20,21,22,23,24,31 stroke:#f1c40f,stroke-width:3px
    linkStyle 25 stroke:#7f8c8d,stroke-width:3px
    linkStyle 26 stroke:#ecf0f1,stroke-width:3px
    linkStyle 27 stroke:#bdc3c7,stroke-width:3px,stroke-dasharray:6 4
    linkStyle 28 stroke:#e74c3c,stroke-width:3px
    linkStyle 29 stroke:#2ecc71,stroke-width:3px
    linkStyle 30 stroke:#95a5a6,stroke-width:3px
```

---

## Subsystem 3: Pure Gas Storage System

*High-pressure gas trunks (`T_O2`, `T_H2`, `T_CH4`, `T_N2O`) run directly at full tank pressure across your walkway to **Subsystem 5**, where all Pressure Regulators (`PR_*`) mount immediately upstream of the `1-Pipe (10 L)` metering stubs.*

```mermaid
flowchart LR
    %% Incoming Filtered Lines from Sub-System 2
    IN_N2(["From Sub-System 2: N2 [Black]"])
    IN_O2(["From Sub-System 2: O2 [White]"])
    IN_H2(["From Sub-System 2: H2 [Red/Silver]"])
    IN_CH4(["From Sub-System 2: CH4 [Red]"])
    IN_N2O(["From Sub-System 2: N2O [Green]"])
    IN_CO2(["From Sub-System 2: CO2 [Grey]"])
    IN_POL(["From Sub-System 2: Pol [Yellow]"])

    %% N2 Line
    VP_N2["<b>VP_N2</b> (Turbo Pump @ 100 L)"]
    BPR_N2["<b>BPR_N2</b> (40 MPa) -> Vent"]
    PA_S_N2["<b>PA_STORE_N2</b> (XFMR_5)"]
    N2_RAW[("<b>N2_RAW Tank</b><br/>[Black] 40 MPa")]
    OUT_N2_TC(["To Sub-System 4: Ambient N2 [Black]"])

    %% O2 Line
    VP_O2["<b>VP_O2</b> (Turbo Pump @ 100 L)"]
    BPR_O2["<b>BPR_O2</b> (40 MPa) -> Vent"]
    PA_S_O2["<b>PA_STORE_O2</b> (XFMR_5)"]
    T_O2[("<b>O2 Tank</b><br/>[White] 40 MPa")]
    OUT_O2_AF(["To Sub-System 5: Tank O2 [White]"])

    %% H2 Line
    VP_H2["<b>VP_H2</b> (Turbo Pump @ 100 L)"]
    BPR_H2["<b>BPR_H2</b> (40 MPa) -> Vent"]
    PA_S_H2["<b>PA_STORE_H2</b> (XFMR_5)"]
    T_H2[("<b>H2 Tank</b><br/>[Red/Silver] 40 MPa")]
    OUT_H2_AF(["To Sub-System 5: Tank H2 [Red/Silver]"])

    %% CH4 Line
    VP_CH4["<b>VP_CH4</b> (Turbo Pump @ 100 L)"]
    BPR_CH4["<b>BPR_CH4</b> (40 MPa) -> Vent"]
    PA_S_CH4["<b>PA_STORE_CH4</b> (XFMR_5)"]
    T_CH4[("<b>CH4 Tank</b><br/>[Red] 40 MPa")]
    OUT_CH4_AF(["To Sub-System 5: Tank CH4 [Red]"])

    %% N2O Line
    VP_N2O["<b>VP_N2O</b> (Turbo Pump @ 100 L)"]
    HTR_N2O["<b><u>HTR_N2O</u></b> (Pipe Heater ≥ 295 K)"]
    BPR_N2O["<b>BPR_N2O</b> (1.5 MPa) -> Vent"]
    T_N2O[("<b>N2O Tank</b><br/>[Green] 1.5 MPa")]
    OUT_N2O_AF(["To Sub-System 5: Tank N2O [Green]"])

    %% CO2 Line
    VP_CO2["<b>VP_CO2</b> (Turbo Pump @ 100 L)"]
    HTR_CO2["<b><u>HTR_CO2</u></b> (Pipe Heater ≥ 295 K)"]
    BPR_CO2["<b>BPR_CO2</b> (5.0 MPa) -> Vent"]
    T_CO2[("<b>CO2 Tank</b><br/>[Grey] 5.0 MPa")]

    %% Pol Line
    VP_POL["<b>VP_POL</b> (Turbo Pump @ 100 L)"]
    BPR_POL["<b>BPR_POL</b> (1.5 MPa) -> Vent"]
    T_POL[("<b>Pol (X) Tank</b><br/>[Yellow] 1.5 MPa")]

    %% 0-4: N2 Connections
    IN_N2 -- "[Black]" --> VP_N2
    VP_N2 -- "[Black]" --> BPR_N2
    VP_N2 -- "[Black]" --> PA_S_N2
    PA_S_N2 -- "[Black]" --> N2_RAW
    N2_RAW -- "[Black]" --> OUT_N2_TC

    %% 5-9: O2 Connections
    IN_O2 -- "[White]" --> VP_O2
    VP_O2 -- "[White]" --> BPR_O2
    VP_O2 -- "[White]" --> PA_S_O2
    PA_S_O2 -- "[White]" --> T_O2
    T_O2 -- "[White]" --> OUT_O2_AF

    %% 10-14: H2 Connections
    IN_H2 -- "[Red/Silver]" --> VP_H2
    VP_H2 -- "[Red/Silver]" --> BPR_H2
    VP_H2 -- "[Red/Silver]" --> PA_S_H2
    PA_S_H2 -- "[Red/Silver]" --> T_H2
    T_H2 -- "[Red/Silver]" --> OUT_H2_AF

    %% 15-19: CH4 Connections
    IN_CH4 -- "[Red]" --> VP_CH4
    VP_CH4 -- "[Red]" --> BPR_CH4
    VP_CH4 -- "[Red]" --> PA_S_CH4
    PA_S_CH4 -- "[Red]" --> T_CH4
    T_CH4 -- "[Red]" --> OUT_CH4_AF

    %% 20-24: N2O Connections
    IN_N2O -- "[Green]" --> VP_N2O
    VP_N2O -- "[Green]" --> HTR_N2O
    HTR_N2O -- "[Green]" --> BPR_N2O
    HTR_N2O -- "[Green]" --> T_N2O
    T_N2O -- "[Green]" --> OUT_N2O_AF

    %% 25-28: CO2 Connections
    IN_CO2 -- "[Grey]" --> VP_CO2
    VP_CO2 -- "[Grey]" --> HTR_CO2
    HTR_CO2 -- "[Grey]" --> BPR_CO2
    HTR_CO2 -- "[Grey]" --> T_CO2

    %% 29-31: Pol Connections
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
    linkStyle 0,1,2,3,4 stroke:#7f8c8d,stroke-width:3px
    linkStyle 5,6,7,8,9 stroke:#ecf0f1,stroke-width:3px
    linkStyle 10,11,12,13,14 stroke:#bdc3c7,stroke-width:3px,stroke-dasharray:6 4
    linkStyle 15,16,17,18,19 stroke:#e74c3c,stroke-width:3px
    linkStyle 20,21,22,23,24 stroke:#2ecc71,stroke-width:3px
    linkStyle 25,26,27,28 stroke:#95a5a6,stroke-width:3px
    linkStyle 29,30,31 stroke:#f1c40f,stroke-width:3px
```

---

## Subsystem 4: Nitrogen Thermal Conditioning (Closed-Loop Batch Chiller & Tank Analyzers)

* **`PA_N2_RAW` (`d2`) + `PR_COOLER` (`d5`) Batch Chiller (`18 °C` / `291 K` Guaranteed):**
  * **`PA_N2_RAW` (`d2` on `XFMR_2` Blue)** monitors the `[Black]` `N2_RAW` supply line upstream of `PR_COOLER`, ensuring at least `200 kPa` is available before admitting a batch.
  * **`PR_COOLER` (`d5`, set to `4,000 kPa`)** switches `On = 1` to fill **`COOLER_LOOP`** to `3,500 kPa`, then switches `On = 0` (acting as a shutoff/check valve) while `COOLER` recirculates the batch (`COOLER` Output → `PA_COOL_LOOP` `d0` → `COOLER` Input) until `PA_COOL_LOOP ≤ 291 K` (`18 °C`).
  * Once `≤ 291 K`, **`<u>PUMP_N2_COLD</u>`** (Turbo Volume Pump @ `100 L`) transfers the verified cold Nitrogen past **`<u>PA_N2_COLD</u>`** into **`N2_COLD`** (`≤ 38,000 kPa` cap).
* **Pipe-Analyzer Telemetry + Hardware `BPR` Burst Protection on `N2_HOT` & `N2_COLD`:**
  * **Pipe Analyzers (`<u>PA_N2_HOT</u>` & `<u>PA_N2_COLD</u>`):** Because Insulated Tanks have no data port in Stationeers, batch-named Pipe Analyzers on each tank header provide `Pressure` and `Temperature` via `lb`, halting intake automatically at **`44 MPa` (`N2_HOT`)** and **`38 MPa` (`N2_COLD`)**.
  * **Hardware Thermal Expansion Relief (`BPR_*`):** Both thermal tanks include an exterior-vented Back-Pressure Regulator (`BPR_N2_HOT` @ **`50 MPa`** and `BPR_N2_COLD` @ **`45 MPa`**) so thermal expansion during `N2_HOT` reheating can never approach the `60 MPa` tank burst limit.

```mermaid
flowchart LR
    IN_EXH(["From Sub-System 1:<br/>Hot Exhaust [Purple]"])
    IN_N2(["From Sub-System 3:<br/>Ambient N2 [Black]"])

    HX["<b>Counterflow HX Sub-Assembly</b><br/>(See HeatExhangerSubDiagram.md)"]
    PA_N2_HOT["<b><u>PA_N2_HOT</u></b><br/>(Tank Line Analyzer | XFMR_3)"]
    N2_HOT[("<b>N2_HOT Tank</b><br/>[Black/Red] ≥ 2,160 K | 44 MPa")]
    BPR_HOT["<b>BPR_N2_HOT</b> (50 MPa) -> Vent"]
    OUT_HOT(["To Sub-System 5:<br/>Tank Hot N2 [Black/Red]"])

    PA_N2_RAW["<b>PA_N2_RAW</b><br/>(Supply Analyzer d2 ≥ 200 kPa)"]
    PR_COOLER["<b>PR_COOLER</b><br/>(Pressure Reg @ 4,000 kPa | d5)"]
    COOLER["<b>COOLER</b><br/>(Medium Air Conditioner)"]
    PA_COOL_LOOP["<b>PA_COOL_LOOP</b><br/>(Loop Analyzer d0 ≤ 291 K)"]
    PUMP_N2_COLD["<b><u>PUMP_N2_COLD</u></b><br/>(Turbo Volume Pump @ 100 L)"]
    PA_N2_COLD["<b><u>PA_N2_COLD</u></b><br/>(Tank Line Analyzer | XFMR_2)"]
    RAD_COOLER["<b>RAD_COOLER</b><br/>(3x Medium Radiators | Waste: 500-1,000 kPa N2)"]
    N2_COLD[("<b>N2_COLD Tank</b><br/>[Black/Blue] ~18°C | 38 MPa")]
    BPR_COLD["<b>BPR_N2_COLD</b> (45 MPa) -> Vent"]
    OUT_COLD(["To Sub-System 5:<br/>Tank Cold N2 [Black/Blue]"])

    OUT_BUS(["To Sub-System 2:<br/>Cooled Exhaust ≤ 350 K [Brown]"])

    %% Links 0-18
    IN_EXH -- "[Purple]" --> HX
    HX -- "≤ 350 K [Brown]" --> OUT_BUS
    IN_N2 -- "[Black]" --> HX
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
    linkStyle 2,7,8,16,17 stroke:#7f8c8d,stroke-width:3px
    linkStyle 3,4,5,6 stroke:#e74c3c,stroke-width:3px,stroke-dasharray:6 4
    linkStyle 9,10,11,12,13,14,15,18 stroke:#3498db,stroke-width:3px,stroke-dasharray:6 4
```

---

## Subsystem 5: Furnace Injection Manifold (`AF_IN` — `1-Pipe (10 L)` Uniform Metering Stubs)

* **Why Regulators (`PR_*`) Mount at the Furnace Manifold:** Every insulated pipe segment holds **`10 L`**. Running long, unequal pipe spans *between* a Pressure Regulator and a Digital Valve creates unequal gas slugs that skew `CH4:O2` combustion ratios. Always run long walkway spans **upstream** of the regulators (at full tank pressure) and mount all 6 `PR_*` regulators directly at the furnace manifold separated from their `VALVE_*` by **strictly `1-Pipe (10 L)`** each.
* **Stub Pre-Charge Verification (`<u>PA_STUB_*</u>`):** Attach batch-named Pipe Analyzers **`<u>PA_STUB_O2</u>`**, **`<u>PA_STUB_CH4</u>`**, **`<u>PA_STUB_HOT</u>`**, and **`<u>PA_STUB_COLD</u>`** (wired to the **`XFMR_4` Green** bus) onto those four `10 L` stubs and set `PR_*` to **`2,500–5,000 kPa`**. `AF_Recipe_Controller.ic10` verifies each stub is charged **`≥ 2,000 kPa`** before opening its valve so every injection burst delivers an exact, repeatable `10 L` molar slug.

```mermaid
flowchart LR
    IN_O2(["From Sub-System 3: Tank O2 [White]"])
    IN_CH4(["From Sub-System 3: Tank CH4 [Red]"])
    IN_H2(["From Sub-System 3: Tank H2 [Red/Silver]"])
    IN_N2O(["From Sub-System 3: Tank N2O [Green]"])
    IN_HOT(["From Sub-System 4: Tank Hot N2 [Black/Red]"])
    IN_COLD(["From Sub-System 4: Tank Cold N2 [Black/Blue]"])

    PR_O2["<b>PR_O2</b> (2.5-5 MPa)"]
    PR_CH4["<b>PR_CH4</b> (2.5-5 MPa)"]
    PR_H2["<b>PR_H2</b> (2.5-5 MPa)"]
    PR_N2O["<b>PR_N2O</b> (1.2 MPa)"]
    PR_HOT["<b>PR_HOT</b> (2.5-5 MPa)"]
    PR_COLD["<b>PR_COLD</b> (2.5-5 MPa)"]

    STUB_O2["<b>1-Pipe (10 L) Stub</b><br/>+ <u>PA_STUB_O2</u>"]
    STUB_CH4["<b>1-Pipe (10 L) Stub</b><br/>+ <u>PA_STUB_CH4</u>"]
    STUB_H2["<b>1-Pipe (10 L) Stub</b><br/>(Uniform 10 L)"]
    STUB_N2O["<b>1-Pipe (10 L) Stub</b><br/>(Uniform 10 L)"]
    STUB_HOT["<b>1-Pipe (10 L) Stub</b><br/>+ <u>PA_STUB_HOT</u>"]
    STUB_COLD["<b>1-Pipe (10 L) Stub</b><br/>+ <u>PA_STUB_COLD</u>"]

    VALVE_O2["<b>VALVE_O2</b> (Digital Valve)"]
    VALVE_CH4["<b>VALVE_CH4</b> (Digital Valve)"]
    VALVE_H2["<b>VALVE_H2</b> (Digital Valve)"]
    VALVE_N2O["<b>VALVE_N2O</b> (Digital Valve)"]
    VALVE_N2_HOT["<b>VALVE_N2_HOT</b> (Digital Valve)"]
    VALVE_N2_COLD["<b>VALVE_N2_COLD</b> (Digital Valve)"]

    AF_IN["<b>AF_IN</b><br/>([Orange] Insulated Pipe)"]
    PA_AF_IN["<b>PA_AF_IN</b><br/>(Pipe Analyzer)"]
    COND_VALVE["<b>COND_VALVE</b><br/>(Condensation Valve -> Liquid Drain)"]
    OUT_AF(["To Sub-System 1:<br/>Injected Charge [Orange]"])

    %% Links 0-5: Tank Trunks -> Manifold Regulators
    IN_O2 -- "[White]" --> PR_O2
    IN_CH4 -- "[Red]" --> PR_CH4
    IN_H2 -- "[Red/Silver]" --> PR_H2
    IN_N2O -- "[Green]" --> PR_N2O
    IN_HOT -- "[Black/Red]" --> PR_HOT
    IN_COLD -- "[Black/Blue]" --> PR_COLD

    %% Links 6-11: Regulators -> 1-Pipe (10 L) Uniform Stubs
    PR_O2 -- "1 Pipe (10 L) [White]" --> STUB_O2
    PR_CH4 -- "1 Pipe (10 L) [Red]" --> STUB_CH4
    PR_H2 -- "1 Pipe (10 L) [Red/Silver]" --> STUB_H2
    PR_N2O -- "1 Pipe (10 L) [Green]" --> STUB_N2O
    PR_HOT -- "1 Pipe (10 L) [Black/Red]" --> STUB_HOT
    PR_COLD -- "1 Pipe (10 L) [Black/Blue]" --> STUB_COLD

    %% Links 12-17: 1-Pipe (10 L) Stubs -> Digital Valves
    STUB_O2 -- "[White]" --> VALVE_O2
    STUB_CH4 -- "[Red]" --> VALVE_CH4
    STUB_H2 -- "[Red/Silver]" --> VALVE_H2
    STUB_N2O -- "[Green]" --> VALVE_N2O
    STUB_HOT -- "[Black/Red]" --> VALVE_N2_HOT
    STUB_COLD -- "[Black/Blue]" --> VALVE_N2_COLD

    %% Links 18-23: Valves -> AF_IN Pipe
    VALVE_O2 -- "[White]" --> AF_IN
    VALVE_CH4 -- "[Red]" --> AF_IN
    VALVE_H2 -- "[Red/Silver]" --> AF_IN
    VALVE_N2O -- "[Green]" --> AF_IN
    VALVE_N2_HOT -- "[Black/Red]" --> AF_IN
    VALVE_N2_COLD -- "[Black/Blue]" --> AF_IN

    %% Links 24-26: AF_IN -> Attachments & Furnace
    AF_IN -- "[Orange]" --> COND_VALVE
    AF_IN -- "[Orange]" --> PA_AF_IN
    PA_AF_IN -- "[Orange]" --> OUT_AF

    %% Boundary & Pipe Node Styling
    style IN_O2 fill:#3a3f44,stroke:#ecf0f1,stroke-width:3px,color:#fff
    style IN_CH4 fill:#3d1c1c,stroke:#e74c3c,stroke-width:3px,color:#fff
    style IN_H2 fill:#382628,stroke:#bdc3c7,stroke-width:3px,stroke-dasharray:6 4,color:#fff
    style IN_N2O fill:#1b3826,stroke:#2ecc71,stroke-width:3px,color:#fff
    style IN_HOT fill:#2b1616,stroke:#e74c3c,stroke-width:3px,stroke-dasharray:6 4,color:#fff
    style IN_COLD fill:#16222f,stroke:#3498db,stroke-width:3px,stroke-dasharray:6 4,color:#fff
    style AF_IN fill:#3d2817,stroke:#e67e22,stroke-width:3px,color:#fff
    style OUT_AF fill:#3d2817,stroke:#e67e22,stroke-width:3px,color:#fff

    %% Pipe Link Colors
    linkStyle 0,6,12,18 stroke:#ecf0f1,stroke-width:3px
    linkStyle 1,7,13,19 stroke:#e74c3c,stroke-width:3px
    linkStyle 2,8,14,20 stroke:#bdc3c7,stroke-width:3px,stroke-dasharray:6 4
    linkStyle 3,9,15,21 stroke:#2ecc71,stroke-width:3px
    linkStyle 4,10,16,22 stroke:#e74c3c,stroke-width:3px,stroke-dasharray:6 4
    linkStyle 5,11,17,23 stroke:#3498db,stroke-width:3px,stroke-dasharray:6 4
    linkStyle 24,25,26 stroke:#e67e22,stroke-width:3px
```
