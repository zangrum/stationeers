# 12 — 3-Tier Bucket-Brigade Counterflow Heat Exchanger (`XFMR_3` — Purple)

* **Back to Master Architecture:** [Advanced-Furnace.md](../Advanced-Furnace.md)
* **Optional / Built After Green Furnace:** Connect the **`EXH_HOT` handoff port** from [08-Exhaust-Waste](../08-Exhaust-Waste/Exhaust-Waste.md) (**keep `BPR_EXH_HOT` `45 MPa` + `Passive Liquid Drain` permanently!**).
* **Script Files (All on `XFMR_3` Purple):**
  * [HX_Controller.ic10](./HX_Controller.ic10) (`IC_HX_FLOW` — zero screw pins; `4.4 mol/t` 4-pump HX driver + `PR_N2_RAW_FILL`)
  * [HX_Cascade_Load.ic10](./HX_Cascade_Load.ic10) (`IC_HX_LOAD` — zero screw pins; state coordinator, `LOAD_EXH`, `LOAD_N2`, `PROC`)
  * [HX_Cascade_Route.ic10](./HX_Cascade_Route.ic10) (`IC_HX_ROUTE` — zero screw pins; post-pass routing, overflow, `ROUTE`)
  * [HX_Reset.ic10](./HX_Reset.ic10) (`IC_HX_RESET` — `d0 = IC_HX_FLOW`; safe full stop & analyzer restore when `IC_HX_FLOW` is `Off`)
* **Design Spec:** [HeatExchangeRedesign.notes](./HeatExchangeRedesign.notes) *(standalone `.ic10` scripts; do not embed code here)*
* **Prefab Hashes (`F1`-verified):** [F1-Prefab-Reference.md](../../F1-Prefab-Reference.md)

> [!NOTE]
> **Tabled (Diagram Cleanup):** Splitting the full HX Mermaid flowchart below into smaller readable sub-diagrams is tracked in [Status.md](../Status.md).

## Overview & Design Principle
Each pass pulls one fixed charge from **`EXH_BATCH`** and one matched **`N2_BATCH`** (`360 L` `StructureInsulatedInLineTankGas1x3`, `-2106658858`), drives **both** streams continuously at **`4.4 mol/tick`** through **`HX1 → HX2 → HX3`** into separate **`EXH_RES`** and **`N2_RES`** (`360 L`) Result tanks, **and only decides tank routing after the pass completes**:

1. **Source Selection (`IC_HX_LOAD`, `MEM_HX_STATE = 2`):** Picks the hottest non-empty `N2` tier colder than `EXH_BATCH` — `N2_HOT` → `N2_WARM` → `N2_BUFF` (`N2_RAW_BUF`). Holds idle until `PA_N2_BUF ≥ 4,900 mol` (`~2 MPa @ 293 K`). `IC_HX_FLOW` keeps `PR_N2_RAW_FILL` (`3,500 kPa`) active up to `18,900 mol` even while paused!
2. **Active HX Pass (`IC_HX_FLOW`, `MEM_HX_PROC = 1`):** All 4 Turbo pumps (`PUMP_EXH_IN`/`OUT`, `PUMP_N2_IN`/`OUT`) move at dynamic **`4.4 mol/tick`** (`clamp(n × 8.314 × T / max(P, 1), 0.1, 100.0)`), emptying `Batch` + `HX1–3` cleanly into `Result` (`≤ 5 kPa`, `40 MPa` `Result` safety cap).
3. **Post-Pass Routing & Overflow (`IC_HX_ROUTE`, `MEM_HX_STATE = 4`):**
   * **`EXH_RES`:** If `T < 350 K` → `V_EXH_TO_BUS` *(hardware `MIX_BUS` inline tank + `PR` protects `MIX_BUS`)*; else → `V_EXH_TO_BATCH` for another pass.
   * **`N2_RES`:** `< 350 K` → `V_DST_RAD`; else `WARM < 4,900 mol` → `V_DST_WARM`; else `< T(WARM)` → `V_DST_RAD`; else `HOT < 2,500 mol` → `V_DST_HOT`; else (`T(HOT) > 2,325 K` or `≥ T(HOT)`) → overflow check + `V_DST_HOT`; else `≥ T(WARM)` → overflow check + `V_DST_WARM`; else (`NaN`-safe) → `V_DST_RAD`.
   * **Overflow (`8`-tick batch pulses @ `100 L/t`):** `PUMP_WARM_TO_RAD` when `N2_WARM > 18,900 mol` (`2×` Waspaloy), then `PUMP_HOT_TO_WARM` when `N2_HOT > 12,000 mol` (`1.27×` Waspaloy, stays `38.7 MPa @ 2,325 K`).

---

## Bucket-Brigade 3-Tier HX Build & Piping Diagram

```mermaid
flowchart LR
    IN_EXH(["From Subsystem 1:<br/>F_PUMP Hot Exhaust [Purple]"])
    EXH_HOT[("<b>EXH_HOT Tank</b><br/>Large 50,000 L | Blast-Isolated")]
    BPR_EXH_HOT["<b>BPR_EXH_HOT</b><br/>45 MPa -> Safety APC"]
    VENT_EXH(["Exterior Passive Vent"])
    DRAIN_EXH(["<b>Passive Liquid Drain</b><br/>StructurePassiveLiquidDrain"])
    PA_EXH_IN["<b><u>PA_EXH_IN</u></b><br/>EXH_HOT P"]
    P_EXH_LOAD["<b><u>PUMP_EXH_LOAD</u></b><br/>Turbo 100 L"]
    EXH_BATCH[("<b>EXH_BATCH</b><br/>360 L 1x3 Insulated")]
    PA_EXH_B["<b><u>PA_EXH_BATCH</u></b><br/>Batch T/P"]
    P_EXH_IN["<b><u>PUMP_EXH_IN</u></b><br/>Turbo 4.4 mol/t"]
    HX1["<b>HX1</b><br/>Hot Stage"]
    HX2["<b>HX2</b><br/>Mid Stage"]
    HX3["<b>HX3</b><br/>Cold Stage"]
    PA_EXH_OUT["<b><u>PA_EXH_OUT</u></b><br/>HX3 Exit T/P"]
    P_EXH_OUT["<b><u>PUMP_EXH_OUT</u></b><br/>Turbo 4.4 mol/t"]
    EXH_RES[("<b>EXH_RES</b><br/>360 L 1x3 Insulated")]
    PA_EXH_RES["<b><u>PA_EXH_RES</u></b><br/>Result T/P"]
    P_EXH_RT["<b><u>PUMP_EXH_ROUTE</u></b><br/>Turbo 100 L"]
    V_EBUS["<b><u>V_EXH_TO_BUS</u></b><br/>T < 350 K"]
    V_EBAT["<b><u>V_EXH_TO_BATCH</u></b><br/>T >= 350 K"]
    BUS_HW["<b>MIX_BUS Inline Tank + PR</b><br/>Hardware Guard"]
    OUT_BUS(["To Subsystem 2:<br/>MIX_BUS [Brown]"])

    IN_N2(["From Subsystem 3:<br/>N2_RAW [Black]"])
    PA_RAW_HX["<b><u>PA_N2_RAW_HX</u></b><br/>Reserve >= 2 MPa"]
    PR_FILL["<b><u>PR_N2_RAW_FILL</u></b><br/>3,500 kPa"]
    N2_BUF[("<b>N2_BUFF Tank</b><br/>Small 6,000 L | Cold")]
    PA_BUF["<b><u>PA_N2_BUF</u></b><br/>T/P/Mols"]
    N2_WARM[("<b>N2_WARM Tank</b><br/>Small 6,000 L | Mid")]
    PA_WARM["<b><u>PA_N2_WARM</u></b><br/>T/P/Mols"]
    N2_HOT[("<b>N2_HOT Tank</b><br/>Small 6,000 L | Hot")]
    PA_HOT["<b><u>PA_N2_HOT</u></b><br/>T/P/Mols"]

    V_SB["<b><u>V_SRC_BUF</u></b>"]
    V_SW["<b><u>V_SRC_WARM</u></b>"]
    V_SH["<b><u>V_SRC_HOT</u></b>"]
    P_N2_LOAD["<b><u>PUMP_N2_LOAD</u></b><br/>Turbo 100 L"]
    N2_BATCH[("<b>N2_BATCH</b><br/>360 L 1x3 Insulated")]
    PA_N2_B["<b><u>PA_N2_BATCH</u></b><br/>Batch T/P"]
    P_N2_IN["<b><u>PUMP_N2_IN</u></b><br/>Turbo 4.4 mol/t"]
    PA_N2_OUT["<b><u>PA_N2_OUT</u></b><br/>HX1 Exit T/P"]
    P_N2_OUT["<b><u>PUMP_N2_OUT</u></b><br/>Turbo 4.4 mol/t"]
    N2_RES[("<b>N2_RES</b><br/>360 L 1x3 Insulated")]
    PA_N2_RES["<b><u>PA_N2_RES</u></b><br/>Result T/P"]
    P_N2_RT["<b><u>PUMP_N2_ROUTE</u></b><br/>Turbo 100 L"]
    V_DR["<b><u>V_DST_RAD</u></b>"]
    V_DW["<b><u>V_DST_WARM</u></b>"]
    V_DH["<b><u>V_DST_HOT</u></b>"]

    P_W2R["<b><u>PUMP_WARM_TO_RAD</u></b><br/>Overflow > 18.9k mol"]
    P_H2W["<b><u>PUMP_HOT_TO_WARM</u></b><br/>Overflow > 12k mol"]
    BPR_HOT["<b><u>BPR_N2_HOT</u></b><br/>45 MPa Relief"]
    RAD_RET["<b>RAD_N2_RET</b><br/>1-2x Med Rad"]
    PA_RET["<b><u>PA_RET</u></b><br/>XFMR_2 Blue <=350 K"]
    P_RET["<b><u>PUMP_RET</u></b><br/>XFMR_2 Blue Turbo"]
    OUT_RAW(["Return to N2_RAW [Black]"])
    OUT_HOT(["To Subsystem 5:<br/>Tank Hot N2 [Black/Red]"])

    %% 0-15: Exhaust Batch -> HX -> Result -> Route
    IN_EXH --> EXH_HOT
    EXH_HOT --> PA_EXH_IN
    PA_EXH_IN --> P_EXH_LOAD
    P_EXH_LOAD --> EXH_BATCH
    EXH_BATCH --> PA_EXH_B
    PA_EXH_B --> P_EXH_IN
    P_EXH_IN --> HX1
    HX1 --> HX2
    HX2 --> HX3
    HX3 --> PA_EXH_OUT
    PA_EXH_OUT --> P_EXH_OUT
    P_EXH_OUT --> EXH_RES
    EXH_RES --> PA_EXH_RES
    PA_EXH_RES --> P_EXH_RT
    P_EXH_RT --> V_EBUS
    P_EXH_RT -.-> V_EBAT

    %% 16-18: Exhaust Return & MIX_BUS
    V_EBAT -.-> EXH_BATCH
    V_EBUS --> BUS_HW
    BUS_HW --> OUT_BUS

    %% 19-28: N2 Tank Sources
    IN_N2 --> PA_RAW_HX
    PA_RAW_HX --> PR_FILL
    PR_FILL --> N2_BUF
    N2_BUF --> PA_BUF
    PA_BUF --> V_SB
    N2_WARM --> PA_WARM
    PA_WARM --> V_SW
    N2_HOT --> PA_HOT
    PA_HOT --> V_SH

    %% 29-39: N2 Batch -> HX3-HX1 -> Result -> Route
    V_SB --> P_N2_LOAD
    V_SW --> P_N2_LOAD
    V_SH --> P_N2_LOAD
    P_N2_LOAD --> N2_BATCH
    N2_BATCH --> PA_N2_B
    PA_N2_B --> P_N2_IN
    P_N2_IN --> HX3
    HX3 --> HX2
    HX2 --> HX1
    HX1 --> PA_N2_OUT
    PA_N2_OUT --> P_N2_OUT

    %% 40-50: N2 Result Routing & Overflow
    P_N2_OUT --> N2_RES
    N2_RES --> PA_N2_RES
    PA_N2_RES --> P_N2_RT
    P_N2_RT --> V_DR
    P_N2_RT --> V_DW
    P_N2_RT --> V_DH
    V_DW --> N2_WARM
    V_DH --> N2_HOT
    N2_WARM -.-> P_W2R
    N2_HOT -.-> P_H2W
    P_H2W -.-> N2_WARM

    %% 51-57: Relief, Radiator Return & Subsystem 5 Feed
    N2_HOT --> BPR_HOT
    N2_HOT --> OUT_HOT
    V_DR --> RAD_RET
    P_W2R -.-> RAD_RET
    BPR_HOT --> RAD_RET
    RAD_RET --> PA_RET
    PA_RET --> P_RET
    P_RET --> OUT_RAW

    %% 58-60: EXH_HOT Over-Pressure & Passive Liquefaction Protection
    EXH_HOT --> BPR_EXH_HOT
    BPR_EXH_HOT --> VENT_EXH
    EXH_HOT -.-> DRAIN_EXH

    %% Node Styling
    style IN_EXH fill:#2b1b36,stroke:#9b59b6,stroke-width:3px,color:#fff
    style EXH_HOT fill:#2b1b36,stroke:#9b59b6,stroke-width:3px,color:#fff
    style EXH_BATCH fill:#3d2250,stroke:#c39bd3,stroke-width:3px,color:#fff
    style EXH_RES fill:#3d2250,stroke:#c39bd3,stroke-width:3px,color:#fff
    style HX1 fill:#1b2838,stroke:#3498db,stroke-width:3px,color:#fff
    style HX2 fill:#1b2838,stroke:#3498db,stroke-width:3px,color:#fff
    style HX3 fill:#1b2838,stroke:#3498db,stroke-width:3px,color:#fff
    style IN_N2 fill:#1c1c1c,stroke:#7f8c8d,stroke-width:3px,color:#fff
    style N2_BUF fill:#1c1c1c,stroke:#7f8c8d,stroke-width:3px,color:#fff
    style OUT_RAW fill:#1c1c1c,stroke:#7f8c8d,stroke-width:3px,color:#fff
    style N2_WARM fill:#3d2a12,stroke:#f39c12,stroke-width:3px,stroke-dasharray:6 4,color:#fff
    style N2_HOT fill:#2b1616,stroke:#e74c3c,stroke-width:3px,stroke-dasharray:6 4,color:#fff
    style N2_BATCH fill:#2b2b36,stroke:#aeb6bf,stroke-width:3px,color:#fff
    style N2_RES fill:#2b2b36,stroke:#aeb6bf,stroke-width:3px,color:#fff
    style OUT_HOT fill:#2b1616,stroke:#e74c3c,stroke-width:3px,stroke-dasharray:6 4,color:#fff
    style OUT_BUS fill:#332216,stroke:#a0522d,stroke-width:3px,color:#fff

    %% Pipe Colors (0-60)
    linkStyle 0,1,2,3,4,5,6,7,8,9,10,11,12,13,15,16,58,59,60 stroke:#9b59b6,stroke-width:3px
    linkStyle 14,17,18 stroke:#a0522d,stroke-width:3px
    linkStyle 19,20,21,22,23,28,32,33,34,42,52,55,56,57 stroke:#7f8c8d,stroke-width:3px
    linkStyle 24,25,29,43,45,47,49,53 stroke:#f39c12,stroke-width:3px,stroke-dasharray:6 4
    linkStyle 26,27,30,31,35,36,37,38,39,40,41,44,46,48,50,51,54 stroke:#e74c3c,stroke-width:3px,stroke-dasharray:6 4
```

---

## Wiring Diagram (`XFMR_3` — All Purple)

```mermaid
flowchart LR
    XFMR_3["<b>Transformer 3 (XFMR_3)</b><br/>Yellow In -> Purple Out"]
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

*(Note: `BPR_EXH_HOT` `45 MPa` stays on the dedicated **Safety APC (`Bronze`)** in [01-Safety-Power](../01-Safety-Power/Safety-Power.md) / [08-Exhaust-Waste](../08-Exhaust-Waste/Exhaust-Waste.md), and `PA_RET`/`PUMP_RET` live on **`XFMR_2` (Blue)** in [05-Bus-Storage-Heaters](../05-Bus-Storage-Heaters/Bus-Storage-Heaters.md).)*

---

## Labeller Checklist (`XFMR_3` — Purple Domain)
*Zero screw pins on `IC_HX_FLOW`, `IC_HX_LOAD`, and `IC_HX_ROUTE`; only `IC_HX_RESET` uses `d0 = IC_HX_FLOW`.*

| Category | Exact Labeller Names |
| :--- | :--- |
| **IC Housings (4x)** | `IC_HX_FLOW`, `IC_HX_LOAD`, `IC_HX_ROUTE`, `IC_HX_RESET` (`d0 = IC_HX_FLOW`) |
| **Logic Memory (2x)** | `MEM_HX_STATE` (`0=IDLE 1=LOAD_EXH 2=LOAD_N2 3=PROC 4=ROUTE`), `MEM_HX_PROC` (`0`/`1`) |
| **Pipe Analyzers (11x)** | `PA_EXH_IN`, `PA_EXH_BATCH`, `PA_EXH_OUT`, `PA_EXH_RES`, `PA_N2_RAW_HX`, `PA_N2_BUF`, `PA_N2_BATCH`, `PA_N2_OUT`, `PA_N2_RES`, `PA_N2_WARM`, `PA_N2_HOT` |
| **Turbo Volume Pumps (10x)** | `PUMP_EXH_LOAD`, `PUMP_EXH_IN`, `PUMP_EXH_OUT`, `PUMP_EXH_ROUTE`, `PUMP_N2_LOAD`, `PUMP_N2_IN`, `PUMP_N2_OUT`, `PUMP_N2_ROUTE`, `PUMP_WARM_TO_RAD`, `PUMP_HOT_TO_WARM` |
| **Digital Valves (8x)** | `V_SRC_BUF`, `V_SRC_WARM`, `V_SRC_HOT`, `V_EXH_TO_BUS`, `V_EXH_TO_BATCH`, `V_DST_RAD`, `V_DST_WARM`, `V_DST_HOT` |
| **Regulators (3x)** | `PR_N2_RAW_FILL` (`3,500 kPa`), `BPR_N2_HOT` (`45,000 kPa` relief), `BPR_EXH_HOT` (`45,000 kPa` → exterior Passive Vent; wire to dedicated safety APC) |
| **Passive Safety** | `Passive Liquid Drain` (`StructurePassiveLiquidDrain` at bottom of `EXH_HOT`; zero power, no wires) |
| **Blue Return (`XFMR_2`)** | `PA_RET`, `PUMP_RET` (driven by `IC_STORAGE_TEMP` / [Storage_Bus_Heaters.ic10](../05-Bus-Storage-Heaters/Storage_Bus_Heaters.ic10)) |
| **Tanks** | `EXH_HOT` (**Large `50,000 L`**, blast-isolated), `N2_HOT`, `N2_WARM`, `N2_BUFF` (Small `6,000 L`) + `EXH_BATCH`, `EXH_RES`, `N2_BATCH`, `N2_RES` (`360 L` `StructureInsulatedInLineTankGas1x3`) + `MIX_BUS` inline tank |
