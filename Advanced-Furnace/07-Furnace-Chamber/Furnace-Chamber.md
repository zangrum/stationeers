# 07 — Actively Cooled `100–105 kPa` Nitrogen Furnace Chamber (Luna)

* **Back to Master Architecture:** [Advanced-Furnace.md](../Advanced-Furnace.md)
* **Exhaust Output:** [08-Exhaust-Waste](../08-Exhaust-Waste/Exhaust-Waste.md) (`EXH_HOT` Large `50,000 L` + `BPR_EXH_HOT` — **works with zero HX built**)
* **Safety Power (`VP_CHAMBER`):** [01-Safety-Power](../01-Safety-Power/Safety-Power.md)
* **Furnace Automation:** [09-Injection-Manifold-Furnace/AF_Recipe_Controller.md](../09-Injection-Manifold-Furnace/AF_Recipe_Controller.md)
* **Chamber Sensor (`XFMR_6` Pink):** [10-Gas-Telemetry/Gas_Telemetry_Displays.md](../10-Gas-Telemetry/Gas_Telemetry_Displays.md)

## Overview & Hardware Purpose
* **Why `100 kPa` Cooled Nitrogen Protects Chutes & Wires:** In Luna's `0 kPa` vacuum, convection is zero—so chutes and wires inside the cell cannot shed radiant heat absorbed from the `1,900 K` Advanced Furnace. Pressurizing the welded 1-cell steel frame cavity (`8,000 L`) to **`100 kPa` (`~330 mol`) of continuously cooled Nitrogen (`20–40 °C`)** gives chutes and cables active convective heat transfer into the cool Nitrogen blanket, preventing thermal meltdowns indefinitely.
* **Pressure & Thermal Expansion Regulation (`100–105 kPa` Deadband):**
  * **`N2_CHAMBER`:** Small Insulated Tank outside the cell pre-charged to **`2,000–5,000 kPa`** with `20 °C` (`293 K`) Nitrogen (`[Black]`).
  * **`PR_CHAMBER`:** Standard Pressure Regulator set to **`100 kPa`** feeding from `N2_CHAMBER` into `P_VENT_IN`.
  * **`BPR_CHAMBER`:** Back-Pressure Regulator set to **`105 kPa`** bleeding expanded warm Nitrogen from `P_VENT_OUT` back into `N2_CHAMBER` (`5 kPa` deadband prevents regulator oscillation).
* **Continuous Active Heat Rejection (`VP_CHAMBER` + `RAD_CHAMBER`):**
  * **`VP_CHAMBER`:** **Turbo Volume Pump** (`Kit (Turbo Volume Pump)`, `100 L` max) set to **`20–30 L`** (wired to constant power on **Bronze**) continuously drawing warm Nitrogen out of `P_VENT_OUT`, pushing it through **`RAD_CHAMBER` (`1x Kit (Medium Radiator)` in Luna's `0 kPa` vacuum)**, and returning chilled `~20 °C` Nitrogen into `P_VENT_IN`.
* **Chamber Telemetry & Hardening:**
  * **`GAS_SENSOR_CHAMBER`:** Interior Gas Sensor (`Kit (Sensor)`) verifying `100–105 kPa` pressure and `20–40 °C` chamber temperature.
  * **Hardware Hardening:** Mount **`AF` (`Advanced Furnace`)** flush against the welded steel frame wall so ore/ingot chutes exit the cell immediately, and use **`Cable Coil (Heavy)`** exclusively inside the cell.

---

## Subsystem 1 Build & Piping Diagram

```mermaid
flowchart LR
    IN_MANIFOLD(["From Subsystem 5:<br/>Injected Charge [Orange]"])
    AF["<b>AF</b><br/>(Advanced Furnace — Rec d1 / Grd d5)<br/>Inside 1-Cell Welded Steel Frame"]
    F_PUMP["<b><u>F_PUMP</u></b><br/>(Turbo Volume Pump @ 100 L | Batch sbn)"]
    OUT_HX(["To Subsystem 4 / HX:<br/>Hot Exhaust [Purple]"])

    GAS_SENS["<b>GAS_SENSOR_CHAMBER</b><br/>(Interior Gas Sensor: 100-105 kPa / 20-40°C)"]
    P_VENT_IN["<b>P_VENT_IN</b><br/>(Passive Vent — Cool N2 Return)"]
    P_VENT_OUT["<b>P_VENT_OUT</b><br/>(Passive Vent — Warm N2 Extraction)"]
    N2_CHAMBER[("<b>N2_CHAMBER</b><br/>(Insulated Tank [Black] 2-5 MPa @ 20°C)")]
    PR_CHAMBER["<b>PR_CHAMBER</b><br/>(Pressure Reg @ 100 kPa)"]
    BPR_CHAMBER["<b>BPR_CHAMBER</b><br/>(Back-Pressure Reg @ 105 kPa)"]
    VP_CHAMBER["<b>VP_CHAMBER</b><br/>(Turbo Volume Pump @ 20-30 L | Bronze Power)"]
    RAD_CHAMBER["<b>RAD_CHAMBER</b><br/>(1x Medium Radiator in Luna Vacuum)"]

    %% Links 0-2: Furnace Charge & Exhaust
    IN_MANIFOLD -- "[Orange]" --> AF
    AF -- "[Purple]" --> F_PUMP
    F_PUMP -- "[Purple]" --> OUT_HX

    %% Links 3-6: Closed-Loop 100-105 kPa Pressure Regulation
    N2_CHAMBER -- "[Black]" --> PR_CHAMBER
    PR_CHAMBER -- "Fill @ 100 kPa [Black]" --> P_VENT_IN
    P_VENT_OUT -- "Expand > 105 kPa [Black]" --> BPR_CHAMBER
    BPR_CHAMBER -- "[Black]" --> N2_CHAMBER

    %% Links 7-9: Continuous Active Radiator Cooling Loop
    P_VENT_OUT -- "Warm N2 [Black]" --> VP_CHAMBER
    VP_CHAMBER -- "[Black]" --> RAD_CHAMBER
    RAD_CHAMBER -- "Chilled ~20°C N2 [Black]" --> P_VENT_IN

    %% Link 10: Chamber Atmosphere Sensing
    P_VENT_IN -. "Chamber Atmosphere" .-> GAS_SENS

    %% Boundary & Machine Node Styling
    style IN_MANIFOLD fill:#3d2817,stroke:#e67e22,stroke-width:3px,color:#fff
    style AF fill:#1e242b,stroke:#e67e22,stroke-width:3px,color:#fff
    style OUT_HX fill:#2b1b36,stroke:#9b59b6,stroke-width:3px,color:#fff
    style N2_CHAMBER fill:#1c1c1c,stroke:#7f8c8d,stroke-width:3px,color:#fff
    style RAD_CHAMBER fill:#16222f,stroke:#3498db,stroke-width:3px,color:#fff

    %% Pipe Link Colors
    linkStyle 0 stroke:#e67e22,stroke-width:3px
    linkStyle 1,2 stroke:#9b59b6,stroke-width:3px
    linkStyle 3,4,5,6,7,8,9 stroke:#7f8c8d,stroke-width:3px
    linkStyle 10 stroke:#3498db,stroke-width:2px,stroke-dasharray:5 5
```

---

## Chamber Wiring Diagram (3 Isolated Connections)

```mermaid
flowchart LR
    APC["<b>Safety APC [Bronze]</b><br/>(01-Safety-Power)"]
    GREEN["<b>XFMR_4 Bus [Green]</b><br/>(09-Injection-Manifold-Furnace)"]
    PINK["<b>XFMR_6 Bus [Pink]</b><br/>(10-Gas-Telemetry)"]

    VP_CH["<b>VP_CHAMBER</b> (Turbo 20-30 L)<br/>+ <b>PR_CHAMBER</b> / <b>BPR_CHAMBER</b>"]
    F_PUMP["<b><u>F_PUMP</u></b> (Turbo 100 L)"]
    AF["<b>AF</b> (Advanced Furnace 2-Port)<br/>Green Power + White Data"]
    SENS["<b>GAS_SENSOR_CHAMBER</b><br/>(Telem d0)"]

    APC -- "Always-On [Bronze]" --> VP_CH
    GREEN -- "Power + Data [Green]" --> F_PUMP
    GREEN -- "Power Port [Green]" --> AF
    GREEN -. "Data-Only Port [White]" .-> AF
    PINK -- "Power + Data [Pink]" --> SENS

    style APC fill:#4a3219,stroke:#cd7f32,stroke-width:3px,color:#fff
    style GREEN fill:#1b3826,stroke:#2ecc71,stroke-width:3px,color:#fff
    style PINK fill:#3d1e32,stroke:#ff69b4,stroke-width:3px,color:#fff
    linkStyle 0 stroke:#cd7f32,stroke-width:3px
    linkStyle 1,2 stroke:#2ecc71,stroke-width:3px
    linkStyle 3 stroke:#ecf0f1,stroke-width:3px,stroke-dasharray:6 4
    linkStyle 4 stroke:#ff69b4,stroke-width:3px
```
