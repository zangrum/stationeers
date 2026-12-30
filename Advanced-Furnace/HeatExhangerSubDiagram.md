# 3-Stage Counterflow Heat Exchanger Sub-Assembly (`HX_Controller.ic10`)

* **Script Files:** [HX_Controller.ic10](./HX_Controller.ic10) (`IC_HX`) & [HX_Reset.ic10](./HX_Reset.ic10) (`IC_HX_RESET`, `d0 = IC_HX`) *(standalone `.ic10` scripts; do not embed code here)*
* **Isolated Network:** Behind `XFMR_3` (`Transformer 3` — **Purple** domain) — see [New-Advanced-Furnace-Wiring.md](./New-Advanced-Furnace-Wiring.md)
* **Parent Subsystem:** [Subsystem 4: Nitrogen Thermal Conditioning](./Subsystem4-ThermalConditioning.md)
* **Prefab Hashes (`F1`-verified):** [F1-Prefab-Reference.md](../F1-Prefab-Reference.md)

## Overview & Hardware Purpose
This **3-stage series Counterflow Heat Exchanger (`HX1 → HX2 → HX3`)** recovers the best achievable waste heat from `[Purple]` furnace exhaust (`EXH_HOT`) into your `[Black/Red]` **`N2_HOT`** thermal battery (`min(6,040 mol, 10% × N2_RAW)` whole-network cap in a Small `6,040 L` tank) with **no super-hot burner tank**, while cooling exhaust down to **`≤ 350 K`** before discharging into `[Brown]` `MIX_BUS`:

1. **Direct 3-Stage Series Chain (No Inter-Stage Pumps):**
   * **Exhaust (Hot → Cold):** `EXH_HOT` → `<u>PA_EXH_IN</u>` → **`<u>PR_EXH</u>` (`1,500 kPa`)** → `HX1` → *(1 pipe)* → `HX2` → *(1 pipe)* → `HX3` → **`<u>PA_EXH_OUT</u>`** → **`<u>BPR_EXH</u>` (`200 kPa`, script-gated `≤ 350 K`)** → `<u>PUMP_EXH_OUT</u>` (Turbo `100 L`) → `<u>PA_MIX_BUS_HX</u>` → `MIX_BUS`.
   * **Reset Return Bypass:** **`<u>BPR_EXH_EMPTY_TO_WASTE</u>`** (`Setting = 0.0`) taps **between `HX3` Output 1 and `<u>BPR_EXH</u>`** (Input) back to **`<u>PA_EXH_IN</u>` / `EXH_HOT`** (Output) so `IC_HX_RESET` drains all three one-way HX stages dry without cycling `N2` or touching `MIX_BUS`.
   * **Nitrogen (Cold → Hot):** `N2_RAW` → `<u>PA_N2_RAW_HX</u>` (`≥ 2,000 kPa`) → **`<u>PR_N2_RAW_FILL</u>` (`3,500 kPa`)** → **`N2_HX_BUF`** (`6,000 L` Small Tank) → **`<u>PA_N2_RAW_BUF</u>`** → `<u>PR_N2_RAW</u>` (`3,500 kPa`) / **`<u>PR_REHEAT</u>` (`3,500 kPa`)** → `HX3` → *(1 pipe)* → `HX2` → *(1 pipe)* → `HX1` → **`<u>PA_N2_OUT</u>`** → `<u>PUMP_N2_OUT</u>` (**Turbo `100 L`**).
   * **`<u>PR_EXH</u>` isolates `EXH_HOT` from `HX1–3`** so cold `N2` cools a small `1,500 kPa` charge (not the entire tank), breaking the deadlock fast without over-pressurizing when `BPR_EXH` is closed. `IC_HX` keeps `<u>PR_EXH</u>` **`On = 1`** (and `<u>BPR_EXH_EMPTY_TO_WASTE</u>` **`Off = 0`**) during operation, while `IC_HX_RESET` isolates `<u>PR_EXH</u>` **`Off = 0`** during reset. Keep `<u>PA_EXH_IN</u>` **upstream** of `<u>PR_EXH</u>` so `IC_HX` reads `EXH_HOT`'s true `T`/`P`.
   * Keeping `<u>PA_EXH_OUT</u>` **upstream** of `<u>BPR_EXH</u>` prevents hot gas (`> 350 K`) from pressurizing the stub between `BPR_EXH` and `PUMP_EXH_OUT` while `PUMP_EXH_OUT` is shut off.
2. **Exit Pump Control (`4.4 mol/tick` `N2` Dynamic / `100 L/tick` Exhaust):**
   * **`<u>PUMP_N2_OUT</u>` (Turbo `100 L`):** Driven every tick using `clamp(n × 8.314 × T / max(P, 1), 0.1, 100.0)` from `PA_N2_OUT` (`N2_MOL_RATE = 4.4`, tunable at the top of [HX_Controller.ic10](./HX_Controller.ic10)).
   * **`<u>PUMP_EXH_OUT</u>` (Turbo `100 L`):** Runs at full **`100 L/tick`** whenever open (`≤ 350 K` & `MIX_BUS < 1,000 kPa`), letting `<u>BPR_EXH</u>` (`200 kPa`) pace upstream flow cleanly without starving the lower-pressure stub downstream.
3. **`ΔT` Reheat vs. Fresh Cold Draw (Hysteresis `+200 K` / `+100 K`):**
   * Computes `ΔT = T(EXH_HOT) − T(N2_HOT)` (strictly mutually exclusive — `PR_N2_RAW` and `PR_REHEAT` never blend).
   * **Reheat (`rMode = 2`):** Enters only when `ΔT ≥ +200 K`, `PA_N2_HOT > 50 mol` / **`> 2,000 kPa`**, and **`PA_EXH_OUT ≤ 330 K`** (unless force-drain is active); exits back to **Fresh Draw** whenever `ΔT ≤ +100 K` **or `PA_EXH_OUT > 350 K`** (anti-deadlock — prevents `REHEAT` from stalling `PUMP_EXH_OUT` shut forever). Returns output directly to `N2_HOT`.
   * **Fresh Cold Draw (`rMode = 1`):** Pulls ambient `N2` from `N2_HX_BUF` so exhaust plunges to `≤ 350 K` and drains into `MIX_BUS`.
   * **Emergency Force-Drain Override:** If `PA_EXH_IN ≥ 40,000 kPa`, latches **Fresh Cold Draw** until `PA_EXH_IN ≤ 30,000 kPa` so `EXH_HOT` can never back up toward `60 MPa`.
4. **Zero-Gas-Loss Output Diverter & Radiator Return:**
   * After `<u>PUMP_N2_OUT</u>`, mutually exclusive Digital Valves **`<u>VALVE_N2_TO_HOT</u>`** and **`<u>VALVE_N2_TO_RAW</u>`** route output to `N2_HOT` only when `PA_N2_HOT < min(6,040 mol, 10% × N2_RAW)` (`HOT_RAW_RATIO 0.10`) **and** (`≤ 2,000 kPa` or `T(N2_OUT) ≥ T(N2_HOT) − 100 K`). **`<u>PR_N2_RAW_FILL</u>`** (`N2_HX_BUF`) also stops filling once `N2_HOT` reaches that relative cap (unless `EXH_HOT ≥ 40 MPa` force-drain is active).
   * Otherwise (cool-exhaust batches like Solder `500 K`, or full `N2_HOT` overflow), **`<u>VALVE_N2_TO_RAW</u>`** — along with **`<u>BPR_N2_HOT</u>` (`45 MPa`)** over-pressure relief — discharges through **`RAD_N2_RET`** (`1–2x Medium Radiator`, plain pipe) → **`<u>PA_RET</u>`** → **`<u>PUMP_RET</u>`** (Turbo `100 L`, **`XFMR_2` Blue**, driven by `IC_STORAGE_TEMP` / [Storage_Bus_Heaters.ic10](./Storage_Bus_Heaters.ic10)) back into **`N2_RAW`**, opening only when **`PA_RET ≤ 350 K` and `> 5 kPa`** so `N2_RAW` is completely isolated from the radiator (no super-cooling, no hot gas return, zero gas lost).
5. **Reset & Safe-Drain Helper (`IC_HX_RESET` / [HX_Reset.ic10](./HX_Reset.ic10), `d0 = IC_HX`):**
   * Runs **only while `IC_HX` is `Off`** (immediate `yield` no-op when `IC_HX` is `On`). Keeps all 6 Purple analyzers **On** and `<u>BPR_N2_HOT</u>` **On** (`45,000 kPa`), forces **`<u>PR_EXH</u>` (`1,500 kPa`), all `N2` regulators/valves/pumps, and `<u>BPR_EXH</u>` / `<u>PUMP_EXH_OUT</u>` strictly `Off`** (zero `N2` cycling, zero `MIX_BUS` heating), and drains **all trapped `HX1–3` exhaust straight back into `EXH_HOT`** via **`<u>BPR_EXH_EMPTY_TO_WASTE</u>`** (`Setting = 0.0`, while `PA_EXH_OUT > 5 kPa` & `PA_EXH_IN < 50 MPa`). *(Input MUST sit between `HX3` Output 1 and `<u>BPR_EXH</u>` because Counterflow HXs only flow forward; Output sits on `<u>PA_EXH_IN</u>` / `EXH_HOT`.)*

---

## 3-Stage Counterflow Heat Exchanger Build & Piping Diagram

```mermaid
flowchart LR
    IN_EXH(["From Subsystem 1:<br/>F_PUMP Hot Exhaust [Purple]"])
    EXH_HOT[("<b>EXH_HOT Tank</b><br/>[Purple] High-Temp Exhaust Buffer")]
    PA_EXH_IN["<b><u>PA_EXH_IN</u></b> (Batch lbn)<br/>(Hot Exhaust Inlet Analyzer)"]
    PR_EXH["<b><u>PR_EXH</u></b> (1,500 kPa)<br/>(IC_HX On / Reset Off | Isolates EXH_HOT)"]

    IN_N2(["From Subsystem 3:<br/>Ambient N2_RAW [Black]"])
    PA_RAW_HX["<b><u>PA_N2_RAW_HX</u></b> (Batch lbn)<br/>(Reserve Analyzer >= 2,000 kPa)"]
    PR_FILL["<b><u>PR_N2_RAW_FILL</u></b> (3,500 kPa)<br/>(Fills N2_HX_BUF)"]
    BUF_N2[("<b>N2_HX_BUF</b><br/>(Small 6,000 L | ~16 min buffer)")]
    PA_RAW_BUF["<b><u>PA_N2_RAW_BUF</u></b><br/>(Monitors N2_HX_BUF T/P)"]
    PR_N2_RAW["<b><u>PR_N2_RAW</u></b> (3,500 kPa)<br/>(Fresh Draw / Reheat Isolator)"]
    PR_REHEAT["<b><u>PR_REHEAT</u></b> (3,500 kPa)<br/>(Pressure Reg — Reheat Loop)"]

    HX1["<b>HX1</b><br/>(Hot Stage)"]
    HX2["<b>HX2</b><br/>(Mid Stage)"]
    HX3["<b>HX3</b><br/>(Cold Stage)"]

    PA_EXH_OUT["<b><u>PA_EXH_OUT</u></b> (Batch lbn)<br/>(Upstream of BPR_EXH <= 350 K)"]
    BPR_EMPTY["<b><u>BPR_EXH_EMPTY_TO_WASTE</u></b> (0 kPa)<br/>(Reset Return -> EXH_HOT)"]
    BPR_EXH["<b><u>BPR_EXH</u></b> (200 kPa | IC_HX sbn)<br/>(Opens <= 350 K only)"]
    PUMP_EXH_OUT["<b><u>PUMP_EXH_OUT</u></b> (Batch sbn)<br/>(Turbo 100 L | Full 100 L/t)"]
    PA_BUS_HX["<b><u>PA_MIX_BUS_HX</u></b> (Batch lbn)<br/>(Duplicate Analyzer #2 on MIX_BUS)"]
    OUT_BUS(["To Subsystem 2:<br/>MIX_BUS (< 1,000 kPa) [Brown]"])

    PA_N2_OUT["<b><u>PA_N2_OUT</u></b> (Batch lbn)<br/>(Heated N2 Intake T/P)"]
    PUMP_N2_OUT["<b><u>PUMP_N2_OUT</u></b> (Batch sbn)<br/>(Turbo 100 L | Dynamic 4.4 mol/t)"]
    V_TO_HOT["<b><u>VALVE_N2_TO_HOT</u></b><br/>(Digital Valve)"]
    V_TO_RAW["<b><u>VALVE_N2_TO_RAW</u></b><br/>(Digital Valve)"]
    PA_N2_HOT["<b><u>PA_N2_HOT</u></b> (Batch lbn)<br/>(<= min(6,040, 10% N2_RAW))"]
    N2_HOT[("<b>N2_HOT Tank</b><br/>[Black/Red] Best-Effort Hot | 6,040 mol")]
    BPR_HOT["<b><u>BPR_N2_HOT</u></b> (45 MPa)"]
    RAD_RET["<b>RAD_N2_RET</b><br/>(1-2x Med Rad in Vacuum)"]
    PA_RET["<b><u>PA_RET</u></b><br/>(XFMR_2 Blue | <= 350 K)"]
    PUMP_RET["<b><u>PUMP_RET</u></b><br/>(Turbo 100 L | XFMR_2 Blue)"]
    OUT_RAW(["Return to N2_RAW [Black]<br/>(Isolated, Zero Gas Lost)"])
    OUT_HOT(["To Subsystem 5:<br/>Tank Hot N2 [Black/Red]"])

    %% Links 0-6: Hot Exhaust Series Chain (Hot -> Cold)
    IN_EXH -- "[Purple]" --> EXH_HOT
    EXH_HOT -- "[Purple]" --> PA_EXH_IN
    PA_EXH_IN -- "[Purple]" --> PR_EXH
    PR_EXH -- "Hot In [Purple]" --> HX1
    HX1 -- "1 Pipe [Purple]" --> HX2
    HX2 -- "1 Pipe [Purple]" --> HX3
    HX3 -- "[Brown]" --> PA_EXH_OUT

    %% Links 6-9: Cooled Exhaust Exit -> MIX_BUS
    PA_EXH_OUT -- "[Brown]" --> BPR_EXH
    PA_EXH_OUT -. "Reset Drain [Purple]" .-> BPR_EMPTY
    BPR_EMPTY -. "Back to Tank [Purple]" .-> PA_EXH_IN
    BPR_EXH -- "[Brown]" --> PUMP_EXH_OUT
    PUMP_EXH_OUT -- "Direct Feed [Brown]" --> PA_BUS_HX
    PA_BUS_HX -- "[Brown]" --> OUT_BUS

    %% Links 10-18: N2 Supply + Series Chain (Cold -> Hot)
    IN_N2 -- "[Black]" --> PA_RAW_HX
    PA_RAW_HX -- "[Black]" --> PR_FILL
    PR_FILL -- "[Black]" --> BUF_N2
    BUF_N2 -- "[Black]" --> PA_RAW_BUF
    PA_RAW_BUF -- "[Black]" --> PR_N2_RAW
    PR_N2_RAW -- "Fresh [Black]" --> HX3
    PR_REHEAT -. "Reheat ΔT>=200K [Black/Red]" .-> HX3
    HX3 -- "1 Pipe [Black/Red]" --> HX2
    HX2 -- "1 Pipe [Black/Red]" --> HX1
    HX1 -- "[Black/Red]" --> PA_N2_OUT

    %% Links 19-28: Output Diverter, N2_HOT, Reheat Branch & Vacuum Radiator Return
    PA_N2_OUT -- "[Black/Red]" --> PUMP_N2_OUT
    PUMP_N2_OUT -- "[Black/Red]" --> V_TO_HOT
    PUMP_N2_OUT -- "[Black/Red]" --> V_TO_RAW
    V_TO_HOT -- "[Black/Red]" --> PA_N2_HOT
    PA_N2_HOT -- "[Black/Red]" --> N2_HOT
    N2_HOT -. "Reheat Branch [Black/Red]" .-> PR_REHEAT
    N2_HOT -- "[Black/Red]" --> BPR_HOT
    N2_HOT -- "[Black/Red]" --> OUT_HOT
    BPR_HOT -- "Excess [Black/Red]" --> RAD_RET
    V_TO_RAW -- "Cool/Full Overflow [Black/Red]" --> RAD_RET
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
    linkStyle 0,1,2,3,4,5,8,9 stroke:#9b59b6,stroke-width:3px
    linkStyle 6,7,10,11,12 stroke:#a0522d,stroke-width:3px
    linkStyle 13,14,15,16,17,18,33,34,35 stroke:#7f8c8d,stroke-width:3px
    linkStyle 19,20,21,22,23,24,25,26,27,28,29,30,31,32 stroke:#e74c3c,stroke-width:3px,stroke-dasharray:6 4
```

---

## Labeller Setup (`XFMR_3` — Purple Domain, Zero Screw Pins)
*`IC_HX` uses **zero `d0`–`d5` screw pins** — every device below is addressed strictly by exact case-sensitive Labeller name (`lbn` / `sbn`).*

| Exact Labeller Name | Device Type | Role |
| :--- | :--- | :--- |
| **`<u>PA_EXH_IN</u>`** | Pipe Analyzer | Reads incoming `EXH_HOT` temp & pressure (`> 10 kPa`; `40/30 MPa` force-drain latch). |
| **`<u>PA_N2_OUT</u>`** | Pipe Analyzer | Reads `HX1` Cold Out `T`/`P` for dynamic `PUMP_N2_OUT` `L/tick` and diverter check. |
| **`<u>PA_EXH_OUT</u>`** | Pipe Analyzer *(**upstream** of `BPR_EXH`)* | Locks both `BPR_EXH` and `PUMP_EXH_OUT` to `≤ 350 K` (`77 °C`) and `> 5 kPa`. |
| **`<u>BPR_EXH</u>`** | Back-Pressure Regulator (`200 kPa`) | Controlled via `sbn` (`StructureBackPressureRegulator`, `-1149857558`); opens only when `≤ 350 K` & `MIX_BUS < 1,000 kPa`. |
| **`<u>PR_N2_RAW</u>`** | Pressure Regulator (`3,500 kPa`) | Opens (`On = 1`) for Fresh Cold Draw from `N2_HX_BUF`; closes (`On = 0`) in Reheat/Idle. |
| **`<u>PR_REHEAT</u>`** | Pressure Regulator (`3,500 kPa`) | Opens (`On = 1`) for Reheat when `ΔT ≥ +200 K` (stays On until `≤ +100 K`); caps `HX3–1` at `3,500 kPa` against `45 MPa` `N2_HOT`. |
| **`<u>PR_N2_RAW_FILL</u>`** | Pressure Regulator (`3,500 kPa`) | Tops up `N2_HX_BUF` from `N2_RAW` when `<u>PA_N2_RAW_HX</u> ≥ 2,000 kPa` and `N2_HOT < min(6,040, 10% N2_RAW)` (or `EXH_HOT ≥ 40 MPa`). |
| **`<u>PA_N2_RAW_HX</u>`** | Pipe Analyzer *(upstream of `PR_N2_RAW_FILL`)* | Read via `lbn` for `≥ 2,000 kPa` reserve & `TotalMoles` (`10%` relative `N2_HOT` cap). |
| **`<u>PA_N2_RAW_BUF</u>`** | Pipe Analyzer *(on `N2_HX_BUF` outlet)* | Monitors `N2_HX_BUF` `T`/`P` *(kept `On` by `IC_HX_RESET`)*. |
| **`<u>PA_N2_HOT</u>`** | Pipe Analyzer *(on `N2_HOT` tank line)* | Read via `lbn` for `T`, `P`, and whole-network `TotalMoles` (`min(6,040 mol, 10% × N2_RAW)`; `> 2,000 kPa` for Reheat & `TO_HOT` bypass). |
| **`<u>PA_MIX_BUS_HX</u>`** | Pipe Analyzer *(Duplicate #2)* | Read via `lbn` to ensure `MIX_BUS` stays `< 1,000 kPa`. |
| **`<u>PR_EXH</u>`** | Pressure Regulator (`1,500 kPa`) | Turned **`On`** by `IC_HX` during run; isolated **`Off`** by `IC_HX_RESET` during reset to drain `HX1–3`. |
| **`<u>BPR_EXH_EMPTY_TO_WASTE</u>`** | Back-Pressure Regulator (`0 kPa` on reset) | Input **between `HX3` Output 1 & `<u>BPR_EXH</u>`**, Output on `<u>PA_EXH_IN</u>` / `EXH_HOT`; **`On`** in `IC_HX_RESET` (`PA_EXH_OUT > 5 kPa` & `PA_EXH_IN < 50 MPa`), forced **`Off`** by `IC_HX`. |
| **`<u>BPR_N2_HOT</u>`** | Back-Pressure Regulator (`45 MPa`) | Always **`On`** safety relief to `RAD_N2_RET` (enforced by `IC_HX_RESET` when `IC_HX` is `Off`). |
| **`<u>PUMP_N2_OUT</u>`** | **Turbo Volume Pump** (`100 L`) | Controlled via `sbn` (`ON ≥ 500 kPa` / `OFF ≤ 200 kPa` hysteresis + dynamic `4.4 mol/tick` `Setting`; held **`Off`** in `IC_HX_RESET`). |
| **`<u>PUMP_EXH_OUT</u>`** | **Turbo Volume Pump** (`100 L`) | Controlled via `sbn` (`On` + full **`100 L/tick`**, `≤ 350 K`; held **`Off`** in `IC_HX_RESET`). |
| **`<u>VALVE_N2_TO_HOT</u>`** | Digital Valve (`StructureDigitalValve`) | Opens during `Reheat`, while `PA_N2_HOT ≤ 2,000 kPa`, or hot `Fresh` under `min(6,040, 10% N2_RAW)` *(held `Off` in `IC_HX_RESET`)*. |
| **`<u>VALVE_N2_TO_RAW</u>`** | Digital Valve (`StructureDigitalValve`) | Opens when routing cool or full-tank overflow through `RAD_N2_RET` *(held `Off` in `IC_HX_RESET`)*. |
| **Label `<u>PA_RET</u>` *(Blue!)*** | `PA_RET` | Pipe Analyzer (**`XFMR_2` Blue**) | Read by `IC_STORAGE_TEMP` (`Storage_Bus_Heaters.ic10`) to isolate `N2_RAW` from `RAD_N2_RET`. |
| **Label `<u>PUMP_RET</u>` *(Blue!)*** | `PUMP_RET` | **Turbo Volume Pump** (`100 L`, **`XFMR_2` Blue**) | Drains `RAD_N2_RET` into `N2_RAW` when `<u>PA_RET</u> ≤ 350 K` and `> 5 kPa`. |

*(`IC_HX_RESET` runs on a 2nd housing on `XFMR_3` **Purple** with **`d0 = IC_HX`**. Optional failsafe: add a `55 MPa` `BPR` → exterior Passive Vent on `N2_HOT` / `EXH_HOT` as a burst-only last resort.)*
