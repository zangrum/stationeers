# Subsystem 5: Furnace Injection Manifold (`AF_IN`) & Telemetry Wall

* **Back to Master Architecture:** [New-Advanced-Furnace.md](./New-Advanced-Furnace.md)
* **Wiring Reference:** [New-Advanced-Furnace-Wiring.md](./New-Advanced-Furnace-Wiring.md) (`XFMR_4` **Green** for all regulators/valves/analyzers/dial/LEDs)
* **Automation Scripts:** [AF_Recipe_Controller.md](./AF_Recipe_Controller.md) (`AF_Recipe_Controller.ic10`) and [InputManifoldProtection.md](./InputManifoldProtection.md) (`AF_Manifold_Guard.ic10`)

## Overview & Hardware Purpose
* **Uniform `1-Pipe (10 L)` Metering Stubs (`PR_*` Mounted Directly at Manifold):**
  * Every insulated pipe segment holds **`10 L`**. All 6 Pressure Regulators (**`PR_O2`**, **`PR_CH4`**, **`PR_H2`**, **`PR_HOT`**, **`PR_COLD`** @ **`2,500–5,000 kPa`**; **`PR_N2O`** @ **`1,200 kPa`**) mount directly at the Furnace Injection Manifold separated from their Digital Valves (`VALVE_*`) by **strictly `1-Pipe (10 L)`** each—preventing unequal walkway pipe lengths from skewing fuel-to-oxidizer ratios.
* **Stub Pre-Charge Verification (`<u>PA_STUB_*</u>`):**
  * Four batch-named Pipe Analyzers (**`<u>PA_STUB_O2</u>`**, **`<u>PA_STUB_CH4</u>`**, **`<u>PA_STUB_HOT</u>`**, **`<u>PA_STUB_COLD</u>`**, wired to `XFMR_4` **Green**) measure the `10 L` metering stubs directly so `AF_Recipe_Controller.ic10` verifies each stub is charged **`≥ 2,000 kPa`** before opening its valve.
* **Manifold Safety & Liquid Drain (`PA_AF_IN` + `COND_VALVE`):**
  * **`PA_AF_IN` (`d0` on `AF_Manifold_Guard.ic10`):** Monitors `[Orange]` `AF_IN` and slams `VALVE_O2`, `VALVE_CH4`, `VALVE_H2`, and `VALVE_N2O` shut if fuel and oxidizer coexist above `300 K`.
  * **`COND_VALVE`:** Condensation Valve at the lowest point of `AF_IN` piped to a liquid drain.
* **Operator Control & 4-Screen LED Telemetry Wall (`6x Kit (Console)` Total, Zero Circuitboards):**
  * **`DIAL_RECIPE` (`d0` on `IC_REC`, `Mode = 9`):** Logic Dial (`Kit (Logic I/O)`) selecting active mode (`0` = Purge/Idle, `1`–`9` = Alloys).
  * **`IC_REC` & `IC_GRD` (`2x Kit (IC Housing)`):** Run `AF_Recipe_Controller.ic10` and `AF_Manifold_Guard.ic10` on `XFMR_4` (**Green**).
  * **`<u>LED_RECIPE</u>` & `<u>LED_STATUS</u>` (`2x Small LED Display` — `1x Kit (Console)` each, `StructureConsoleLED5`):** Display active dial recipe (`0`–`9`) and state code (`0`–`4`).
  * **`<u>LED_TEMP</u>` & `<u>LED_PRESS</u>` (`2x Medium LED Display` — `2x Kit (Console)` each, `StructureConsoleLED8`):** Display full 4-digit Kelvin temperature (`K`) and 5-digit pressure (`kPa`) without truncation.

---

## Subsystem 5 Build, Manifold & Telemetry Diagram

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

    STUB_O2["<b>1-Pipe (10 L) Stub</b><br/>+ <u>PA_STUB_O2</u> (XFMR_4 Batch lb)"]
    STUB_CH4["<b>1-Pipe (10 L) Stub</b><br/>+ <u>PA_STUB_CH4</u> (XFMR_4 Batch lb)"]
    STUB_H2["<b>1-Pipe (10 L) Stub</b><br/>(Uniform 10 L)"]
    STUB_N2O["<b>1-Pipe (10 L) Stub</b><br/>(Uniform 10 L)"]
    STUB_HOT["<b>1-Pipe (10 L) Stub</b><br/>+ <u>PA_STUB_HOT</u> (XFMR_4 Batch lb)"]
    STUB_COLD["<b>1-Pipe (10 L) Stub</b><br/>+ <u>PA_STUB_COLD</u> (XFMR_4 Batch lb)"]

    VALVE_O2["<b>VALVE_O2</b> (Rec d3 / Grd d1)"]
    VALVE_CH4["<b>VALVE_CH4</b> (Rec d2 / Grd d2)"]
    VALVE_H2["<b>VALVE_H2</b> (Grd d3)"]
    VALVE_N2O["<b>VALVE_N2O</b> (Grd d4)"]
    VALVE_N2_HOT["<b>VALVE_N2_HOT</b> (Rec d4)"]
    VALVE_N2_COLD["<b>VALVE_N2_COLD</b> (Rec d5)"]

    AF_IN["<b>AF_IN</b><br/>([Orange] Insulated Pipe)"]
    PA_AF_IN["<b>PA_AF_IN</b><br/>(Pipe Analyzer | Grd d0)"]
    COND_VALVE["<b>COND_VALVE</b><br/>(Condensation Valve -> Liquid Drain)"]
    OUT_AF(["To Subsystem 1:<br/>Injected Charge [Orange]"])

    DIAL["<b>DIAL_RECIPE</b><br/>(Logic Dial Mode=9 | Rec d0)"]
    IC_REC["<b>IC_REC</b><br/>(IC Housing: AF_Recipe_Controller.ic10)"]
    IC_GRD["<b>IC_GRD</b><br/>(IC Housing: AF_Manifold_Guard.ic10)"]
    LED_REC["<b><u>LED_RECIPE</u></b><br/>(Small LED Display | 1x Kit Console)"]
    LED_STAT["<b><u>LED_STATUS</u></b><br/>(Small LED Display | 1x Kit Console)"]
    LED_TEMP["<b><u>LED_TEMP</u></b><br/>(Medium LED Display | 2x Kit Console)"]
    LED_PRESS["<b><u>LED_PRESS</u></b><br/>(Medium LED Display | 2x Kit Console)"]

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

    %% Links 27-33: Operator Dial, IC Housings & 4-LED Telemetry Wall (Green Data)
    DIAL -. "Recipe 0-9 [Green Data]" .-> IC_REC
    PA_AF_IN -. "Manifold Temp/Mix [Green Data]" .-> IC_GRD
    IC_GRD -. "Safety Interlock [Green Data]" .-> IC_REC
    IC_REC -. "[Green Data]" .-> LED_REC
    IC_REC -. "[Green Data]" .-> LED_STAT
    IC_REC -. "[Green Data]" .-> LED_TEMP
    IC_REC -. "[Green Data]" .-> LED_PRESS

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
    style IC_REC fill:#1b3826,stroke:#2ecc71,stroke-width:3px,color:#fff
    style IC_GRD fill:#1b3826,stroke:#2ecc71,stroke-width:3px,color:#fff
    style LED_REC fill:#16222f,stroke:#3498db,stroke-width:3px,color:#fff
    style LED_STAT fill:#16222f,stroke:#3498db,stroke-width:3px,color:#fff
    style LED_TEMP fill:#16222f,stroke:#3498db,stroke-width:3px,color:#fff
    style LED_PRESS fill:#16222f,stroke:#3498db,stroke-width:3px,color:#fff

    %% Pipe & Data Link Colors
    linkStyle 0,6,12,18 stroke:#ecf0f1,stroke-width:3px
    linkStyle 1,7,13,19 stroke:#e74c3c,stroke-width:3px
    linkStyle 2,8,14,20 stroke:#bdc3c7,stroke-width:3px,stroke-dasharray:6 4
    linkStyle 3,9,15,21 stroke:#2ecc71,stroke-width:3px
    linkStyle 4,10,16,22 stroke:#e74c3c,stroke-width:3px,stroke-dasharray:6 4
    linkStyle 5,11,17,23 stroke:#3498db,stroke-width:3px,stroke-dasharray:6 4
    linkStyle 24,25,26 stroke:#e67e22,stroke-width:3px
    linkStyle 27,28,29,30,31,32,33 stroke:#2ecc71,stroke-width:2px,stroke-dasharray:5 5
```
