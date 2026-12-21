# Stationeers Advanced Furnace — Isolated Wiring Architecture

## Wiring Rules & Color Standard
* **Color = Isolation Domain (Not Gas Type):** In Stationeers, all cables touching each other share the same electrical and logic data network regardless of color. Therefore, **every cable inside a single transformer-isolated domain uses one solid color**, and wire colors **only change across a Transformer firewall** or when separating a **Data-Only** port:
  * **Red:** Main Heavy Power Trunk (upstream of all Transformers — **do not connect IC10 data devices here**).
  * **Orange:** `XFMR_1` Isolated Network (Filtration Spine — Power + Data).
  * **Blue:** `XFMR_2` Isolated Network (Thermal Conditioning & Bus Heater — Power + Data).
  * **Purple:** `XFMR_3` Isolated Network (Counterflow Heat Exchanger — Power + Data).
  * **Green:** `XFMR_4` Isolated Network (Advanced Furnace, Manifold Guard & LEDs — Power + Data).
  * **White (`Data-Only`):** Dedicated logic-only connections to devices with separate **Data** and **Power** ports (such as the **Advanced Furnace**, **Ice Crusher**, and **IC Housing Data** ports).
* **Combined Power + Data Rule:** Standard 1-port devices (**Volume Pumps**, **Digital Valves**, **Pipe Analyzers**, **Pipe Heaters**, **Logic Dials**, **Console LEDs**, and **Filtration Units**) receive **both power and IC10 data over a single colored cable** from their block's Transformer—no second wire is needed.
* **Labeller Underlines (`<u>...</u>`):** Every component underlined below **must** be named with a **Labeller** using that exact case-sensitive string.

---

## Master Power & Transformer Isolation Overview

```mermaid
flowchart TD
    MAIN_BUS["<b>Main Heavy Power Trunk [Red]</b><br/>(Station Battery / APC Output)"]

    XFMR_1["<b>Transformer 1 (XFMR_1)</b><br/>(Data Firewall -> Filtration Spine)"]
    XFMR_2["<b>Transformer 2 (XFMR_2)</b><br/>(Data Firewall -> Thermal & Bus)"]
    XFMR_3["<b>Transformer 3 (XFMR_3)</b><br/>(Data Firewall -> Counterflow HX)"]
    XFMR_4["<b>Transformer 4 (XFMR_4)</b><br/>(Data Firewall -> Furnace & Guard)"]

    %% 0-3: Main Heavy Power Trunk (Red)
    MAIN_BUS -- "Heavy Power [Red]" --> XFMR_1
    MAIN_BUS -- "Heavy Power [Red]" --> XFMR_2
    MAIN_BUS -- "Heavy Power [Red]" --> XFMR_3
    MAIN_BUS -- "Heavy Power [Red]" --> XFMR_4

    style MAIN_BUS fill:#3d1c1c,stroke:#e74c3c,stroke-width:3px,color:#fff
    style XFMR_1 fill:#3d2817,stroke:#e67e22,stroke-width:3px,color:#fff
    style XFMR_2 fill:#16222f,stroke:#3498db,stroke-width:3px,color:#fff
    style XFMR_3 fill:#2b1b36,stroke:#9b59b6,stroke-width:3px,color:#fff
    style XFMR_4 fill:#1b3826,stroke:#2ecc71,stroke-width:3px,color:#fff

    linkStyle 0,1,2,3 stroke:#e74c3c,stroke-width:3px
```

---

## Block 1: Filtration Spine Network (`XFMR_1` — All Orange)
*Every Filtration Unit and Output Volume Pump (`VP_*`) is a 1-port device: a single **Orange** heavy cable bus powers all 14 devices and carries `d0` logic signals between each Filtration Unit's internal `IC10` chip and its paired `VP_*` pump. (Optionally add individual Small Transformers per unit if you want isolated manual power switches).*

```mermaid
flowchart LR
    XFMR_1["<b>Transformer 1 (XFMR_1)</b><br/>(Firewall: Red In -> Orange Out)"]
    BUS_1["<b>Block 1 Shared Bus [Orange]</b><br/>(Combined Power + IC10 Data)"]

    F1["<b>Filtration 1: N2</b> + <b>VP_N2</b> (d0)"]
    F2["<b>Filtration 2: O2</b> + <b>VP_O2</b> (d0)"]
    F3["<b>Filtration 3: H2</b> + <b>VP_H2</b> (d0)"]
    F4["<b>Filtration 4: CH4</b> + <b>VP_CH4</b> (d0)"]
    F5["<b>Filtration 5: N2O</b> + <b>VP_N2O</b> (d0)"]
    F6["<b>Filtration 6: CO2</b> + <b>VP_CO2</b> (d0)"]
    F7["<b>Filtration 7: Pol</b> + <b>VP_POL</b> (d0)"]

    %% 0-7: Single Orange Domain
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

---

## Block 2: Thermal Conditioning & Bus Heater Network (`XFMR_2` — Blue + White Data)
*All 1-port devices (`PA_N2_COLD`, `COOLER`, `PA_N2_RAW`, `PA_MIX_BUS`, `HEATER_BUS`, `<u>HTR_N2O</u>`, `<u>HTR_CO2</u>`) share one **Blue** Power + Data bus. The **Ice Crusher** has separate `Power` and `Data` ports: wire its `Power` port to **Blue** (or **Red** main power) and its `Data` port (`d5`) to **White (Data-Only)** so you never bridge data across power trunks.*

```mermaid
flowchart LR
    XFMR_2["<b>Transformer 2 (XFMR_2)</b><br/>(Firewall: Red In -> Blue Out)"]
    BUS_2["<b>Block 2 Shared Bus [Blue]</b><br/>(Combined Power + IC10 Data)"]
    IC_COOL["<b>IC Housing: Cooler_BusHeater</b><br/>(Cooler_BusHeater.ic10)"]

    PA_COLD["<b>PA_N2_COLD</b> (d0)"]
    COOLER["<b>COOLER</b> (d1)"]
    PA_RAW["<b>PA_N2_RAW</b> (d2)"]
    PA_BUS["<b>PA_MIX_BUS</b> (d3)"]
    HTR_BUS["<b>HEATER_BUS</b> (d4)"]
    HTR_N2O["<b><u>HTR_N2O</u></b> (Batch sbn)"]
    HTR_CO2["<b><u>HTR_CO2</u></b> (Batch sbn)"]
    ICE["<b>Ice Crusher</b> (d5)<br/>(2-Port: Blue Power + White Data)"]

    %% 0-8: Blue Power + Data Bus
    XFMR_2 -- "Power + Data [Blue]" --> BUS_2
    BUS_2 -- "[Blue]" --> IC_COOL
    BUS_2 -- "[Blue]" --> PA_COLD
    BUS_2 -- "[Blue]" --> COOLER
    BUS_2 -- "[Blue]" --> PA_RAW
    BUS_2 -- "[Blue]" --> PA_BUS
    BUS_2 -- "[Blue]" --> HTR_BUS
    BUS_2 -- "[Blue]" --> HTR_N2O
    BUS_2 -- "[Blue]" --> HTR_CO2

    %% 9-10: Ice Crusher (Blue Power Port + White Data-Only Port)
    BUS_2 -- "Power Port [Blue]" --> ICE
    IC_COOL -. "Data-Only Port (d5) [White]" .-> ICE

    style XFMR_2 fill:#16222f,stroke:#3498db,stroke-width:3px,color:#fff
    style BUS_2 fill:#16222f,stroke:#3498db,stroke-width:3px,color:#fff

    linkStyle 0,1,2,3,4,5,6,7,8,9 stroke:#3498db,stroke-width:3px
    linkStyle 10 stroke:#ecf0f1,stroke-width:3px,stroke-dasharray:6 4
```

---

## Block 3: Counterflow Heat Exchanger Network (`XFMR_3` — All Purple)
*Every device in Block 3 (`PA_EXH_IN`, `PA_N2_IN`, `PA_EXH_OUT`, `VALVE_N2_RAW`, `VALVE_REHEAT`, `VALVE_BUS`, `<u>PUMP_N2_OUT</u>`, `<u>PUMP_EXH_OUT</u>`, and duplicate analyzer `<u>PA_MIX_BUS_HX</u>`) is a 1-port device wired on a single **Purple** Power + Data bus behind `XFMR_3`.*

```mermaid
flowchart LR
    XFMR_3["<b>Transformer 3 (XFMR_3)</b><br/>(Firewall: Red In -> Purple Out)"]
    BUS_3["<b>Block 3 Shared Bus [Purple]</b><br/>(Combined Power + IC10 Data)"]
    IC_HX["<b>IC Housing: HX_Controller</b><br/>(HX_Controller.ic10)"]

    PA_EXH_IN["<b>PA_EXH_IN</b> (d0)"]
    PA_N2_IN["<b>PA_N2_IN</b> (d1)"]
    PA_EXH_OUT["<b>PA_EXH_OUT</b> (d2)"]
    V_RAW["<b>VALVE_N2_RAW</b> (d3)"]
    V_REHEAT["<b>VALVE_REHEAT</b> (d4)"]
    V_BUS["<b>VALVE_BUS</b> (d5)"]
    P_N2["<b><u>PUMP_N2_OUT</u></b> (Batch sbn)"]
    P_EXH["<b><u>PUMP_EXH_OUT</u></b> (Batch sbn)"]
    PA_BUS_HX["<b><u>PA_MIX_BUS_HX</u></b> (Batch lb)"]

    %% 0-10: Single Purple Domain
    XFMR_3 -- "Power + Data [Purple]" --> BUS_3
    BUS_3 -- "[Purple]" --> IC_HX
    BUS_3 -- "[Purple]" --> PA_EXH_IN
    BUS_3 -- "[Purple]" --> PA_N2_IN
    BUS_3 -- "[Purple]" --> PA_EXH_OUT
    BUS_3 -- "[Purple]" --> V_RAW
    BUS_3 -- "[Purple]" --> V_REHEAT
    BUS_3 -- "[Purple]" --> V_BUS
    BUS_3 -- "[Purple]" --> P_N2
    BUS_3 -- "[Purple]" --> P_EXH
    BUS_3 -- "[Purple]" --> PA_BUS_HX

    style XFMR_3 fill:#2b1b36,stroke:#9b59b6,stroke-width:3px,color:#fff
    style BUS_3 fill:#2b1b36,stroke:#9b59b6,stroke-width:3px,color:#fff

    linkStyle 0,1,2,3,4,5,6,7,8,9,10 stroke:#9b59b6,stroke-width:3px
```

---

## Block 4: Furnace, Manifold Guard & Telemetry Network (`XFMR_4` — Green + White Data)
*All 1-port valves, sensors, pumps, and LED displays share one **Green** Power + Data bus so both `AF_Recipe_Controller` and `AF_Manifold_Guard` can read `PA_AF_IN` and control the shared valves. Because the **Advanced Furnace** has separate `Power` and `Data` ports, wire its heavy `Power` port to **Red** (or **Green**) and its `Data` port to **White (Data-Only)**.*

```mermaid
flowchart LR
    XFMR_4["<b>Transformer 4 (XFMR_4)</b><br/>(Firewall: Red In -> Green Out)"]
    BUS_4["<b>Block 4 Shared Bus [Green]</b><br/>(Combined Power + IC10 Data)"]
    IC_REC["<b>IC Housing: AF_Recipe_Controller</b><br/>(AF_Recipe_Controller.ic10)"]
    IC_GRD["<b>IC Housing: AF_Manifold_Guard</b><br/>(AF_Manifold_Guard.ic10)"]

    DIAL["<b>DIAL_RECIPE</b> (Rec d0)"]
    PA_GUARD["<b>PA_AF_IN</b> (Grd d0)"]
    V_O2["<b>VALVE_O2</b> (Rec d3 / Grd d1)"]
    V_CH4["<b>VALVE_CH4</b> (Rec d2 / Grd d2)"]
    V_H2["<b>VALVE_H2</b> (Grd d3)"]
    V_N2O["<b>VALVE_N2O</b> (Grd d4)"]
    V_HOT["<b>VALVE_N2_HOT</b> (Rec d4)"]
    V_COLD["<b>VALVE_N2_COLD</b> (Rec d5)"]
    FPUMP["<b><u>F_PUMP</u></b> (Batch sbn)"]
    LEDS["<b><u>LED_RECIPE</u> / <u>LED_STATUS</u><br/><u>LED_TEMP</u> / <u>LED_PRESS</u></b> (Batch sbn)"]
    AF["<b>Advanced Furnace</b> (Rec d1 / Grd d5)<br/>(2-Port: Red/Green Power + White Data)"]

    %% 0-12: Green Power + Data Bus
    XFMR_4 -- "Power + Data [Green]" --> BUS_4
    BUS_4 -- "[Green]" --> IC_REC
    BUS_4 -- "[Green]" --> IC_GRD
    BUS_4 -- "[Green]" --> DIAL
    BUS_4 -- "[Green]" --> PA_GUARD
    BUS_4 -- "[Green]" --> V_O2
    BUS_4 -- "[Green]" --> V_CH4
    BUS_4 -- "[Green]" --> V_H2
    BUS_4 -- "[Green]" --> V_N2O
    BUS_4 -- "[Green]" --> V_HOT
    BUS_4 -- "[Green]" --> V_COLD
    BUS_4 -- "[Green]" --> FPUMP
    BUS_4 -- "[Green]" --> LEDS

    %% 13-14: Advanced Furnace (Green/Red Power Port + White Data-Only Port)
    BUS_4 -- "Power Port [Green]" --> AF
    BUS_4 -. "Data-Only Port [White]" .-> AF

    style XFMR_4 fill:#1b3826,stroke:#2ecc71,stroke-width:3px,color:#fff
    style BUS_4 fill:#1b3826,stroke:#2ecc71,stroke-width:3px,color:#fff

    linkStyle 0,1,2,3,4,5,6,7,8,9,10,11,12,13 stroke:#2ecc71,stroke-width:3px
    linkStyle 14 stroke:#ecf0f1,stroke-width:3px,stroke-dasharray:6 4
```

---

## Complete Labeller Checklist (All Underlined Components)
Use a **Labeller** with these exact case-sensitive strings before powering on the IC housings:

| Isolated Domain | Exact Labeller Name | Device Type | Script That Targets It |
| :--- | :--- | :--- | :--- |
| **Block 2 (`XFMR_2` — Blue)** | `HTR_N2O` | Pipe Heater | `Cooler_BusHeater.ic10` (`sbn`) |
| **Block 2 (`XFMR_2` — Blue)** | `HTR_CO2` | Pipe Heater | `Cooler_BusHeater.ic10` (`sbn`) |
| **Block 3 (`XFMR_3` — Purple)** | `N2_HOT` | Insulated Tank *(Passive — no wire)* | `HX_Controller.ic10` (`lb`) |
| **Block 3 (`XFMR_3` — Purple)** | `PUMP_N2_OUT` | Volume Pump | `HX_Controller.ic10` (`sbn`) |
| **Block 3 (`XFMR_3` — Purple)** | `PUMP_EXH_OUT` | Volume Pump | `HX_Controller.ic10` (`sbn`) |
| **Block 3 (`XFMR_3` — Purple)** | `PA_MIX_BUS_HX` | Pipe Analyzer *(Duplicate #2)* | `HX_Controller.ic10` (`lb`) |
| **Block 4 (`XFMR_4` — Green)** | `F_PUMP` | Volume Pump | `AF_Recipe_Controller.ic10` (`sbn`) |
| **Block 4 (`XFMR_4` — Green)** | `LED_RECIPE` | Console LED Display | `AF_Recipe_Controller.ic10` (`sbn`) |
| **Block 4 (`XFMR_4` — Green)** | `LED_STATUS` | Console LED Display | `AF_Recipe_Controller.ic10` (`sbn`) |
| **Block 4 (`XFMR_4` — Green)** | `LED_TEMP` | Console LED Display | `AF_Recipe_Controller.ic10` (`sbn`) |
| **Block 4 (`XFMR_4` — Green)** | `LED_PRESS` | Console LED Display | `AF_Recipe_Controller.ic10` (`sbn`) |
