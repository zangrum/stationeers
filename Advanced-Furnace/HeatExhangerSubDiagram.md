# 3-Stage Continuous-Flow Counterflow Heat Exchanger (`HX_Controller.ic10`)

* **Script Files:** [HX_Controller.ic10](./HX_Controller.ic10) (`IC_HX` — zero screw pins) & [HX_Reset.ic10](./HX_Reset.ic10) (`IC_HX_RESET`, `d0 = IC_HX`) *(standalone `.ic10` scripts; do not embed code here)*
* **Isolated Network:** Behind `XFMR_3` (`Transformer 3` — **Purple** domain) — see [New-Advanced-Furnace-Wiring.md](./New-Advanced-Furnace-Wiring.md)
* **Parent Subsystem:** [Subsystem 4: Nitrogen Thermal Conditioning](./Subsystem4-ThermalConditioning.md)
* **Prefab Hashes (`F1`-verified):** [F1-Prefab-Reference.md](../F1-Prefab-Reference.md)

## Overview & Design Principle ("Gas Never Stops Moving")
Counterflow Heat Exchangers transfer **zero Joules** when gas stops moving, and `Pressure Regulator` / `Back-Pressure Regulator` devices are engine-capped at `~101.3 kPa × pipe volume` per tick. This rebuild eliminates **every** regulator and shutoff valve from both active HX loops so **both streams move continuously** at matched molar flow rates (**`4.0 mol/tick` Exhaust**, **`4.4 mol/tick` `N2`**) with **no `REHEAT` loop and no deadlocks**:

1. **All 4 HX Ports Driven by Turbo Volume Pumps (`calc_flow`):**
   * **Exhaust (Hot → Cold, `4.0 mol/tick`):** `EXH_HOT` → `<u>PA_EXH_IN</u>` → **`<u>PUMP_EXH_IN</u>`** (Turbo `100 L`) → `HX1` → *(1 pipe)* → `HX2` → *(1 pipe)* → `HX3` → **`<u>PA_EXH_OUT</u>`** → **`<u>PUMP_EXH_OUT</u>`** (Turbo `100 L`).
   * **Nitrogen (Cold → Hot, `4.4 mol/tick`):** `N2_RAW` → `<u>PA_N2_RAW_HX</u>` (`≥ 2,000 kPa`) → **`<u>PR_N2_RAW_FILL</u>` (`3,500 kPa`)** → **`N2_HX_BUF`** (`6,000 L` Small Tank) → **`<u>PA_N2_RAW_BUF</u>`** → **`<u>PUMP_N2_IN</u>`** (Turbo `100 L`) → `HX3` → *(1 pipe)* → `HX2` → *(1 pipe)* → `HX1` → **`<u>PA_N2_OUT</u>`** → **`<u>PUMP_N2_OUT</u>`** (Turbo `100 L`).
   * Keep at least **1 insulated pipe segment** between every pump and its adjacent HX port (never bolt a pump flush against an HX port).
   * Dynamic `L/tick` formula every tick: `clamp(n × 8.314 × T / max(P, 1), 0.1, 100.0)` with `EXH_MOL_RATE = 4.0` and `N2_MOL_RATE = 4.4` tunable at the top of [HX_Controller.ic10](./HX_Controller.ic10).
2. **Output Diverters Replace Shutoffs (Zero Deadlocks):**
   * **Exhaust Diverter (after `<u>PUMP_EXH_OUT</u>`):**
     * **`<u>VALVE_EXH_TO_BUS</u>`** opens when `PA_EXH_OUT ≤ 350 K` **and** `PA_MIX_BUS_HX < 1,000 kPa`, discharging cool exhaust cleanly into `[Brown]` `MIX_BUS`.
     * Otherwise (**`> 350 K`** or `MIX_BUS ≥ 1,000 kPa`), **`<u>VALVE_EXH_TO_LOOP</u>`** opens and returns moving `4.0 mol/tick` exhaust straight back into **`EXH_HOT`** — **exhaust never pauses and heat transfer never drops to zero**.
     * When `PA_EXH_OUT ≤ 50 kPa`, `<u>PUMP_EXH_OUT</u>` and both exhaust valves turn `Off`.
   * **Nitrogen Diverter (after `<u>PUMP_N2_OUT</u>`):**
     * **`<u>VALVE_N2_TO_HOT</u>`** opens when `PA_N2_HOT < min(6,040 mol, 10% × N2_RAW)` **and** (`PA_N2_HOT ≤ 2,000 kPa` **or** `T(N2_OUT) ≥ T(N2_HOT) − 100 K`).
     * Otherwise, **`<u>VALVE_N2_TO_RAW</u>`** routes moving `4.4 mol/tick` `N2` — along with **`<u>BPR_N2_HOT</u>` (`45 MPa`)** over-pressure relief — through **`RAD_N2_RET`** (`1–2x Medium Radiator`, plain pipe) → **`<u>PA_RET</u>`** → **`<u>PUMP_RET</u>`** (Turbo `100 L`, **`XFMR_2` Blue**, driven by `IC_STORAGE_TEMP` / [Storage_Bus_Heaters.ic10](./Storage_Bus_Heaters.ic10)) back into **`N2_RAW`** when `PA_RET ≤ 350 K` & `> 5 kPa` (**zero gas lost**).
     * When `PA_N2_OUT ≤ 50 kPa`, `<u>PUMP_N2_OUT</u>` and both `N2` valves turn `Off`.
3. **Buffer Fill, Relative Cap & Pipe Safety Bands:**
   * **`<u>PR_N2_RAW_FILL</u>` (`3,500 kPa`)** fills `N2_HX_BUF` whenever `PA_N2_RAW_HX ≥ 2,000 kPa` **and** (`PA_N2_HOT < min(6,040 mol, 10% × N2_RAW)` **or** `EXH_HOT` `40/30 MPa` force-drain latch **or** `PA_EXH_OUT > 350 K`).
   * Both inlet pumps run whenever **both feeds `> 50 kPa`** and their exit pipe is **`< 10,000 kPa` (`10 MPa`)**; exit pumps keep draining any pipe `> 50 kPa`.
4. **Reset & Safe-Drain Helper (`IC_HX_RESET` / [HX_Reset.ic10](./HX_Reset.ic10), `d0 = IC_HX`):**
   * Runs **only while `IC_HX` is `Off`** (immediate `yield` no-op when `IC_HX` is `On`). Keeps all **7** Purple analyzers **On** and `<u>BPR_N2_HOT</u>` **On** (`45,000 kPa`), shuts `<u>PR_N2_RAW_FILL</u>`, `<u>PUMP_EXH_IN</u>`, `<u>PUMP_N2_IN</u>`, `<u>PUMP_N2_OUT</u>`, `<u>VALVE_EXH_TO_BUS</u>`, `<u>VALVE_N2_TO_HOT</u>`, and `<u>VALVE_N2_TO_RAW</u>` **Off**, and reuses **`<u>VALVE_EXH_TO_LOOP</u>` + `<u>PUMP_EXH_OUT</u>` (`20 L/tick`)** to drain `HX1–3` exhaust cleanly back into `EXH_HOT` while `PA_EXH_OUT > 5 kPa` & `PA_EXH_IN < 50 MPa`.

---

## 3-Stage Continuous-Flow Counterflow HX Build & Piping Diagram

```mermaid
flowchart LR
    IN_EXH(["From Subsystem 1:<br/>F_PUMP Hot Exhaust [Purple]"])
    EXH_HOT[("<b>EXH_HOT Tank</b><br/>[Purple] Exhaust Buffer")]
    PA_EXH_IN["<b><u>PA_EXH_IN</u></b> (Batch lbn)<br/>(EXH_HOT T/P)"]
    PUMP_EXH_IN["<b><u>PUMP_EXH_IN</u></b> (Batch sbn)<br/>(Turbo 100 L | 4.0 mol/t)"]

    HX1["<b>HX1</b><br/>(Hot Stage)"]
    HX2["<b>HX2</b><br/>(Mid Stage)"]
    HX3["<b>HX3</b><br/>(Cold Stage)"]

    PA_EXH_OUT["<b><u>PA_EXH_OUT</u></b> (Batch lbn)<br/>(Exhaust Exit T/P)"]
    PUMP_EXH_OUT["<b><u>PUMP_EXH_OUT</u></b> (Batch sbn)<br/>(Turbo 100 L | 4.0 mol/t)"]
    V_TO_BUS["<b><u>VALVE_EXH_TO_BUS</u></b><br/>(Digital Valve | <=350 K)"]
    V_TO_LOOP["<b><u>VALVE_EXH_TO_LOOP</u></b><br/>(Digital Valve | >350 K / Reset)"]
    PA_BUS_HX["<b><u>PA_MIX_BUS_HX</u></b> (Batch lbn)<br/>(Duplicate #2 on MIX_BUS)"]
    OUT_BUS(["To Subsystem 2:<br/>MIX_BUS (< 1,000 kPa) [Brown]"])

    IN_N2(["From Subsystem 3:<br/>Ambient N2_RAW [Black]"])
    PA_RAW_HX["<b><u>PA_N2_RAW_HX</u></b> (Batch lbn)<br/>(>= 2 MPa & 10% N2_HOT cap)"]
    PR_FILL["<b><u>PR_N2_RAW_FILL</u></b> (3,500 kPa)<br/>(Fills N2_HX_BUF)"]
    BUF_N2[("<b>N2_HX_BUF</b><br/>(Small 6,000 L Buffer)")]
    PA_RAW_BUF["<b><u>PA_N2_RAW_BUF</u></b> (Batch lbn)<br/>(N2_HX_BUF T/P)"]
    PUMP_N2_IN["<b><u>PUMP_N2_IN</u></b> (Batch sbn)<br/>(Turbo 100 L | 4.4 mol/t)"]

    PA_N2_OUT["<b><u>PA_N2_OUT</u></b> (Batch lbn)<br/>(Heated N2 Exit T/P)"]
    PUMP_N2_OUT["<b><u>PUMP_N2_OUT</u></b> (Batch sbn)<br/>(Turbo 100 L | 4.4 mol/t)"]
    V_TO_HOT["<b><u>VALVE_N2_TO_HOT</u></b><br/>(Digital Valve)"]
    V_TO_RAW["<b><u>VALVE_N2_TO_RAW</u></b><br/>(Digital Valve)"]
    PA_N2_HOT["<b><u>PA_N2_HOT</u></b> (Batch lbn)<br/>(<= min(6,040, 10% N2_RAW))"]
    N2_HOT[("<b>N2_HOT Tank</b><br/>[Black/Red] Hot N2 Storage")]
    BPR_HOT["<b><u>BPR_N2_HOT</u></b> (45 MPa)"]
    RAD_RET["<b>RAD_N2_RET</b><br/>(1-2x Med Rad in Vacuum)"]
    PA_RET["<b><u>PA_RET</u></b><br/>(XFMR_2 Blue | <= 350 K)"]
    PUMP_RET["<b><u>PUMP_RET</u></b><br/>(Turbo 100 L | XFMR_2 Blue)"]
    OUT_RAW(["Return to N2_RAW [Black]<br/>(Isolated, Zero Gas Lost)"])
    OUT_HOT(["To Subsystem 5:<br/>Tank Hot N2 [Black/Red]"])

    %% 0-6: Exhaust Series Chain (Hot -> Cold)
    IN_EXH -- "[Purple]" --> EXH_HOT
    EXH_HOT -- "[Purple]" --> PA_EXH_IN
    PA_EXH_IN -- "[Purple]" --> PUMP_EXH_IN
    PUMP_EXH_IN -- "1 Pipe [Purple]" --> HX1
    HX1 -- "1 Pipe [Purple]" --> HX2
    HX2 -- "1 Pipe [Purple]" --> HX3
    HX3 -- "1 Pipe [Purple]" --> PA_EXH_OUT

    %% 7-12: Exhaust Diverter (MIX_BUS vs Continuous Recirculate to EXH_HOT)
    PA_EXH_OUT -- "[Purple]" --> PUMP_EXH_OUT
    PUMP_EXH_OUT -- "<= 350 K [Brown]" --> V_TO_BUS
    V_TO_BUS -- "[Brown]" --> PA_BUS_HX
    PA_BUS_HX -- "[Brown]" --> OUT_BUS
    PUMP_EXH_OUT -. ">350 K / Reset [Purple]" .-> V_TO_LOOP
    V_TO_LOOP -. "Keep Moving [Purple]" .-> EXH_HOT

    %% 13-21: N2 Supply & Series Chain (Cold -> Hot)
    IN_N2 -- "[Black]" --> PA_RAW_HX
    PA_RAW_HX -- "[Black]" --> PR_FILL
    PR_FILL -- "[Black]" --> BUF_N2
    BUF_N2 -- "[Black]" --> PA_RAW_BUF
    PA_RAW_BUF -- "[Black]" --> PUMP_N2_IN
    PUMP_N2_IN -- "1 Pipe [Black]" --> HX3
    HX3 -- "1 Pipe [Black/Red]" --> HX2
    HX2 -- "1 Pipe [Black/Red]" --> HX1
    HX1 -- "1 Pipe [Black/Red]" --> PA_N2_OUT

    %% 22-33: N2 Output Diverter, N2_HOT & Vacuum Radiator Return
    PA_N2_OUT -- "[Black/Red]" --> PUMP_N2_OUT
    PUMP_N2_OUT -- "[Black/Red]" --> V_TO_HOT
    PUMP_N2_OUT -- "[Black/Red]" --> V_TO_RAW
    V_TO_HOT -- "[Black/Red]" --> PA_N2_HOT
    PA_N2_HOT -- "[Black/Red]" --> N2_HOT
    N2_HOT -- "[Black/Red]" --> BPR_HOT
    N2_HOT -- "[Black/Red]" --> OUT_HOT
    BPR_HOT -- "Excess [Black/Red]" --> RAD_RET
    V_TO_RAW -- "Cool/Full [Black/Red]" --> RAD_RET
    RAD_RET -- "[Black]" --> PA_RET
    PA_RET -- "[Black]" --> PUMP_RET
    PUMP_RET -- "<= 350 K [Black]" --> OUT_RAW

    %% Node Styling
    style IN_EXH fill:#2b1b36,stroke:#9b59b6,stroke-width:3px,color:#fff
    style EXH_HOT fill:#2b1b36,stroke:#9b59b6,stroke-width:3px,color:#fff
    style IN_N2 fill:#1c1c1c,stroke:#7f8c8d,stroke-width:3px,color:#fff
    style BUF_N2 fill:#1c1c1c,stroke:#7f8c8d,stroke-width:3px,color:#fff
    style OUT_RAW fill:#1c1c1c,stroke:#7f8c8d,stroke-width:3px,color:#fff
    style HX1 fill:#1b2838,stroke:#3498db,stroke-width:3px,color:#fff
    style HX2 fill:#1b2838,stroke:#3498db,stroke-width:3px,color:#fff
    style HX3 fill:#1b2838,stroke:#3498db,stroke-width:3px,color:#fff
    style N2_HOT fill:#2b1616,stroke:#e74c3c,stroke-width:3px,stroke-dasharray:6 4,color:#fff
    style OUT_HOT fill:#2b1616,stroke:#e74c3c,stroke-width:3px,stroke-dasharray:6 4,color:#fff
    style OUT_BUS fill:#332216,stroke:#a0522d,stroke-width:3px,color:#fff

    %% Pipe Colors
    linkStyle 0,1,2,3,4,5,6,7,11,12 stroke:#9b59b6,stroke-width:3px
    linkStyle 8,9,10 stroke:#a0522d,stroke-width:3px
    linkStyle 13,14,15,16,17,18,31,32,33 stroke:#7f8c8d,stroke-width:3px
    linkStyle 19,20,21,22,23,24,25,26,27,28,29,30 stroke:#e74c3c,stroke-width:3px,stroke-dasharray:6 4
```

---

## Labeller Setup (`XFMR_3` — Purple Domain, Zero Screw Pins on `IC_HX`)
*`IC_HX` uses **zero `d0`–`d5` screw pins** — every device below is addressed strictly by exact case-sensitive Labeller name (`lbn` / `sbn`). `IC_HX_RESET` uses `d0 = IC_HX`.*

| Exact Labeller Name | Device Type | Role |
| :--- | :--- | :--- |
| **`<u>PA_EXH_IN</u>`** | Pipe Analyzer | Reads `EXH_HOT` `T`/`P` (`> 50 kPa` run; `40/30 MPa` force-drain latch; `< 50 MPa` reset safety). |
| **`<u>PA_EXH_OUT</u>`** | Pipe Analyzer | Reads `HX3` exhaust exit `T`/`P` (`≤ 350 K` diverter gate; `< 10 MPa` inlet safety; `> 50 kPa` exit pump). |
| **`<u>PA_N2_RAW_HX</u>`** | Pipe Analyzer *(upstream of `PR_N2_RAW_FILL`)* | Reads `N2_RAW` `P` (`≥ 2,000 kPa`) and `TotalMoles` (`10%` relative `N2_HOT` cap). |
| **`<u>PA_N2_RAW_BUF</u>`** | Pipe Analyzer *(on `N2_HX_BUF` outlet)* | Reads `N2_HX_BUF` `T`/`P` (`> 50 kPa` run + `<u>PUMP_N2_IN</u>` `4.4 mol/tick` calc). |
| **`<u>PA_N2_OUT</u>`** | Pipe Analyzer | Reads `HX1` heated `N2` exit `T`/`P` (`< 10 MPa` safety + `<u>PUMP_N2_OUT</u>` `4.4 mol/tick` calc). |
| **`<u>PA_N2_HOT</u>`** | Pipe Analyzer *(on `N2_HOT` tank line)* | Reads `T`, `P`, and whole-network `TotalMoles` (`min(6,040 mol, 10% × N2_RAW)`). |
| **`<u>PA_MIX_BUS_HX</u>`** | Pipe Analyzer *(Duplicate #2)* | Ensures `MIX_BUS` stays `< 1,000 kPa` before opening `<u>VALVE_EXH_TO_BUS</u>`. |
| **`<u>PUMP_EXH_IN</u>`** | **Turbo Volume Pump** (`100 L`) | Feeds `HX1` Input 1 at dynamic `4.0 mol/tick` *(held `Off` in `IC_HX_RESET`)*. |
| **`<u>PUMP_EXH_OUT</u>`** | **Turbo Volume Pump** (`100 L`) | Pulls `HX3` Output 1 at dynamic `4.0 mol/tick` *(`20 L/tick` drain in `IC_HX_RESET`)*. |
| **`<u>PUMP_N2_IN</u>`** | **Turbo Volume Pump** (`100 L`) | Feeds `HX3` Input 2 from `N2_HX_BUF` at dynamic `4.4 mol/tick` *(held `Off` in `IC_HX_RESET`)*. |
| **`<u>PUMP_N2_OUT</u>`** | **Turbo Volume Pump** (`100 L`) | Pulls `HX1` Output 2 at dynamic `4.4 mol/tick` *(held `Off` in `IC_HX_RESET`)*. |
| **`<u>VALVE_EXH_TO_BUS</u>`** | Digital Valve (`StructureDigitalValve`) | Discharges cooled exhaust (`≤ 350 K` & `MIX_BUS < 1,000 kPa`) into `MIX_BUS`. |
| **`<u>VALVE_EXH_TO_LOOP</u>`** | Digital Valve (`StructureDigitalValve`) | Returns `> 350 K` (or `BUS`-full) exhaust continuously back to `EXH_HOT`; also used by `IC_HX_RESET` to drain `HX1–3`. |
| **`<u>VALVE_N2_TO_HOT</u>`** | Digital Valve (`StructureDigitalValve`) | Routes heated `N2` to `N2_HOT` when under `min(6,040, 10% N2_RAW)` & (`≤ 2 MPa` or hot). |
| **`<u>VALVE_N2_TO_RAW</u>`** | Digital Valve (`StructureDigitalValve`) | Routes cool/overflow `N2` continuously through `RAD_N2_RET` → `N2_RAW`. |
| **`<u>PR_N2_RAW_FILL</u>`** | Pressure Regulator (`3,500 kPa`) | Passive tank fill for `N2_HX_BUF` (`N2_RAW ≥ 2 MPa` & needed). |
| **`<u>BPR_N2_HOT</u>`** | Back-Pressure Regulator (`45 MPa`) | Always **`On`** safety relief from `N2_HOT` → `RAD_N2_RET` (enforced by `IC_HX_RESET`). |
| **`<u>PA_RET</u>` *(Blue!)*** | Pipe Analyzer (**`XFMR_2` Blue**) | Driven by `IC_STORAGE_TEMP` (`Storage_Bus_Heaters.ic10`) — isolates `N2_RAW` from `RAD_N2_RET`. |
| **`<u>PUMP_RET</u>` *(Blue!)*** | **Turbo Volume Pump** (`100 L`, **`XFMR_2` Blue**) | Drains `RAD_N2_RET` → `N2_RAW` when `<u>PA_RET</u> ≤ 350 K` & `> 5 kPa`. |

*(Optional failsafe: add a `55 MPa` `BPR` → exterior Passive Vent on `N2_HOT` / `EXH_HOT` as a burst-only last resort.)*
