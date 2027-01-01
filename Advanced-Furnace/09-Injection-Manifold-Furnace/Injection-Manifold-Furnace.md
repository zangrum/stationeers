# 09 — Furnace Injection Manifold (`AF_IN`) & Green Automation (`XFMR_4` — Green)

* **Back to Master Architecture:** [Advanced-Furnace.md](../Advanced-Furnace.md)
* **Can Run Without HX:** Yes! `IC_FURN` falls back to `CH4`/`O2` combustion whenever `PA_STUB_HOT` is `< 2,000 kPa` or too cold. Just make sure [08-Exhaust-Waste](../08-Exhaust-Waste/Exhaust-Waste.md) (`EXH_HOT` `50,000 L` + `BPR_EXH_HOT` + `Passive Liquid Drain`) is connected to `F_PUMP` first!
* **Automation Scripts:** [AF_Recipe_Controller.md](./AF_Recipe_Controller.md) (`AF_UI_Controller.ic10`, `AF_Furnace_Controller.ic10`, `AF_Status_Displays.ic10`, `AF_Contents_Display.ic10`), [AlloyRecipes.md](./AlloyRecipes.md), and [InputManifoldProtection.md](./InputManifoldProtection.md) (`AF_Manifold_Guard.ic10`)
* **Related Rooms / Domains:** [10-Gas-Telemetry](../10-Gas-Telemetry/Gas_Telemetry_Displays.md) (`XFMR_6` Pink) · [11-Control-Room](../11-Control-Room/ControlRoom.md) (all 27 LEDs & signs)

## Overview & Hardware Purpose
* **Uniform `1-Pipe (10 L)` Metering Stubs (`PR_*` Mounted Directly at Manifold):**
  * Every insulated pipe segment holds **`10 L`**. All 6 Pressure Regulators (**`PR_O2`**, **`PR_CH4`**, **`PR_H2`**, **`PR_HOT`**, **`PR_COLD`** @ **`2,500–5,000 kPa`**; **`PR_N2O`** @ **`1,200 kPa`**) mount directly at the Furnace Injection Manifold separated from their Digital Valves (`VALVE_*`) by **strictly `1-Pipe (10 L)`** each—preventing unequal walkway pipe lengths from skewing fuel-to-oxidizer ratios.
* **Stub Pre-Charge Verification (`<u>PA_STUB_*</u>`):**
  * Four batch-named Pipe Analyzers (**`<u>PA_STUB_O2</u>`**, **`<u>PA_STUB_CH4</u>`**, **`<u>PA_STUB_HOT</u>`**, **`<u>PA_STUB_COLD</u>`**, wired to `XFMR_4` **Green**) measure the `10 L` metering stubs directly so `AF_Furnace_Controller.ic10` verifies each stub is charged **`≥ 2,000 kPa`** before opening its valve.
* **Manifold Safety & Liquid Drain (`PA_AF_IN` + `COND_VALVE`):**
  * **`PA_AF_IN` (`d0` on `AF_Manifold_Guard.ic10`):** Monitors `[Orange]` `AF_IN` and slams `VALVE_O2`, `VALVE_CH4`, `VALVE_H2`, and `VALVE_N2O` shut if fuel and oxidizer coexist above `300 K`.
  * **`COND_VALVE`:** Passive Liquid Drain (`StructurePassiveLiquidDrain`) at the lowest point of `AF_IN`.
* **Split Operator Control, Memory Interface & 24-Screen Medium LED Telemetry Wall (`48x Kit (Console)` Total):**
  * **`DIAL_RECIPE` (`d0` on `IC_UI`, `Mode = 11`) & `<u>BTN_CONFIRM</u>` (Logic Button `StructureLogicButton`):** Turn `DIAL_RECIPE` (`0` = Expel [gas + ore], `1` = Purge [gas only], `2`–`11` = Alloys including separate `10` Astroloy & `11` Stellite) to preview on `<u>LED_PREVIEW</u>`, then press `<u>BTN_CONFIRM</u>` to lock the string onto `<u>LED_PREP</u>` and commit target temperature/pressure/recipe ID to Logic Memory.
  * **`SW_EJECT` (`d5` on `IC_FURN`, Lever / `Kit (Logic Switch)`):** Flip **On** to open the furnace mould (`Open = 1`) and dump finished ingots into the output chute **without** purging hot pressurized gas; flip **Off** before loading the next batch.
  * **`<u>MEM_TGT_TEMP</u>`, `<u>MEM_TGT_PRESS</u>`, `<u>MEM_SEL_RECIPE</u>` (`3x Kit (Logic Memory)`):** Clean data interface linking `IC_UI` (`AF_UI_Controller.ic10`) to `IC_FURN` (`AF_Furnace_Controller.ic10`) and `IC_AF_LED` (`AF_Status_Displays.ic10`).
  * **`IC_UI`, `IC_FURN`, `IC_AF_LED`, `IC_AF_STATUS`, `IC_GRD` (`XFMR_4` Green) + `IC_TELEM` (`XFMR_6` Pink):** 5 dedicated furnace controllers (`IC_UI` selection/memory, `IC_FURN` closed-loop `± 25 K` / `± 250 kPa` regulation + `PR_HOT`/`PR_COLD` gating via Green copies of `PA_DISP_HOT`/`COLD`, `IC_AF_LED` status values & colors, `IC_AF_STATUS` contents/ready state + `CHUTE_DIV` flip-flop diverter, `IC_GRD` manifold auto-ignition safety) on **Green**, while non-furnace `IC_TELEM` (`18x LED_GAS_*`, `18x LED_PRESS_*`, `LED_ROOM_PRESS`/`TEMP`, `GAS_SENSOR_CHAMBER`, and `9x PA_DISP_*`) sits isolated on **`XFMR_6` Pink**.
  * **`CHUTE_DIV` (`d1` on `IC_AF_STATUS`, Chute Digital Flip Flop Splitter):** Inline right before `AF`'s inlet; straight path feeds `AF`, side branch routes unloaded ore to the output chute during `EXPEL` (`0`), and slot `0` `Occupied` feeds **`<u>LED_CHUTE</u>`** (`3 s` hold).
  * **`<u>LED_FURN_STATE</u>`, `<u>LED_REAGENTS</u>` & `<u>LED_CHUTE</u>` (`3x Medium LED Display` — `2x Kit (Console)` each):** Driven by `IC_AF_STATUS` showing `EXPEL`/`READY`/`MELT`/`EMPTY` (`Mode = 10`), live total `Reagents` (`Mode = 0`), and `DIVERT`/`ORE`/`CLEAR` (`Mode = 10`).
  * **`<u>LED_PREVIEW</u>` & `<u>LED_PREP</u>` (`2x Medium LED Display` — `2x Kit (Console)` each, `Mode = 10` String):** `IC_UI` sets preview text/color and `LED_PREP` string hash; `IC_AF_LED` sets `LED_PREP` color (**Red** Expel, **White** Purge, **Green** ready within `± 21.25 K` & `± 212.5 kPa`, **Yellow** conditioning).
  * **`<u>LED_TEMP</u>` & `<u>LED_PRESS</u>` (`2x Medium LED Display` — `2x Kit (Console)` each, `Mode = 0` Numeric):** Driven by `IC_AF_LED` showing live Kelvin (`K`) and kPa (`kPa`) colored **White** (Purge), **Green** (`≤ 50%` of `±`: `± 12.5 K` / `± 125 kPa`), **Yellow** (`50%–85%`: `12.5–21.25 K` / `125–212.5 kPa`), or **Red** (`≤ 15%` from edge or outside: `> ± 21.25 K` / `> ± 212.5 kPa`).
  * **9 Twin Gas Inventory Displays (`18x Medium LED Display`, `Mode = 13` `mol`):** `<u>LED_GAS_N2</u>`, `<u>LED_GAS_HOT</u>`, `<u>LED_GAS_COLD</u>`, `<u>LED_GAS_O2</u>`, `<u>LED_GAS_H2</u>`, `<u>LED_GAS_CH4</u>`, `<u>LED_GAS_N2O</u>`, `<u>LED_GAS_CO2</u>`, `<u>LED_GAS_POL</u>` (2x each: 1 set at the tank farm + 1 set inside the furnace control room) driven by 9 dedicated Green-network Pipe Analyzers (`<u>PA_DISP_*</u>`).
  * **Furnace Chamber Atmosphere Gauges (`2x Medium LED Display`):** `<u>LED_ROOM_PRESS</u>` (`Mode = 2` `kPa`, Green inside `95–110 kPa`) and `<u>LED_ROOM_TEMP</u>` (`Mode = 0` `K`, Green `≤ 313.15 K` / `40 °C`) driven by `GAS_SENSOR_CHAMBER` (`d0` on `IC_TELEM`).

---

## Subsystem 5 Build, Manifold & Control Wall Diagram

```mermaid
flowchart LR
    IN_O2(["From Subsystem 3: Tank O2 [White]"])
    IN_CH4(["From Subsystem 3: Tank CH4 [Red]"])
    IN_H2(["From Subsystem 3: Tank H2 [Red/Silver]"])
    IN_N2O(["From Subsystem 3: Tank N2O [Green]"])
    IN_HOT(["From Subsystem 4: Tank Hot N2 [Black/Red]"])
    IN_COLD(["From Subsystem 4: Tank Cold N2 [Black/Blue]"])

    PR_O2["<b>PR_O2</b> (2.5-5 MPa)"]
    PR_CH4["<b>PR_CH4</b> (2.5-5 MPa)"]
    PR_H2["<b>PR_H2</b> (2.5-5 MPa)"]
    PR_N2O["<b>PR_N2O</b> (1.2 MPa)"]
    PR_HOT["<b>PR_HOT</b> (2.5-5 MPa)"]
    PR_COLD["<b>PR_COLD</b> (2.5-5 MPa)"]

    STUB_O2["<b>1-Pipe (10 L) Stub</b><br/>+ <u>PA_STUB_O2</u> (XFMR_4 Batch lbn)"]
    STUB_CH4["<b>1-Pipe (10 L) Stub</b><br/>+ <u>PA_STUB_CH4</u> (XFMR_4 Batch lbn)"]
    STUB_H2["<b>1-Pipe (10 L) Stub</b><br/>(Uniform 10 L)"]
    STUB_N2O["<b>1-Pipe (10 L) Stub</b><br/>(Uniform 10 L)"]
    STUB_HOT["<b>1-Pipe (10 L) Stub</b><br/>+ <u>PA_STUB_HOT</u> (XFMR_4 Batch lbn)"]
    STUB_COLD["<b>1-Pipe (10 L) Stub</b><br/>+ <u>PA_STUB_COLD</u> (XFMR_4 Batch lbn)"]

    VALVE_O2["<b>VALVE_O2</b> (Furn d2 / Grd d1)"]
    VALVE_CH4["<b>VALVE_CH4</b> (Furn d1 / Grd d2)"]
    VALVE_H2["<b>VALVE_H2</b> (Grd d3)"]
    VALVE_N2O["<b>VALVE_N2O</b> (Grd d4)"]
    VALVE_N2_HOT["<b>VALVE_N2_HOT</b> (Furn d3)"]
    VALVE_N2_COLD["<b>VALVE_N2_COLD</b> (Furn d4)"]

    AF_IN["<b>AF_IN</b><br/>([Orange] Insulated Pipe)"]
    PA_AF_IN["<b>PA_AF_IN</b><br/>(Pipe Analyzer | Grd d0)"]
    COND_VALVE["<b>COND_VALVE</b><br/>(Passive Liquid Drain)"]
    OUT_AF(["To Subsystem 1:<br/>Injected Charge [Orange]"])

    DIAL["<b>DIAL_RECIPE</b><br/>(Logic Dial Mode=11 | UI d0)"]
    BTN["<b><u>BTN_CONFIRM</u></b><br/>(Logic Button | UI Batch lbn)"]
    EJECT["<b>SW_EJECT</b><br/>(Lever | Furn d5 -> Open)"]
    IC_UI["<b>IC_UI</b><br/>(IC Housing: AF_UI_Controller.ic10)"]
    MEMS["<b><u>MEM_TGT_TEMP</u> / <u>MEM_TGT_PRESS</u><br/><u>MEM_SEL_RECIPE</u></b> (3x Logic Memory)"]
    IC_FURN["<b>IC_FURN</b><br/>(IC Housing: AF_Furnace_Controller.ic10)"]
    IC_AF_LED["<b>IC_AF_LED</b><br/>(IC Housing: AF_Status_Displays.ic10)"]
    IC_AF_STATUS["<b>IC_AF_STATUS</b><br/>(AF_Contents_Display.ic10)"]
    CHUTE["<b>CHUTE_DIV</b><br/>(Flip-Flop | Status d1)"]
    IC_TELEM["<b>IC_TELEM</b> [XFMR_6 Pink]<br/>(Gas_Telemetry_Displays.ic10)"]
    IC_GRD["<b>IC_GRD</b><br/>(IC Housing: AF_Manifold_Guard.ic10)"]
    LED_UI["<b><u>LED_PREVIEW</u> / <u>LED_PREP</u></b><br/>(2x Medium LED | Mode=10 String)"]
    LED_GAUGE["<b><u>LED_TEMP</u> / <u>LED_PRESS</u></b><br/>(2x Medium LED | Mode=0 Numeric)"]
    LED_TWIN["<b>18x <u>LED_GAS_*</u> + 18x <u>LED_PRESS_*</u><br/>+ 2x <u>LED_ROOM_*</u></b> [XFMR_6 Pink]"]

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

    %% Links 27-39: Split UI, Memory Interface, Status LEDs, Contents/Chute, Telemetry & Furnace Regulation (Green Data)
    DIAL -. "Preview 0-11 [Green Data]" .-> IC_UI
    BTN -. "Confirm [Green Data]" .-> IC_UI
    IC_UI -. "Preview + Prep Hash [Green Data]" .-> LED_UI
    IC_UI -. "Write Targets [Green Data]" .-> MEMS
    MEMS -. "Read Targets [Green Data]" .-> IC_FURN
    MEMS -. "Read Targets [Green Data]" .-> IC_AF_LED
    IC_AF_LED -. "Prep Color Only [Green Data]" .-> LED_UI
    IC_AF_LED -. "Live K / kPa + Color [Green Data]" .-> LED_GAUGE
    IC_TELEM -. "Storage & Room Gauges [Pink Data]" .-> LED_TWIN
    PA_AF_IN -. "Manifold Safety [Green Data]" .-> IC_GRD
    EJECT -. "Eject Ingots (Keep Gas) [Green Data]" .-> IC_FURN
    MEMS -. "EXPEL Divert Flag [Green Data]" .-> IC_AF_STATUS
    IC_AF_STATUS -. "Divert / Ore Detect [Green Data]" .-> CHUTE

    %% Boundary & Pipe Node Styling
    style IN_O2 fill:#3a3f44,stroke:#ecf0f1,stroke-width:3px,color:#fff
    style IN_CH4 fill:#3d1c1c,stroke:#e74c3c,stroke-width:3px,color:#fff
    style IN_H2 fill:#382628,stroke:#bdc3c7,stroke-width:3px,stroke-dasharray:6 4,color:#fff
    style IN_N2O fill:#1b3826,stroke:#2ecc71,stroke-width:3px,color:#fff
    style IN_HOT fill:#2b1616,stroke:#e74c3c,stroke-width:3px,stroke-dasharray:6 4,color:#fff
    style IN_COLD fill:#16222f,stroke:#3498db,stroke-width:3px,stroke-dasharray:6 4,color:#fff
    style AF_IN fill:#3d2817,stroke:#e67e22,stroke-width:3px,color:#fff
    style OUT_AF fill:#3d2817,stroke:#e67e22,stroke-width:3px,color:#fff
    style DIAL fill:#1b3826,stroke:#2ecc71,stroke-width:3px,color:#fff
    style BTN fill:#1b3826,stroke:#2ecc71,stroke-width:3px,color:#fff
    style EJECT fill:#1b3826,stroke:#2ecc71,stroke-width:3px,color:#fff
    style IC_UI fill:#1b3826,stroke:#2ecc71,stroke-width:3px,color:#fff
    style MEMS fill:#2b1b36,stroke:#9b59b6,stroke-width:3px,color:#fff
    style IC_FURN fill:#1b3826,stroke:#2ecc71,stroke-width:3px,color:#fff
    style IC_AF_LED fill:#1b3826,stroke:#2ecc71,stroke-width:3px,color:#fff
    style IC_AF_STATUS fill:#1b3826,stroke:#2ecc71,stroke-width:3px,color:#fff
    style CHUTE fill:#1b3826,stroke:#2ecc71,stroke-width:3px,color:#fff
    style IC_TELEM fill:#3d1e32,stroke:#ff69b4,stroke-width:3px,color:#fff
    style IC_GRD fill:#1b3826,stroke:#2ecc71,stroke-width:3px,color:#fff
    style LED_UI fill:#16222f,stroke:#3498db,stroke-width:3px,color:#fff
    style LED_GAUGE fill:#16222f,stroke:#3498db,stroke-width:3px,color:#fff
    style LED_TWIN fill:#3d1e32,stroke:#ff69b4,stroke-width:3px,color:#fff

    %% Pipe & Data Link Colors
    linkStyle 0,6,12,18 stroke:#ecf0f1,stroke-width:3px
    linkStyle 1,7,13,19 stroke:#e74c3c,stroke-width:3px
    linkStyle 2,8,14,20 stroke:#bdc3c7,stroke-width:3px,stroke-dasharray:6 4
    linkStyle 3,9,15,21 stroke:#2ecc71,stroke-width:3px
    linkStyle 4,10,16,22 stroke:#e74c3c,stroke-width:3px,stroke-dasharray:6 4
    linkStyle 5,11,17,23 stroke:#3498db,stroke-width:3px,stroke-dasharray:6 4
    linkStyle 24,25,26 stroke:#e67e22,stroke-width:3px
    linkStyle 27,28,29,30,31,32,33,34,36,37,38,39 stroke:#2ecc71,stroke-width:2px,stroke-dasharray:5 5
    linkStyle 35 stroke:#ff69b4,stroke-width:2px,stroke-dasharray:5 5
```

---

## Wiring Diagram (`XFMR_4` — Green + White Data)
*All 5 furnace IC housings (`IC_UI`, `IC_FURN`, `IC_AF_LED`, `IC_AF_STATUS`, `IC_GRD`), `DIAL_RECIPE`, `<u>BTN_CONFIRM</u>`, `SW_EJECT` (`Furn d5`), `CHUTE_DIV` (`Status d1`), `PR_HOT`/`PR_COLD` (gated by `IC_FURN`), the 3 Logic Memory chips, all 4 `10 L` stub Pipe Analyzers, **`<u>PA_DISP_HOT</u>` & `<u>PA_DISP_COLD</u>`** (Green copies for `IC_FURN`), and the **7 furnace Medium LED Displays** share the **Green** bus behind `XFMR_4`. Storage & room telemetry live on **`XFMR_6` (Pink)** in [10-Gas-Telemetry](../10-Gas-Telemetry/Gas_Telemetry_Displays.md).*

```mermaid
flowchart LR
    XFMR_4["<b>Transformer 4 (XFMR_4)</b><br/>Yellow In -> Green Out"]
    BUS_4["<b>Block 4 Shared Bus [Green]</b><br/>Combined Power + IC10 Data"]
    IC_UI["<b>IC_UI</b><br/>AF_UI_Controller.ic10"]
    IC_FURN["<b>IC_FURN</b><br/>AF_Furnace_Controller.ic10"]
    IC_AF_LED["<b>IC_AF_LED</b><br/>AF_Status_Displays.ic10"]
    IC_AF_STATUS["<b>IC_AF_STATUS</b><br/>AF_Contents_Display.ic10"]
    IC_GRD["<b>IC_GRD</b><br/>AF_Manifold_Guard.ic10"]

    DIAL["<b>DIAL_RECIPE</b> (UI d0 | Mode 11)"]
    BTN["<b><u>BTN_CONFIRM</u></b> (StructureLogicButton)"]
    EJECT["<b>SW_EJECT</b> (Furn d5 | Lever)"]
    CHUTE["<b>CHUTE_DIV</b> (Status d1 | Flip-Flop)"]
    MEMS["<b><u>MEM_TGT_TEMP</u> / <u>MEM_TGT_PRESS</u><br/><u>MEM_SEL_RECIPE</u></b>"]
    PA_GUARD["<b>PA_AF_IN</b> (Grd d0)"]
    PA_STUBS["<b><u>PA_STUB_O2</u> / <u>CH4</u> / <u>HOT</u> / <u>COLD</u></b>"]
    PA_PR_GATE["<b><u>PA_DISP_HOT</u> / <u>PA_DISP_COLD</u></b><br/>(Green copies for PR gating)"]
    VALVES["<b>6x <u>VALVE_*</u></b> + <b><u>F_PUMP</u></b><br/>+ <b><u>PR_HOT</u> / <u>PR_COLD</u></b>"]
    LEDS_CTRL["<b>7x Furnace Medium LEDs</b><br/>PREVIEW / PREP / TEMP / PRESS<br/>FURN_STATE / REAGENTS / CHUTE"]
    AF["<b>Advanced Furnace</b> (2-Port)<br/>Green Power + White Data"]

    XFMR_4 -- "Power + Data [Green]" --> BUS_4
    BUS_4 -- "[Green]" --> IC_UI
    BUS_4 -- "[Green]" --> IC_FURN
    BUS_4 -- "[Green]" --> IC_AF_LED
    BUS_4 -- "[Green]" --> IC_AF_STATUS
    BUS_4 -- "[Green]" --> IC_GRD
    BUS_4 -- "[Green]" --> DIAL
    BUS_4 -- "[Green]" --> BTN
    BUS_4 -- "[Green]" --> EJECT
    BUS_4 -- "[Green]" --> CHUTE
    BUS_4 -- "[Green]" --> MEMS
    BUS_4 -- "[Green]" --> PA_GUARD
    BUS_4 -- "[Green]" --> PA_STUBS
    BUS_4 -- "[Green]" --> PA_PR_GATE
    BUS_4 -- "[Green]" --> VALVES
    BUS_4 -- "[Green]" --> LEDS_CTRL
    BUS_4 -- "Power Port [Green]" --> AF
    BUS_4 -. "Data-Only Port [White]" .-> AF

    style XFMR_4 fill:#1b3826,stroke:#2ecc71,stroke-width:3px,color:#fff
    style BUS_4 fill:#1b3826,stroke:#2ecc71,stroke-width:3px,color:#fff
    linkStyle 0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16 stroke:#2ecc71,stroke-width:3px
    linkStyle 17 stroke:#ecf0f1,stroke-width:3px,stroke-dasharray:6 4
```

## Labeller Checklist (`XFMR_4` — Green Domain)

| Exact Labeller Name | Device Type | Script That Targets It |
| :--- | :--- | :--- |
| **`BTN_CONFIRM`** | Logic Button (`StructureLogicButton`, `491845673`) | `AF_UI_Controller.ic10` (`lbn`) |
| **`SW_EJECT`** | Lever (`Kit (Logic Switch)`) | `AF_Furnace_Controller.ic10` (`d5`) |
| **`CHUTE_DIV`** | Chute Digital Flip Flop Splitter | `AF_Contents_Display.ic10` (`d1`) |
| **`MEM_TGT_TEMP` / `MEM_TGT_PRESS` / `MEM_SEL_RECIPE`** | 3x Logic Memory | `IC_UI`, `IC_FURN`, `IC_AF_LED`, `IC_AF_STATUS` |
| **`LED_PREVIEW` / `LED_PREP`** | 2x Medium LED (`Mode = 10`) | `IC_UI` + `IC_AF_LED` (`LED_PREP` `Color`) |
| **`LED_TGT_TEMP` / `LED_TGT_PRESS`** | 2x Medium LED (`Mode = 3` `K` / `Mode = 14` `Pa`) | `IC_UI` (active confirmed targets) |
| **`LED_TEMP` / `LED_PRESS`** | 2x Medium LED (`Mode = 3` `K` / `Mode = 14` `Pa`) | `IC_AF_LED` |
| **`LED_FURN_STATE` / `LED_REAGENTS` / `LED_CHUTE`** | 3x Medium LED (`Mode = 10` / `0` / `10`) | `IC_AF_STATUS` |
| **`PA_STUB_O2` / `CH4` / `HOT` / `COLD`** | 4x Pipe Analyzers (`10 L` stubs) | `IC_FURN` (`lbn`) |
| **`PA_DISP_HOT` / `PA_DISP_COLD`** *(Green copies)* | 2x Pipe Analyzers | `IC_FURN` (`PR_HOT`/`PR_COLD` temp gating) |
| **`F_PUMP`** | Turbo Volume Pump (`100 L`) | `IC_FURN` (`sbn`) |
