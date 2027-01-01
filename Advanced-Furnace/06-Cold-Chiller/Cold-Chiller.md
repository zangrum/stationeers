# 06 — Cold Nitrogen Batch Chiller (`N2_COLD`, `XFMR_2` — Blue)

* **Back to Master Architecture:** [Advanced-Furnace.md](../Advanced-Furnace.md)
* **Script File:** [Cold_Tank_Chiller.ic10](./Cold_Tank_Chiller.ic10) (`IC_COLD` — zero screw pins)
* **Upstream:** [04-Pure-Gas-Storage](../04-Pure-Gas-Storage/Pure-Gas-Storage.md) (`N2_RAW` `[Black]`)
* **Downstream:** [09-Injection-Manifold-Furnace](../09-Injection-Manifold-Furnace/Injection-Manifold-Furnace.md) (`PR_COLD` `[Black/Blue]`)
* **Isolated Network:** Behind **`XFMR_2` (Blue)** — shares the Blue bus with [05-Bus-Storage-Heaters](../05-Bus-Storage-Heaters/Bus-Storage-Heaters.md), completely independent IC10 chip! *(Hot `N2_HOT` / HX moved completely to [12-Heat-Exchanger](../12-Heat-Exchanger/HeatExhangerSubDiagram.md).)*

---

## Overview & 3-Stage Batch Cycle (`IC_COLD`, Verified Working In-Game)
* **`N2_RAW` Reserve Guard:** Holds `PR_COOLER` closed until `PA_N2_RAW ≥ 2,000 kPa` (`2 MPa`).
* **Relative `N2_COLD` Cap:** Caps charging at **`min(9,920 mol, 10% × N2_RAW)`** (`COLD_RAW_RATIO 0.10`, `~3,973 kPa @ 291 K` across `6,040 L`) so `N2_COLD` scales automatically with Nitrice reserves.
* **Batch Loop (`360 L` `StructureInsulatedInLineTankGas1x3`, `-2106658858`, inside `COOLER_LOOP`):**
  1. **`state_fill`:** Opens **`PR_COOLER`** (`4,000 kPa`) until `PA_COOL_LOOP` hits **`min(3,500 kPa, PA_N2_RAW − 200 kPa)`**, then closes `PR_COOLER`.
  2. **`state_chill`:** Runs **`COOLER`** (`Mode = 1`, `Setting = 290.0 K`, waste loop charged `500–1,000 kPa N2` + **`3x Medium Radiators`**) until `PA_COOL_LOOP ≤ 291 K` (`18 °C`).
  3. **`state_transfer`:** Runs **`PUMP_N2_COLD`** (`100 L` Turbo) until `PA_COOL_LOOP ≤ 50 kPa` or `PA_N2_COLD` hits the relative cap.
* **`BPR_N2_COLD` (`45 MPa`):** Over-pressure relief to exterior Passive Vent (wire to [01-Safety-Power](../01-Safety-Power/Safety-Power.md) Safety APC).
* **Open follow-up (Luna vacuum):** Monitor `COOLER`'s closed waste loop (`WastePIPE` observed at `580 kPa, -64 °C` while idle with `3x Medium Radiators`).

---

## Piping Diagram

```mermaid
flowchart LR
    IN_N2(["From 04-Pure-Gas-Storage:<br/>N2_RAW [Black]"])
    PA_RAW["<b><u>PA_N2_RAW</u></b><br/>Reserve >= 2 MPa"]
    PR_COOL["<b><u>PR_COOLER</u></b><br/>4,000 kPa"]
    LOOP["<b>COOLER_LOOP</b><br/>+ 360 L 1x3 Insulated Tank"]
    PA_LOOP["<b><u>PA_COOL_LOOP</u></b><br/><= 291 K | 3.5 MPa / 50 kPa"]
    COOLER["<b><u>COOLER</u></b><br/>Mode 1 / 290.0 K"]
    RAD["<b>RAD_COOLER</b><br/>500-1,000 kPa N2 + 3x Med Rad"]
    P_COLD["<b><u>PUMP_N2_COLD</u></b><br/>Turbo 100 L"]
    PA_COLD["<b><u>PA_N2_COLD</u></b><br/>min(9,920, 10% N2_RAW)"]
    N2_COLD[("<b>N2_COLD Tank</b><br/>Small 6,000 L @ 18 C")]
    BPR_COLD["<b>BPR_N2_COLD</b><br/>45 MPa -> Vent (Safety APC)"]
    OUT_COLD(["To 09-Injection-Manifold-Furnace:<br/>Cold N2 [Black/Blue]"])

    IN_N2 -- "[Black]" --> PA_RAW
    PA_RAW -- "[Black]" --> PR_COOL
    PR_COOL -- "[Black]" --> LOOP
    LOOP -- "[Black]" --> PA_LOOP
    PA_LOOP -- "[Black]" --> COOLER
    COOLER -- "Recirculate [Black]" --> LOOP
    COOLER -. "Closed Waste Loop [Black]" .-> RAD
    LOOP -- "[Black/Blue]" --> P_COLD
    P_COLD -- "[Black/Blue]" --> PA_COLD
    PA_COLD -- "[Black/Blue]" --> N2_COLD
    N2_COLD -- "[Black/Blue]" --> BPR_COLD
    N2_COLD -- "[Black/Blue]" --> OUT_COLD

    style IN_N2 fill:#1a1c20,stroke:#95a5a6,stroke-width:3px,color:#fff
    style N2_COLD fill:#16222f,stroke:#3498db,stroke-width:3px,stroke-dasharray:6 4,color:#fff
    style OUT_COLD fill:#16222f,stroke:#3498db,stroke-width:3px,stroke-dasharray:6 4,color:#fff
    linkStyle 0,1,2,3,4,5,6 stroke:#95a5a6,stroke-width:3px
    linkStyle 7,8,9,10,11 stroke:#3498db,stroke-width:3px,stroke-dasharray:6 4
```

---

## Wiring Diagram (`XFMR_2` — Blue, Chiller Subset)

```mermaid
flowchart LR
    XFMR_2["<b>Transformer 2 (XFMR_2)</b><br/>Yellow In -> Blue Out"]
    BUS_2["<b>Block 2 Shared Bus [Blue]</b><br/>(Shared with 05-Bus-Storage-Heaters)"]
    IC_COLD["<b><u>IC_COLD</u></b><br/>Cold_Tank_Chiller.ic10 (0 pins)"]

    PA_RAW["<b><u>PA_N2_RAW</u></b> (lbn)"]
    PR_COOL["<b><u>PR_COOLER</u></b> (sbn)"]
    PA_LOOP["<b><u>PA_COOL_LOOP</u></b> (lbn)"]
    COOLER["<b><u>COOLER</u></b> (sbn)"]
    P_COLD["<b><u>PUMP_N2_COLD</u></b> Turbo (sbn)"]
    PA_COLD["<b><u>PA_N2_COLD</u></b> (lbn)"]

    XFMR_2 -- "Power + Data [Blue]" --> BUS_2
    BUS_2 -- "[Blue]" --> IC_COLD
    BUS_2 -- "[Blue]" --> PA_RAW
    BUS_2 -- "[Blue]" --> PR_COOL
    BUS_2 -- "[Blue]" --> PA_LOOP
    BUS_2 -- "[Blue]" --> COOLER
    BUS_2 -- "[Blue]" --> P_COLD
    BUS_2 -- "[Blue]" --> PA_COLD

    style XFMR_2 fill:#16222f,stroke:#3498db,stroke-width:3px,color:#fff
    style BUS_2 fill:#16222f,stroke:#3498db,stroke-width:3px,color:#fff
    linkStyle 0,1,2,3,4,5,6,7 stroke:#3498db,stroke-width:3px
```

## Labeller Setup & Permanently `On` (`XFMR_2` — Blue, Zero Screw Pins)

| Exact Labeller Name | Device Type | Role | Must Start `On`? |
| :--- | :--- | :--- | :---: |
| **`IC_COLD`** | IC Housing | Runs `Cold_Tank_Chiller.ic10` (`0` screw pins) | **Yes** |
| **`PA_N2_RAW`** | Pipe Analyzer | `≥ 2,000 kPa` reserve check + `TotalMoles` cap | **Yes** |
| **`PR_COOLER`** | Pressure Regulator (`4,000 kPa`) | Fill & isolate batch | Auto |
| **`PA_COOL_LOOP`** | Pipe Analyzer | `≤ 291 K` & batch fill/drain pressure | **Yes** |
| **`COOLER`** | Medium Air Conditioner | `Mode 1`, `Setting 290.0 K` | Auto |
| **`PUMP_N2_COLD`** | Turbo Volume Pump (`100 L`) | Transfers cooled batch into `N2_COLD` | Auto |
| **`PA_N2_COLD`** | Pipe Analyzer | Relative mole cap check | **Yes** |
| **`BPR_N2_COLD`** *(no label)* | Back-Pressure Reg (`45 MPa`) | Safety relief → Safety APC (`Bronze`) | **Yes (Safety APC)** |
