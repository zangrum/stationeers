# Stationeers Advanced Furnace & Gas Conditioning System

## Overview & Purpose
This system provides closed-loop smelting, thermal conditioning, and non-blocking seven-gas separation for the **Advanced Furnace** following the **Gases Update (Methane + Hydrogen)** and the **Stationeers Pipe Color Coding Standard**.

* **Zero-Loss Vacuum Smelting:** Houses the Advanced Furnace inside an evacuated steel frame room (`0 kPa`) to eliminate convective heat loss while transferring ore and ingots via airtight chutes.
* **Non-Blocking Vacuum-Assisted Filtration (`~0 kPa` Output Differential):** Places a dedicated **Volume Pump (`VP_*`)** immediately after every Filtration Unit's filtered output to hold the filter output pipe near `0 kPa` for peak filtration speed.
* **Tank-Side Overfill & Condensation Relief (`BPR` → `Passive Vent`):** Manages storage pressure on each **Storage Tank** line rather than halting filtration. Once a tank reaches its safe condensation/overfill cap (`1.5 MPa` for $\text{N}_2\text{O}$/Pollutants, `5.0 MPa` for $\text{CO}_2$, `40 MPa` for $\text{N}_2$/$\text{O}_2$/$\text{H}_2$/$\text{CH}_4$), its dedicated **Back-Pressure Regulator** vents excess pure gas outdoors—preventing excess $\text{N}_2\text{O}$, $\text{CO}_2$, or Pollutants from backing up and choking `MIX_BUS` while high-pressure tanks are still filling.
* **Freeze-Protected Bus & Heated High-Boiling Lines:** `HEATER_BUS` (**Pipe Heater**) warms cold Ice Crusher gas on `MIX_BUS` (`≥ 280 K`), `HTR_N2O` and `HTR_CO2` hold the $\text{N}_2\text{O}$ and $\text{CO}_2$ storage lines at `≥ 295 K` (`22 °C`) via `Cooler_BusHeater.ic10`, and **Pressure Regulators** step `40 MPa` storage down cleanly before feeding `HX`, `COOLER`, and `AF_IN`.

---

## Master System Overview Diagram (Cross-Subsystem Pipe Runs)

This top-level diagram shows the **5 major subsystems** and calls out every physical pipe line connecting them, painted in its exact **Stationeers Pipe Color Coding Standard**.

```mermaid
flowchart TD
    SYS_1["<b>1. Vacuum Furnace Room</b><br/>(Advanced Furnace + Exhaust Pump)"]
    SYS_2["<b>2. Filtration Spine</b><br/>(Ice Crusher + MIX_BUS + 7x Filtration Units)"]
    SYS_3["<b>3. Pure Gas Storage System</b><br/>(7x Volume Pumps, Overflow BPRs, Heaters, Tanks & Feed PRs)"]
    SYS_4["<b>4. Nitrogen Thermal Conditioning</b><br/>(Counterflow HX Sub-Assembly, Cooler, N2_HOT & N2_COLD)"]
    SYS_5["<b>5. Furnace Injection Manifold</b><br/>(6x Digital Valves, AF_IN Pipe, PA_AF_IN & Cond. Valve)"]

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

    %% 10-13: 4 Regulated Process Gases -> Furnace Injection Manifold
    SYS_3 -- "Regulated O2 [White]" --> SYS_5
    SYS_3 -- "Regulated CH4 [Red]" --> SYS_5
    SYS_3 -- "Regulated H2 [Red/Silver]" --> SYS_5
    SYS_3 -- "Regulated N2O [Green]" --> SYS_5

    %% 14-15: 2 Regulated Thermal N2 Feeds -> Furnace Injection Manifold
    SYS_4 -- "Regulated Hot N2 [Black/Red]" --> SYS_5
    SYS_4 -- "Regulated Cold N2 [Black/Blue]" --> SYS_5

    %% 16: Combined Injection Charge -> Vacuum Furnace Room (Orange)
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

---

## Subsystem 1: Vacuum-Sealed Insulated Furnace Room

Covers the airtight steel frame enclosure (`0 kPa` vacuum), chamber evacuation pump, ore/ingot chutes, and exhaust recovery into the Thermal Conditioning subsystem.

```mermaid
flowchart LR
    IN_MANIFOLD(["From Sub-System 5:<br/>Injected Charge [Orange]"])
    AF["<b>Advanced Furnace</b><br/>(In 0 kPa Vacuum = Zero Heat Loss)"]
    F_PUMP["<b>F_PUMP</b><br/>(Volume Pump - Exhaust Recovery)"]
    OUT_HX(["To Sub-System 4:<br/>Hot Exhaust [Purple]"])

    P_VENT["<b>Passive Vent</b><br/>(Room Evacuation)"]
    VP_VAC["<b>VP_VAC</b><br/>(Volume Pump)"]
    OUT_VAC(["To Exterior / MIX_BUS [Yellow]"])

    %% Links 0-4
    IN_MANIFOLD -- "[Orange]" --> AF
    AF -- "[Purple]" --> F_PUMP
    F_PUMP -- "[Purple]" --> OUT_HX
    P_VENT -- "[Yellow]" --> VP_VAC
    VP_VAC -- "[Yellow]" --> OUT_VAC

    %% Boundary & Machine Node Styling
    style IN_MANIFOLD fill:#3d2817,stroke:#e67e22,stroke-width:3px,color:#fff
    style AF fill:#1e242b,stroke:#e67e22,stroke-width:3px,color:#fff
    style OUT_HX fill:#2b1b36,stroke:#9b59b6,stroke-width:3px,color:#fff
    style OUT_VAC fill:#3d3518,stroke:#f1c40f,stroke-width:3px,color:#fff

    %% Pipe Link Colors
    linkStyle 0 stroke:#e67e22,stroke-width:3px
    linkStyle 1,2 stroke:#9b59b6,stroke-width:3px
    linkStyle 3,4 stroke:#f1c40f,stroke-width:3px
```

---

## Subsystem 2: Main Gas Filtration Spine (7x Filtration Units)

Covers the Ice Crusher, `HEATER_BUS` anti-freeze heating (`≥ 280 K`), `PA_MIX_BUS`, `MIX_BUS` (`500 kPa` via `BPR_BUS`), and sequential separation across all 7 Filtration Units. Includes the MIX_BUS_BUF (Small Insulated Buffer Tank) to absorb Ice Crusher molar spikes, HEATER_BUS (293–295 K) mounted directly on MIX_BUS, COND_BUS (Condensation Valve → Liquid Drain) at the lowest pipe segment, and BPR_BUS (1,500 kPa → Exterior Passive Vent) as an emergency over-pressure relief valve.

```mermaid
flowchart TD
    ICE["<b>Ice Crusher</b><br/>(Throttled if MIX_BUS > 1,000 kPa or < 285 K)"]
    IN_HX(["From Sub-System 4:<br/>Cooled Exhaust ≤ 350 K [Brown]"])

    MIX_BUS["<b>MIX_BUS</b><br/>([Brown] Parallel Insulated Header)"]
    MIX_BUS_BUF[("<b>MIX_BUS_BUF</b><br/>(Small Insulated Buffer Tank)")]
    HEATER_BUS["<b>HEATER_BUS</b><br/>(Pipe Heater 293-295 K)"]
    PA_MIX_BUS["<b>PA_MIX_BUS</b><br/>(Pipe Analyzer)"]
    COND_BUS["<b>COND_BUS</b><br/>(Condensation Valve -> Liquid Drain)"]
    BPR_BUS["<b>BPR_BUS</b><br/>(Emergency Relief @ 1,500 kPa -> Vent)"]
    WASTE_BUS["<b>WASTE_BUS</b><br/>([Yellow] Plain Unfiltered Return Loop)"]

    F_N2["<b>Filtration 1: N2</b>"]
    F_O2["<b>Filtration 2: O2</b>"]
    F_H2["<b>Filtration 3: H2</b>"]
    F_CH4["<b>Filtration 4: CH4</b>"]
    F_N2O["<b>Filtration 5: N2O</b>"]
    F_CO2["<b>Filtration 6: CO2</b>"]
    F_POL["<b>Filtration 7: Pol (X)</b>"]

    OUT_N2(["To Sub-System 3: N2 [Black]"])
    OUT_O2(["To Sub-System 3: O2 [White]"])
    OUT_H2(["To Sub-System 3: H2 [Red/Silver]"])
    OUT_CH4(["To Sub-System 3: CH4 [Red]"])
    OUT_N2O(["To Sub-System 3: N2O [Green]"])
    OUT_CO2(["To Sub-System 3: CO2 [Grey]"])
    OUT_POL(["To Sub-System 3: Pol [Yellow]"])

    %% Links 0-6: Bus Conditioning, Buffer & Failsafes
    ICE -- "[Brown]" --> MIX_BUS
    IN_HX -- "[Brown]" --> MIX_BUS
    MIX_BUS -- "[Brown]" --> MIX_BUS_BUF
    MIX_BUS -- "[Brown]" --> HEATER_BUS
    MIX_BUS -- "[Brown]" --> PA_MIX_BUS
    MIX_BUS -- "[Brown]" --> COND_BUS
    MIX_BUS -- "[Brown]" --> BPR_BUS

    %% Links 7-13: Parallel MIX_BUS Feeds -> All 7 Intakes
    MIX_BUS -- "[Brown]" --> F_N2
    MIX_BUS -- "[Brown]" --> F_O2
    MIX_BUS -- "[Brown]" --> F_H2
    MIX_BUS -- "[Brown]" --> F_CH4
    MIX_BUS -- "[Brown]" --> F_N2O
    MIX_BUS -- "[Brown]" --> F_CO2
    MIX_BUS -- "[Brown]" --> F_POL

    %% Links 14-21: All 7 Unfiltered Exhausts -> Plain WASTE_BUS -> MIX_BUS
    F_N2 -- "Unfiltered [Yellow]" --> WASTE_BUS
    F_O2 -- "Unfiltered [Yellow]" --> WASTE_BUS
    F_H2 -- "Unfiltered [Yellow]" --> WASTE_BUS
    F_CH4 -- "Unfiltered [Yellow]" --> WASTE_BUS
    F_N2O -- "Unfiltered [Yellow]" --> WASTE_BUS
    F_CO2 -- "Unfiltered [Yellow]" --> WASTE_BUS
    F_POL -- "Unfiltered [Yellow]" --> WASTE_BUS
    WASTE_BUS -- "Direct Loop [Yellow]" --> MIX_BUS

    %% Links 22-28: Filtered Outputs -> Storage Volume Pumps
    F_N2 -- "[Black]" --> OUT_N2
    F_O2 -- "[White]" --> OUT_O2
    F_H2 -- "[Red/Silver]" --> OUT_H2
    F_CH4 -- "[Red]" --> OUT_CH4
    F_N2O -- "[Green]" --> OUT_N2O
    F_CO2 -- "[Grey]" --> OUT_CO2
    F_POL -- "[Yellow]" --> OUT_POL

    %% Boundary & Pipe Node Styling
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

    %% Pipe Link Colors (1-to-1 Indexed 0 to 28)
    linkStyle 0,1,2,3,4,5,6,7,8,9,10,11,12,13 stroke:#a0522d,stroke-width:3px
    linkStyle 14,15,16,17,18,19,20,21,28 stroke:#f1c40f,stroke-width:3px
    linkStyle 22 stroke:#7f8c8d,stroke-width:3px
    linkStyle 23 stroke:#ecf0f1,stroke-width:3px
    linkStyle 24 stroke:#bdc3c7,stroke-width:3px,stroke-dasharray:6 4
    linkStyle 25 stroke:#e74c3c,stroke-width:3px
    linkStyle 26 stroke:#2ecc71,stroke-width:3px
    linkStyle 27 stroke:#95a5a6,stroke-width:3px

```

---

## Subsystem 3: Pure Gas Storage System

Covers the 7 parallel storage lines, each featuring an output **Volume Pump (`VP_*`)** to keep the filtration output at `~0 kPa`, a tank-side **Back-Pressure Regulator (`BPR_*`) → Passive Vent** to prevent overfill/liquefaction without blocking `MIX_BUS`, **Pipe Heaters (`HTR_N2O`, `HTR_CO2`)**, and **Feed Pressure Regulators (`PR_*`)**.

```mermaid
flowchart LR
    %% Incoming Filtered Lines from Sub-System 2
    IN_N2(["From Sub-System 2: N2 [Black]"])
    IN_O2(["From Sub-System 2: O2 [White]"])
    IN_H2(["From Sub-System 2: H2 [Red/Silver]"])
    IN_CH4(["From Sub-System 2: CH4 [Red]"])
    IN_N2O(["From Sub-System 2: N2O [Green]"])
    IN_CO2(["From Sub-System 2: CO2 [Grey]"])
    IN_POL(["From Sub-System 2: Pol [Yellow]"])

    %% N2 Line
    VP_N2["<b>VP_N2</b> (Volume Pump)"]
    BPR_N2["<b>BPR_N2</b> (40 MPa) -> Vent"]
    N2_RAW[("<b>N2_RAW Tank</b><br/>[Black] 40 MPa")]
    OUT_N2_TC(["To Sub-System 4: Ambient N2 [Black]"])

    %% O2 Line
    VP_O2["<b>VP_O2</b> (Volume Pump)"]
    BPR_O2["<b>BPR_O2</b> (40 MPa) -> Vent"]
    T_O2[("<b>O2 Tank</b><br/>[White] 40 MPa")]
    PR_O2["<b>PR_O2</b> (Pressure Reg)"]
    OUT_O2_AF(["To Sub-System 5: Reg. O2 [White]"])

    %% H2 Line
    VP_H2["<b>VP_H2</b> (Volume Pump)"]
    BPR_H2["<b>BPR_H2</b> (40 MPa) -> Vent"]
    T_H2[("<b>H2 Tank</b><br/>[Red/Silver] 40 MPa")]
    PR_H2["<b>PR_H2</b> (Pressure Reg)"]
    OUT_H2_AF(["To Sub-System 5: Reg. H2 [Red/Silver]"])

    %% CH4 Line
    VP_CH4["<b>VP_CH4</b> (Volume Pump)"]
    BPR_CH4["<b>BPR_CH4</b> (40 MPa) -> Vent"]
    T_CH4[("<b>CH4 Tank</b><br/>[Red] 40 MPa")]
    PR_CH4["<b>PR_CH4</b> (Pressure Reg)"]
    OUT_CH4_AF(["To Sub-System 5: Reg. CH4 [Red]"])

    %% N2O Line
    VP_N2O["<b>VP_N2O</b> (Volume Pump)"]
    HTR_N2O["<b>HTR_N2O</b> (Pipe Heater ≥ 295 K)"]
    BPR_N2O["<b>BPR_N2O</b> (1.5 MPa) -> Vent"]
    T_N2O[("<b>N2O Tank</b><br/>[Green] 1.5 MPa")]
    PR_N2O["<b>PR_N2O</b> (Pressure Reg)"]
    OUT_N2O_AF(["To Sub-System 5: Reg. N2O [Green]"])

    %% CO2 Line
    VP_CO2["<b>VP_CO2</b> (Volume Pump)"]
    HTR_CO2["<b>HTR_CO2</b> (Pipe Heater ≥ 295 K)"]
    BPR_CO2["<b>BPR_CO2</b> (5.0 MPa) -> Vent"]
    T_CO2[("<b>CO2 Tank</b><br/>[Grey] 5.0 MPa")]

    %% Pol Line
    VP_POL["<b>VP_POL</b> (Volume Pump)"]
    BPR_POL["<b>BPR_POL</b> (1.5 MPa) -> Vent"]
    T_POL[("<b>Pol (X) Tank</b><br/>[Yellow] 1.5 MPa")]

    %% 0-3: N2 Connections
    IN_N2 -- "[Black]" --> VP_N2
    VP_N2 -- "[Black]" --> BPR_N2
    VP_N2 -- "[Black]" --> N2_RAW
    N2_RAW -- "[Black]" --> OUT_N2_TC

    %% 4-8: O2 Connections
    IN_O2 -- "[White]" --> VP_O2
    VP_O2 -- "[White]" --> BPR_O2
    VP_O2 -- "[White]" --> T_O2
    T_O2 -- "[White]" --> PR_O2
    PR_O2 -- "[White]" --> OUT_O2_AF

    %% 9-13: H2 Connections
    IN_H2 -- "[Red/Silver]" --> VP_H2
    VP_H2 -- "[Red/Silver]" --> BPR_H2
    VP_H2 -- "[Red/Silver]" --> T_H2
    T_H2 -- "[Red/Silver]" --> PR_H2
    PR_H2 -- "[Red/Silver]" --> OUT_H2_AF

    %% 14-18: CH4 Connections
    IN_CH4 -- "[Red]" --> VP_CH4
    VP_CH4 -- "[Red]" --> BPR_CH4
    VP_CH4 -- "[Red]" --> T_CH4
    T_CH4 -- "[Red]" --> PR_CH4
    PR_CH4 -- "[Red]" --> OUT_CH4_AF

    %% 19-24: N2O Connections
    IN_N2O -- "[Green]" --> VP_N2O
    VP_N2O -- "[Green]" --> HTR_N2O
    HTR_N2O -- "[Green]" --> BPR_N2O
    HTR_N2O -- "[Green]" --> T_N2O
    T_N2O -- "[Green]" --> PR_N2O
    PR_N2O -- "[Green]" --> OUT_N2O_AF

    %% 25-28: CO2 Connections
    IN_CO2 -- "[Grey]" --> VP_CO2
    VP_CO2 -- "[Grey]" --> HTR_CO2
    HTR_CO2 -- "[Grey]" --> BPR_CO2
    HTR_CO2 -- "[Grey]" --> T_CO2

    %% 29-31: Pol Connections
    IN_POL -- "[Yellow]" --> VP_POL
    VP_POL -- "[Yellow]" --> BPR_POL
    VP_POL -- "[Yellow]" --> T_POL

    %% Boundary & Tank Node Styling
    style IN_N2 fill:#1c1c1c,stroke:#7f8c8d,stroke-width:3px,color:#fff
    style N2_RAW fill:#1c1c1c,stroke:#7f8c8d,stroke-width:3px,color:#fff
    style OUT_N2_TC fill:#1c1c1c,stroke:#7f8c8d,stroke-width:3px,color:#fff

    style IN_O2 fill:#3a3f44,stroke:#ecf0f1,stroke-width:3px,color:#fff
    style T_O2 fill:#3a3f44,stroke:#ecf0f1,stroke-width:3px,color:#fff
    style OUT_O2_AF fill:#3a3f44,stroke:#ecf0f1,stroke-width:3px,color:#fff

    style IN_H2 fill:#382628,stroke:#bdc3c7,stroke-width:3px,stroke-dasharray:6 4,color:#fff
    style T_H2 fill:#382628,stroke:#bdc3c7,stroke-width:3px,stroke-dasharray:6 4,color:#fff
    style OUT_H2_AF fill:#382628,stroke:#bdc3c7,stroke-width:3px,stroke-dasharray:6 4,color:#fff

    style IN_CH4 fill:#3d1c1c,stroke:#e74c3c,stroke-width:3px,color:#fff
    style T_CH4 fill:#3d1c1c,stroke:#e74c3c,stroke-width:3px,color:#fff
    style OUT_CH4_AF fill:#3d1c1c,stroke:#e74c3c,stroke-width:3px,color:#fff

    style IN_N2O fill:#1b3826,stroke:#2ecc71,stroke-width:3px,color:#fff
    style T_N2O fill:#1b3826,stroke:#2ecc71,stroke-width:3px,color:#fff
    style OUT_N2O_AF fill:#1b3826,stroke:#2ecc71,stroke-width:3px,color:#fff

    style IN_CO2 fill:#2c3034,stroke:#95a5a6,stroke-width:3px,color:#fff
    style T_CO2 fill:#2c3034,stroke:#95a5a6,stroke-width:3px,color:#fff

    style IN_POL fill:#3d3518,stroke:#f1c40f,stroke-width:3px,color:#fff
    style T_POL fill:#3d3518,stroke:#f1c40f,stroke-width:3px,color:#fff

    %% Pipe Link Colors
    linkStyle 0,1,2,3 stroke:#7f8c8d,stroke-width:3px
    linkStyle 4,5,6,7,8 stroke:#ecf0f1,stroke-width:3px
    linkStyle 9,10,11,12,13 stroke:#bdc3c7,stroke-width:3px,stroke-dasharray:6 4
    linkStyle 14,15,16,17,18 stroke:#e74c3c,stroke-width:3px
    linkStyle 19,20,21,22,23,24 stroke:#2ecc71,stroke-width:3px
    linkStyle 25,26,27,28 stroke:#95a5a6,stroke-width:3px
    linkStyle 29,30,31 stroke:#f1c40f,stroke-width:3px
```

---

## Subsystem 4: Nitrogen Thermal Conditioning

Covers the **Hot Nitrogen (`N2_HOT`)** loop heated by the managed **Counterflow Heat Exchanger** (detailed further in `HeatExhangerSubDiagram.md`) and the **Cold Nitrogen (`N2_COLD`)** loop chilled by the **Medium Air Conditioner (`COOLER`)**, along with their downstream **Feed Pressure Regulators (`PR_HOT`, `PR_COLD`)**.

```mermaid
flowchart LR
    IN_EXH(["From Sub-System 1:<br/>Hot Exhaust [Purple]"])
    IN_N2(["From Sub-System 3:<br/>Ambient N2 [Black]"])

    HX["<b>Counterflow HX Sub-Assembly</b><br/>(See HeatExhangerSubDiagram.md)"]
    N2_HOT[("<b>N2_HOT Tank</b><br/>[Black/Red] ≥ 2,160 K | 44 MPa")]
    PR_HOT["<b>PR_HOT</b> (Pressure Reg)"]
    OUT_HOT(["To Sub-System 5:<br/>Reg. Hot N2 [Black/Red]"])

    PR_COOLER["<b>PR_COOLER</b> (Pressure Reg)"]
    COOLER["<b>COOLER</b><br/>(Medium Air Conditioner)"]
    N2_COLD[("<b>N2_COLD Tank</b><br/>[Black/Blue] 15-20°C | 40 MPa")]
    PR_COLD["<b>PR_COLD</b> (Pressure Reg)"]
    OUT_COLD(["To Sub-System 5:<br/>Reg. Cold N2 [Black/Blue]"])

    OUT_BUS(["To Sub-System 2:<br/>Cooled Exhaust ≤ 350 K [Brown]"])

    %% Links 0-10
    IN_EXH -- "[Purple]" --> HX
    HX -- "≤ 350 K [Brown]" --> OUT_BUS
    IN_N2 -- "[Black]" --> HX
    HX -- "[Black/Red]" --> N2_HOT
    N2_HOT -- "[Black/Red]" --> PR_HOT
    PR_HOT -- "[Black/Red]" --> OUT_HOT

    IN_N2 -- "[Black]" --> PR_COOLER
    PR_COOLER -- "[Black]" --> COOLER
    COOLER -- "[Black/Blue]" --> N2_COLD
    N2_COLD -- "[Black/Blue]" --> PR_COLD
    PR_COLD -- "[Black/Blue]" --> OUT_COLD

    %% Boundary & Tank Node Styling
    style IN_EXH fill:#2b1b36,stroke:#9b59b6,stroke-width:3px,color:#fff
    style IN_N2 fill:#1c1c1c,stroke:#7f8c8d,stroke-width:3px,color:#fff
    style OUT_BUS fill:#332216,stroke:#a0522d,stroke-width:3px,color:#fff

    style N2_HOT fill:#2b1616,stroke:#e74c3c,stroke-width:3px,stroke-dasharray:6 4,color:#fff
    style OUT_HOT fill:#2b1616,stroke:#e74c3c,stroke-width:3px,stroke-dasharray:6 4,color:#fff

    style N2_COLD fill:#16222f,stroke:#3498db,stroke-width:3px,stroke-dasharray:6 4,color:#fff
    style OUT_COLD fill:#16222f,stroke:#3498db,stroke-width:3px,stroke-dasharray:6 4,color:#fff

    %% Pipe Link Colors
    linkStyle 0 stroke:#9b59b6,stroke-width:3px
    linkStyle 1 stroke:#a0522d,stroke-width:3px
    linkStyle 2,6,7 stroke:#7f8c8d,stroke-width:3px
    linkStyle 3,4,5 stroke:#e74c3c,stroke-width:3px,stroke-dasharray:6 4
    linkStyle 8,9,10 stroke:#3498db,stroke-width:3px,stroke-dasharray:6 4
```

---

## Subsystem 5: Furnace Injection Manifold (`AF_IN`)

Covers all **6 Digital Valves**, the shared **Orange Insulated Pipe (`AF_IN`)**, the **Auto-Ignition Pipe Analyzer (`PA_AF_IN`)**, and the **Condensation Valve (`COND_VALVE`)** liquid drain failsafe feeding the Advanced Furnace.

```mermaid
flowchart LR
    IN_O2(["From Sub-System 3: Reg. O2 [White]"])
    IN_CH4(["From Sub-System 3: Reg. CH4 [Red]"])
    IN_H2(["From Sub-System 3: Reg. H2 [Red/Silver]"])
    IN_N2O(["From Sub-System 3: Reg. N2O [Green]"])
    IN_HOT(["From Sub-System 4: Reg. Hot N2 [Black/Red]"])
    IN_COLD(["From Sub-System 4: Reg. Cold N2 [Black/Blue]"])

    VALVE_O2["<b>VALVE_O2</b> (Digital Valve)"]
    VALVE_CH4["<b>VALVE_CH4</b> (Digital Valve)"]
    VALVE_H2["<b>VALVE_H2</b> (Digital Valve)"]
    VALVE_N2O["<b>VALVE_N2O</b> (Digital Valve)"]
    VALVE_N2_HOT["<b>VALVE_N2_HOT</b> (Digital Valve)"]
    VALVE_N2_COLD["<b>VALVE_N2_COLD</b> (Digital Valve)"]

    AF_IN["<b>AF_IN</b><br/>([Orange] Insulated Pipe)"]
    PA_AF_IN["<b>PA_AF_IN</b><br/>(Pipe Analyzer)"]
    COND_VALVE["<b>COND_VALVE</b><br/>(Condensation Valve -> Liquid Drain)"]
    OUT_AF(["To Sub-System 1:<br/>Injected Charge [Orange]"])

    %% Links 0-5: Feeds -> Valves
    IN_O2 -- "[White]" --> VALVE_O2
    IN_CH4 -- "[Red]" --> VALVE_CH4
    IN_H2 -- "[Red/Silver]" --> VALVE_H2
    IN_N2O -- "[Green]" --> VALVE_N2O
    IN_HOT -- "[Black/Red]" --> VALVE_N2_HOT
    IN_COLD -- "[Black/Blue]" --> VALVE_N2_COLD

    %% Links 6-11: Valves -> AF_IN Pipe
    VALVE_O2 -- "[White]" --> AF_IN
    VALVE_CH4 -- "[Red]" --> AF_IN
    VALVE_H2 -- "[Red/Silver]" --> AF_IN
    VALVE_N2O -- "[Green]" --> AF_IN
    VALVE_N2_HOT -- "[Black/Red]" --> AF_IN
    VALVE_N2_COLD -- "[Black/Blue]" --> AF_IN

    %% Links 12-14: AF_IN -> Attachments & Furnace
    AF_IN -- "[Orange]" --> COND_VALVE
    AF_IN -- "[Orange]" --> PA_AF_IN
    PA_AF_IN -- "[Orange]" --> OUT_AF

    %% Boundary & Pipe Node Styling
    style IN_O2 fill:#3a3f44,stroke:#ecf0f1,stroke-width:3px,color:#fff
    style IN_CH4 fill:#3d1c1c,stroke:#e74c3c,stroke-width:3px,color:#fff
    style IN_H2 fill:#382628,stroke:#bdc3c7,stroke-width:3px,stroke-dasharray:6 4,color:#fff
    style IN_N2O fill:#1b3826,stroke:#2ecc71,stroke-width:3px,color:#fff
    style IN_HOT fill:#2b1616,stroke:#e74c3c,stroke-width:3px,stroke-dasharray:6 4,color:#fff
    style IN_COLD fill:#16222f,stroke:#3498db,stroke-width:3px,stroke-dasharray:6 4,color:#fff
    style AF_IN fill:#3d2817,stroke:#e67e22,stroke-width:3px,color:#fff
    style OUT_AF fill:#3d2817,stroke:#e67e22,stroke-width:3px,color:#fff

    %% Pipe Link Colors
    linkStyle 0,6 stroke:#ecf0f1,stroke-width:3px
    linkStyle 1,7 stroke:#e74c3c,stroke-width:3px
    linkStyle 2,8 stroke:#bdc3c7,stroke-width:3px,stroke-dasharray:6 4
    linkStyle 3,9 stroke:#2ecc71,stroke-width:3px
    linkStyle 4,10 stroke:#e74c3c,stroke-width:3px,stroke-dasharray:6 4
    linkStyle 5,11 stroke:#3498db,stroke-width:3px,stroke-dasharray:6 4
    linkStyle 12,13,14 stroke:#e67e22,stroke-width:3px
```

---

## Pipe Color Coding Reference (Applied to This Build)

| Pipe Paint Color / Pattern | System Line / Tank | Purpose in This Build |
| :--- | :--- | :--- |
| **Purple** | `AF` → `F_PUMP` → `HX` | High-temperature furnace exhaust prior to heat recovery. |
| **Brown** | `ICE` → `HEATER_BUS` → `MIX_BUS` → Spine | Unfiltered mixed gases from Ice Crusher and cooled exhaust (`≤ 350 K`). |
| **Black** | `N2_RAW` → `HX` & `PR_COOLER` → `COOLER` | Room-temperature ambient Nitrogen buffer and supply lines. |
| **Black / Red** *(Alternating)* | `HX` → `N2_HOT` → `AF_IN` | High-temperature Nitrogen thermal battery (`≥ 2,160 K`). |
| **Black / Blue** *(Alternating)* | `COOLER` → `N2_COLD` → `AF_IN` | Chilled Nitrogen thermal battery (`15–20 °C`). |
| **White** | `F_O2` → `T_O2` → `AF_IN` | Pure Oxygen (`O2`) storage and oxidizer feed. |
| **Red / Silver** *(Alternating)* | `F_H2` → `T_H2` → `AF_IN` | Pure Hydrogen (`H2`) storage and secondary fuel feed. |
| **Red** | `F_CH4` → `T_CH4` → `AF_IN` | Pure Methane (`CH4`) storage and primary fuel feed. |
| **Green** | `F_N2O` → `T_N2O` → `AF_IN` | Pure Nitrous Oxide (`N2O`) storage and oxidizer feed. |
| **Grey** | `F_CO2` → `T_CO2` | Pure Carbon Dioxide (`CO2`) storage. |
| **Yellow** | `F_POL` → `T_POL` & Waste Return | Pure Pollutants (`X`) storage and residual spine return loop. |
| **Orange** | `AF_IN` → `AF` | Combined fuel/oxidizer/thermal injection manifold entering the furnace. |

---

## Special Setup & Pinout Instructions

### 1. Storage Tank Overfill Relief, Heaters & Feed Regulators
* **Output Volume Pumps (`VP_N2` through `VP_POL`):** Place a single `10 L` pipe segment between each Filtration Unit's **Filtered** port and its `Volume Pump` (dial set to `100 L`). Keeping that short stub near `0 kPa` maximizes the pressure differential across the filter for peak speed.
* **Storage Overflow Back-Pressure Regulators (`BPR_*` → Exterior Passive Vent):** Install a **Back-Pressure Regulator** on a tee branch between each `VP_*` outlet and its Storage Tank, piping the BPR outlet to an exterior **Passive Vent**:
  * **`BPR_N2`, `BPR_O2`, `BPR_H2`, `BPR_CH4`:** Set dial to **`40,000 kPa` (`40 MPa`)** (protects tanks from `45 MPa` burst pressure).
  * **`BPR_CO2`:** Set dial to **`5,000 kPa` (`5.0 MPa`)** (vents excess $\text{CO}_2$ before its `5.7 MPa` room-temperature condensation point).
  * **`BPR_N2O` & `BPR_POL`:** Set dial to **`1,500 kPa` (`1.5 MPa`)** (vents excess $\text{N}_2\text{O}$ and Pollutants before room-temperature liquefaction while allowing `MIX_BUS` to keep sorting $\text{O}_2$, $\text{CH}_4$, $\text{H}_2$, and $\text{N}_2$).
* **Storage Pipe Heaters (`HTR_N2O` & `HTR_CO2`):** Installed on the insulated $\text{N}_2\text{O}$ and $\text{CO}_2$ tank lines and controlled automatically by `Cooler_BusHeater.ic10` via **Labeller** names (`HTR_N2O` and `HTR_CO2`) whenever `MIX_BUS` or ambient temperatures dip below `295 K` (`22 °C`).
* **Feed Pressure Regulators (`PR_O2`, `PR_CH4`, `PR_H2`, `PR_N2O`, `PR_HOT`, `PR_COLD`):** Step storage pressure down to **`2,000–5,000 kPa`** upstream of the Digital Valves so `AF_IN` never experiences `40 MPa` pressure spikes when a valve opens.

### 2. Filtration Unit Pinout (`Filtration_7Unit.ic10`)
Install one IC10 chip directly inside **each** of the 7 Filtration Units (`db`). Because tank overfill is handled mechanically by the storage-side `BPR_*` vents, each Filtration Unit only needs **one** external screw pin (`d0`):

| Pin | Device | Role |
| :--- | :--- | :--- |
| **`db`** | *(Self)* | Reads installed filter hashes (`Slot 0` & `Slot 1`), remaining filter quantity, and input gas ratio. |
| **`d0`** | Output `Volume Pump` (`VP_*`) | Powers the line's Volume Pump on/off in lockstep with the Filtration Unit whenever that gas is present in `MIX_BUS`. |

### 3. Thermal Conditioning Pinout (`Cooler_BusHeater.ic10`)
Wire the **IC Housing** for thermal conditioning to the following devices, and use a **Labeller** on `HTR_N2O` and `HTR_CO2`:

| Pin / Name | Diagram Tag | Device Type | Role |
| :--- | :--- | :--- | :--- |
| **`d0`** | `PA_N2_COLD` | Pipe Analyzer | Reads `N2_COLD` tank line temperature and pressure (`≤ 40 MPa` cap). |
| **`d1`** | `COOLER` | Medium Air Conditioner | Chills regulated `N2_RAW` feed into `N2_COLD` (`289–293 K` / `16–20 °C`). |
| **`d2`** | `PA_N2_RAW` | Pipe Analyzer | Verifies `N2_RAW` buffer has `≥ 200 kPa` supply pressure before running `COOLER`. |
| **`d3`** | `PA_MIX_BUS` | Pipe Analyzer | Monitors `MIX_BUS` temperature and pressure downstream of the Ice Crusher. |
| **`d4`** | `HEATER_BUS` | Pipe Heater | Warms `MIX_BUS` whenever gas is present (`> 5 kPa`) and temperature drops below `280 K`. |
| **`d5`** | `VALVE_COLD` | Digital Valve *(Optional)* | Optional supply isolation valve feeding `COOLER` (automatically skipped if unwired). |
| **Label `HTR_N2O`** | `HTR_N2O` | Pipe Heater *(Batch `sbn`)* | Warms `N2O` storage line whenever `MIX_BUS` or ambient temp drops below `295 K` (`22 °C`). |
| **Label `HTR_CO2`** | `HTR_CO2` | Pipe Heater *(Batch `sbn`)* | Warms `CO2` storage line whenever `MIX_BUS` or ambient temp drops below `295 K` (`22 °C`). |

### 4. Furnace Manifold Guard Pinout (`AF_Manifold_Guard.ic10`)
Wire the **IC Housing** for the Advanced Furnace safety controller to the following devices:

| Pin | Diagram Tag | Device Type | Role |
| :--- | :--- | :--- | :--- |
| **`d0`** | `PA_AF_IN` | Pipe Analyzer | Monitors `AF_IN` temperature and gas ratios (`CH4`, `H2`, `O2`, `N2O`). |
| **`d1`** | `VALVE_O2` | Digital Valve | Controls Oxygen feed into `AF_IN`. |
| **`d2`** | `VALVE_CH4` | Digital Valve | Controls Methane feed into `AF_IN`. |
| **`d3`** | `VALVE_H2` | Digital Valve | Controls Hydrogen feed into `AF_IN`. |
| **`d4`** | `VALVE_N2O` | Digital Valve | Controls Nitrous Oxide feed into `AF_IN`. |
| **`d5`** | `AF` | Advanced Furnace | Reference connection to the Advanced Furnace. |

---

## Automation Scripts

### 1. Non-Blocking 7-Unit Filtration Controller (`Filtration_7Unit.ic10`)

```ic10
# Non-Blocking 7-Gas Filtration Unit Controller with Output Volume Pump
# Install inside each Filtration Unit (db)
# Storage overfill & condensation caps are enforced mechanically on each tank line
# via BPR -> Passive Vent (40 MPa N2/O2/H2/CH4, 5 MPa CO2, 1.5 MPa N2O/Pol).
#
# Device Pins:
# db: Filtration Unit (Self)
# d0: Filtered Output Volume Pump (VP_N2, VP_O2, VP_H2, VP_CH4, VP_N2O, VP_CO2, VP_POL)

alias filt      db
alias vpOut     d0

alias rSlot     r0
alias rHash     r1
alias rQty      r2
alias rRatio    r3
alias rRun      r4

define MIN_RATIO 0.001

# Gas Filter Prefab Hashes (Small / Medium / Heavy)
define F_O2_S   HASH("ItemGasFilterOxygen")
define F_O2_M   HASH("ItemGasFilterOxygenMedium")
define F_O2_L   HASH("ItemGasFilterOxygenHeavy")

define F_N2_S   HASH("ItemGasFilterNitrogen")
define F_N2_M   HASH("ItemGasFilterNitrogenMedium")
define F_N2_L   HASH("ItemGasFilterNitrogenHeavy")

define F_CO2_S  HASH("ItemGasFilterCarbonDioxide")
define F_CO2_M  HASH("ItemGasFilterCarbonDioxideMedium")
define F_CO2_L  HASH("ItemGasFilterCarbonDioxideHeavy")

define F_POL_S  HASH("ItemGasFilterPollutants")
define F_POL_M  HASH("ItemGasFilterPollutantsMedium")
define F_POL_L  HASH("ItemGasFilterPollutantsHeavy")

define F_N2O_S  HASH("ItemGasFilterNitrousOxide")
define F_N2O_M  HASH("ItemGasFilterNitrousOxideMedium")
define F_N2O_L  HASH("ItemGasFilterNitrousOxideHeavy")

define F_CH4_S  HASH("ItemGasFilterMethane")
define F_CH4_M  HASH("ItemGasFilterMethaneMedium")
define F_CH4_L  HASH("ItemGasFilterMethaneHeavy")

define F_H2_S   HASH("ItemGasFilterHydrogen")
define F_H2_M   HASH("ItemGasFilterHydrogenMedium")
define F_H2_L   HASH("ItemGasFilterHydrogenHeavy")

main:
    yield
    move rRun 0

    move rSlot 0
    jal check_slot

    move rSlot 1
    jal check_slot

    s filt On rRun
    bdns vpOut main
    s vpOut On rRun
    j main

check_slot:
    ls r0 filt rSlot Occupied
    beqz r0 ra
    ls rQty filt rSlot Quantity
    blez rQty ra
    ls rHash filt rSlot OccupantHash
    move rRatio 0

    # Oxygen
    beq rHash F_O2_S read_o2
    beq rHash F_O2_M read_o2
    beq rHash F_O2_L read_o2

    # Nitrogen
    beq rHash F_N2_S read_n2
    beq rHash F_N2_M read_n2
    beq rHash F_N2_L read_n2

    # Methane
    beq rHash F_CH4_S read_ch4
    beq rHash F_CH4_M read_ch4
    beq rHash F_CH4_L read_ch4

    # Hydrogen
    beq rHash F_H2_S read_h2
    beq rHash F_H2_M read_h2
    beq rHash F_H2_L read_h2

    # Carbon Dioxide
    beq rHash F_CO2_S read_co2
    beq rHash F_CO2_M read_co2
    beq rHash F_CO2_L read_co2

    # Pollutants
    beq rHash F_POL_S read_pol
    beq rHash F_POL_M read_pol
    beq rHash F_POL_L read_pol

    # Nitrous Oxide
    beq rHash F_N2O_S read_n2o
    beq rHash F_N2O_M read_n2o
    beq rHash F_N2O_L read_n2o
    j ra

read_o2:
    l rRatio filt RatioOxygenInput
    j eval_ratio
read_n2:
    l rRatio filt RatioNitrogenInput
    j eval_ratio
read_ch4:
    l rRatio filt RatioMethaneInput
    j eval_ratio
read_h2:
    l rRatio filt RatioHydrogenInput
    j eval_ratio
read_co2:
    l rRatio filt RatioCarbonDioxideInput
    j eval_ratio
read_pol:
    l rRatio filt RatioPollutantInput
    j eval_ratio
read_n2o:
    l rRatio filt RatioNitrousOxideInput
    j eval_ratio

eval_ratio:
    blt rRatio MIN_RATIO ra
    move rRun 1
    j ra
```

### 2. Cold N₂, `MIX_BUS` & Storage Line Heater Controller (`Cooler_BusHeater.ic10`)

```ic10
# Cold Nitrogen (N2_COLD), MIX_BUS & N2O/CO2 Storage Line Heater Controller
#
# Device Pins:
# d0: PA_N2_COLD  (Pipe Analyzer on N2_COLD tank line)
# d1: COOLER      (Medium Air Conditioner chilling N2_COLD)
# d2: PA_N2_RAW   (Pipe Analyzer on N2_RAW buffer line - skips if unwired)
# d3: PA_MIX_BUS  (Pipe Analyzer on MIX_BUS unfiltered spine)
# d4: HEATER_BUS  (Pipe Heater on MIX_BUS)
# d5: VALVE_COLD  (Optional Digital Valve feeding COOLER - skips if unwired)
#
# Batch-Named Pipe Heaters (sbn):
# Labelled "HTR_N2O" and "HTR_CO2" on N2O and CO2 storage lines

alias paCold     d0
alias cooler     d1
alias paRaw      d2
alias paBus      d3
alias heaterBus  d4
alias vColdFeed  d5

define HASH_HEATER    HASH("StructurePipeHeater")
define NAME_HTR_N2O   HASH("HTR_N2O")
define NAME_HTR_CO2   HASH("HTR_CO2")

define COLD_OFF_K      289.0    # Turn COOLER off at ~16°C
define COLD_ON_K       293.0    # Turn COOLER on above ~20°C
define MAX_COLD_KPA    40000.0  # Max safe N2_COLD pressure (< 45 MPa)
define MIN_RAW_KPA     200.0    # Minimum N2_RAW supply pressure to run COOLER

define BUS_HEAT_ON_K   280.0    # Turn HEATER_BUS on below ~7°C
define BUS_HEAT_OFF_K  285.0    # Turn HEATER_BUS off above ~12°C
define STOR_HEAT_ON_K  295.0    # Warm N2O/CO2 lines when bus/ambient < 22°C
define MIN_BUS_KPA     5.0      # Do not heat an empty pipe

alias rColdTemp  r0
alias rColdPress r1
alias rRawPress  r2
alias rBusTemp   r3
alias rBusPress  r4
alias rCoolState r5
alias rHeatState r6
alias rTmp       r7

move rCoolState 0
move rHeatState 0

main:
    yield

    # --- 1. N2_COLD Chiller Control (Hysteresis 289 K - 293 K) ---
    l rColdTemp  paCold Temperature
    l rColdPress paCold Pressure

    sgt rTmp rColdTemp COLD_ON_K
    or  rCoolState rCoolState rTmp
    sle rTmp rColdTemp COLD_OFF_K
    beqz rTmp check_cold_limits
    move rCoolState 0

check_cold_limits:
    slt rTmp rColdPress MAX_COLD_KPA
    and rCoolState rCoolState rTmp

    bdns paRaw apply_cooler
    l rRawPress paRaw Pressure
    sge rTmp rRawPress MIN_RAW_KPA
    and rCoolState rCoolState rTmp

apply_cooler:
    s cooler On rCoolState
    bdns vColdFeed check_bus_heater
    s vColdFeed On rCoolState

    # --- 2. MIX_BUS & N2O/CO2 Storage Pipe Heater Control ---
check_bus_heater:
    l rBusTemp  paBus Temperature
    l rBusPress paBus Pressure

    slt rTmp rBusTemp BUS_HEAT_ON_K
    or  rHeatState rHeatState rTmp
    sge rTmp rBusTemp BUS_HEAT_OFF_K
    beqz rTmp check_bus_press
    move rHeatState 0

check_bus_press:
    sgt rTmp rBusPress MIN_BUS_KPA
    and rHeatState rHeatState rTmp
    s heaterBus On rHeatState

    # Warm N2O & CO2 storage lines whenever incoming bus gas is below 295 K (22°C)
    slt rTmp rBusTemp STOR_HEAT_ON_K
    sgt r7   rBusPress MIN_BUS_KPA
    and rTmp rTmp r7
    sbn HASH_HEATER NAME_HTR_N2O On rTmp
    sbn HASH_HEATER NAME_HTR_CO2 On rTmp

    j main
```

### 3. Advanced Furnace Manifold Auto-Ignition Guard (`AF_Manifold_Guard.ic10`)

```ic10
# Advanced Furnace Input Manifold Auto-Ignition Safety Guard
# Prevents Methane/Hydrogen + O2/N2O auto-ignition inside AF_IN pipe
#
# Device Pins:
# d0: PA_AF_IN  (Pipe Analyzer on AF_IN manifold)
# d1: VALVE_O2  (Digital Valve from Oxygen tank)
# d2: VALVE_CH4 (Digital Valve from Methane tank)
# d3: VALVE_H2  (Digital Valve from Hydrogen tank)
# d4: VALVE_N2O (Digital Valve from Nitrous Oxide tank)
# d5: AF        (Advanced Furnace)

alias paIn     d0
alias vO2      d1
alias vCH4     d2
alias vH2      d3
alias vN2O     d4
alias af       d5

alias rTemp    r0
alias rFuel    r1
alias rOx      r2
alias rTmp     r3
alias rDanger  r4

define SAFE_TEMP_K 300.0
define MIN_GAS     0.002

main:
    yield
    l rTemp paIn Temperature

    # Sum total fuel ratio (Methane + Hydrogen)
    l rFuel paIn RatioMethane
    l rTmp  paIn RatioHydrogen
    add rFuel rFuel rTmp

    # Sum total oxidizer ratio (Oxygen + Nitrous Oxide)
    l rOx   paIn RatioOxygen
    l rTmp  paIn RatioNitrousOxide
    add rOx rOx rTmp

    # Check if Fuel + Oxidizer coexist above safe temperature
    sgt r0 rTemp SAFE_TEMP_K
    sgt r1 rFuel MIN_GAS
    sgt r2 rOx   MIN_GAS
    and rDanger r0 r1
    and rDanger rDanger r2

    bnez rDanger emergency_lockout
    j main

emergency_lockout:
    # Immediately slam shut all fuel and oxidizer valves
    s vO2  On 0
    s vCH4 On 0
    s vH2  On 0
    s vN2O On 0
    j main
```
