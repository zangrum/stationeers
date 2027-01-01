# Stationeers Advanced Furnace & Gas Conditioning System — Master Architecture

## Overview & Build-Order Navigation Hub
This project is organized into **12 numbered, standalone subsystems** in recommended build order so you can build and run **Green Furnace (`09-Injection-Manifold-Furnace`)** safely **without building `12-Heat-Exchanger` (Purple) first**. Each subdirectory holds its own piping diagram, transformer-isolated wiring diagram, Labeller checklist, and `.ic10` scripts.

| Build Order | Subsystem Folder | Power / Data Domain | Can Run Without HX? |
| :-: | :--- | :--- | :---: |
| **01** | [01-Safety-Power/Safety-Power.md](./01-Safety-Power/Safety-Power.md) | **Bronze** — Dedicated Always-On Safety APC | **Yes (Build First)** |
| **02** | [02-Ice-And-Base-Waste/Ice-And-Base-Waste.md](./02-Ice-And-Base-Waste/Ice-And-Base-Waste.md) | **`XFMR_5` (Yellow)** + White Data | **Yes** |
| **03** | [03-Filtration-Spine/Filtration-Spine.md](./03-Filtration-Spine/Filtration-Spine.md) | **`XFMR_1` (Orange)** | **Yes** |
| **04** | [04-Pure-Gas-Storage/Pure-Gas-Storage.md](./04-Pure-Gas-Storage/Pure-Gas-Storage.md) | Multi-domain tank farm | **Yes** |
| **05** | [05-Bus-Storage-Heaters/Bus-Storage-Heaters.md](./05-Bus-Storage-Heaters/Bus-Storage-Heaters.md) | **`XFMR_2` (Blue)** — `IC_STORAGE_TEMP` | **Yes** |
| **06** | [06-Cold-Chiller/Cold-Chiller.md](./06-Cold-Chiller/Cold-Chiller.md) | **`XFMR_2` (Blue)** — `IC_COLD` | **Yes** |
| **07** | [07-Furnace-Chamber/Furnace-Chamber.md](./07-Furnace-Chamber/Furnace-Chamber.md) | **Bronze** (`VP_CHAMBER`) + **Green** (`AF`/`F_PUMP`) + **Pink** (`GAS_SENSOR_CHAMBER`) | **Yes** |
| **08** | [08-Exhaust-Waste/Exhaust-Waste.md](./08-Exhaust-Waste/Exhaust-Waste.md) | **Safety APC (`Bronze`)** — `EXH_HOT` `50,000 L` + `BPR_EXH_HOT` + Drain | **Yes (Permanent Safety)** |
| **09** | [09-Injection-Manifold-Furnace/Injection-Manifold-Furnace.md](./09-Injection-Manifold-Furnace/Injection-Manifold-Furnace.md) | **`XFMR_4` (Green)** + White Data | **Yes (`CH4`/`O2` fallback)** |
| **10** | [10-Gas-Telemetry/Gas_Telemetry_Displays.md](./10-Gas-Telemetry/Gas_Telemetry_Displays.md) | **`XFMR_6` (Pink)** | **Yes** |
| **11** | [11-Control-Room/ControlRoom.md](./11-Control-Room/ControlRoom.md) | **Green + Pink** *(kept separate)* | **Yes** |
| **12** | [12-Heat-Exchanger/HeatExhangerSubDiagram.md](./12-Heat-Exchanger/HeatExhangerSubDiagram.md) | **`XFMR_3` (Purple)** | *Optional / Build Later* |

* **Planning & Status:** [README.md](./README.md) · [Status.md](./Status.md) · [BillOfMaterials.md](./BillOfMaterials.md) · [PreparingForAdvanceFurnace.md](./PreparingForAdvanceFurnace.md) · [F1-Prefab-Reference.md](../F1-Prefab-Reference.md)

> **Diagram Convention:** Any component name **<u>underlined</u>** across diagrams **must** be named with a **Labeller** using that exact case-sensitive string so IC10 batch instructions (`lbn` / `sbn`) can target it.

---

## Wiring Rules & Color Standard
* **Color = Isolation Domain (Not Gas Type):** Every cable inside a single transformer-isolated domain uses one solid color, changing colors **only** across a Transformer firewall or **Data-Only** port:
  * **Yellow (Upstream Battery Trunk):** Main heavy power line coming in from the base battery system feeding the `Input` side of `XFMR_1`–`XFMR_6` and the **Safety APC** input. **Do not connect IC10 data devices here.** *(Advanced Furnace domain colors start at the transformer outputs; keep `XFMR_5`'s downstream Yellow bus strictly isolated from the upstream trunk!)*
  * **Bronze (Mandatory-On Output):** Always-On **Safety APC** output (`01-Safety-Power` — `BPR_*` relief regulators and `VP_CHAMBER`). *(Note: **`Red`** wire is reserved for base lighting across the base.)*
  * **Orange (`XFMR_1`):** `03-Filtration-Spine` + `VP_*` pumps.
  * **Blue (`XFMR_2`):** `05-Bus-Storage-Heaters` (`IC_STORAGE_TEMP`) + `06-Cold-Chiller` (`IC_COLD`).
  * **Purple (`XFMR_3`):** `12-Heat-Exchanger` (optional / built after Green).
  * **Green (`XFMR_4`):** `09-Injection-Manifold-Furnace` (5 furnace IC housings, `DIAL_RECIPE`, `BTN_CONFIRM`, `SW_EJECT`, `CHUTE_DIV`, 3x `MEM_*`, `PA_STUB_*`, Green copies of `PA_DISP_HOT`/`COLD`, 7 furnace LEDs).
  * **Yellow (`XFMR_5`):** `02-Ice-And-Base-Waste` (`IC_WASTE`, `IC_ICE`, `VEND_ICE`, `ICE_CRUSHER`, `PA_BASE_WASTE`, `PUMP_BASE_WASTE`, `PA_STORE_*`, 2x `MEM_*`).
  * **Pink (`XFMR_6`):** `10-Gas-Telemetry` (`IC_TELEM`, `GAS_SENSOR_CHAMBER`, 9x `PA_DISP_*`, 18x `LED_GAS_*`, 18x `LED_PRESS_*`, `LED_ROOM_PRESS`, `LED_ROOM_TEMP`).
  * **White (`Data-Only`):** Separate logic-only ports on 2-port devices (`AF` and `ICE_CRUSHER`).

---

## Master Power & Transformer Isolation Overview

```mermaid
flowchart TD
    MAIN_BUS["<b>Incoming Heavy Power Trunk [Yellow]</b><br/>(Furnace Feed From Base Battery System)"]
    SAFETY_APC["<b>01-Safety-Power: Safety APC [Bronze Out]</b><br/>BPR_EXH_HOT, Storage/Thermal BPR_*, VP_CHAMBER"]

    XFMR_1["<b>XFMR_1 [Orange]</b><br/>03-Filtration-Spine"]
    XFMR_2["<b>XFMR_2 [Blue]</b><br/>05-Bus-Storage-Heaters & 06-Cold-Chiller"]
    XFMR_3["<b>XFMR_3 [Purple]</b><br/>12-Heat-Exchanger (Optional)"]
    XFMR_4["<b>XFMR_4 [Green]</b><br/>09-Injection-Manifold-Furnace"]
    XFMR_5["<b>XFMR_5 [Yellow Out]</b><br/>02-Ice-And-Base-Waste (Isolated)"]
    XFMR_6["<b>XFMR_6 [Pink]</b><br/>10-Gas-Telemetry"]

    MAIN_BUS -- "Heavy Power [Yellow]" --> SAFETY_APC
    MAIN_BUS -- "Heavy Power [Yellow]" --> XFMR_1
    MAIN_BUS -- "Heavy Power [Yellow]" --> XFMR_2
    MAIN_BUS -- "Heavy Power [Yellow]" --> XFMR_3
    MAIN_BUS -- "Heavy Power [Yellow]" --> XFMR_4
    MAIN_BUS -- "Heavy Power [Yellow]" --> XFMR_5
    MAIN_BUS -- "Heavy Power [Yellow]" --> XFMR_6

    style MAIN_BUS fill:#3d3518,stroke:#f1c40f,stroke-width:3px,color:#fff
    style SAFETY_APC fill:#4a3219,stroke:#cd7f32,stroke-width:3px,color:#fff
    style XFMR_1 fill:#3d2817,stroke:#e67e22,stroke-width:3px,color:#fff
    style XFMR_2 fill:#16222f,stroke:#3498db,stroke-width:3px,color:#fff
    style XFMR_3 fill:#2b1b36,stroke:#9b59b6,stroke-width:3px,color:#fff
    style XFMR_4 fill:#1b3826,stroke:#2ecc71,stroke-width:3px,color:#fff
    style XFMR_5 fill:#3d3518,stroke:#f1c40f,stroke-width:3px,color:#fff
    style XFMR_6 fill:#3d1e32,stroke:#ff69b4,stroke-width:3px,color:#fff

    linkStyle 0,1,2,3,4,5,6 stroke:#f1c40f,stroke-width:3px
```

---

## Cross-Subsystem Pipe Flow Overview

```mermaid
flowchart TD
    S02["<b>02-Ice-And-Base-Waste</b><br/>(XFMR_5 Yellow)"]
    S03["<b>03-Filtration-Spine</b><br/>(XFMR_1 Orange)"]
    S04["<b>04-Pure-Gas-Storage</b><br/>(7 Pure Tanks + BPR_*)"]
    S06["<b>06-Cold-Chiller</b><br/>(XFMR_2 Blue)"]
    S07["<b>07-Furnace-Chamber</b><br/>(AF + F_PUMP)"]
    S08["<b>08-Exhaust-Waste</b><br/>(EXH_HOT 50kL + BPR 45MPa + Drain)"]
    S09["<b>09-Injection-Manifold-Furnace</b><br/>(XFMR_4 Green)"]
    S12["<b>12-Heat-Exchanger</b><br/>(XFMR_3 Purple | Optional)"]

    S02 -- "MIX_BUS [Brown]" --> S03
    S03 -- "7 Filtered Gases" --> S04
    S04 -- "N2_RAW [Black]" --> S06
    S04 -- "O2 / CH4 / H2 / N2O" --> S09
    S06 -- "Cold N2 [Black/Blue]" --> S09
    S09 -- "Injected Charge [Orange]" --> S07
    S07 -- "Hot Exhaust [Purple]" --> S08
    S08 -. "Optional HX Feed [Purple]" .-> S12
    S12 -. "Cooled Exhaust <= 350 K [Brown]" .-> S03
    S12 -. "Hot N2 [Black/Red]" .-> S09
    S12 -. "RAD_N2_RET -> N2_RAW [Black]" .-> S04

    style S02 fill:#3d3518,stroke:#f1c40f,stroke-width:2px,color:#fff
    style S03 fill:#3d2817,stroke:#e67e22,stroke-width:2px,color:#fff
    style S04 fill:#1e2b22,stroke:#2ecc71,stroke-width:2px,color:#fff
    style S06 fill:#16222f,stroke:#3498db,stroke-width:2px,color:#fff
    style S07 fill:#1e242b,stroke:#6c7a89,stroke-width:2px,color:#fff
    style S08 fill:#4a3219,stroke:#cd7f32,stroke-width:3px,color:#fff
    style S09 fill:#1b3826,stroke:#2ecc71,stroke-width:2px,color:#fff
    style S12 fill:#2b1b36,stroke:#9b59b6,stroke-width:2px,stroke-dasharray:5 5,color:#fff

    linkStyle 0 stroke:#a0522d,stroke-width:3px
    linkStyle 1 stroke:#2ecc71,stroke-width:3px
    linkStyle 2 stroke:#7f8c8d,stroke-width:3px
    linkStyle 3 stroke:#ecf0f1,stroke-width:3px
    linkStyle 4 stroke:#3498db,stroke-width:3px,stroke-dasharray:6 4
    linkStyle 5 stroke:#e67e22,stroke-width:3px
    linkStyle 6 stroke:#9b59b6,stroke-width:3px
    linkStyle 7 stroke:#9b59b6,stroke-width:2px,stroke-dasharray:5 5
    linkStyle 8 stroke:#a0522d,stroke-width:2px,stroke-dasharray:5 5
    linkStyle 9 stroke:#e74c3c,stroke-width:2px,stroke-dasharray:5 5
    linkStyle 10 stroke:#7f8c8d,stroke-width:2px,stroke-dasharray:5 5
```
