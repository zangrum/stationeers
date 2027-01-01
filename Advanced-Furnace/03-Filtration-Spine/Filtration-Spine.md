# 03 — Main 7-Gas Filtration Spine (`MIX_BUS`, `XFMR_1` — Orange)

* **Back to Master Architecture:** [Advanced-Furnace.md](../Advanced-Furnace.md)
* **Upstream Feeds:** [02-Ice-And-Base-Waste](../02-Ice-And-Base-Waste/Ice-And-Base-Waste.md) (`ICE_CRUSHER` + `PUMP_BASE_WASTE`) and optionally [12-Heat-Exchanger](../12-Heat-Exchanger/HeatExhangerSubDiagram.md) (cooled exhaust `≤ 350 K`)
* **Downstream:** [04-Pure-Gas-Storage](../04-Pure-Gas-Storage/Pure-Gas-Storage.md) (`7x VP_*` Turbo pumps)
* **Bus Heater (`XFMR_2` Blue):** [05-Bus-Storage-Heaters](../05-Bus-Storage-Heaters/Bus-Storage-Heaters.md) (`HEATER_BUS`, `PA_MIX_BUS`)
* **Automation Script:** [FiltrationSpineController.md](./FiltrationSpineController.md) ([FiltrationSpineController.ic10](./FiltrationSpineController.ic10))

---

## Overview & Hardware Purpose
* **`MIX_BUS` Conditioning & Failsafes:**
  * **`MIX_BUS_BUF`:** Small Insulated Tank absorbing molar pressure spikes from `ICE_CRUSHER`.
  * **Isolated Duplicate `MIX_BUS` Analyzers:** `PA_MIX_BUS` (`XFMR_2` Blue), `PA_MIX_BUS_HX` (`XFMR_3` Purple), and `PA_MIX_BUS_ICE` (`XFMR_5` Yellow) keep transformer domains 100% isolated.
  * **`COND_BUS`:** `StructurePassiveLiquidDrain` (`Kit (Liquid Drain)`, zero power/wires) at the lowest point of `MIX_BUS`.
  * **`BPR_BUS`:** Back-Pressure Regulator (`1,500 kPa` → Exterior Passive Vent, powered via [01-Safety-Power](../01-Safety-Power/Safety-Power.md)).
* **7-Gas Parallel Filtration Spine (`F_N2`–`F_POL` + `WASTE_BUS`):**
  * All 7 Filtration Units (`XFMR_1` **Orange**) draw in parallel from `[Brown]` `MIX_BUS`, return unfiltered gas via `[Yellow]` `WASTE_BUS` back to `MIX_BUS`, and run the identical internal `IC10` script driving each unit's paired `100 L` Turbo Volume Pump (`VP_*` in [04-Pure-Gas-Storage](../04-Pure-Gas-Storage/Pure-Gas-Storage.md)).

---

## Piping Diagram

```mermaid
flowchart TD
    IN_ICE(["From 02-Ice-And-Base-Waste:<br/>ICE_CRUSHER & PUMP_BASE_WASTE [Brown]"])
    IN_HX(["Optional From 12-Heat-Exchanger:<br/>Cooled Exhaust <= 350 K [Brown]"])

    MIX_BUS["<b>MIX_BUS</b><br/>([Brown] Parallel Insulated Header)"]
    MIX_BUS_BUF[("<b>MIX_BUS_BUF</b><br/>(Small Insulated Buffer Tank)")]
    HEATER_BUS["<b>HEATER_BUS</b><br/>(Pipe Heater 293-295 K | XFMR_2 Blue)"]
    PA_ANALYZERS["<b>3x Isolated Analyzers</b><br/>PA_MIX_BUS (Blue) | PA_MIX_BUS_HX (Purple)<br/>PA_MIX_BUS_ICE (Yellow)"]
    COND_BUS["<b>COND_BUS</b><br/>(Passive Liquid Drain | 0 W)"]
    BPR_BUS["<b>BPR_BUS</b><br/>(Back-Pressure Reg @ 1,500 kPa -> Vent)"]
    WASTE_BUS["<b>WASTE_BUS</b><br/>([Yellow] Unfiltered Return Loop)"]

    F_N2["<b>F_N2</b> (N2 | XFMR_1)"]
    F_O2["<b>F_O2</b> (O2 | XFMR_1)"]
    F_H2["<b>F_H2</b> (H2 | XFMR_1)"]
    F_CH4["<b>F_CH4</b> (CH4 | XFMR_1)"]
    F_N2O["<b>F_N2O</b> (N2O | XFMR_1)"]
    F_CO2["<b>F_CO2</b> (CO2 | XFMR_1)"]
    F_POL["<b>F_POL</b> (Pol X | XFMR_1)"]

    OUT_N2(["To 04-Pure-Gas-Storage: N2 [Black]"])
    OUT_O2(["To 04-Pure-Gas-Storage: O2 [White]"])
    OUT_H2(["To 04-Pure-Gas-Storage: H2 [Red/Silver]"])
    OUT_CH4(["To 04-Pure-Gas-Storage: CH4 [Red]"])
    OUT_N2O(["To 04-Pure-Gas-Storage: N2O [Green]"])
    OUT_CO2(["To 04-Pure-Gas-Storage: CO2 [Grey]"])
    OUT_POL(["To 04-Pure-Gas-Storage: Pol [Yellow]"])

    IN_ICE -- "[Brown]" --> MIX_BUS
    IN_HX -- "[Brown]" --> MIX_BUS
    MIX_BUS -- "[Brown]" --> MIX_BUS_BUF
    MIX_BUS -- "[Brown]" --> HEATER_BUS
    MIX_BUS -- "[Brown]" --> PA_ANALYZERS
    MIX_BUS -- "[Brown]" --> COND_BUS
    MIX_BUS -- "[Brown]" --> BPR_BUS

    MIX_BUS -- "[Brown]" --> F_N2
    MIX_BUS -- "[Brown]" --> F_O2
    MIX_BUS -- "[Brown]" --> F_H2
    MIX_BUS -- "[Brown]" --> F_CH4
    MIX_BUS -- "[Brown]" --> F_N2O
    MIX_BUS -- "[Brown]" --> F_CO2
    MIX_BUS -- "[Brown]" --> F_POL

    F_N2 -- "Unfiltered [Yellow]" --> WASTE_BUS
    F_O2 -- "Unfiltered [Yellow]" --> WASTE_BUS
    F_H2 -- "Unfiltered [Yellow]" --> WASTE_BUS
    F_CH4 -- "Unfiltered [Yellow]" --> WASTE_BUS
    F_N2O -- "Unfiltered [Yellow]" --> WASTE_BUS
    F_CO2 -- "Unfiltered [Yellow]" --> WASTE_BUS
    F_POL -- "Unfiltered [Yellow]" --> WASTE_BUS
    WASTE_BUS -- "Direct Loop [Yellow]" --> MIX_BUS

    F_N2 -- "[Black]" --> OUT_N2
    F_O2 -- "[White]" --> OUT_O2
    F_H2 -- "[Red/Silver]" --> OUT_H2
    F_CH4 -- "[Red]" --> OUT_CH4
    F_N2O -- "[Green]" --> OUT_N2O
    F_CO2 -- "[Grey]" --> OUT_CO2
    F_POL -- "[Yellow]" --> OUT_POL

    style IN_ICE fill:#332216,stroke:#a0522d,stroke-width:3px,color:#fff
    style IN_HX fill:#332216,stroke:#a0522d,stroke-width:2px,stroke-dasharray:5 5,color:#fff
    style MIX_BUS fill:#332216,stroke:#a0522d,stroke-width:3px,color:#fff
    style MIX_BUS_BUF fill:#332216,stroke:#a0522d,stroke-width:3px,color:#fff
    style WASTE_BUS fill:#3d3518,stroke:#f1c40f,stroke-width:3px,color:#fff
    linkStyle 0,1,2,3,4,5,6,7,8,9,10,11,12,13 stroke:#a0522d,stroke-width:3px
    linkStyle 14,15,16,17,18,19,20,21,28 stroke:#f1c40f,stroke-width:3px
    linkStyle 22 stroke:#7f8c8d,stroke-width:3px
    linkStyle 23 stroke:#ecf0f1,stroke-width:3px
    linkStyle 24 stroke:#bdc3c7,stroke-width:3px,stroke-dasharray:6 4
    linkStyle 25 stroke:#e74c3c,stroke-width:3px
    linkStyle 26 stroke:#2ecc71,stroke-width:3px
    linkStyle 27 stroke:#95a5a6,stroke-width:3px
```

---

## Wiring Diagram (`XFMR_1` — All Orange)
*All 7 Filtration Units and their paired **`VP_*` Turbo Volume Pumps (`100 L` max)** share one **Orange** Power + Data bus behind `XFMR_1`. Enable each Filtration Unit's internal IC10 housing.*

```mermaid
flowchart LR
    XFMR_1["<b>Transformer 1 (XFMR_1)</b><br/>Yellow In -> Orange Out"]
    BUS_1["<b>Block 1 Shared Bus [Orange]</b><br/>Combined Power + IC10 Data"]

    F1["<b>Filtration 1: N2</b> + <b>VP_N2</b> Turbo (d0)"]
    F2["<b>Filtration 2: O2</b> + <b>VP_O2</b> Turbo (d0)"]
    F3["<b>Filtration 3: H2</b> + <b>VP_H2</b> Turbo (d0)"]
    F4["<b>Filtration 4: CH4</b> + <b>VP_CH4</b> Turbo (d0)"]
    F5["<b>Filtration 5: N2O</b> + <b>VP_N2O</b> Turbo (d0)"]
    F6["<b>Filtration 6: CO2</b> + <b>VP_CO2</b> Turbo (d0)"]
    F7["<b>Filtration 7: Pol</b> + <b>VP_POL</b> Turbo (d0)"]

    XFMR_1 -- "Power + Data [Orange]" --> BUS_1
    BUS_1 -- "[Orange]" --> F1
    BUS_1 -- "[Orange]" --> F2
    BUS_1 -- "[Orange]" --> F3
    BUS_1 -- "[Orange]" --> F4
    BUS_1 -- "[Orange]" --> F5
    BUS_1 -- "[Orange]" --> F6
    BUS_1 -- "[Orange]" --> F7

    style XFMR_1 fill:#3d2817,stroke:#e67e22,stroke-width:3px,color:#fff
    style BUS_1 fill:#3d2817,stroke:#e67e22,stroke-width:3px,color:#fff
    linkStyle 0,1,2,3,4,5,6,7 stroke:#e67e22,stroke-width:3px
```
