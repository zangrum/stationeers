# Subsystem 2: Main Gas Filtration Spine, Automated Ice Feed & Base Waste Recovery (`MIX_BUS`)

* **Back to Master Architecture:** [New-Advanced-Furnace.md](./New-Advanced-Furnace.md)
* **Wiring Reference:** [New-Advanced-Furnace-Wiring.md](./New-Advanced-Furnace-Wiring.md) (`XFMR_1` **Orange** for Filtration Units; `XFMR_2` **Blue** for `HEATER_BUS` & `PA_MIX_BUS`; `XFMR_3` **Purple** for `<u>PA_MIX_BUS_HX</u>`; `XFMR_5` **Yellow** + **White** Data for `VEND_ICE`, `<u>ICE_CRUSHER</u>`, `PA_MIX_BUS_ICE`, `<u>PA_BASE_WASTE</u>` & `<u>PUMP_BASE_WASTE</u>`)
* **Automation Scripts:** [FiltrationSpineController.md](./FiltrationSpineController.md) (`Filtration_7Unit.ic10`), [IceDemandController.md](./IceDemandController.md) (`Ice_Demand_Controller.ic10`), and [Cooler_BusHeater.md](./Cooler_BusHeater.md) (`Cooler_BusHeater.ic10`)

## Overview & Hardware Purpose
* **Automated Refrigerated Ice Feed (`VEND_ICE` + `<u>ICE_CRUSHER</u>`):**
  * **`VEND_ICE` (`d0` on `XFMR_5` Yellow):** Refrigerated Vending Machine storing **Nitrogen**, **Oxite**, and **Volatiles** ice stacks frozen and dispensing them via chute into `<u>ICE_CRUSHER</u>` based on whichever storage tank (`PA_STORE_N2`, `PA_STORE_O2`, `PA_STORE_CH4`/`PA_STORE_H2`) has the lowest fill percentage (`< 98%` of `38 MPa`).
  * **`<u>ICE_CRUSHER</u>` (Batch `sbn` on `XFMR_5` Yellow + White Data):** Melts dispensed ice into `MIX_BUS`, pausing automatically if `PA_MIX_BUS_ICE > 1,000 kPa` or `< 285 K` and shutting down once storage is full.
* **Base Atmospherics Waste Recovery (`<u>PA_BASE_WASTE</u>` + `<u>PUMP_BASE_WASTE</u>`):**
  * **`<u>PA_BASE_WASTE</u>` (Batch `lb` on `XFMR_5` Yellow):** Mounted on the insulated waste line coming from your base's single filtration unit, verifying upstream pressure is `> 10 kPa`.
  * **`<u>PUMP_BASE_WASTE</u>` (Regular Volume Pump @ `10 L`, Batch `sbn` on `XFMR_5` Yellow):** Transfers `Pol` + `N2O` (and any base `N2` carryover) into `MIX_BUS` next to `<u>ICE_CRUSHER</u>` whenever `PA_BASE_WASTE > 10 kPa`, `PA_MIX_BUS_ICE < 800 kPa`, and `PA_MIX_BUS_ICE ≥ 285 K`.
* **`MIX_BUS` Conditioning, Duplicate Analyzers & Failsafes:**
  * **`MIX_BUS_BUF`:** Small Insulated Tank absorbing molar pressure spikes from `<u>ICE_CRUSHER</u>`.
  * **`HEATER_BUS` (`d4` on `XFMR_2` Blue):** Pipe Heater warming `MIX_BUS` (`293–295 K`) whenever gas is present (`> 5 kPa`) so crushed-ice gas and base waste gas never condense.
  * **3x Isolated Duplicate Pipe Analyzers:** **`PA_MIX_BUS`** (`d3` on `XFMR_2` Blue), **`<u>PA_MIX_BUS_HX</u>`** (Batch `lb` on `XFMR_3` Purple), and **`PA_MIX_BUS_ICE`** (`d5` on `XFMR_5` Yellow) give each IC10 block direct `MIX_BUS` telemetry without bridging transformer domains.
  * **`COND_BUS` & `BPR_BUS`:** `COND_BUS` drains any transient liquid droplets at the lowest point of `MIX_BUS`, while `BPR_BUS` (`1,500 kPa` → Exterior Passive Vent) provides passive overpressure relief.
* **7-Gas Parallel Filtration Spine (`F_N2`–`F_POL` + `WASTE_BUS`):**
  * All 7 Filtration Units (`XFMR_1` **Orange**) draw in parallel from `[Brown]` `MIX_BUS` and return unfiltered gas through `[Yellow]` `WASTE_BUS` directly back to `MIX_BUS` while each unit's internal IC10 script drives its paired `100 L` Turbo Volume Pump (`VP_*` in [Subsystem 3](./Subsystem3-PureGasStorage.md)).

---

## Subsystem 2 Build & Piping Diagram

```mermaid
flowchart TD
    VEND_ICE["<b>VEND_ICE</b><br/>(Refrigerated Vending Machine | XFMR_5 d0)"]
    ICE["<b><u>ICE_CRUSHER</u></b><br/>(Ice Crusher | XFMR_5 Batch sbn)"]
    IN_BASE(["From Base Atmospherics:<br/>Single Filter Waste [Yellow]"])
    PA_WASTE["<b><u>PA_BASE_WASTE</u></b><br/>(Upstream Analyzer | XFMR_5 Batch lb)"]
    PUMP_WASTE["<b><u>PUMP_BASE_WASTE</u></b><br/>(Volume Pump @ 10 L | XFMR_5 Batch sbn)"]
    IN_HX(["From Counterflow HX:<br/>Cooled Exhaust ≤ 350 K [Brown]"])

    MIX_BUS["<b>MIX_BUS</b><br/>([Brown] Parallel Insulated Header)"]
    MIX_BUS_BUF[("<b>MIX_BUS_BUF</b><br/>(Small Insulated Buffer Tank)")]
    HEATER_BUS["<b>HEATER_BUS</b><br/>(Pipe Heater 293-295 K | XFMR_2 d4)"]
    PA_MIX_BUS["<b>PA_MIX_BUS</b><br/>(Pipe Analyzer #1 | XFMR_2 d3)"]
    PA_MIX_BUS_HX["<b><u>PA_MIX_BUS_HX</u></b><br/>(Pipe Analyzer #2 | XFMR_3 Batch lb)"]
    PA_MIX_BUS_ICE["<b>PA_MIX_BUS_ICE</b><br/>(Pipe Analyzer #3 | XFMR_5 d5)"]
    COND_BUS["<b>COND_BUS</b><br/>(Condensation Valve -> Liquid Drain)"]
    BPR_BUS["<b>BPR_BUS</b><br/>(Back-Pressure Reg @ 1,500 kPa -> Vent)"]
    WASTE_BUS["<b>WASTE_BUS</b><br/>([Yellow] Unfiltered Return Loop)"]

    F_N2["<b>F_N2</b> (Filtration 1: N2 | XFMR_1)"]
    F_O2["<b>F_O2</b> (Filtration 2: O2 | XFMR_1)"]
    F_H2["<b>F_H2</b> (Filtration 3: H2 | XFMR_1)"]
    F_CH4["<b>F_CH4</b> (Filtration 4: CH4 | XFMR_1)"]
    F_N2O["<b>F_N2O</b> (Filtration 5: N2O | XFMR_1)"]
    F_CO2["<b>F_CO2</b> (Filtration 6: CO2 | XFMR_1)"]
    F_POL["<b>F_POL</b> (Filtration 7: Pol X | XFMR_1)"]

    OUT_N2(["To Subsystem 3: N2 [Black]"])
    OUT_O2(["To Subsystem 3: O2 [White]"])
    OUT_H2(["To Subsystem 3: H2 [Red/Silver]"])
    OUT_CH4(["To Subsystem 3: CH4 [Red]"])
    OUT_N2O(["To Subsystem 3: N2O [Green]"])
    OUT_CO2(["To Subsystem 3: CO2 [Grey]"])
    OUT_POL(["To Subsystem 3: Pol [Yellow]"])

    %% Link 0: Chute Feed from Refrigerated Vending Machine
    VEND_ICE -. "Ice Chute" .-> ICE

    %% Links 1-3: Base Atmospherics Waste Feed -> MIX_BUS
    IN_BASE -- "[Yellow]" --> PA_WASTE
    PA_WASTE -- "[Yellow]" --> PUMP_WASTE
    PUMP_WASTE -- "Pol + N2O (< 800 kPa) [Brown]" --> MIX_BUS

    %% Links 4-12: Bus Conditioning, Buffer & Failsafes
    ICE -- "[Brown]" --> MIX_BUS
    IN_HX -- "[Brown]" --> MIX_BUS
    MIX_BUS -- "[Brown]" --> MIX_BUS_BUF
    MIX_BUS -- "[Brown]" --> HEATER_BUS
    MIX_BUS -- "[Brown]" --> PA_MIX_BUS
    MIX_BUS -- "[Brown]" --> PA_MIX_BUS_HX
    MIX_BUS -- "[Brown]" --> PA_MIX_BUS_ICE
    MIX_BUS -- "[Brown]" --> COND_BUS
    MIX_BUS -- "[Brown]" --> BPR_BUS

    %% Links 13-19: Parallel MIX_BUS Feeds -> All 7 Intakes
    MIX_BUS -- "[Brown]" --> F_N2
    MIX_BUS -- "[Brown]" --> F_O2
    MIX_BUS -- "[Brown]" --> F_H2
    MIX_BUS -- "[Brown]" --> F_CH4
    MIX_BUS -- "[Brown]" --> F_N2O
    MIX_BUS -- "[Brown]" --> F_CO2
    MIX_BUS -- "[Brown]" --> F_POL

    %% Links 20-27: All 7 Unfiltered Exhausts -> WASTE_BUS -> MIX_BUS
    F_N2 -- "Unfiltered [Yellow]" --> WASTE_BUS
    F_O2 -- "Unfiltered [Yellow]" --> WASTE_BUS
    F_H2 -- "Unfiltered [Yellow]" --> WASTE_BUS
    F_CH4 -- "Unfiltered [Yellow]" --> WASTE_BUS
    F_N2O -- "Unfiltered [Yellow]" --> WASTE_BUS
    F_CO2 -- "Unfiltered [Yellow]" --> WASTE_BUS
    F_POL -- "Unfiltered [Yellow]" --> WASTE_BUS
    WASTE_BUS -- "Direct Loop [Yellow]" --> MIX_BUS

    %% Links 28-34: Filtered Outputs -> Subsystem 3 Turbo Volume Pumps
    F_N2 -- "[Black]" --> OUT_N2
    F_O2 -- "[White]" --> OUT_O2
    F_H2 -- "[Red/Silver]" --> OUT_H2
    F_CH4 -- "[Red]" --> OUT_CH4
    F_N2O -- "[Green]" --> OUT_N2O
    F_CO2 -- "[Grey]" --> OUT_CO2
    F_POL -- "[Yellow]" --> OUT_POL

    %% Boundary & Pipe Node Styling
    style VEND_ICE fill:#16222f,stroke:#3498db,stroke-width:3px,color:#fff
    style IN_BASE fill:#3d3518,stroke:#f1c40f,stroke-width:3px,color:#fff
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

    %% Pipe Link Colors (1-to-1 Indexed 0 to 34)
    linkStyle 0 stroke:#3498db,stroke-width:3px,stroke-dasharray:5 5
    linkStyle 1,2,20,21,22,23,24,25,26,27,34 stroke:#f1c40f,stroke-width:3px
    linkStyle 3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19 stroke:#a0522d,stroke-width:3px
    linkStyle 28 stroke:#7f8c8d,stroke-width:3px
    linkStyle 29 stroke:#ecf0f1,stroke-width:3px
    linkStyle 30 stroke:#bdc3c7,stroke-width:3px,stroke-dasharray:6 4
    linkStyle 31 stroke:#e74c3c,stroke-width:3px
    linkStyle 32 stroke:#2ecc71,stroke-width:3px
    linkStyle 33 stroke:#95a5a6,stroke-width:3px
```
