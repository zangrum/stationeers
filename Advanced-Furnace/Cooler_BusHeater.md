# Thermal Conditioning & Bus Anti-Liquefaction Controllers (`XFMR_2` — Blue)

* **Script 1 (Cold Tank Batch Chiller):** [Cold_Tank_Chiller.ic10](./Cold_Tank_Chiller.ic10) (`IC_COLD` — zero screw pins)
* **Script 2 (Bus & Storage Line Heaters):** [Storage_Bus_Heaters.ic10](./Storage_Bus_Heaters.ic10) (`IC_STORAGE_TEMP` — zero screw pins)
* **Isolated Network:** Behind `XFMR_2` (`Transformer 2` — **Blue** domain) — see [New-Advanced-Furnace-Wiring.md](./New-Advanced-Furnace-Wiring.md)
* **Build Diagrams:** [Subsystem 2: Main Gas Filtration Spine](./Subsystem2-FiltrationSpine.md), [Subsystem 3: Pure Gas Storage](./Subsystem3-PureGasStorage.md), and [Subsystem 4: Nitrogen Thermal Conditioning](./Subsystem4-ThermalConditioning.md)

## Overview & Purpose
This subsystem splits the `XFMR_2` (**Blue**) thermal conditioning network across two compact, zero-screw-pin IC10 controllers (`<u>IC_COLD</u>` and `<u>IC_STORAGE_TEMP</u>`) that address every device by exact **Labeller name (`lbn` / `sbn`)** using dedicated **Pipe Analyzers** on every controlled line (zero passive tank measurements and `bnan`-safe on unprimed `0 mol` pipes):

1. **Closed-Loop Batch Chiller with `10,000 kPa` (`10 MPa`) `N2_RAW` Reserve & `4×` Furnace Mole Cap (`Cold_Tank_Chiller.ic10` on `<u>IC_COLD</u>`):**
   * **`N2_RAW` Reserve Buffer (`≥ 10,000 kPa` / `10 MPa`):** Holds `<u>PR_COOLER</u>` closed (`On = 0`) until `<u>PA_N2_RAW</u>` reaches **`≥ 10,000 kPa` (`10 MPa`)** so batch chilling never drains your Large `N2_RAW` reserve store.
   * **`4×` Full-Furnace `N2_COLD` Mole Cap (`16.42 mol` on `<u>PA_N2_COLD</u>` = `9,920 mol` total):** Halts batch charging once `<u>PA_N2_COLD</u>` reaches **`16.42 mol`**—which equals **`9,920 mol`** (`~3,973 kPa` at `291 K`) across the `6,040 L` `N2_COLD` network (`6,000 L` Small Insulated Tank + `4 × 10 L` pipe segments), providing **4 full `60 MPa` furnace runs** of `18 °C` (`291 K`) Nitrogen without over-draining `N2_RAW`. *(Note: If upgrading `N2_COLD` from a Small Insulated Tank `6,000 L` to a Large Insulated Tank `50,000 L`, adjust `MAX_COLD_PIPE_MOL` to `1.98 mol`.)*
   * **3-Stage Batch Cycle (`Fill` → `Chill` → `Transfer`):** Switches **`<u>PR_COOLER</u>`** (set to `4,000 kPa`) `On` to admit a `3,500 kPa` batch of Nitrogen into `COOLER_LOOP`, then switches `<u>PR_COOLER</u>` `Off` (`On = 0`) while `<u>COOLER</u>` recirculates the trapped gas until `<u>PA_COOL_LOOP</u>` reaches **`≤ 291 K` (`18 °C`)**, and then transfers the chilled Nitrogen into `N2_COLD` via `<u>PUMP_N2_COLD</u>` (`100 L` Turbo) until `<u>PA_COOL_LOOP</u>` drains to `≤ 50 kPa` or `<u>PA_N2_COLD</u>` hits `16.42 mol`.
2. **`MIX_BUS` Anti-Liquefaction Heater (`<u>HEATER_BUS</u>` + `<u>PA_MIX_BUS</u>` in `Storage_Bus_Heaters.ic10` on `<u>IC_STORAGE_TEMP</u>`):**
   * Warms `MIX_BUS` whenever gas is present (`> 5 kPa`) and `<u>PA_MIX_BUS</u>` dips below **`293 K` (`20 °C`)**, shutting off at **`295 K` (`22 °C`)**.
3. **Dedicated `N2O` Storage Line Heater (`<u>HTR_N2O</u>` + `<u>PA_HTR_N2O</u>` in `Storage_Bus_Heaters.ic10` on `<u>IC_STORAGE_TEMP</u>`):**
   * Measures the `[Green]` `N2O` storage header directly via **`<u>PA_HTR_N2O</u>`** (`lbn`)—turning `<u>HTR_N2O</u>` `On` when `N2O` pressure is `> 5 kPa` and temperature dips below **`295 K` (`22 °C`)**, and shutting off at **`298 K` (`25 °C`)** to prevent `N2O` liquefaction up to `5.0 MPa`.
4. **Dedicated `CO2` Storage Line Heater (`<u>HTR_CO2</u>` + `<u>PA_HTR_CO2</u>` in `Storage_Bus_Heaters.ic10` on `<u>IC_STORAGE_TEMP</u>`):**
   * Measures the `[Grey]` `CO2` storage header directly via **`<u>PA_HTR_CO2</u>`** (`lbn`)—turning `<u>HTR_CO2</u>` `On` when `CO2` pressure is `> 5 kPa` and temperature dips below **`295 K` (`22 °C`)**, and shutting off at **`298 K` (`25 °C`)** to prevent `CO2` liquefaction up to `5.0 MPa`.
5. **`RAD_N2_RET` Cooled Return Pump (`<u>PA_RET</u>` + `<u>PUMP_RET</u>` in `Storage_Bus_Heaters.ic10` on `<u>IC_STORAGE_TEMP</u>`):**
   * Isolates `N2_RAW` from the `RAD_N2_RET` vacuum radiator return line (fed by `BPR_N2_HOT` and `VALVE_N2_TO_RAW`), turning **`<u>PUMP_RET</u>`** (`Turbo 100 L`) **On** only when `<u>PA_RET</u>` reads **`≤ 350 K` and `> 5 kPa`** so `N2_RAW` never super-cools or receives hot gas.

---

## Labeller Setup (`XFMR_2` — Blue Domain, Zero Screw Pins)
*Neither `<u>IC_COLD</u>` nor `<u>IC_STORAGE_TEMP</u>` uses `d0`–`d5` screw pins—every device below is addressed by exact case-sensitive Labeller name (`lbn` / `sbn`) on the **Blue** network:*

| Controller | Exact Labeller Name | Diagram Tag | Device Type | Role |
| :--- | :--- | :--- | :--- | :--- |
| **Housing 1** | **`<u>IC_COLD</u>`** | `IC_COLD` | IC Housing (`Kit (IC Housing)`) | Runs [Cold_Tank_Chiller.ic10](./Cold_Tank_Chiller.ic10) (`0` screw pins). |
| **`<u>IC_COLD</u>`** | **`<u>PA_COOL_LOOP</u>`** | `PA_COOL_LOOP` | Pipe Analyzer | Monitors closed `COOLER` recirculation loop temperature (`≤ 291 K`) and batch pressure (`3,500 kPa` / `≤ 50 kPa`). |
| **`<u>IC_COLD</u>`** | **`<u>COOLER</u>`** | `COOLER` | Medium Air Conditioner (`Kit (Atmospherics)`) | Recirculates and chills `COOLER_LOOP` until `≤ 291 K` (`18 °C`) (`500–1,000 kPa` `N2` waste loop + `3x Medium Radiators`). |
| **`<u>IC_COLD</u>`** | **`<u>PA_N2_RAW</u>`** | `PA_N2_RAW` | Pipe Analyzer | Enforces **`≥ 10,000 kPa` (`10 MPa`)** `N2_RAW` reserve buffer before opening `<u>PR_COOLER</u>` to fill `COOLER_LOOP`. |
| **`<u>IC_COLD</u>`** | **`<u>PR_COOLER</u>`** | `PR_COOLER` | Pressure Regulator (`4,000 kPa`) | Switches `On = 1` to charge `COOLER_LOOP` up to `3,500 kPa`, then `On = 0` to isolate the batch during chilling and transfer. |
| **`<u>IC_COLD</u>`** | **`<u>PA_N2_COLD</u>`** | `PA_N2_COLD` | Pipe Analyzer *(on `N2_COLD` header)* | Read via `lbn` (`TotalMoles`) so chilling stops once `N2_COLD` header reaches **`16.42 mol`** (`9,920 mol` across `6,040 L`). |
| **`<u>IC_COLD</u>`** | **`<u>PUMP_N2_COLD</u>`** | `PUMP_N2_COLD` | Turbo Volume Pump (`100 L`) | Transfers verified `≤ 291 K` (`18 °C`) Nitrogen from `COOLER_LOOP` into `N2_COLD` tank (controlled via `sbn`). |
| **Housing 2** | **`<u>IC_STORAGE_TEMP</u>`** | `IC_STORAGE_TEMP` | IC Housing (`Kit (IC Housing)`) | Runs [Storage_Bus_Heaters.ic10](./Storage_Bus_Heaters.ic10) (`0` screw pins). |
| **`<u>IC_STORAGE_TEMP</u>`** | **`<u>PA_MIX_BUS</u>`** | `PA_MIX_BUS` | Pipe Analyzer | Dedicated Analyzer #1 monitoring `MIX_BUS` temperature and pressure. |
| **`<u>IC_STORAGE_TEMP</u>`** | **`<u>HEATER_BUS</u>`** | `HEATER_BUS` | Pipe Heater | Warms `MIX_BUS` (`293–295 K`) when gas is present (`> 5 kPa`). |
| **`<u>IC_STORAGE_TEMP</u>`** | **`<u>PA_HTR_N2O</u>`** | `PA_HTR_N2O` | Pipe Analyzer *(on `[Green]` `N2O` pipe)* | Read via `lbn` to measure `N2O` storage line temperature (`295–298 K`) and pressure (`> 5 kPa`). |
| **`<u>IC_STORAGE_TEMP</u>`** | **`<u>HTR_N2O</u>`** | `HTR_N2O` | Pipe Heater *(Batch `sbn`)* | Warms `[Green]` `N2O` storage line independently when `< 295 K` (`22 °C`). |
| **`<u>IC_STORAGE_TEMP</u>`** | **`<u>PA_HTR_CO2</u>`** | `PA_HTR_CO2` | Pipe Analyzer *(on `[Grey]` `CO2` pipe)* | Read via `lbn` to measure `CO2` storage line temperature (`295–298 K`) and pressure (`> 5 kPa`). |
| **`<u>IC_STORAGE_TEMP</u>`** | **`<u>HTR_CO2</u>`** | `HTR_CO2` | Pipe Heater *(Batch `sbn`)* | Warms `[Grey]` `CO2` storage line independently when `< 295 K` (`22 °C`). |
| **`<u>IC_STORAGE_TEMP</u>`** | **`<u>PA_RET</u>`** | `PA_RET` | Pipe Analyzer *(after `RAD_N2_RET`)* | Read via `lbn` (`≤ 350 K` & `> 5 kPa`) so `N2_RAW` stays isolated from vacuum radiators. |
| **`<u>IC_STORAGE_TEMP</u>`** | **`<u>PUMP_RET</u>`** | `PUMP_RET` | **Turbo Volume Pump** (`100 L`, Batch `sbn`) | Drains cooled `RAD_N2_RET` return gas cleanly into `N2_RAW`. |
