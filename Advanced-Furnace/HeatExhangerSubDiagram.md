# 3-Stage Counterflow Heat Exchanger Sub-Assembly (`HX_Controller.ic10`)

* **Script File:** [HX_Controller.ic10](./HX_Controller.ic10) *(standalone `.ic10` script; do not embed code here)*
* **Isolated Network:** Behind `XFMR_3` (`Transformer 3` — **Purple** domain) — see [New-Advanced-Furnace-Wiring.md](./New-Advanced-Furnace-Wiring.md)
* **Parent Subsystem:** [Subsystem 4: Nitrogen Thermal Conditioning](./Subsystem4-ThermalConditioning.md)
* **Prefab Hashes (`F1`-verified):** [F1-Prefab-Reference.md](../F1-Prefab-Reference.md)

## Overview & Hardware Purpose
This **3-stage series Counterflow Heat Exchanger (`HX1 → HX2 → HX3`)** recovers the best achievable waste heat from `[Purple]` furnace exhaust (`EXH_HOT`) into your `[Black/Red]` **`N2_HOT`** thermal battery (`10.0 mol` pipe cap = `6,040 mol` in a Small `6,040 L` tank) with **no super-hot burner tank**, while cooling exhaust down to **`≤ 350 K`** before discharging into `[Brown]` `MIX_BUS`:

1. **Direct 3-Stage Series Chain (No Inter-Stage Pumps):**
   * **Exhaust (Hot → Cold):** `EXH_HOT` → `PA_EXH_IN` (`d0`) → `HX1` → *(1 pipe)* → `HX2` → *(1 pipe)* → `HX3` → **`BPR_EXH` (`200 kPa`)** → `PA_EXH_OUT` (`d2`) → `<u>PUMP_EXH_OUT</u>` (Turbo `100 L`) → `<u>PA_MIX_BUS_HX</u>` → `MIX_BUS`.
   * **Nitrogen (Cold → Hot):** `N2_RAW` → `<u>PA_N2_RAW_HX</u>` (`≥ 2,000 kPa`) → **`PR_N2_RAW_FILL` (`d5`, `3,500 kPa`)** → **`N2_HX_BUF`** (`6,000 L` Small Tank) → `PR_N2_RAW` (`d3`, `3,500 kPa`) / **`PR_REHEAT` (`d4`, `3,500 kPa`)** → `HX3` → *(1 pipe)* → `HX2` → *(1 pipe)* → `HX1` → **`PA_N2_OUT` (`d1`)** → `<u>PUMP_N2_OUT</u>` (**Turbo `100 L`**).
   * Keeping `BPR_EXH` at **`200 kPa`** holds every HX stage above `101.3 kPa` (1 atm) for 100% effectiveness.
2. **Dynamic Ideal-Gas Flow Control (`4.0` Exhaust / `4.4` `N2` `mol/tick`):**
   * Both exit pumps are **Turbo Volume Pumps (`100 L`)** driven every tick using `clamp(n × 8.314 × T / max(P, 1), 0.1, 100.0)` from `PA_N2_OUT` (`d1`) and `PA_EXH_OUT` (`d2`).
   * `N2_MOL_RATE` defaults to **`4.4 mol/tick`** (`1.1×` vs. `EXH_MOL_RATE = 4.0`) and is tunable at the top of [HX_Controller.ic10](./HX_Controller.ic10).
3. **`ΔT` Reheat vs. Fresh Cold Draw (Hysteresis `+200 K` / `+100 K`):**
   * Computes `ΔT = T(EXH_HOT) − T(N2_HOT)` (strictly mutually exclusive — `PR_N2_RAW` and `PR_REHEAT` never blend).
   * **Reheat (`rMode = 2`):** Enters when `ΔT ≥ +200 K` (and `N2_HOT > 0.10 mol` / `> 100 kPa`, unless force-drain is active); exits to Fresh Draw when `ΔT ≤ +100 K`. Returns output directly to `N2_HOT`. *(Exhaust exit cools only toward `T(N2_HOT)`, so `PUMP_EXH_OUT` holds shut until switching to Fresh Draw.)*
   * **Fresh Cold Draw (`rMode = 1`):** Pulls ambient `N2` from `N2_HX_BUF` so exhaust plunges to `≤ 350 K` and drains into `MIX_BUS`.
   * **Emergency Force-Drain Override:** If `PA_EXH_IN ≥ 40,000 kPa`, latches **Fresh Cold Draw** until `PA_EXH_IN ≤ 30,000 kPa` so `EXH_HOT` can never back up toward `60 MPa`.
4. **Zero-Gas-Loss Output Diverter & Radiator Return:**
   * After `<u>PUMP_N2_OUT</u>`, mutually exclusive Digital Valves **`<u>VALVE_N2_TO_HOT</u>`** and **`<u>VALVE_N2_TO_RAW</u>`** route output to `N2_HOT` only when `PA_N2_HOT < 10.0 mol` **and** (`≤ 0.10 mol` or `T(N2_OUT) ≥ T(N2_HOT) − 100 K`).
   * Otherwise (cool-exhaust batches like Solder `500 K`, or full `N2_HOT` overflow), **`<u>VALVE_N2_TO_RAW</u>`** — along with **`BPR_N2_HOT` (`45 MPa`)** over-pressure relief — discharges through **`RAD_N2_RET`** (`1–2x Medium Radiator`, plain pipe) → **`<u>PA_RET</u>`** → **`<u>PUMP_RET</u>`** (Turbo `100 L`, **`XFMR_2` Blue**, driven by `IC_STORAGE_TEMP` / [Storage_Bus_Heaters.ic10](./Storage_Bus_Heaters.ic10)) back into **`N2_RAW`**, opening only when **`PA_RET ≤ 350 K` and `> 5 kPa`** so `N2_RAW` is completely isolated from the radiator (no super-cooling, no hot gas return, zero gas lost).

---

## 3-Stage Counterflow Heat Exchanger Build & Piping Diagram

```mermaid
flowchart LR
    IN_EXH(["From Subsystem 1:<br/>F_PUMP Hot Exhaust [Purple]"])
    EXH_HOT[("<b>EXH_HOT Tank</b><br/>[Purple] High-Temp Exhaust Buffer")]
    PA_EXH_IN["<b>PA_EXH_IN</b> (d0)<br/>(Hot Exhaust Inlet Analyzer)"]

    IN_N2(["From Subsystem 3:<br/>Ambient N2_RAW [Black]"])
    PA_RAW_HX["<b><u>PA_N2_RAW_HX</u></b> (Batch lbn)<br/>(Reserve Analyzer >= 2,000 kPa)"]
    PR_FILL["<b>PR_N2_RAW_FILL</b> (d5 @ 3,500 kPa)<br/>(Fills N2_HX_BUF)"]
    BUF_N2[("<b>N2_HX_BUF</b><br/>(Small 6,000 L | ~16 min buffer)")]
    PR_N2_RAW["<b>PR_N2_RAW</b> (d3 @ 3,500 kPa)<br/>(Fresh Draw / Reheat Isolator)"]
    PR_REHEAT["<b>PR_REHEAT</b> (d4 @ 3,500 kPa)<br/>(Pressure Reg — Reheat Loop)"]

    HX1["<b>HX1</b><br/>(Hot Stage)"]
    HX2["<b>HX2</b><br/>(Mid Stage)"]
    HX3["<b>HX3</b><br/>(Cold Stage)"]

    BPR_EXH["<b>BPR_EXH</b> (200 kPa)<br/>(Keeps chain > 1 atm)"]
    PA_EXH_OUT["<b>PA_EXH_OUT</b> (d2)<br/>(Cooled Exhaust <= 350 K)"]
    PUMP_EXH_OUT["<b><u>PUMP_EXH_OUT</u></b> (Batch sbn)<br/>(Turbo 100 L | Dynamic 4.0 mol/t)"]
    PA_BUS_HX["<b><u>PA_MIX_BUS_HX</u></b> (Batch lbn)<br/>(Duplicate Analyzer #2 on MIX_BUS)"]
    OUT_BUS(["To Subsystem 2:<br/>MIX_BUS (< 1,000 kPa) [Brown]"])

    PA_N2_OUT["<b>PA_N2_OUT</b> (d1)<br/>(Heated N2 Intake T/P)"]
    PUMP_N2_OUT["<b><u>PUMP_N2_OUT</u></b> (Batch sbn)<br/>(Turbo 100 L | Dynamic 4.4 mol/t)"]
    V_TO_HOT["<b><u>VALVE_N2_TO_HOT</u></b><br/>(Digital Valve)"]
    V_TO_RAW["<b><u>VALVE_N2_TO_RAW</u></b><br/>(Digital Valve)"]
    PA_N2_HOT["<b><u>PA_N2_HOT</u></b> (Batch lbn)<br/>(<= 10.0 mol cap)"]
    N2_HOT[("<b>N2_HOT Tank</b><br/>[Black/Red] Best-Effort Hot | 6,040 mol")]
    BPR_HOT["<b>BPR_N2_HOT</b> (45 MPa)"]
    RAD_RET["<b>RAD_N2_RET</b><br/>(1-2x Med Rad in Vacuum)"]
    PA_RET["<b><u>PA_RET</u></b><br/>(XFMR_2 Blue | <= 350 K)"]
    PUMP_RET["<b><u>PUMP_RET</u></b><br/>(Turbo 100 L | XFMR_2 Blue)"]
    OUT_RAW(["Return to N2_RAW [Black]<br/>(Isolated, Zero Gas Lost)"])
    OUT_HOT(["To Subsystem 5:<br/>Tank Hot N2 [Black/Red]"])

    %% Links 0-5: Hot Exhaust Series Chain (Hot -> Cold)
    IN_EXH -- "[Purple]" --> EXH_HOT
    EXH_HOT -- "[Purple]" --> PA_EXH_IN
    PA_EXH_IN -- "Hot In [Purple]" --> HX1
    HX1 -- "1 Pipe [Purple]" --> HX2
    HX2 -- "1 Pipe [Purple]" --> HX3
    HX3 -- "[Brown]" --> BPR_EXH

    %% Links 6-9: Cooled Exhaust Exit -> MIX_BUS
    BPR_EXH -- "[Brown]" --> PA_EXH_OUT
    PA_EXH_OUT -- "[Brown]" --> PUMP_EXH_OUT
    PUMP_EXH_OUT -- "Direct Feed [Brown]" --> PA_BUS_HX
    PA_BUS_HX -- "[Brown]" --> OUT_BUS

    %% Links 10-18: N2 Supply + Series Chain (Cold -> Hot)
    IN_N2 -- "[Black]" --> PA_RAW_HX
    PA_RAW_HX -- "[Black]" --> PR_FILL
    PR_FILL -- "[Black]" --> BUF_N2
    BUF_N2 -- "[Black]" --> PR_N2_RAW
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
    linkStyle 0,1,2,3,4 stroke:#9b59b6,stroke-width:3px
    linkStyle 5,6,7,8,9 stroke:#a0522d,stroke-width:3px
    linkStyle 10,11,12,13,14,29,30,31 stroke:#7f8c8d,stroke-width:3px
    linkStyle 15,16,17,18,19,20,21,22,23,24,25,26,27,28 stroke:#e74c3c,stroke-width:3px,stroke-dasharray:6 4
```

---

## Pinout & Labeller Setup (`XFMR_3` — Purple Domain)

| Pin / Label | Diagram Tag | Device Type | Role |
| :--- | :--- | :--- | :--- |
| **`d0`** | `PA_EXH_IN` | Pipe Analyzer | Reads incoming `EXH_HOT` temp & pressure (`> 10 kPa`; `40/30 MPa` force-drain latch). |
| **`d1`** | `PA_N2_OUT` | Pipe Analyzer | Reads `HX1` Cold Out `T`/`P` for dynamic `PUMP_N2_OUT` `L/tick` and diverter check. |
| **`d2`** | `PA_EXH_OUT` | Pipe Analyzer *(after `BPR_EXH`)* | Reads exact `PUMP_EXH_OUT` intake `T`/`P`; locks discharge to `≤ 350 K` (`77 °C`) and `> 5 kPa`. |
| **`d3`** | `PR_N2_RAW` | Pressure Regulator (`3,500 kPa`) | Opens (`On = 1`) for Fresh Cold Draw from `N2_HX_BUF`; closes (`On = 0`) in Reheat/Idle. |
| **`d4`** | `PR_REHEAT` | Pressure Regulator (`3,500 kPa`) | Opens (`On = 1`) for Reheat when `ΔT ≥ +200 K` (stays On until `≤ +100 K`); caps `HX3–1` at `3,500 kPa` against up to `45 MPa` `N2_HOT`. |
| **`d5`** | `PR_N2_RAW_FILL` | Pressure Regulator (`3,500 kPa`) | Tops up `N2_HX_BUF` from `N2_RAW` whenever `<u>PA_N2_RAW_HX</u> ≥ 2,000 kPa`. |
| **Label `<u>PA_N2_RAW_HX</u>`** | `PA_N2_RAW_HX` | Pipe Analyzer *(upstream of `PR_N2_RAW_FILL`)* | Read via `lbn` to require `≥ 2,000 kPa` `N2_RAW` reserve. |
| **Label `<u>PA_N2_HOT</u>`** | `PA_N2_HOT` | Pipe Analyzer *(on `N2_HOT` tank line)* | Read via `lbn` for `T`, `P`, and `TotalMoles` (`≤ 10.0 mol` cap). |
| **Label `<u>PA_MIX_BUS_HX</u>`** | `PA_MIX_BUS_HX` | Pipe Analyzer *(Duplicate #2)* | Read via `lbn` to ensure `MIX_BUS` stays `< 1,000 kPa`. |
| **Label `<u>PUMP_N2_OUT</u>`** | `PUMP_N2_OUT` | **Turbo Volume Pump** (`100 L`) | Controlled via `sbn` (`On` + dynamic `4.4 mol/tick` `Setting`). |
| **Label `<u>PUMP_EXH_OUT</u>`** | `PUMP_EXH_OUT` | **Turbo Volume Pump** (`100 L`) | Controlled via `sbn` (`On` + dynamic `4.0 mol/tick` `Setting`, `≤ 350 K`). |
| **Label `<u>VALVE_N2_TO_HOT</u>`** | `VALVE_N2_TO_HOT` | Digital Valve (`StructureDigitalValve`) | Opens when routing output to `N2_HOT` (`Reheat` or hot `Fresh` under `10.0 mol`). |
| **Label `<u>VALVE_N2_TO_RAW</u>`** | `VALVE_N2_TO_RAW` | Digital Valve (`StructureDigitalValve`) | Opens when routing cool or full-tank overflow through `RAD_N2_RET`. |
| **Label `<u>PA_RET</u>` *(Blue!)*** | `PA_RET` | Pipe Analyzer (**`XFMR_2` Blue**) | Read by `IC_STORAGE_TEMP` (`Storage_Bus_Heaters.ic10`) to isolate `N2_RAW` from `RAD_N2_RET`. |
| **Label `<u>PUMP_RET</u>` *(Blue!)*** | `PUMP_RET` | **Turbo Volume Pump** (`100 L`, **`XFMR_2` Blue**) | Drains `RAD_N2_RET` into `N2_RAW` when `<u>PA_RET</u> ≤ 350 K` and `> 5 kPa`. |

*(Optional failsafe: add a `55 MPa` `BPR` → exterior Passive Vent on `N2_HOT` / `EXH_HOT` as a burst-only last resort.)*
