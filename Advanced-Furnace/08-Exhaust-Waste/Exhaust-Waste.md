# 08 — Exhaust Holding Tank & Safety System (`EXH_HOT`)

* **Back to Master Architecture:** [Advanced-Furnace.md](../Advanced-Furnace.md)
* **Upstream:** [07-Furnace-Chamber](../07-Furnace-Chamber/Furnace-Chamber.md) (`F_PUMP` hot exhaust `[Purple]`)
* **Downstream *(Optional / Later)*:** [12-Heat-Exchanger](../12-Heat-Exchanger/HeatExhangerSubDiagram.md) (`XFMR_3` Purple — **not required to run the Green furnace**)
* **Safety Power:** [01-Safety-Power](../01-Safety-Power/Safety-Power.md) (`BPR_EXH_HOT` powered by dedicated always-on Safety APC)

---

## Purpose (Standalone Now, Permanent Safety Layer Forever)
This subsystem isolates **all hot furnace exhaust holding and burst/liquefaction protection** away from both the **Green** furnace electronics and the **Purple** Heat Exchanger.

* **Build & run Green (`09-Injection-Manifold-Furnace`) immediately** with **zero HX built** — `F_PUMP` discharges safely into the Large `50,000 L` `EXH_HOT` tank.
* **Keep every safety feature permanently even AFTER building `12-Heat-Exchanger/`:** `BPR_EXH_HOT` (`45 MPa`) and `StructurePassiveLiquidDrain` remain mounted on `EXH_HOT` forever so a stalled HX, Waspaloy `55 MPa` purge, residual combustion, or low main battery can never burst the tank again.

---

## Piping & Safety Wiring Diagram

```mermaid
flowchart LR
    IN_EXH(["From 07-Furnace-Chamber:<br/>F_PUMP Hot Exhaust [Purple]"])
    EXH_HOT[("<b>EXH_HOT Tank</b><br/>Large 50,000 L Insulated<br/>(Blast-Isolated From Electronics)")]
    BPR_EXH["<b>BPR_EXH_HOT</b><br/>Back-Pressure Reg @ 45 MPa<br/>(Always-On Safety APC)"]
    VENT_EXH(["Exterior Passive Vent<br/>(Luna Vacuum)"])
    DRAIN_EXH(["<b>Passive Liquid Drain</b><br/>StructurePassiveLiquidDrain<br/>(0 W / No Wires — Lowest Point)"])
    OUT_HX(["Future Handoff -> 12-Heat-Exchanger:<br/>PA_EXH_IN [Purple]<br/>(Cap / Shut-Off Until HX Built)"])

    %% Power Note
    APC["<b>Safety APC [Bronze]</b><br/>(01-Safety-Power)"]

    IN_EXH -- "[Purple]" --> EXH_HOT
    EXH_HOT -- "[Purple]" --> BPR_EXH
    BPR_EXH -- "[Purple]" --> VENT_EXH
    EXH_HOT -. "Liquefaction Drain" .-> DRAIN_EXH
    EXH_HOT -- "[Purple] (Optional HX Feed)" --> OUT_HX
    APC -. "Always-On Power [Bronze]" .-> BPR_EXH

    style IN_EXH fill:#2b1b36,stroke:#9b59b6,stroke-width:3px,color:#fff
    style EXH_HOT fill:#2b1b36,stroke:#9b59b6,stroke-width:3px,color:#fff
    style BPR_EXH fill:#4a3219,stroke:#cd7f32,stroke-width:3px,color:#fff
    style APC fill:#4a3219,stroke:#cd7f32,stroke-width:2px,color:#fff
    style OUT_HX fill:#25221e,stroke:#9b59b6,stroke-width:2px,stroke-dasharray:5 5,color:#fff

    linkStyle 0,1,2,3,4 stroke:#9b59b6,stroke-width:3px
    linkStyle 5 stroke:#cd7f32,stroke-width:2px,stroke-dasharray:5 5
```

---

## Hardware & Safety Checklist

| Component | Kit / Prefab | Setting / Placement | Required Before Green Furnace? | Keep After HX Built? |
| :--- | :--- | :--- | :---: | :---: |
| **`EXH_HOT`** | `Kit (Tank Insulated)` (**Large `50,000 L`**) | **Blast-isolate** physically away from IC housings, cables, and control room | **Yes** | **Yes** |
| **`BPR_EXH_HOT`** | `Kit (Pressure Regulator)` (`StructureBackPressureRegulator`, `-1149857558`) | Back-Pressure Regulator set to **`45,000 kPa` (`45 MPa`)** → **Safety APC (`Bronze`)** | **Yes** | **Yes (permanent)** |
| **`VENT_EXH_HOT`** | `Kit (Passive Vent)` | Exterior outlet of `BPR_EXH_HOT` into Luna vacuum | **Yes** | **Yes (permanent)** |
| **`DRAIN_EXH_HOT`** | `Kit (Liquid Drain)` (`ItemLiquidDrain` → `StructurePassiveLiquidDrain`) | Lowest pipe segment directly off `EXH_HOT` (**zero power, no wires**) | **Yes** | **Yes (permanent)** |
| **Insulated Exhaust Run** | `Kit (Pipe Insulated)` (`[Purple]`) | From `F_PUMP` output in `07-Furnace-Chamber/` into `EXH_HOT` | **Yes** | **Yes** |
| **HX Handoff Stub** | `[Purple]` capped pipe / future `PA_EXH_IN` | Leave stubbed/capped until building `12-Heat-Exchanger/` | No | Connects to `PA_EXH_IN` |

## Wiring Summary
* **No IC10 chip or Labeller name required** for this standalone safety layer (`EXH_HOT` has no sensors until `PA_EXH_IN` is added for `12-Heat-Exchanger/`).
* Wire **`BPR_EXH_HOT`** directly to your dedicated **Safety APC (`Bronze`)** — see [01-Safety-Power](../01-Safety-Power/Safety-Power.md) — **do not** share data wires with `XFMR_4` (Green) or `XFMR_3` (Purple).
* **Running Green Without HX:** Monitor `EXH_HOT` occasionally via Tablet; once pressure hits `45 MPa`, `BPR_EXH_HOT` automatically bleeds safely outdoors so you can smelt alloys (`Steel` through `Waspaloy`) freely until `12-Heat-Exchanger/` comes online.
