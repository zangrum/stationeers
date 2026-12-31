# Stationeers Advanced Furnace — Isolated Wiring Architecture

## Wiring Rules & Color Standard
* **Color = Isolation Domain (Not Gas Type):** In Stationeers, all cables touching each other share the same electrical and logic data network regardless of color. Therefore, **every cable inside a single transformer-isolated domain uses one solid color**, and wire colors **only change across a Transformer firewall** or when separating a **Data-Only** port:
  * **Red:** Main Heavy Power Trunk (upstream of all Transformers — **do not connect IC10 data devices here**; also powers continuous chamber cooling pump `VP_CHAMBER`).
  * **Orange:** `XFMR_1` Isolated Network (Filtration Spine — Power + Data).
  * **Blue:** `XFMR_2` Isolated Network (Thermal Conditioning, Bus Heater & Storage Line Heaters — Power + Data).
  * **Purple:** `XFMR_3` Isolated Network (Counterflow Heat Exchanger & `N2_RAW` HX Reserve Analyzer — Power + Data).
  * **Green:** `XFMR_4` Isolated Network (Advanced Furnace, Manifold Guard, `10 L` Stub Analyzers, `PA_DISP_HOT`/`COLD` for `PR_HOT`/`PR_COLD` gating, UI Controls, `SW_EJECT`, `CHUTE_DIV`, 3x Logic Memory & 7 furnace Medium LED Displays — Power + Data).
  * **Yellow:** `XFMR_5` Isolated Network (Refrigerated Vending Machine, Ice Crusher, Base Waste Recovery, Storage Demand Sensors & 2 Logic Memory Flags — Power + Data).
  * **Pink:** `XFMR_6` Isolated Network (Non-Furnace Storage & Room Telemetry — `IC_TELEM`, 9x `PA_DISP_*` [incl. duplicates of `HOT`/`COLD`], `GAS_SENSOR_CHAMBER`, 18x `LED_GAS_*`, 18x `LED_PRESS_*`, `LED_ROOM_PRESS`, `LED_ROOM_TEMP` — Power + Data).
  * **White (`Data-Only`):** Dedicated logic-only connections to devices with separate **Data** and **Power** ports (such as the **Advanced Furnace** and **Ice Crusher**).
* **Combined Power + Data Rule:** Standard 1-port devices (**Volume Pumps**, **Turbo Volume Pumps**, **Pressure Regulators**, **Digital Valves**, **Pipe Analyzers**, **Pipe Heaters**, **Logic Dials**, **Logic Buttons**, **Logic Memory**, **LED Displays**, **Gas Sensors**, **Refrigerated Vending Machine**, and **Filtration Units**) receive **both power and IC10 data over a single colored cable** from their block's Transformer—no second wire is needed.
* **Manual Regulators (`BPR_*` / Unscripted `PR_*`):** Passive/always-On regulators (like `BPR_N2_HOT`, `BPR_N2_COLD`, `BPR_BUS`, `BPR_CHAMBER`, and storage `BPR_*`) still require **power** (wire to their nearest local bus or the **Red** Main Heavy Power Trunk; never join two different solid-colored buses together). No Labeller name is needed for manual regulators.
* **Labeller Underlines (`<u>...</u>`):** Every component underlined below **must** be named with a **Labeller** using that exact case-sensitive string.

---

## Master Power & Transformer Isolation Overview

```mermaid
flowchart TD
    MAIN_BUS["<b>Main Heavy Power Trunk [Red]</b><br/>(Station Battery / APC Output)"]

    XFMR_1["<b>Transformer 1 (XFMR_1)</b><br/>(Data Firewall -> Filtration Spine)"]
    XFMR_2["<b>Transformer 2 (XFMR_2)</b><br/>(Data Firewall -> Thermal & Bus)"]
    XFMR_3["<b>Transformer 3 (XFMR_3)</b><br/>(Data Firewall -> Counterflow HX)"]
    XFMR_4["<b>Transformer 4 (XFMR_4)</b><br/>(Data Firewall -> Furnace, UI & Guard)"]
    XFMR_5["<b>Transformer 5 (XFMR_5)</b><br/>(Data Firewall -> Ice Demand & Base Waste)"]
    XFMR_6["<b>Transformer 6 (XFMR_6)</b><br/>(Data Firewall -> Storage & Room Telemetry)"]
    VP_CH["<b>VP_CHAMBER</b> (No Data)<br/>(Turbo Volume Pump @ 20-30 L)"]

    %% 0-6: Main Heavy Power Trunk (Red)
    MAIN_BUS -- "Heavy Power [Red]" --> XFMR_1
    MAIN_BUS -- "Heavy Power [Red]" --> XFMR_2
    MAIN_BUS -- "Heavy Power [Red]" --> XFMR_3
    MAIN_BUS -- "Heavy Power [Red]" --> XFMR_4
    MAIN_BUS -- "Heavy Power [Red]" --> XFMR_5
    MAIN_BUS -- "Heavy Power [Red]" --> XFMR_6
    MAIN_BUS -- "Continuous Power [Red]" --> VP_CH

    style MAIN_BUS fill:#3d1c1c,stroke:#e74c3c,stroke-width:3px,color:#fff
    style XFMR_1 fill:#3d2817,stroke:#e67e22,stroke-width:3px,color:#fff
    style XFMR_2 fill:#16222f,stroke:#3498db,stroke-width:3px,color:#fff
    style XFMR_3 fill:#2b1b36,stroke:#9b59b6,stroke-width:3px,color:#fff
    style XFMR_4 fill:#1b3826,stroke:#2ecc71,stroke-width:3px,color:#fff
    style XFMR_5 fill:#3d3518,stroke:#f1c40f,stroke-width:3px,color:#fff
    style XFMR_6 fill:#3d1e32,stroke:#ff69b4,stroke-width:3px,color:#fff

    linkStyle 0,1,2,3,4,5,6 stroke:#e74c3c,stroke-width:3px
```

---

## Block 1: Filtration Spine Network (`XFMR_1` — All Orange)
*All 7 Filtration Units and their paired **`VP_*` Turbo Volume Pumps (`100 L` max)** share a single **Orange** Power + Data bus behind `XFMR_1`.*

```mermaid
flowchart LR
    XFMR_1["<b>Transformer 1 (XFMR_1)</b><br/>(Firewall: Red In -> Orange Out)"]
    BUS_1["<b>Block 1 Shared Bus [Orange]</b><br/>(Combined Power + IC10 Data)"]

    F1["<b>Filtration 1: N2</b> + <b>VP_N2</b> Turbo (d0)"]
    F2["<b>Filtration 2: O2</b> + <b>VP_O2</b> Turbo (d0)"]
    F3["<b>Filtration 3: H2</b> + <b>VP_H2</b> Turbo (d0)"]
    F4["<b>Filtration 4: CH4</b> + <b>VP_CH4</b> Turbo (d0)"]
    F5["<b>Filtration 5: N2O</b> + <b>VP_N2O</b> Turbo (d0)"]
    F6["<b>Filtration 6: CO2</b> + <b>VP_CO2</b> Turbo (d0)"]
    F7["<b>Filtration 7: Pol</b> + <b>VP_POL</b> Turbo (d0)"]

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

## Block 2: Thermal Conditioning, Bus Heater & Storage Line Heaters (`XFMR_2` — All Blue)
*All 14 powered devices (`PA_COOL_LOOP`, `COOLER`, `PA_N2_RAW`, `PA_MIX_BUS`, `HEATER_BUS`, `PR_COOLER`, `<u>PA_N2_COLD</u>`, `<u>PUMP_N2_COLD</u>`, `<u>PA_HTR_N2O</u>`, `<u>HTR_N2O</u>`, `<u>PA_HTR_CO2</u>`, `<u>HTR_CO2</u>`, `<u>PA_RET</u>`, and `<u>PUMP_RET</u>`) are 1-port devices wired on a single **Blue** Power + Data bus behind `XFMR_2`.*

```mermaid
flowchart LR
    XFMR_2["<b>Transformer 2 (XFMR_2)</b><br/>(Firewall: Red In -> Blue Out)"]
    BUS_2["<b>Block 2 Shared Bus [Blue]</b><br/>(Combined Power + IC10 Data)"]
    IC_COOL["<b>IC Housing: Cooler_BusHeater</b><br/>(Cooler_BusHeater.ic10)"]

    PA_LOOP["<b>PA_COOL_LOOP</b> (d0)"]
    COOLER["<b>COOLER</b> (d1)"]
    PA_RAW["<b>PA_N2_RAW</b> (d2)"]
    PA_BUS["<b>PA_MIX_BUS</b> (d3)"]
    HTR_BUS["<b>HEATER_BUS</b> (d4)"]
    PR_COOL["<b>PR_COOLER</b> (d5)"]
    PA_COLD["<b><u>PA_N2_COLD</u></b> (Batch lbn)"]
    P_COLD["<b><u>PUMP_N2_COLD</u></b> Turbo (Batch sbn)"]
    PA_N2O["<b><u>PA_HTR_N2O</u></b> (Batch lbn)"]
    HTR_N2O["<b><u>HTR_N2O</u></b> (Batch sbn)"]
    PA_CO2["<b><u>PA_HTR_CO2</u></b> (Batch lbn)"]
    HTR_CO2["<b><u>HTR_CO2</u></b> (Batch sbn)"]
    PA_RET["<b><u>PA_RET</u></b> (Batch lbn <= 350 K)"]
    P_RET["<b><u>PUMP_RET</u></b> Turbo (Batch sbn)"]

    %% 0-15: Single Blue Domain
    XFMR_2 -- "Power + Data [Blue]" --> BUS_2
    BUS_2 -- "[Blue]" --> IC_COOL
    BUS_2 -- "[Blue]" --> PA_LOOP
    BUS_2 -- "[Blue]" --> COOLER
    BUS_2 -- "[Blue]" --> PA_RAW
    BUS_2 -- "[Blue]" --> PA_BUS
    BUS_2 -- "[Blue]" --> HTR_BUS
    BUS_2 -- "[Blue]" --> PR_COOL
    BUS_2 -- "[Blue]" --> PA_COLD
    BUS_2 -- "[Blue]" --> P_COLD
    BUS_2 -- "[Blue]" --> PA_N2O
    BUS_2 -- "[Blue]" --> HTR_N2O
    BUS_2 -- "[Blue]" --> PA_CO2
    BUS_2 -- "[Blue]" --> HTR_CO2
    BUS_2 -- "[Blue]" --> PA_RET
    BUS_2 -- "[Blue]" --> P_RET

    style XFMR_2 fill:#16222f,stroke:#3498db,stroke-width:3px,color:#fff
    style BUS_2 fill:#16222f,stroke:#3498db,stroke-width:3px,color:#fff

    linkStyle 0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15 stroke:#3498db,stroke-width:3px
```

---

## Block 3: 3-Tier Bucket-Brigade Counterflow HX (`XFMR_3` — All Purple)
*Every device in Block 3 (**4 IC housings**: `IC_HX_FLOW`, `IC_HX_LOAD`, `IC_HX_ROUTE` [all zero screw pins], `IC_HX_RESET` [`d0 = IC_HX_FLOW`]; **2 Logic Memory**: `MEM_HX_STATE`, `MEM_HX_PROC`; **11 Analyzers**; **10 Turbo Pumps**; **8 Digital Valves**; `PR_N2_RAW_FILL`; `BPR_N2_HOT`) shares one **Purple** Power + Data bus behind `XFMR_3` — see [HeatExhangerSubDiagram.md](./HeatExhangerSubDiagram.md).*

```mermaid
flowchart LR
    XFMR_3["<b>Transformer 3 (XFMR_3)</b><br/>Red In -> Purple Out"]
    BUS_3["<b>Block 3 Shared Bus [Purple]</b><br/>Combined Power + IC10 Data"]
    ICS["<b>4x IC Housings</b><br/>IC_HX_FLOW / IC_HX_LOAD<br/>IC_HX_ROUTE / IC_HX_RESET (d0=FLOW)"]
    MEMS["<b>2x Logic Memory</b><br/>MEM_HX_STATE / MEM_HX_PROC"]
    PAS["<b>11x Pipe Analyzers</b><br/>PA_EXH_IN / BATCH / OUT / RES<br/>PA_N2_RAW_HX / BUF / BATCH / OUT / RES<br/>PA_N2_WARM / HOT"]
    PUMPS["<b>10x Turbo Volume Pumps</b><br/>PUMP_EXH_LOAD / IN / OUT / ROUTE<br/>PUMP_N2_LOAD / IN / OUT / ROUTE<br/>PUMP_WARM_TO_RAD / HOT_TO_WARM"]
    VALVES["<b>8x Digital Valves</b><br/>V_SRC_BUF / WARM / HOT<br/>V_EXH_TO_BUS / BATCH<br/>V_DST_RAD / WARM / HOT"]
    REGS["<b>2x Regulators</b><br/>PR_N2_RAW_FILL (3,500 kPa)<br/>BPR_N2_HOT (45 MPa)"]

    XFMR_3 -- "Power + Data [Purple]" --> BUS_3
    BUS_3 -- "[Purple]" --> ICS
    BUS_3 -- "[Purple]" --> MEMS
    BUS_3 -- "[Purple]" --> PAS
    BUS_3 -- "[Purple]" --> PUMPS
    BUS_3 -- "[Purple]" --> VALVES
    BUS_3 -- "[Purple]" --> REGS

    style XFMR_3 fill:#2b1b36,stroke:#9b59b6,stroke-width:3px,color:#fff
    style BUS_3 fill:#2b1b36,stroke:#9b59b6,stroke-width:3px,color:#fff
    linkStyle 0,1,2,3,4,5,6 stroke:#9b59b6,stroke-width:3px
```

---

## Block 4: Furnace, UI, Status, Contents & Guard Controllers (`XFMR_4` — Green + White Data)
*All 5 furnace IC housings (`IC_UI`, `IC_FURN`, `IC_AF_LED`, `IC_AF_STATUS`, `IC_GRD`), `DIAL_RECIPE`, `<u>BTN_CONFIRM</u>`, `SW_EJECT` (`Furn d5`), `CHUTE_DIV` (`Status d1`), `PR_HOT`/`PR_COLD` (gated by `IC_FURN`), the 3 Logic Memory chips, all 4 `10 L` stub Pipe Analyzers, **`<u>PA_DISP_HOT</u>` & `<u>PA_DISP_COLD</u>`** (kept on Green for `IC_FURN` `PR_HOT`/`PR_COLD` gating), and the **7 furnace Medium LED Displays** share the **Green** Power + Data bus behind `XFMR_4`. All storage & room telemetry displays live separately on **`XFMR_6` (Pink)** below.*

```mermaid
flowchart LR
    XFMR_4["<b>Transformer 4 (XFMR_4)</b><br/>(Firewall: Red In -> Green Out)"]
    BUS_4["<b>Block 4 Shared Bus [Green]</b><br/>(Combined Power + IC10 Data)"]
    IC_UI["<b>IC_UI: AF_UI_Controller</b><br/>(AF_UI_Controller.ic10)"]
    IC_FURN["<b>IC_FURN: AF_Furnace_Controller</b><br/>(AF_Furnace_Controller.ic10)"]
    IC_AF_LED["<b>IC_AF_LED: AF_Status_Displays</b><br/>(AF_Status_Displays.ic10)"]
    IC_AF_STATUS["<b>IC_AF_STATUS: AF_Contents_Display</b><br/>(AF_Contents_Display.ic10)"]
    IC_GRD["<b>IC_GRD: AF_Manifold_Guard</b><br/>(AF_Manifold_Guard.ic10)"]

    DIAL["<b>DIAL_RECIPE</b> (UI d0 | Mode 11)"]
    BTN["<b><u>BTN_CONFIRM</u></b> (UI Batch lbn)"]
    EJECT["<b>SW_EJECT</b> (Furn d5 | Lever)"]
    CHUTE["<b>CHUTE_DIV</b> (Status d1 | Flip-Flop)"]
    MEMS["<b><u>MEM_TGT_TEMP</u> / <u>MEM_TGT_PRESS</u><br/><u>MEM_SEL_RECIPE</u></b> (3x Logic Memory)"]
    PA_GUARD["<b>PA_AF_IN</b> (Grd d0)"]
    PA_STUBS["<b><u>PA_STUB_O2</u> / <u>PA_STUB_CH4</u><br/><u>PA_STUB_HOT</u> / <u>PA_STUB_COLD</u></b> (Batch lbn)"]
    PA_PR_GATE["<b><u>PA_DISP_HOT</u> / <u>PA_DISP_COLD</u></b><br/>(Kept on Green for PR_HOT/PR_COLD)"]
    VALVES["<b>6x Manifold <u>VALVE_*</u></b> + <b><u>F_PUMP</u></b><br/>+ <b><u>PR_HOT</u> / <u>PR_COLD</u></b>"]
    LEDS_CTRL["<b><u>LED_PREVIEW</u> / <u>LED_PREP</u></b> (UI + Status Color)<br/><b><u>LED_TEMP</u> / <u>LED_PRESS</u></b> (Status Val + Color)<br/><b><u>LED_FURN_STATE</u> / <u>LED_REAGENTS</u> / <u>LED_CHUTE</u></b> (Contents)"]
    AF["<b>Advanced Furnace</b> (Furn d0 / LED d0 / Grd d5)<br/>(2-Port: Green Power + White Data)"]

    %% 0-13: Green Power + Data Bus
    XFMR_4 -- "Power + Data [Green]" --> BUS_4
    BUS_4 -- "[Green]" --> IC_UI
    BUS_4 -- "[Green]" --> IC_FURN
    BUS_4 -- "[Green]" --> IC_AF_LED
    BUS_4 -- "[Green]" --> IC_GRD
    BUS_4 -- "[Green]" --> DIAL
    BUS_4 -- "[Green]" --> BTN
    BUS_4 -- "[Green]" --> MEMS
    BUS_4 -- "[Green]" --> PA_GUARD
    BUS_4 -- "[Green]" --> PA_STUBS
    BUS_4 -- "[Green]" --> PA_PR_GATE
    BUS_4 -- "[Green]" --> VALVES
    BUS_4 -- "[Green]" --> LEDS_CTRL
    BUS_4 -- "[Green]" --> EJECT

    %% 14-17: Advanced Furnace (Green Power + White Data-Only), Status Chip & Chute Diverter
    BUS_4 -- "Power Port [Green]" --> AF
    BUS_4 -. "Data-Only Port [White]" .-> AF
    BUS_4 -- "[Green]" --> IC_AF_STATUS
    BUS_4 -- "[Green]" --> CHUTE

    style XFMR_4 fill:#1b3826,stroke:#2ecc71,stroke-width:3px,color:#fff
    style BUS_4 fill:#1b3826,stroke:#2ecc71,stroke-width:3px,color:#fff

    linkStyle 0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,16,17 stroke:#2ecc71,stroke-width:3px
    linkStyle 15 stroke:#ecf0f1,stroke-width:3px,stroke-dasharray:6 4
```

---

## Block 5: Refrigerated Ice Demand, Crusher & Base Waste Network (`XFMR_5` — Yellow + White Data)
*Both IC housings (`IC_WASTE` running `Bus_Crusher_Waste_Controller.ic10` and `IC_ICE` running `Ice_Demand_Controller.ic10`), both Logic Memory chips (`<u>MEM_WASTE_ACTIVE</u>`, `<u>MEM_CRUSHER_BUSY</u>`), `<u>VEND_ICE</u>`, `PA_STORE_*`, `PA_MIX_BUS_ICE` (`Waste d0`), `<u>PA_BASE_WASTE</u>`, and `<u>PUMP_BASE_WASTE</u>` share the **Yellow** Power + Data bus behind `XFMR_5`, while `<u>ICE_CRUSHER</u>` uses **Yellow** Power + **White** Data-Only.*

```mermaid
flowchart LR
    XFMR_5["<b>Transformer 5 (XFMR_5)</b><br/>(Firewall: Red In -> Yellow Out)"]
    BUS_5["<b>Block 5 Shared Bus [Yellow]</b><br/>(Combined Power + IC10 Data)"]
    IC_WASTE["<b>IC_WASTE: Bus_Crusher_Waste_Controller</b><br/>(Bus_Crusher_Waste_Controller.ic10)"]
    IC_ICE["<b>IC_ICE: Ice_Demand_Controller</b><br/>(Ice_Demand_Controller.ic10)"]

    MEMS_5["<b><u>MEM_WASTE_ACTIVE</u> / <u>MEM_CRUSHER_BUSY</u></b><br/>(2x Logic Memory)"]
    VEND["<b><u>VEND_ICE</u></b> (Batch sbn)<br/>Refrigerated Vending Machine"]
    PA_N2["<b>PA_STORE_N2</b> (Ice d1)<br/>Pipe Analyzer (N2_RAW)"]
    PA_O2["<b>PA_STORE_O2</b> (Ice d2)<br/>Pipe Analyzer (T_O2)"]
    PA_CH4["<b>PA_STORE_CH4</b> (Ice d3)<br/>Pipe Analyzer (T_CH4)"]
    PA_H2["<b>PA_STORE_H2</b> (Ice d4)<br/>Pipe Analyzer (T_H2)"]
    PA_BUS["<b>PA_MIX_BUS_ICE</b> (Waste d0)<br/>Duplicate Analyzer #3 (MIX_BUS)"]
    PA_WASTE["<b><u>PA_BASE_WASTE</u></b> (Batch lbn)<br/>Pipe Analyzer (Base Waste Upstream)"]
    P_WASTE["<b><u>PUMP_BASE_WASTE</u></b> Reg (Batch sbn)<br/>Volume Pump @ 10 L (Base Waste -> MIX_BUS)"]
    ICE["<b><u>ICE_CRUSHER</u></b> (Batch sbn / lbns)<br/>(2-Port: Yellow Power + White Data)"]

    %% 0-12: Yellow Power + Data Bus
    XFMR_5 -- "Power + Data [Yellow]" --> BUS_5
    BUS_5 -- "[Yellow]" --> IC_WASTE
    BUS_5 -- "[Yellow]" --> IC_ICE
    BUS_5 -- "[Yellow]" --> MEMS_5
    BUS_5 -- "[Yellow]" --> VEND
    BUS_5 -- "[Yellow]" --> PA_N2
    BUS_5 -- "[Yellow]" --> PA_O2
    BUS_5 -- "[Yellow]" --> PA_CH4
    BUS_5 -- "[Yellow]" --> PA_H2
    BUS_5 -- "[Yellow]" --> PA_BUS
    BUS_5 -- "[Yellow]" --> PA_WASTE
    BUS_5 -- "[Yellow]" --> P_WASTE

    %% 12-13: Ice Crusher (Yellow Power Port + White Data-Only Port)
    BUS_5 -- "Power Port [Yellow]" --> ICE
    BUS_5 -. "Data-Only Port [White]" .-> ICE

    style XFMR_5 fill:#3d3518,stroke:#f1c40f,stroke-width:3px,color:#fff
    style BUS_5 fill:#3d3518,stroke:#f1c40f,stroke-width:3px,color:#fff

    linkStyle 0,1,2,3,4,5,6,7,8,9,10,11,12 stroke:#f1c40f,stroke-width:3px
    linkStyle 13 stroke:#ecf0f1,stroke-width:3px,stroke-dasharray:6 4
```

---

## Block 6: Isolated Gas Storage & Room Telemetry (`XFMR_6` — All Pink)
*All non-furnace telemetry devices (`IC_TELEM`, `GAS_SENSOR_CHAMBER`, all **9x** `<u>PA_DISP_*</u>` analyzers [including **2x duplicates** of `PA_DISP_HOT` & `PA_DISP_COLD` so `IC_FURN` keeps its own copies on Green], **18x** `<u>LED_GAS_*</u>`, **18x** `<u>LED_PRESS_*</u>`, **`<u>LED_ROOM_PRESS</u>`**, and **`<u>LED_ROOM_TEMP</u>`**) share one isolated **Pink** Power + Data bus behind `XFMR_6`—zero code changes needed in [Gas_Telemetry_Displays.ic10](./Gas_Telemetry_Displays.ic10).*

```mermaid
flowchart LR
    XFMR_6["<b>Transformer 6 (XFMR_6)</b><br/>Red In -> Pink Out"]
    BUS_6["<b>Block 6 Shared Bus [Pink]</b><br/>Combined Power + IC10 Data"]
    IC_TELEM["<b><u>IC_TELEM</u>: Gas_Telemetry_Displays</b><br/>Gas_Telemetry_Displays.ic10"]
    SENS_CH["<b>GAS_SENSOR_CHAMBER</b><br/>Telem d0"]
    PA_DISP_6["<b>9x <u>PA_DISP_*</u> Tank Analyzers</b><br/>N2, O2, H2, CH4, N2O, CO2, POL<br/>+ 2x Duplicate HOT & COLD"]
    LEDS_MOL["<b>18x Twin <u>LED_GAS_*</u></b><br/>Mode=13 mol | Tank Farm & Control Room"]
    LEDS_PRES["<b>18x Twin <u>LED_PRESS_*</u></b><br/>Mode=14 Pa | Tank Farm & Control Room"]
    LEDS_ROOM["<b><u>LED_ROOM_PRESS</u> / <u>LED_ROOM_TEMP</u></b><br/>Mode=14 Pa / Mode=4 C"]

    XFMR_6 -- "Power + Data [Pink]" --> BUS_6
    BUS_6 -- "[Pink]" --> IC_TELEM
    BUS_6 -- "[Pink]" --> SENS_CH
    BUS_6 -- "[Pink]" --> PA_DISP_6
    BUS_6 -- "[Pink]" --> LEDS_MOL
    BUS_6 -- "[Pink]" --> LEDS_PRES
    BUS_6 -- "[Pink]" --> LEDS_ROOM

    style XFMR_6 fill:#3d1e32,stroke:#ff69b4,stroke-width:3px,color:#fff
    style BUS_6 fill:#3d1e32,stroke:#ff69b4,stroke-width:3px,color:#fff
    linkStyle 0,1,2,3,4,5,6 stroke:#ff69b4,stroke-width:3px
```

---

## Complete Labeller Checklist (All 48 Underlined Components)
Use a **Labeller** with these exact case-sensitive strings before powering on the IC housings:

| Isolated Domain | Exact Labeller Name | Device Type | Script That Targets It |
  | :--- | :--- | :--- | :--- |
  | **Block 2 (`XFMR_2` — Blue)** | `PUMP_N2_COLD` | **Turbo Volume Pump** *(`100 L` max)* | `Cooler_BusHeater.ic10` (`sbn`) |
  | **Block 2 (`XFMR_2` — Blue)** | `PA_N2_COLD` | Pipe Analyzer *(on `N2_COLD` tank line)* | `Cooler_BusHeater.ic10` (`lbn`) |
  | **Block 2 (`XFMR_2` — Blue)** | `PA_HTR_N2O` | Pipe Analyzer *(on `[Green]` `N2O` storage pipe)* | `Cooler_BusHeater.ic10` (`lbn`) |
  | **Block 2 (`XFMR_2` — Blue)** | `HTR_N2O` | Pipe Heater *(on `[Green]` `N2O` storage pipe)* | `Cooler_BusHeater.ic10` (`sbn`) |
  | **Block 2 (`XFMR_2` — Blue)** | `PA_HTR_CO2` | Pipe Analyzer *(on `[Grey]` `CO2` storage pipe)* | `Cooler_BusHeater.ic10` (`lbn`) |
  | **Block 2 (`XFMR_2` — Blue)** | `HTR_CO2` | Pipe Heater *(on `[Grey]` `CO2` storage pipe)* | `Cooler_BusHeater.ic10` (`sbn`) |
  | **Block 2 (`XFMR_2` — Blue)** | `PA_RET` | Pipe Analyzer *(after `RAD_N2_RET`)* | `Storage_Bus_Heaters.ic10` (`lbn` `≤ 350 K` & `> 5 kPa`) |
  | **Block 2 (`XFMR_2` — Blue)** | `PUMP_RET` | **Turbo Volume Pump** *(`100 L` max)* | `Storage_Bus_Heaters.ic10` (`sbn` drains to `N2_RAW`) |
  | **Block 3 (`XFMR_3` — Purple)** | `IC_HX_FLOW` / `IC_HX_LOAD` / `IC_HX_ROUTE` / `IC_HX_RESET` | 4x IC Housing *(`FLOW`/`LOAD`/`ROUTE` zero pins; `RESET` `d0 = IC_HX_FLOW`)* | `HX_Controller.ic10`, `HX_Cascade_Load.ic10`, `HX_Cascade_Route.ic10`, `HX_Reset.ic10` |
  | **Block 3 (`XFMR_3` — Purple)** | `MEM_HX_STATE` / `MEM_HX_PROC` | 2x Logic Memory | Shared state (`0..4`) & active HX pass flag (`0`/`1`) |
  | **Block 3 (`XFMR_3` — Purple)** | `PR_N2_RAW_FILL` / `BPR_N2_HOT` | Pressure Reg / BPR | `PR_N2_RAW_FILL` (`3,500 kPa`), `BPR_N2_HOT` (`45 MPa`) |
  | **Block 3 (`XFMR_3` — Purple)** | `PA_EXH_IN` / `BATCH` / `OUT` / `RES` | 4x Pipe Analyzers | Exhaust bucket-brigade telemetry |
  | **Block 3 (`XFMR_3` — Purple)** | `PA_N2_RAW_HX` / `BUF` / `BATCH` / `OUT` / `RES` / `WARM` / `HOT` | 7x Pipe Analyzers | `N2` bucket-brigade & 3-tier tank telemetry |
  | **Block 3 (`XFMR_3` — Purple)** | `PUMP_EXH_LOAD` / `IN` / `OUT` / `ROUTE` | 4x **Turbo Volume Pump** *(`100 L`)* | `EXH` load, `4.4 mol/t` HX pass, & route drain |
  | **Block 3 (`XFMR_3` — Purple)** | `PUMP_N2_LOAD` / `IN` / `OUT` / `ROUTE` | 4x **Turbo Volume Pump** *(`100 L`)* | `N2` load, `4.4 mol/t` HX pass, & route drain |
  | **Block 3 (`XFMR_3` — Purple)** | `PUMP_WARM_TO_RAD` / `PUMP_HOT_TO_WARM` | 2x **Turbo Volume Pump** *(`100 L`)* | Overflow `8`-tick pulses (`> 18,900` / `> 12,000 mol`) |
  | **Block 3 (`XFMR_3` — Purple)** | `V_SRC_BUF` / `WARM` / `HOT` | 3x Digital Valve *(`-1280984102`)* | `IC_HX_LOAD` source selector |
  | **Block 3 (`XFMR_3` — Purple)** | `V_EXH_TO_BUS` / `BATCH` & `V_DST_RAD` / `WARM` / `HOT` | 5x Digital Valve *(`-1280984102`)* | `IC_HX_ROUTE` post-pass destination valves |
  | **Block 4 (`XFMR_4` — Green)** | `BTN_CONFIRM` | **Logic Button** (`StructureLogicButton`, `491845673`) | `AF_UI_Controller.ic10` (`lbn`) |
  | **Block 4 (`XFMR_4` — Green)** | `SW_EJECT` | **Lever** (`Kit (Logic Switch)`) | `AF_Furnace_Controller.ic10` (`d5`, `Setting` → `Open = 1` without purging gas) |
  | **Block 4 (`XFMR_4` — Green)** | `CHUTE_DIV` | Chute Digital Flip Flop Splitter | `AF_Contents_Display.ic10` (`d1`, ore detect `3 s` hold & `EXPEL` divert) |
  | **Block 4 (`XFMR_4` — Green)** | `LED_FURN_STATE` / `LED_REAGENTS` / `LED_CHUTE` | 3x **Medium LED Display** *(`2x Kit (Console)` each)* | `AF_Contents_Display.ic10` (`sbn`) |
  | **Block 4 (`XFMR_4` — Green)** | `MEM_TGT_TEMP` | Logic Memory *(`Kit (Logic Memory)`)* | `AF_UI_Controller.ic10` (`sbn`), `AF_Furnace_Controller.ic10` (`lbn`), `AF_Status_Displays.ic10` (`lbn`) |
  | **Block 4 (`XFMR_4` — Green)** | `MEM_TGT_PRESS` | Logic Memory *(`Kit (Logic Memory)`)* | `AF_UI_Controller.ic10` (`sbn`), `AF_Furnace_Controller.ic10` (`lbn`), `AF_Status_Displays.ic10` (`lbn`) |
  | **Block 4 (`XFMR_4` — Green)** | `MEM_SEL_RECIPE` | Logic Memory *(`Kit (Logic Memory)`)* | `AF_UI_Controller.ic10` (`sbn`), `AF_Furnace_Controller.ic10` (`lbn`), `AF_Status_Displays.ic10` (`lbn`) |
  | **Block 4 (`XFMR_4` — Green)** | `LED_PREVIEW` | **Medium LED Display** *(`2x Kit (Console)`)* | `AF_UI_Controller.ic10` (`sbn`) |
  | **Block 4 (`XFMR_4` — Green)** | `LED_PREP` | **Medium LED Display** *(`2x Kit (Console)`)* | `AF_UI_Controller.ic10` (`sbn` text), `AF_Status_Displays.ic10` (`sbn` `Color`) |
  | **Block 4 (`XFMR_4` — Green)** | `PA_STUB_O2` | Pipe Analyzer *(on `10 L` `O2` stub)* | `AF_Furnace_Controller.ic10` (`lbn`) |
  | **Block 4 (`XFMR_4` — Green)** | `PA_STUB_CH4` | Pipe Analyzer *(on `10 L` `CH4` stub)* | `AF_Furnace_Controller.ic10` (`lbn`) |
  | **Block 4 (`XFMR_4` — Green)** | `PA_STUB_HOT` | Pipe Analyzer *(on `10 L` `N2_HOT` stub)* | `AF_Furnace_Controller.ic10` (`lbn`) |
  | **Block 4 (`XFMR_4` — Green)** | `PA_STUB_COLD` | Pipe Analyzer *(on `10 L` `N2_COLD` stub)* | `AF_Furnace_Controller.ic10` (`lbn`) |
  | **Block 4 (`XFMR_4` — Green)** | `F_PUMP` | **Turbo Volume Pump** *(`100 L` max)* | `AF_Furnace_Controller.ic10` (`sbn`) |
  | **Block 4 (`XFMR_4` — Green)** | `LED_TEMP` | **Medium LED Display** *(`2x Kit (Console)`)* | `AF_Status_Displays.ic10` (`sbn`) |
  | **Block 4 (`XFMR_4` — Green)** | `LED_PRESS` | **Medium LED Display** *(`2x Kit (Console)`)* | `AF_Status_Displays.ic10` (`sbn`) |
  | **Block 4 (`XFMR_4` — Green)** | `PA_DISP_HOT` / `PA_DISP_COLD` *(2x)* | 2x Pipe Analyzers *(Green copies)* | `AF_Furnace_Controller.ic10` (`PR_HOT`/`PR_COLD` temp gating) |
  | **Block 6 (`XFMR_6` — Pink)** | `IC_TELEM` | IC Housing | `Gas_Telemetry_Displays.ic10` (`d0 = GAS_SENSOR_CHAMBER`) |
  | **Block 6 (`XFMR_6` — Pink)** | `PA_DISP_N2` .. `POL` *(9x)* | 9x Pipe Analyzers *(incl. duplicates of `HOT`/`COLD`)* | `Gas_Telemetry_Displays.ic10` (`lbn` `TotalMoles` & `Pressure`) |
  | **Block 6 (`XFMR_6` — Pink)** | `LED_GAS_N2` .. `POL` *(18x)* | 18x **Medium LED Display** *(2x per gas, `Mode = 13` `mol`)* | `Gas_Telemetry_Displays.ic10` (`sbn`) |
  | **Block 6 (`XFMR_6` — Pink)** | `LED_PRESS_N2` .. `POL` *(18x)* | 18x **Medium LED Display** *(2x per gas, `Mode = 14` `Pa`)* | `Gas_Telemetry_Displays.ic10` (`sbn`) |
  | **Block 6 (`XFMR_6` — Pink)** | `LED_ROOM_PRESS` | **Medium LED Display** *(`Mode = 14` `Pa`)* | `Gas_Telemetry_Displays.ic10` (`sbn`) |
  | **Block 6 (`XFMR_6` — Pink)** | `LED_ROOM_TEMP` | **Medium LED Display** *(`Mode = 4` `°C`)* | `Gas_Telemetry_Displays.ic10` (`sbn`) |
  | **Block 5 (`XFMR_5` — Yellow)** | `MEM_WASTE_ACTIVE` | Logic Memory *(`Kit (Logic Memory)`)* | `Bus_Crusher_Waste_Controller.ic10` (`sbn`), `Ice_Demand_Controller.ic10` (`lbn`) |
  | **Block 5 (`XFMR_5` — Yellow)** | `MEM_CRUSHER_BUSY` | Logic Memory *(`Kit (Logic Memory)`)* | `Bus_Crusher_Waste_Controller.ic10` (`sbn`), `Ice_Demand_Controller.ic10` (`lbn`) |
  | **Block 5 (`XFMR_5` — Yellow)** | `VEND_ICE` | Refrigerated Vending Machine | `Ice_Demand_Controller.ic10` (`sbn` `RequestHash`) |
  | **Block 5 (`XFMR_5` — Yellow)** | `ICE_CRUSHER` | Ice Crusher *(2-Port)* | `Bus_Crusher_Waste_Controller.ic10` (`sbn`, `lbns`) |
  | **Block 5 (`XFMR_5` — Yellow)** | `PA_BASE_WASTE` | Pipe Analyzer *(Base waste upstream)* | `Bus_Crusher_Waste_Controller.ic10` (`lbn`) |
  | **Block 5 (`XFMR_5` — Yellow)** | `PUMP_BASE_WASTE` | Volume Pump *(Regular `10 L`)* | `Bus_Crusher_Waste_Controller.ic10` (`sbn`) |
