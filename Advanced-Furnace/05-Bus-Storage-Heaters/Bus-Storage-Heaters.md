# 05 — Bus & Storage Anti-Liquefaction Heaters (`XFMR_2` — Blue)

* **Back to Master Architecture:** [Advanced-Furnace.md](../Advanced-Furnace.md)
* **Script File:** [Storage_Bus_Heaters.ic10](./Storage_Bus_Heaters.ic10) (`IC_STORAGE_TEMP` — zero screw pins)
* **Isolated Network:** Behind **`XFMR_2` (Blue)** — shares the Blue bus with [06-Cold-Chiller](../06-Cold-Chiller/Cold-Chiller.md) (`IC_COLD`), fully independent IC10 chip!
* **Touches Pipes In:** [03-Filtration-Spine](../03-Filtration-Spine/Filtration-Spine.md) (`MIX_BUS`), [04-Pure-Gas-Storage](../04-Pure-Gas-Storage/Pure-Gas-Storage.md) (`N2O`, `CO2`), and optionally [12-Heat-Exchanger](../12-Heat-Exchanger/HeatExhangerSubDiagram.md) (`RAD_N2_RET` return)

---

## Overview & Setpoints
Zero-screw-pin controller (`lbn`/`sbn` only, `bnan`-safe on empty pipes) preventing condensation/liquefaction across `MIX_BUS`, `N2O`, and `CO2`, plus isolating `N2_RAW` from the vacuum radiator return line:

1. **`MIX_BUS` Heater (`HEATER_BUS` + `PA_MIX_BUS`):** `On` when `> 5 kPa` and `< 293 K` (`20 °C`); `Off` at `295 K` (`22 °C`).
2. **`N2O` Storage Heater (`HTR_N2O` + `PA_HTR_N2O`):** `On` when `> 5 kPa` and `< 295 K` (`22 °C`); `Off` at `298 K` (`25 °C`).
3. **`CO2` Storage Heater (`HTR_CO2` + `PA_HTR_CO2`):** `On` when `> 5 kPa` and `< 295 K` (`22 °C`); `Off` at `298 K` (`25 °C`).
4. **`RAD_N2_RET` Cooled Return Gate (`PA_RET` + `PUMP_RET` — Optional until HX built):** Turbo `100 L` pump drains cooled return gas into `N2_RAW` **only** when `PA_RET` reads `≤ 350 K` and `> 5 kPa`.

---

## Wiring Diagram (`XFMR_2` — Blue, Heater Subset)

```mermaid
flowchart LR
    XFMR_2["<b>Transformer 2 (XFMR_2)</b><br/>Yellow In -> Blue Out"]
    BUS_2["<b>Block 2 Shared Bus [Blue]</b><br/>(Shared with 06-Cold-Chiller)"]
    IC_HTR["<b><u>IC_STORAGE_TEMP</u></b><br/>Storage_Bus_Heaters.ic10 (0 pins)"]

    PA_BUS["<b><u>PA_MIX_BUS</u></b> (lbn)"]
    HTR_BUS["<b><u>HEATER_BUS</u></b> (sbn 293-295 K)"]
    PA_N2O["<b><u>PA_HTR_N2O</u></b> (lbn)"]
    HTR_N2O["<b><u>HTR_N2O</u></b> (sbn 295-298 K)"]
    PA_CO2["<b><u>PA_HTR_CO2</u></b> (lbn)"]
    HTR_CO2["<b><u>HTR_CO2</u></b> (sbn 295-298 K)"]
    PA_RET["<b><u>PA_RET</u></b> (lbn <= 350 K | Opt HX)"]
    P_RET["<b><u>PUMP_RET</u></b> Turbo (sbn | Opt HX)"]

    XFMR_2 -- "Power + Data [Blue]" --> BUS_2
    BUS_2 -- "[Blue]" --> IC_HTR
    BUS_2 -- "[Blue]" --> PA_BUS
    BUS_2 -- "[Blue]" --> HTR_BUS
    BUS_2 -- "[Blue]" --> PA_N2O
    BUS_2 -- "[Blue]" --> HTR_N2O
    BUS_2 -- "[Blue]" --> PA_CO2
    BUS_2 -- "[Blue]" --> HTR_CO2
    BUS_2 -- "[Blue]" --> PA_RET
    BUS_2 -- "[Blue]" --> P_RET

    style XFMR_2 fill:#16222f,stroke:#3498db,stroke-width:3px,color:#fff
    style BUS_2 fill:#16222f,stroke:#3498db,stroke-width:3px,color:#fff
    linkStyle 0,1,2,3,4,5,6,7,8,9 stroke:#3498db,stroke-width:3px
```

## Labeller Setup & Permanently `On` (`XFMR_2` — Blue, Zero Screw Pins)

| Exact Labeller Name | Device Type | Role | Must Start `On`? |
| :--- | :--- | :--- | :---: |
| **`IC_STORAGE_TEMP`** | IC Housing | Runs `Storage_Bus_Heaters.ic10` (`0` screw pins) | **Yes** |
| **`PA_MIX_BUS`** | Pipe Analyzer (Dup #1) | `MIX_BUS` temp & pressure | **Yes** |
| **`HEATER_BUS`** | Pipe Heater | Warms `MIX_BUS` (`293–295 K`) | Auto |
| **`PA_HTR_N2O`** | Pipe Analyzer | `[Green]` `N2O` header temp & pressure | **Yes** |
| **`HTR_N2O`** | Pipe Heater | Warms `N2O` (`295–298 K`) | Auto |
| **`PA_HTR_CO2`** | Pipe Analyzer | `[Grey]` `CO2` header temp & pressure | **Yes** |
| **`HTR_CO2`** | Pipe Heater | Warms `CO2` (`295–298 K`) | Auto |
| **`PA_RET`** *(optional HX)* | Pipe Analyzer | After `RAD_N2_RET` (`≤ 350 K` & `> 5 kPa`) | **Yes** *(when built)* |
| **`PUMP_RET`** *(optional HX)* | Turbo Volume Pump (`100 L`) | Drains cooled return into `N2_RAW` | Auto |
