# 02 — Automated Ice Feed, Crusher & Base Waste Recovery (`XFMR_5` — Yellow)

* **Back to Master Architecture:** [Advanced-Furnace.md](../Advanced-Furnace.md)
* **Downstream:** [03-Filtration-Spine](../03-Filtration-Spine/Filtration-Spine.md) (`[Brown]` `MIX_BUS`)
* **Demand Sensors:** [04-Pure-Gas-Storage](../04-Pure-Gas-Storage/Pure-Gas-Storage.md) (`PA_STORE_N2`, `PA_STORE_O2`, `PA_STORE_CH4`, `PA_STORE_H2`)
* **Scripts:** [Bus_Crusher_Waste_Controller.ic10](./Bus_Crusher_Waste_Controller.ic10) (`IC_WASTE`) & [Ice_Demand_Controller.ic10](./Ice_Demand_Controller.ic10) (`IC_ICE`)
* **Controller Details:** [IceDemandController.md](./IceDemandController.md)

---

## Overview
All automated ice feeding and base atmospherics waste recovery live cleanly on **`XFMR_5` (Yellow + White Data-Only for `ICE_CRUSHER`)**, completely independent of filtration (`XFMR_1`), furnace (`XFMR_4`), and HX (`XFMR_3`).

* **Priority 1 — Base Waste Recovery (`IC_WASTE`):** `PA_BASE_WASTE` hysteresis (`ON ≥ 15 kPa`, `OFF ≤ 2 kPa`) drives regular `10 L` `PUMP_BASE_WASTE` into `MIX_BUS` while `PA_MIX_BUS_ICE < 800 kPa` and `≥ 285 K` (or `≤ 10 kPa` cold boot), setting `MEM_WASTE_ACTIVE = 1`.
* **Priority 2 — One-Batch-at-a-Time Ice Vending (`IC_ICE`):** Waits for `MEM_WASTE_ACTIVE == 0` and `MEM_CRUSHER_BUSY == 0`, then dispenses `ItemNitrice`, `ItemOxite`, or `ItemVolatiles` for the lowest-pressure storage tank (`< 37.24 MPa`), skipping empty stacks cleanly via `rSkipMask`.

---

## Piping Diagram

```mermaid
flowchart LR
    VEND_ICE["<b><u>VEND_ICE</u></b><br/>Refrigerated Vending Machine"]
    ICE["<b><u>ICE_CRUSHER</u></b><br/>(2-Port: Yellow Pwr + White Data)"]
    IN_BASE(["From Base Atmospherics:<br/>Single Filter Waste [Yellow]"])
    PA_WASTE["<b><u>PA_BASE_WASTE</u></b><br/>(ON >= 15 kPa | OFF <= 2 kPa)"]
    PUMP_WASTE["<b><u>PUMP_BASE_WASTE</u></b><br/>Regular Volume Pump @ 10 L"]
    OUT_BUS(["To 03-Filtration-Spine:<br/>MIX_BUS [Brown]"])
    PA_BUS["<b>PA_MIX_BUS_ICE</b><br/>(Waste d0 | Duplicate #3)"]

    VEND_ICE -. "Ice Chute" .-> ICE
    IN_BASE -- "[Yellow]" --> PA_WASTE
    PA_WASTE -- "[Yellow]" --> PUMP_WASTE
    PUMP_WASTE -- "Pol + N2O (< 800 kPa) [Brown]" --> OUT_BUS
    ICE -- "[Brown]" --> OUT_BUS
    OUT_BUS --- PA_BUS

    style VEND_ICE fill:#16222f,stroke:#3498db,stroke-width:3px,color:#fff
    style IN_BASE fill:#3d3518,stroke:#f1c40f,stroke-width:3px,color:#fff
    style OUT_BUS fill:#332216,stroke:#a0522d,stroke-width:3px,color:#fff
    linkStyle 0 stroke:#3498db,stroke-width:3px,stroke-dasharray:5 5
    linkStyle 1,2 stroke:#f1c40f,stroke-width:3px
    linkStyle 3,4,5 stroke:#a0522d,stroke-width:3px
```

---

## Wiring Diagram (`XFMR_5` — Yellow + White Data)

```mermaid
flowchart LR
    XFMR_5["<b>Transformer 5 (XFMR_5)</b><br/>Yellow Trunk In -> Yellow Out (Isolated)"]
    BUS_5["<b>Block 5 Shared Bus [Yellow]</b><br/>Combined Power + IC10 Data"]
    IC_WASTE["<b>IC_WASTE</b><br/>Bus_Crusher_Waste_Controller.ic10"]
    IC_ICE["<b>IC_ICE</b><br/>Ice_Demand_Controller.ic10"]
    MEMS_5["<b><u>MEM_WASTE_ACTIVE</u> / <u>MEM_CRUSHER_BUSY</u></b><br/>2x Logic Memory"]
    VEND["<b><u>VEND_ICE</u></b> (Batch sbn)"]
    PAS["<b>PA_STORE_N2</b> (Ice d1) / <b>O2</b> (d2)<br/><b>CH4</b> (d3) / <b>H2</b> (d4)"]
    PA_BUS["<b>PA_MIX_BUS_ICE</b> (Waste d0)"]
    PA_WASTE["<b><u>PA_BASE_WASTE</u></b> (Batch lbn)"]
    P_WASTE["<b><u>PUMP_BASE_WASTE</u></b> (Batch sbn)"]
    ICE["<b><u>ICE_CRUSHER</u></b> (2-Port)<br/>Yellow Power + White Data"]

    XFMR_5 -- "Power + Data [Yellow]" --> BUS_5
    BUS_5 -- "[Yellow]" --> IC_WASTE
    BUS_5 -- "[Yellow]" --> IC_ICE
    BUS_5 -- "[Yellow]" --> MEMS_5
    BUS_5 -- "[Yellow]" --> VEND
    BUS_5 -- "[Yellow]" --> PAS
    BUS_5 -- "[Yellow]" --> PA_BUS
    BUS_5 -- "[Yellow]" --> PA_WASTE
    BUS_5 -- "[Yellow]" --> P_WASTE
    BUS_5 -- "Power Port [Yellow]" --> ICE
    BUS_5 -. "Data-Only Port [White]" .-> ICE

    style XFMR_5 fill:#3d3518,stroke:#f1c40f,stroke-width:3px,color:#fff
    style BUS_5 fill:#3d3518,stroke:#f1c40f,stroke-width:3px,color:#fff
    linkStyle 0,1,2,3,4,5,6,7,8,9 stroke:#f1c40f,stroke-width:3px
    linkStyle 10 stroke:#ecf0f1,stroke-width:3px,stroke-dasharray:6 4
```

## Labeller Checklist & Permanently `On` (`XFMR_5` — Yellow)

| Exact Labeller Name | Device Type | Script / Role | Must Start `On`? |
| :--- | :--- | :--- | :---: |
| **`IC_WASTE`** | IC Housing | `Bus_Crusher_Waste_Controller.ic10` (`d0 = PA_MIX_BUS_ICE`) | **Yes** |
| **`IC_ICE`** | IC Housing | `Ice_Demand_Controller.ic10` (`d1–d4 = PA_STORE_*`) | **Yes** |
| **`MEM_WASTE_ACTIVE` / `MEM_CRUSHER_BUSY`** | 2x Logic Memory | Coordination flags (`IC_WASTE` → `IC_ICE`) | Passive |
| **`VEND_ICE`** | Refrigerated Vending Machine | `IC_ICE` (`sbn` `RequestHash`) | Auto |
| **`ICE_CRUSHER`** | Ice Crusher (2-Port) | `IC_WASTE` (`sbn`, `lbns`) | Auto |
| **`PA_BASE_WASTE`** | Pipe Analyzer | `IC_WASTE` (`lbn`) | **Yes** |
| **`PUMP_BASE_WASTE`** | Volume Pump (`10 L` reg) | `IC_WASTE` (`sbn`) | Auto |
| **`PA_STORE_N2`/`O2`/`CH4`/`H2`** | 4x Pipe Analyzers | `IC_ICE` (`d1`–`d4`) | **Yes** |
| **`PA_MIX_BUS_ICE`** | Pipe Analyzer (Dup #3) | `IC_WASTE` (`d0`) | **Yes** |
