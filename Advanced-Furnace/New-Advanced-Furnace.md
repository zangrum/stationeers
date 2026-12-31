# Stationeers Advanced Furnace & Gas Conditioning System — Master Architecture

## Overview & Navigation Hub
This master page covers the **cross-subsystem piping topology** and links directly to the **5 dedicated Subsystem Build Pages** (plus the Counterflow Heat Exchanger sub-assembly) so every pipe, valve, regulator, analyzer, pump, sensor, dial, console LED, and IC housing is easy to locate and verify during construction.

* **Subsystem Build Pages (Individual Piping & Device Diagrams):**
  1. **[Subsystem 1: Actively Cooled 100–105 kPa Furnace Chamber](./Subsystem1-FurnaceChamber.md)** (`AF`, `F_PUMP`, `N2_CHAMBER`, `PR_CHAMBER`, `BPR_CHAMBER`, `VP_CHAMBER`, `RAD_CHAMBER`, `GAS_SENSOR_CHAMBER`)
  2. **[Subsystem 2: Main Gas Filtration Spine & Automated Ice Feed](./Subsystem2-FiltrationSpine.md)** (`VEND_ICE`, `ICE_CRUSHER`, `MIX_BUS`, `MIX_BUS_BUF`, `HEATER_BUS`, 3x `PA_MIX_BUS*`, `COND_BUS`, `BPR_BUS`, 7x Filtration Units, `WASTE_BUS`)
  3. **[Subsystem 3: Pure Gas Storage & Dedicated Heater Analyzers](./Subsystem3-PureGasStorage.md)** (7x `VP_*` Turbo Pumps, 7x `BPR_*` vents, 4x `PA_STORE_*`, `PA_HTR_N2O` + `HTR_N2O`, `PA_HTR_CO2` + `HTR_CO2`, 7x tanks, `PA_N2_RAW` exit)
  4. **[Subsystem 4: Nitrogen Thermal Conditioning](./Subsystem4-ThermalConditioning.md)** (`PA_N2_RAW`, `PR_COOLER`, `COOLER`, `PA_COOL_LOOP`, `PUMP_N2_COLD`, `PA_N2_COLD`, `N2_COLD`, `BPR_N2_COLD`, `RAD_COOLER`, `N2_HOT`, `BPR_N2_HOT`)
  5. **[Subsystem 5: Furnace Injection Manifold & Telemetry](./Subsystem5-InjectionManifold.md)** (6x `PR_*`, 6x `1-Pipe (10 L)` stubs + 4x `PA_STUB_*`, 6x `VALVE_*`, `AF_IN`, `PA_AF_IN`, `COND_VALVE`, `DIAL_RECIPE`, 4x `LED_*`)
  6. **[Counterflow Heat Exchanger Sub-Assembly](./HeatExhangerSubDiagram.md)** (`EXH_HOT`, `PA_EXH_IN`, `PUMP_EXH_IN`, `PA_N2_RAW_HX`, `PR_N2_RAW_FILL`, `N2_HX_BUF`, `PA_N2_RAW_BUF`, `PUMP_N2_IN`, `HX1`–`HX3`, `PA_EXH_OUT`, `PUMP_EXH_OUT`, `VALVE_EXH_TO_BUS`/`LOOP`, `PA_N2_OUT`, `PUMP_N2_OUT`, `VALVE_N2_TO_HOT`/`RAW`, `RAD_N2_RET`, `PA_RET`, `PUMP_RET`, `PA_N2_HOT`, `PA_MIX_BUS_HX`)
* **Wiring, BOM & Pre-Build Guides:**
  * **Wiring & Transformer Isolation:** [New-Advanced-Furnace-Wiring.md](./New-Advanced-Furnace-Wiring.md) (`XFMR_1`–`XFMR_5` & 20-item Labeller Checklist)
  * **Bill of Materials & Mining Prep:** [BillOfMaterials.md](./BillOfMaterials.md) and [PreparingForAdvanceFurnace.md](./PreparingForAdvanceFurnace.md)
* **IC10 Automation Scripts:**
  * [FiltrationSpineController.md](./FiltrationSpineController.md) (`Filtration_7Unit.ic10`)
  * [Cooler_BusHeater.md](./Cooler_BusHeater.md) (`Cooler_BusHeater.ic10`)
  * [IceDemandController.md](./IceDemandController.md) (`Ice_Demand_Controller.ic10`)
  * [HeatExhangerSubDiagram.md](./HeatExhangerSubDiagram.md) (`HX_Controller.ic10`, `HX_Cascade_Load.ic10`, `HX_Cascade_Route.ic10`, & `HX_Reset.ic10`)
  * [InputManifoldProtection.md](./InputManifoldProtection.md) (`AF_Manifold_Guard.ic10`)
  * [AF_Recipe_Controller.md](./AF_Recipe_Controller.md) (`AF_UI_Controller.ic10`, `AF_Furnace_Controller.ic10`, `AF_Status_Displays.ic10`, `AF_Manifold_Guard.ic10`, & non-furnace `Gas_Telemetry_Displays.ic10`)

> **Diagram Convention:** Any component name **<u>underlined</u>** across all diagrams **must** be named with a **Labeller** using that exact case-sensitive string so IC10 batch instructions (`lb` / `sbn`) can target it.

---

## Master System Overview Diagram (Cross-Subsystem Pipe Runs)

```mermaid
flowchart TD
    SYS_1["<b>1. Actively Cooled 100 kPa N2 Furnace Chamber</b><br/>(Subsystem1-FurnaceChamber.md)"]
    SYS_2["<b>2. Filtration Spine & Ice Feed</b><br/>(Subsystem2-FiltrationSpine.md)"]
    SYS_3["<b>3. Pure Gas Storage System</b><br/>(Subsystem3-PureGasStorage.md)"]
    SYS_4["<b>4. Nitrogen Thermal Conditioning</b><br/>(Subsystem4-ThermalConditioning.md)"]
    SYS_5["<b>5. Furnace Injection Manifold</b><br/>(Subsystem5-InjectionManifold.md)"]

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
