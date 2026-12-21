# Stationeers Advanced Furnace — Transformer-Isolated Wiring Architecture

## Design Principles
* **Strict Data Isolation via Power Transformers:** In Stationeers, a **Power Transformer** (or **APC**) passes power downstream while acting as a **hard firewall for logic/data signals**. Every IC10 control block sits behind its own dedicated **Small Transformer** so `lb`/`sbn` batch instructions never collide with devices in neighboring blocks.
* **Duplicate Pipe Analyzers Over Network Bridging:** Rather than bridging two isolated data networks together to share a single Pipe Analyzer, dedicated duplicate analyzers (such as **`PA_MIX_BUS`** on the Thermal Conditioning network and **`PA_MIX_BUS_HX`** on the Heat Exchanger network) are mounted on the same pipe so each data bus stays 100% isolated.
* **Gas-Matched Wire Paint Colors:** Control and power wires feeding gas-specific valves, pumps, and heaters are spray-painted to match the **Stationeers Pipe Color Coding Standard** (`White` for O2, `Red` for CH4, `Red/Silver` for H2, `Green` for N2O, `Grey` for CO2, `Yellow` for Pollutants, `Black/Red` for Hot N2, `Black/Blue` for Cold N2, `Brown` for `MIX_BUS`, and `Orange` for `AF_IN` / Furnace control).
* **Labeller Underlines (`<u>...</u>`):** Every component underlined in the diagrams below **must** be named with a **Labeller** using that exact case-sensitive name.

---

## Master Power & Transformer Isolation Overview

```mermaid
flowchart TD
    MAIN_BUS["<b>Main Heavy Power Trunk</b><br/>(Station Battery / APC Output)"]

    XFMR_1["<b>Transformer 1: Filtration Spine</b><br/>(Isolates 7x Filtration Units + 7x VP_*)"]
    XFMR_2["<b>Transformer 2: Thermal Conditioning</b><br/>(Isolates Cooler, Bus Heater & Storage Heaters)"]
    XFMR_3["<b>Transformer 3: Counterflow HX</b><br/>(Isolates HX Controller, Pumps & Valves)"]
    XFMR_4["<b>Transformer 4: Furnace & Manifold</b><br/>(Isolates AF, Recipe Controller, Guard & 4x LEDs)"]

    MAIN_BUS -- "Heavy Power [Orange]" --> XFMR_1
    MAIN_BUS -- "Heavy Power [Blue]" --> XFMR_2
    MAIN_BUS -- "Heavy Power [Purple]" --> XFMR_3
    MAIN_BUS -- "Heavy Power [Orange]" --> XFMR_4

    style MAIN_BUS fill:#2c3034,stroke:#e67e22,stroke-width:3px,color:#fff
    style XFMR_1 fill:#25221e,stroke:#e67e22,stroke-width:3px,color:#fff
    style XFMR_2 fill:#1b2838,stroke:#3498db,stroke-width:3px,color:#fff
    style XFMR_3 fill:#2b1b36,stroke:#9b59b6,stroke-width:3px,color:#fff
    style XFMR_4 fill:#2d1f14,stroke:#e67e22,stroke-width:3px,color:#fff

    linkStyle 0 stroke:#e67e22,stroke-width:3px
    linkStyle 1 stroke:#3498db,stroke-width:3px
    linkStyle 2 stroke:#9b59b6,stroke-width:3px
    linkStyle 3 stroke:#e67e22,stroke-width:3px
```

---

## Block 1: Filtration Spine Wiring (`Transformer 1` Isolated Network)
*Each Filtration Unit contains its own internal `IC10` chip (`Filtration_7Unit.ic10`) wired via `d0` to its matching `VP_*` Volume Pump. No Labeller names are required in Block 1.*

```mermaid
flowchart LR
    XFMR_1["<b>Transformer 1</b><br/>(Data Firewall)"]

    F1["<b>Filtration 1: N2</b><br/>(Internal IC10)"]
    VP1["<b>VP_N2</b>"]

    F2["<b>Filtration 2: O2</b><br/>(Internal IC10)"]
    VP2["<b>VP_O2</b>"]

    F3["<b>Filtration 3: H2</b><br/>(Internal IC10)"]
    VP3["<b>VP_H2</b>"]

    F4["<b>Filtration 4: CH4</b><br/>(Internal IC10)"]
    VP4["<b>VP_CH4</b>"]

    F5["<b>Filtration 5: N2O</b><br/>(Internal IC10)"]
    VP5["<b>VP_N2O</b>"]

    F6["<b>Filtration 6: CO2</b><br/>(Internal IC10)"]
    VP6["<b>VP_CO2</b>"]

    F7["<b>Filtration 7: Pol</b><br/>(Internal IC10)"]
    VP7["<b>VP_POL</b>"]

    %% Power/Data Trunk from Transformer 1 (0-6)
    XFMR_1 -- "[Black]" --> F1
    XFMR_1 -- "[White]" --> F2
    XFMR_1 -- "[Red/Silver]" --> F3
    XFMR_1 -- "[Red]" --> F4
    XFMR_1 -- "[Green]" --> F5
    XFMR_1 -- "[Grey]" --> F6
    XFMR_1 -- "[Yellow]" --> F7

    %% d0 Screw Connections to Output Volume Pumps (7-13)
    F1 -- "d0 [Black]" --> VP1
    F2 -- "d0 [White]" --> VP2
    F3 -- "d0 [Red/Silver]" --> VP3
    F4 -- "d0 [Red]" --> VP4
    F5 -- "d0 [Green]" --> VP5
    F6 -- "d0 [Grey]" --> VP6
    F7 -- "d0 [Yellow]" --> VP7

    linkStyle 0,7 stroke:#7f8c8d,stroke-width:3px
    linkStyle 1,8 stroke:#ecf0f1,stroke-width:3px
    linkStyle 2,9 stroke:#bdc3c7,stroke-width:3px,stroke-dasharray:6 4
    linkStyle 3,10 stroke:#e74c3c,stroke-width:3px
    linkStyle 4,11 stroke:#2ecc71,stroke-width:3px
    linkStyle 5,12 stroke:#95a5a6,stroke-width:3px
    linkStyle 6,13 stroke:#f1c40f,stroke-width:3px
```

---

## Block 2: Thermal Conditioning & Bus Anti-Liquefaction Wiring (`Transformer 2` Isolated Network)
*Uses dedicated **`PA_MIX_BUS`** on `MIX_BUS` (separate from Block 3's duplicate analyzer) and targets **`<u>HTR_N2O</u>`** and **`<u>HTR_CO2</u>`** via `sbn`.*

```mermaid
flowchart LR
    XFMR_2["<b>Transformer 2</b><br/>(Data Firewall)"]
    IC_COOL["<b>IC Housing: Cooler_BusHeater</b><br/>(Cooler_BusHeater.ic10)"]

    PA_COLD["<b>PA_N2_COLD</b><br/>(Pipe Analyzer)"]
    COOLER["<b>COOLER</b><br/>(Medium Air Conditioner)"]
    PA_RAW["<b>PA_N2_RAW</b><br/>(Pipe Analyzer)"]
    PA_BUS["<b>PA_MIX_BUS</b><br/>(Dedicated Analyzer #1)"]
    HTR_BUS["<b>HEATER_BUS</b><br/>(Pipe Heater on MIX_BUS)"]
    ICE["<b>Ice Crusher</b><br/>(Over-Pressure Throttle)"]

    HTR_N2O["<b><u>HTR_N2O</u></b><br/>(Pipe Heater - Batch sbn)"]
    HTR_CO2["<b><u>HTR_CO2</u></b><br/>(Pipe Heater - Batch sbn)"]

    %% Power Feed (0)
    XFMR_2 -- "Isolated Data/Power [Blue]" --> IC_COOL

    %% Pin Connections d0-d5 & Batch sbn (1-8)
    IC_COOL -- "d0 [Black/Blue]" --> PA_COLD
    IC_COOL -- "d1 [Black/Blue]" --> COOLER
    IC_COOL -- "d2 [Black]" --> PA_RAW
    IC_COOL -- "d3 [Brown]" --> PA_BUS
    IC_COOL -- "d4 [Brown]" --> HTR_BUS
    IC_COOL -- "d5 [Brown]" --> ICE
    IC_COOL -. "sbn [Green]" .-> HTR_N2O
    IC_COOL -. "sbn [Grey]" .-> HTR_CO2

    linkStyle 0,1,2 stroke:#3498db,stroke-width:3px
    linkStyle 3 stroke:#7f8c8d,stroke-width:3px
    linkStyle 4,5,6 stroke:#a0522d,stroke-width:3px
    linkStyle 7 stroke:#2ecc71,stroke-width:3px,stroke-dasharray:6 4
    linkStyle 8 stroke:#95a5a6,stroke-width:3px,stroke-dasharray:6 4
```

---

## Block 3: Counterflow Heat Exchanger Wiring (`Transformer 3` Isolated Network)
*Uses its own duplicate **`<u>PA_MIX_BUS_HX</u>`** analyzer mounted on `MIX_BUS` so Block 3 never bridges networks with Block 2. Note: Update line 27 in `HX_Controller.ic10` to `HASH("PA_MIX_BUS_HX")`.*

```mermaid
flowchart LR
    XFMR_3["<b>Transformer 3</b><br/>(Data Firewall)"]
    IC_HX["<b>IC Housing: HX_Controller</b><br/>(HX_Controller.ic10)"]

    PA_EXH_IN["<b>PA_EXH_IN</b><br/>(Pipe Analyzer)"]
    PA_N2_IN["<b>PA_N2_IN</b><br/>(Pipe Analyzer)"]
    PA_EXH_OUT["<b>PA_EXH_OUT</b><br/>(Pipe Analyzer)"]
    V_RAW["<b>VALVE_N2_RAW</b><br/>(Digital Valve)"]
    V_REHEAT["<b>VALVE_REHEAT</b><br/>(Digital Valve)"]
    V_BUS["<b>VALVE_BUS</b><br/>(Digital Valve)"]

    N2_HOT[("<b><u>N2_HOT</u></b><br/>(Insulated Tank - Batch lb)")]
    P_N2["<b><u>PUMP_N2_OUT</u></b><br/>(Volume Pump - Batch sbn)"]
    P_EXH["<b><u>PUMP_EXH_OUT</u></b><br/>(Volume Pump - Batch sbn)"]
    PA_BUS_HX["<b><u>PA_MIX_BUS_HX</u></b><br/>(Duplicate Analyzer #2 - Batch lb)"]

    %% Power Feed (0)
    XFMR_3 -- "Isolated Data/Power [Purple]" --> IC_HX

    %% Pin Connections d0-d5 (1-6)
    IC_HX -- "d0 [Purple]" --> PA_EXH_IN
    IC_HX -- "d1 [Black/Red]" --> PA_N2_IN
    IC_HX -- "d2 [Brown]" --> PA_EXH_OUT
    IC_HX -- "d3 [Black]" --> V_RAW
    IC_HX -- "d4 [Black/Red]" --> V_REHEAT
    IC_HX -- "d5 [Brown]" --> V_BUS

    %% Batch lb / sbn Connections (7-10)
    IC_HX -. "lb [Black/Red]" .-> N2_HOT
    IC_HX -. "sbn [Black/Red]" .-> P_N2
    IC_HX -. "sbn [Brown]" .-> P_EXH
    IC_HX -. "lb [Brown]" .-> PA_BUS_HX

    linkStyle 0,1 stroke:#9b59b6,stroke-width:3px
    linkStyle 2,5,7,8 stroke:#e74c3c,stroke-width:3px,stroke-dasharray:6 4
    linkStyle 3,6,9,10 stroke:#a0522d,stroke-width:3px
    linkStyle 4 stroke:#7f8c8d,stroke-width:3px
```

---

## Block 4: Furnace & Injection Manifold Wiring (`Transformer 4` Isolated Network)
*Houses both **`AF_Recipe_Controller`** and **`AF_Manifold_Guard`** on the same isolated network behind `Transformer 4` so both chips can safely command the shared fuel/oxidizer Digital Valves (`VALVE_O2`, `VALVE_CH4`, `VALVE_H2`, `VALVE_N2O`) and `AF`, while **`PA_AF_IN`** and **`PA_AF_IN_GUARD`** use two duplicate Pipe Analyzers on `AF_IN` for clean separation.*

```mermaid
flowchart LR
    XFMR_4["<b>Transformer 4</b><br/>(Data Firewall)"]
    IC_REC["<b>IC Housing: AF_Recipe_Controller</b><br/>(AF_Recipe_Controller.ic10)"]
    IC_GRD["<b>IC Housing: AF_Manifold_Guard</b><br/>(AF_Manifold_Guard.ic10)"]

    DIAL["<b>DIAL_RECIPE</b><br/>(Logic Dial, Mode = 9)"]
    AF["<b>Advanced Furnace</b>"]

    V_O2["<b>VALVE_O2</b>"]
    V_CH4["<b>VALVE_CH4</b>"]
    V_H2["<b>VALVE_H2</b>"]
    V_N2O["<b>VALVE_N2O</b>"]
    V_HOT["<b>VALVE_N2_HOT</b>"]
    V_COLD["<b>VALVE_N2_COLD</b>"]

    PA_GUARD["<b>PA_AF_IN</b><br/>(Pipe Analyzer on AF_IN)"]
    FPUMP["<b><u>F_PUMP</u></b><br/>(Exhaust Pump - Batch sbn)"]
    LED1["<b><u>LED_RECIPE</u></b><br/>(Console LED)"]
    LED2["<b><u>LED_STATUS</u></b><br/>(Console LED)"]
    LED3["<b><u>LED_TEMP</u></b><br/>(Console LED)"]
    LED4["<b><u>LED_PRESS</u></b><br/>(Console LED)"]

    %% Power Feeds (0-1)
    XFMR_4 -- "Isolated Power [Orange]" --> IC_REC
    XFMR_4 -- "Isolated Power [Orange]" --> IC_GRD

    %% Recipe Controller Pins d0-d5 (2-7)
    IC_REC -- "d0 [Orange]" --> DIAL
    IC_REC -- "d1 [Orange]" --> AF
    IC_REC -- "d2 [Red]" --> V_CH4
    IC_REC -- "d3 [White]" --> V_O2
    IC_REC -- "d4 [Black/Red]" --> V_HOT
    IC_REC -- "d5 [Black/Blue]" --> V_COLD

    %% Manifold Guard Pins d0-d5 (8-13)
    IC_GRD -- "d0 [Orange]" --> PA_GUARD
    IC_GRD -- "d1 [White]" --> V_O2
    IC_GRD -- "d2 [Red]" --> V_CH4
    IC_GRD -- "d3 [Red/Silver]" --> V_H2
    IC_GRD -- "d4 [Green]" --> V_N2O
    IC_GRD -- "d5 [Orange]" --> AF

    %% Recipe Controller Batch sbn Targets (14-18)
    IC_REC -. "sbn [Purple]" .-> FPUMP
    IC_REC -. "sbn [Orange]" .-> LED1
    IC_REC -. "sbn [Orange]" .-> LED2
    IC_REC -. "sbn [Orange]" .-> LED3
    IC_REC -. "sbn [Orange]" .-> LED4

    linkStyle 0,1,2,3,8,13,15,16,17,18 stroke:#e67e22,stroke-width:3px
    linkStyle 4,10 stroke:#e74c3c,stroke-width:3px
    linkStyle 5,9 stroke:#ecf0f1,stroke-width:3px
    linkStyle 6 stroke:#e74c3c,stroke-width:3px,stroke-dasharray:6 4
    linkStyle 7 stroke:#3498db,stroke-width:3px,stroke-dasharray:6 4
    linkStyle 11 stroke:#bdc3c7,stroke-width:3px,stroke-dasharray:6 4
    linkStyle 12 stroke:#2ecc71,stroke-width:3px
    linkStyle 14 stroke:#9b59b6,stroke-width:3px
```

---

## Complete Labeller Checklist (All Underlined Components)
Use a **Labeller** with these exact case-sensitive strings before powering on the IC housings:

| Network Block | Exact Labeller Name | Device Type | Script That Targets It |
| :--- | :--- | :--- | :--- |
| **Block 2 (`Transformer 2`)** | `HTR_N2O` | Pipe Heater | `Cooler_BusHeater.ic10` (`sbn`) |
| **Block 2 (`Transformer 2`)** | `HTR_CO2` | Pipe Heater | `Cooler_BusHeater.ic10` (`sbn`) |
| **Block 3 (`Transformer 3`)** | `N2_HOT` | Insulated Tank | `HX_Controller.ic10` (`lb`) |
| **Block 3 (`Transformer 3`)** | `PUMP_N2_OUT` | Volume Pump | `HX_Controller.ic10` (`sbn`) |
| **Block 3 (`Transformer 3`)** | `PUMP_EXH_OUT` | Volume Pump | `HX_Controller.ic10` (`sbn`) |
| **Block 3 (`Transformer 3`)** | `PA_MIX_BUS_HX` | Pipe Analyzer *(Duplicate #2)* | `HX_Controller.ic10` (`lb`) |
| **Block 4 (`Transformer 4`)** | `F_PUMP` | Volume Pump | `AF_Recipe_Controller.ic10` (`sbn`) |
| **Block 4 (`Transformer 4`)** | `LED_RECIPE` | Console LED Display | `AF_Recipe_Controller.ic10` (`sbn`) |
| **Block 4 (`Transformer 4`)** | `LED_STATUS` | Console LED Display | `AF_Recipe_Controller.ic10` (`sbn`) |
| **Block 4 (`Transformer 4`)** | `LED_TEMP` | Console LED Display | `AF_Recipe_Controller.ic10` (`sbn`) |
| **Block 4 (`Transformer 4`)** | `LED_PRESS` | Console LED Display | `AF_Recipe_Controller.ic10` (`sbn`) |
