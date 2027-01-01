# 01 — Safety Power (`Always-On` Safety APC / Battery)

* **Back to Master Architecture:** [Advanced-Furnace.md](../Advanced-Furnace.md)
* **Why Build This First:** In Stationeers, **Back-Pressure Regulators (`BPR_*`) stop relieving at `0 W`**, and pipe heaters stop preventing liquefaction at `0 W`. When the main base battery runs low, a tank filled by smelting or ice crushing can burst silently (this is what destroyed the original Small `EXH_HOT` tank and electronics).

---

## Architecture & Wiring Diagram

Feed a **dedicated, isolated small Battery / APC** from your **Main Heavy Power Trunk (`Yellow` — furnace battery bus)**, with **`Bronze`** wiring downstream exclusively for mandatory-on passive safety hardware — never attach furnaces, crushers, filtration units, or LED walls to this APC. *(Note: **`Red`** wire is reserved for base lighting across the base, and Advanced Furnace colors start at the transformer / Safety APC outputs.)*

```mermaid
flowchart TD
    MAIN["<b>Main Heavy Power Trunk [Yellow]</b><br/>(Furnace Battery System)"]
    APC["<b>Dedicated Safety APC + Battery</b><br/>(Yellow In -> Bronze Out | No Heavy Loads)"]

    BPR_EXH["<b>BPR_EXH_HOT</b> (45 MPa)<br/>Exhaust Tank Relief [08-Exhaust-Waste]"]
    BPR_THERM["<b>BPR_N2_HOT</b> (45 MPa) & <b>BPR_N2_COLD</b> (45 MPa)<br/>Thermal Battery Relief"]
    BPR_BUS["<b>BPR_BUS</b> (1.5 MPa)<br/>MIX_BUS Relief [03-Filtration-Spine]"]
    BPR_STORE["<b>7x Storage BPR_*</b><br/>N2/O2/H2/CH4 40 MPa | CO2 5 MPa | N2O/POL 1.5 MPa"]
    HTR_CRIT["<b>HTR_N2O</b> / <b>HTR_CO2</b><br/>(Keep on XFMR_2 Blue or UPS-backed Feed)"]
    CHAMBER["<b>VP_CHAMBER</b> (Turbo 20-30 L)<br/>+ <b>PR_CHAMBER</b> (100 kPa) / <b>BPR_CHAMBER</b> (105 kPa)"]

    MAIN -- "[Yellow]" --> APC
    APC -- "[Bronze] Always-On" --> BPR_EXH
    APC -- "[Bronze] Always-On" --> BPR_THERM
    APC -- "[Bronze] Always-On" --> BPR_BUS
    APC -- "[Bronze] Always-On" --> BPR_STORE
    APC -. "Priority Reserve" .-> HTR_CRIT
    APC -- "[Bronze] Always-On" --> CHAMBER

    style MAIN fill:#3d3518,stroke:#f1c40f,stroke-width:3px,color:#fff
    style APC fill:#4a3219,stroke:#cd7f32,stroke-width:3px,color:#fff
    linkStyle 0 stroke:#f1c40f,stroke-width:3px
    linkStyle 1,2,3,4,6 stroke:#cd7f32,stroke-width:3px
    linkStyle 5 stroke:#3498db,stroke-width:2px,stroke-dasharray:5 5
```

> [!IMPORTANT]
> **Data-Domain Rule:** Keep `BPR_N2_HOT` wired to **`XFMR_3` (Purple)** if you want `IC_HX_RESET` to enforce it `On` automatically, OR put it on the dedicated Safety APC if you prefer pure power backup — **never join two colored data buses together**. All manual/passive `BPR_*` regulators require **no Labeller name**.

---

## Always-On Safety Device Checklist

| Device | Subsystem | Setpoint / Setting | Purpose |
| :--- | :--- | :---: | :--- |
| **`BPR_EXH_HOT`** | [08-Exhaust-Waste](../08-Exhaust-Waste/Exhaust-Waste.md) | **`45,000 kPa` (`45 MPa`)** | Relief to exterior Passive Vent on `EXH_HOT` *(kept permanently even after HX is built)* |
| **`BPR_N2_HOT`** | [12-Heat-Exchanger](../12-Heat-Exchanger/HeatExhangerSubDiagram.md) | **`45,000 kPa` (`45 MPa`)** | Relief to `RAD_N2_RET` → `N2_RAW` |
| **`BPR_N2_COLD`** | [06-Cold-Chiller](../06-Cold-Chiller/Cold-Chiller.md) | **`45,000 kPa` (`45 MPa`)** | Relief to exterior Passive Vent |
| **`BPR_BUS`** | [03-Filtration-Spine](../03-Filtration-Spine/Filtration-Spine.md) | **`1,500 kPa` (`1.5 MPa`)** | `MIX_BUS` over-pressure relief |
| **`BPR_N2` / `O2` / `H2` / `CH4`** | [04-Pure-Gas-Storage](../04-Pure-Gas-Storage/Pure-Gas-Storage.md) | **`40,000 kPa` (`40 MPa`)** | Tank overfill relief to exterior Passive Vents |
| **`BPR_CO2`** | [04-Pure-Gas-Storage](../04-Pure-Gas-Storage/Pure-Gas-Storage.md) | **`5,000 kPa` (`5.0 MPa`)** | Prevents `CO2` tank liquefaction |
| **`BPR_N2O` / `BPR_POL`** | [04-Pure-Gas-Storage](../04-Pure-Gas-Storage/Pure-Gas-Storage.md) | **`1,500 kPa` (`1.5 MPa`)** | Prevents `N2O` / `Pol` liquefaction |
| **`VP_CHAMBER` / `PR_CHAMBER` / `BPR_CHAMBER`** | [07-Furnace-Chamber](../07-Furnace-Chamber/Furnace-Chamber.md) | **`20–30 L` / `100` / `105 kPa`** | Continuous convective cooling of welded furnace cell |
| **`HTR_N2O` / `HTR_CO2`** | [05-Bus-Storage-Heaters](../05-Bus-Storage-Heaters/Bus-Storage-Heaters.md) | **`295–298 K`** *(on `XFMR_2` Blue)* | Anti-liquefaction heating (give `XFMR_2` battery priority too) |
| **Passive Liquid Drains (3x)** | `MIX_BUS`, `AF_IN`, `EXH_HOT` | **`0 W` (unwired)** | `StructurePassiveLiquidDrain` — works even at total blackout |
