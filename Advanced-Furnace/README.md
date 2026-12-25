# Stationeers — Automated Advanced Furnace & 7-Gas Conditioning System

A complete, modular **Advanced Furnace** smelting, thermal battery, automated ice-demand & base-waste feeding, and non-blocking **7-gas separation** architecture built for **Stationeers (Gases Update: Methane + Hydrogen)** on **Luna**.

## System Highlights
* **Actively Cooled `100–105 kPa` Nitrogen Furnace Chamber (Chute & Cable Protection):** Encloses the Advanced Furnace inside a 6-sided welded Steel Frame cavity pressurized to **`100–105 kPa` pure Nitrogen** (`PR_CHAMBER` @ `100 kPa`, `BPR_CHAMBER` @ `105 kPa`, `N2_CHAMBER` @ `2,000–5,000 kPa`, `GAS_SENSOR_CHAMBER`) with a continuous **`20–30 L` Turbo Volume Pump (`VP_CHAMBER`)** circulating warm chamber Nitrogen through **`1x Kit (Medium Radiator)` (`RAD_CHAMBER`)** in Luna's vacuum—providing active convective cooling (`20–40 °C`) so chutes and Heavy Cables never melt from radiant heat.
* **Uniform `1-Pipe (10 L)` Metering Stubs + Pre-Charge Verification (`<u>PA_STUB_*</u>`):** Mounts all 6 manifold Pressure Regulators (`PR_*`) directly at the Furnace Injection Manifold separated from their Digital Valves (`VALVE_*`) by **strictly `1-Pipe (10 L)`** each, with batch-named Pipe Analyzers (`<u>PA_STUB_O2</u>`, `<u>PA_STUB_CH4</u>`, `<u>PA_STUB_HOT</u>`, `<u>PA_STUB_COLD</u>`) verifying each `10 L` slug has recharged to **`≥ 2,000 kPa`** before opening its valve—eliminating ratio drift across long walkway runs.
* **100% Pipe-Analyzer Telemetry (Zero Passive Tank Reads):** Every pressure and temperature check across all 6 `.ic10` scripts reads a dedicated **Pipe Analyzer (`StructurePipeAnalysizer`)** on the pipe itself—including **`<u>PA_N2_HOT</u>`**, **`<u>PA_N2_COLD</u>`**, **`<u>PA_HTR_N2O</u>`**, **`<u>PA_HTR_CO2</u>`**, **`<u>PA_BASE_WASTE</u>`**, and **`PA_N2_RAW`**—because passive Insulated Tanks have no data connection in Stationeers.
* **High-Flow Turbo Pumps (`100 L`) & Deadhead-Free Exhaust Transfer:** Uses **11x `Kit (Turbo Volume Pump)`** for all `> 10 L` flow lines (`VP_N2`–`VP_POL` @ `100 L`, `F_PUMP` @ `100 L`, `VP_CHAMBER` @ `20–30 L`, `PUMP_EXH_OUT` @ `20–50 L`, and `PUMP_N2_COLD` @ `100 L`) and **2x regular `Kit (Volume Pump)`** (`PUMP_N2_OUT` @ `10 L` for Counterflow HX dwell time + `<u>PUMP_BASE_WASTE</u>` @ `10 L` for base `Pol` + `N2O` recovery).
* **Storage-Balanced Refrigerated Ice Feeding & Base Waste Recovery (`VEND_ICE` + `ICE_CRUSHER` + `PUMP_BASE_WASTE`):** Automatically dispenses **Nitrogen**, **Oxite**, or **Volatiles** ice stacks from a **Refrigerated Vending Machine** into the Ice Crusher based on whichever storage line (`PA_STORE_N2`, `PA_STORE_O2`, `PA_STORE_CH4`/`PA_STORE_H2`) has the lowest fill percentage—halting at `38 MPa`—while `<u>PUMP_BASE_WASTE</u>` safely bleeds `Pol` + `N2O` from your base atmospherics waste pipe into `MIX_BUS` whenever `PA_BASE_WASTE > 10 kPa`, `MIX_BUS < 800 kPa`, and `MIX_BUS ≥ 285 K`.
* **Non-Blocking Overfill & Anti-Liquefaction Protection:** Uses tank-side **Back-Pressure Regulators (`BPR_*` → Exterior Passive Vents)** (`40 MPa` for `N2`/`O2`/`H2`/`CH4`, `5.0 MPa` for `CO2`, `1.5 MPa` for `N2O`/`X`, `50 MPa` for `N2_HOT`, and `45 MPa` for `N2_COLD`), independent **Pipe Heaters + Analyzers** (`HEATER_BUS` + `PA_MIX_BUS`, `<u>HTR_N2O</u>` + `<u>PA_HTR_N2O</u>`, `<u>HTR_CO2</u>` + `<u>PA_HTR_CO2</u>`), **Condensation Valves**, and a **`1,000 kPa` `MIX_BUS` throttle**.
* **Dual-Tank Nitrogen Thermal Battery (`≥ 2,160 K` Hot / `18 °C` Guaranteed Cold):** Recovers furnace exhaust heat via a managed **Counterflow Heat Exchanger** (`PR_N2_RAW` @ `3,500 kPa` + `<u>PA_N2_HOT</u>`) into `N2_HOT` and chills `N2_COLD` via a **Closed-Loop Batch Air Conditioner** (`COOLER` + `PR_COOLER` @ `4,000 kPa` + `PA_COOL_LOOP` + `PUMP_N2_COLD` + `<u>PA_N2_COLD</u>`, waste loop filled to **`500–1,000 kPa` `N2`** + **`3x Kit (Medium Radiator)`**), recirculating each batch until `≤ 291 K` (`18 °C`) before pumping into `N2_COLD` (`38 MPa` cap).
* **Transformer-Isolated Data Networks (`XFMR_1`–`XFMR_5`):** Separates all five IC10 automation blocks behind dedicated **Small Transformers** using a strict **1-color-per-isolation-domain** wiring standard and duplicate Pipe Analyzers (`PA_MIX_BUS`, `PA_MIX_BUS_HX`, `PA_MIX_BUS_ICE`).

---

## Repository Documentation Index (15 Markdown Files + 6 `.ic10` Scripts)

### 1. Pre-Build Planning & Fabrication
* **[PreparingForAdvanceFurnace.md](./PreparingForAdvanceFurnace.md)** — Complete raw ore mining stacks, ingot smelting list, `3×` insulated pipe (`456`), plain radiator pipe (`15`), and heavy cable (`390`) distance breakdowns, and printer-by-printer crafting queues.
* **[BillOfMaterials.md](./BillOfMaterials.md)** — Consolidated checkable Master Fabrication Totals (`6x Kit (Console)` for `2x Small LED Display` + `2x Medium LED Display`, zero circuitboards), itemized in-game `Kit (...)` counts, and complete 15-file repository checklist.

### 2. Modular Piping & Subsystem Build Pages
* **[New-Advanced-Furnace.md](./New-Advanced-Furnace.md)** — Master Overview & Navigation Hub showing cross-subsystem pipe runs.
* **[Subsystem1-FurnaceChamber.md](./Subsystem1-FurnaceChamber.md)** — Build diagram & setup for the `100–105 kPa` Actively Cooled Luna Nitrogen Furnace Chamber (`AF`, `F_PUMP`, `N2_CHAMBER`, `PR_CHAMBER`, `BPR_CHAMBER`, `VP_CHAMBER`, `RAD_CHAMBER`, `GAS_SENSOR_CHAMBER`).
* **[Subsystem2-FiltrationSpine.md](./Subsystem2-FiltrationSpine.md)** — Build diagram & setup for the Refrigerated Ice Feed, Base Waste Recovery (`PA_BASE_WASTE` + `PUMP_BASE_WASTE`) & 7-Gas Filtration Spine (`VEND_ICE`, `ICE_CRUSHER`, `MIX_BUS`, `MIX_BUS_BUF`, `HEATER_BUS`, 3x `PA_MIX_BUS*`, `COND_BUS`, `BPR_BUS`, 7x Filtration Units, `WASTE_BUS`).
* **[Subsystem3-PureGasStorage.md](./Subsystem3-PureGasStorage.md)** — Build diagram & setup for Pure Gas Storage & Dedicated Heater Analyzers (`VP_*`, `BPR_*`, `PA_STORE_*`, `PA_HTR_N2O` + `HTR_N2O`, `PA_HTR_CO2` + `HTR_CO2`, 7x tanks, `PA_N2_RAW`).
* **[Subsystem4-ThermalConditioning.md](./Subsystem4-ThermalConditioning.md)** — Build diagram & setup for Nitrogen Thermal Conditioning (`PA_N2_RAW`, `PR_COOLER`, `COOLER`, `PA_COOL_LOOP`, `PUMP_N2_COLD`, `PA_N2_COLD`, `N2_COLD`, `BPR_N2_COLD`, `RAD_COOLER`, `N2_HOT`, `BPR_N2_HOT`).
* **[Subsystem5-InjectionManifold.md](./Subsystem5-InjectionManifold.md)** — Build diagram & setup for the `1-Pipe (10 L)` Uniform Metering Stubs, Manifold Safety & 4-Screen LED Telemetry Wall (`PR_*`, `PA_STUB_*`, `VALVE_*`, `AF_IN`, `PA_AF_IN`, `COND_VALVE`, `DIAL_RECIPE`, 2x Small LED + 2x Medium LED Displays).
* **[HeatExhangerSubDiagram.md](./HeatExhangerSubDiagram.md)** — Counterflow Heat Exchanger sub-assembly diagram (`PR_N2_RAW` @ `3,500 kPa`, `PA_N2_HOT`, `BPR_N2_HOT` @ `50 MPa`), reheat loop (`< 2,160 K`), `≤ 350 K` exhaust safety cutoff, and `HX_Controller.ic10`.

### 3. Wiring & IC10 Automation Scripts
* **[New-Advanced-Furnace-Wiring.md](./New-Advanced-Furnace-Wiring.md)** — Transformer-isolated wiring diagrams (`XFMR_1`–`XFMR_5`), domain-based wire color standard, and 22-item Labeller checklist.
* **[FiltrationSpineController.md](./FiltrationSpineController.md)** (`Filtration_7Unit.ic10`) — Internal IC10 controller for all 7 Filtration Units and their paired `VP_*` output Turbo Volume Pumps.
* **[Cooler_BusHeater.md](./Cooler_BusHeater.md)** (`Cooler_BusHeater.ic10`) — Closed-loop batch chiller (`COOLER`, `PR_COOLER` @ `d5`, `PA_COOL_LOOP`, `PUMP_N2_COLD`, `PA_N2_COLD` → `N2_COLD` @ `≤ 291 K`), `HEATER_BUS` (`293–295 K`), and independent `PA_HTR_N2O` / `PA_HTR_CO2` storage heaters (`295–298 K`).
* **[IceDemandController.md](./IceDemandController.md)** (`Ice_Demand_Controller.ic10`) — Controls `VEND_ICE`, `ICE_CRUSHER`, and base atmospherics waste transfer (`PA_BASE_WASTE` + `PUMP_BASE_WASTE` @ `10 L`).
* **[InputManifoldProtection.md](./InputManifoldProtection.md)** (`AF_Manifold_Guard.ic10`) — Auto-ignition safety lockout monitoring `AF_IN` to prevent premature `CH4`/`H2` + `O2`/`N2O` combustion above `300 K`.
* **[AF_Recipe_Controller.md](./AF_Recipe_Controller.md)** (`AF_Recipe_Controller.ic10`) — Furnace Control & Telemetry Panel diagram, Alloy Dial (`0`–`9`) lookup table, `10 L` stub pre-charge verification (`PA_STUB_*`), `2x Small LED` + `2x Medium LED` telemetry setup, and `AF_Recipe_Controller.ic10`.

---

## Pipe Color Legend (Gas Identification)
All insulated pipes (and plain exterior radiator pipes) are spray-painted to match the **Stationeers Pipe Color Coding Standard** so every gas line can be traced visually at a glance:

| Pipe Paint Color / Pattern | Assigned Gas / Line Type | System Locations |
| :--- | :--- | :--- |
| **Purple** | **High-Temperature Exhaust** | `AF` → `F_PUMP` → `EXH_HOT` → `HX` Hot Inlet (`Top 1`). |
| **Brown** | **Unfiltered Mixed Gas (`MIX_BUS`)** | `ICE_CRUSHER`, `PUMP_BASE_WASTE` (`< 800 kPa`), & cooled `HX` outlet (`≤ 350 K` via `PUMP_EXH_OUT`) → `MIX_BUS` → 7x Filtration Intakes. |
| **Black** | **Ambient Nitrogen (`N2`)** | `N2_CHAMBER` cooling/pressure loop (`100–105 kPa` + `1x Medium Radiator`), `N2_RAW` buffer → `PR_N2_RAW` (`3,500 kPa`) → `HX` & `PA_N2_RAW` → `PR_COOLER` (`4,000 kPa`), plus `COOLER` closed waste loop (`500–1,000 kPa` `N2` + `3x Medium Radiators`). |
| **Black / Red** *(Alternating)* | **Hot Nitrogen (`N2_HOT`)** | `HX` heated outlet (`Bottom 2` via `PUMP_N2_OUT` @ `10 L`) → `PA_N2_HOT` → `N2_HOT` (`≥ 2,160 K` + `BPR_N2_HOT` @ `50 MPa`) → `PR_HOT` → `10 L` Stub (`PA_STUB_HOT`) → `VALVE_N2_HOT`. |
| **Black / Blue** *(Alternating)* | **Cold Nitrogen (`N2_COLD`)** | `COOLER_LOOP` (`PA_COOL_LOOP` ≤ `291 K`) → `PUMP_N2_COLD` (`100 L` Turbo) → `PA_N2_COLD` → `N2_COLD` (`~18 °C` + `BPR_N2_COLD` @ `45 MPa`) → `PR_COLD` → `10 L` Stub (`PA_STUB_COLD`) → `VALVE_N2_COLD`. |
| **White** | **Oxygen (`O2`)** | `Filtration 2` → `VP_O2` (`100 L` Turbo) → `T_O2` → `PR_O2` → `10 L` Stub (`PA_STUB_O2`) → `VALVE_O2`. |
| **Red / Silver** *(Alternating)* | **Hydrogen (`H2`)** | `Filtration 3` → `VP_H2` (`100 L` Turbo) → `T_H2` → `PR_H2` → `10 L` Stub → `VALVE_H2`. |
| **Red** | **Methane (`CH4`)** | `Filtration 4` → `VP_CH4` (`100 L` Turbo) → `T_CH4` → `PR_CH4` → `10 L` Stub (`PA_STUB_CH4`) → `VALVE_CH4`. |
| **Green** | **Nitrous Oxide (`N2O`)** | `Filtration 5` → `VP_N2O` (`100 L` Turbo) → `PA_HTR_N2O` → `HTR_N2O` → `T_N2O` → `PR_N2O` → `10 L` Stub → `VALVE_N2O`. |
| **Grey** | **Carbon Dioxide (`CO2`)** | `Filtration 6` → `VP_CO2` (`100 L` Turbo) → `PA_HTR_CO2` → `HTR_CO2` → `T_CO2`. |
| **Yellow** | **Pollutants (`X`) & Waste Return** | `Filtration 7` → `VP_POL` (`100 L` Turbo) → `T_POL`, `WASTE_BUS` return loop, and base atmospherics waste feed (`PA_BASE_WASTE` → `PUMP_BASE_WASTE`). |
| **Orange** | **Fuel / Oxidizer Injection Mix** | Combined `AF_IN` manifold (`PA_AF_IN` + `COND_VALVE`) → `Advanced Furnace`. |

---

## Wire Color Legend (Electrical & Data Isolation Domains)
Unlike pipes, wire colors in this build **strictly denote transformer isolation boundaries and signal type** (see [New-Advanced-Furnace-Wiring.md](./New-Advanced-Furnace-Wiring.md)). Two different solid domain colors must **never** touch:

| Wire Paint Color | Circuit Type | Isolation Domain / Purpose |
| :--- | :--- | :--- |
| **Red** *(Solid)* | **Main Heavy Power Trunk** | Unisolated station power feeding the `Input` side of `XFMR_1`–`XFMR_5` and continuous chamber cooling turbo pump `VP_CHAMBER`. |
| **Orange** *(Solid)* | **Combined Power + Data** | **`XFMR_1` Domain:** Powers & connects all 7 Filtration Units and their 7 `VP_*` output Turbo Volume Pumps. |
| **Blue** *(Solid)* | **Combined Power + Data** | **`XFMR_2` Domain:** Powers & connects `IC_COOL`, `COOLER`, `PR_COOLER` (`d5`), `PUMP_N2_COLD` (Turbo), `HEATER_BUS`, `PA_HTR_N2O`, `HTR_N2O`, `PA_HTR_CO2`, `HTR_CO2`, `PA_COOL_LOOP`, `PA_N2_COLD`, and `PA_*` analyzers. |
| **Purple** *(Solid)* | **Combined Power + Data** | **`XFMR_3` Domain:** Powers & connects `IC_HX`, `PR_N2_RAW` (`d3`), `VALVE_REHEAT` (`d4`), `PUMP_N2_OUT` (Reg), `PUMP_EXH_OUT` (Turbo), `PA_N2_HOT`, and HX `PA_*` analyzers. |
| **Green** *(Solid)* | **Combined Power + Data** | **`XFMR_4` Domain:** Powers & connects `IC_REC`, `IC_GRD`, `F_PUMP` (Turbo), 6x manifold `VALVE_*`, `PA_AF_IN`, 4x `PA_STUB_*` analyzers, `DIAL_RECIPE`, and 2x Small LED + 2x Medium LED Displays. |
| **Yellow** *(Solid)* | **Combined Power + Data** | **`XFMR_5` Domain:** Powers & connects `IC_ICE`, `VEND_ICE` Refrigerated Vending Machine, `ICE_CRUSHER` (`Power` port), `PA_BASE_WASTE`, `PUMP_BASE_WASTE` (`10 L`), and storage demand `PA_*` analyzers. |
| **White** *(Dashed)* | **Data-Only Port** | Dedicated logic-only connections for 2-port machines (`Advanced Furnace` on `XFMR_4` and `ICE_CRUSHER` on `XFMR_5`) that have separate `Power` and `Data` ports. |

---

## Quick Labeller Reference (All 22 Case-Sensitive Components)
Every component **<u>underlined</u>** in the diagrams **must** be named with a **Labeller** using these exact strings before powering on the IC housings:

| Isolated Domain | Exact Labeller Name | Device Type | Script That Targets It |
| :--- | :--- | :--- | :--- |
| **Block 2 (`XFMR_2` — Blue)** | `PUMP_N2_COLD` | **Turbo Volume Pump** *(`100 L` max)* | `Cooler_BusHeater.ic10` (`sbn`) |
| **Block 2 (`XFMR_2` — Blue)** | `PA_N2_COLD` | Pipe Analyzer *(on `N2_COLD` tank line)* | `Cooler_BusHeater.ic10` (`lb`) |
| **Block 2 (`XFMR_2` — Blue)** | `PA_HTR_N2O` | Pipe Analyzer *(on `[Green]` `N2O` storage pipe)* | `Cooler_BusHeater.ic10` (`lb`) |
| **Block 2 (`XFMR_2` — Blue)** | `HTR_N2O` | Pipe Heater *(on `[Green]` `N2O` storage pipe)* | `Cooler_BusHeater.ic10` (`sbn`) |
| **Block 2 (`XFMR_2` — Blue)** | `PA_HTR_CO2` | Pipe Analyzer *(on `[Grey]` `CO2` storage pipe)* | `Cooler_BusHeater.ic10` (`lb`) |
| **Block 2 (`XFMR_2` — Blue)** | `HTR_CO2` | Pipe Heater *(on `[Grey]` `CO2` storage pipe)* | `Cooler_BusHeater.ic10` (`sbn`) |
| **Block 3 (`XFMR_3` — Purple)** | `PA_N2_HOT` | Pipe Analyzer *(on `N2_HOT` tank line)* | `HX_Controller.ic10` (`lb`) |
| **Block 3 (`XFMR_3` — Purple)** | `PUMP_N2_OUT` | Volume Pump *(Regular `10 L`)* | `HX_Controller.ic10` (`sbn`) |
| **Block 3 (`XFMR_3` — Purple)** | `PUMP_EXH_OUT` | **Turbo Volume Pump** *(`100 L` max)* | `HX_Controller.ic10` (`sbn`) |
| **Block 3 (`XFMR_3` — Purple)** | `PA_MIX_BUS_HX` | Pipe Analyzer *(Duplicate #2)* | `HX_Controller.ic10` (`lb`) |
| **Block 4 (`XFMR_4` — Green)** | `PA_STUB_O2` | Pipe Analyzer *(on `10 L` `O2` stub)* | `AF_Recipe_Controller.ic10` (`lb`) |
| **Block 4 (`XFMR_4` — Green)** | `PA_STUB_CH4` | Pipe Analyzer *(on `10 L` `CH4` stub)* | `AF_Recipe_Controller.ic10` (`lb`) |
| **Block 4 (`XFMR_4` — Green)** | `PA_STUB_HOT` | Pipe Analyzer *(on `10 L` `N2_HOT` stub)* | `AF_Recipe_Controller.ic10` (`lb`) |
| **Block 4 (`XFMR_4` — Green)** | `PA_STUB_COLD` | Pipe Analyzer *(on `10 L` `N2_COLD` stub)* | `AF_Recipe_Controller.ic10` (`lb`) |
| **Block 4 (`XFMR_4` — Green)** | `F_PUMP` | **Turbo Volume Pump** *(`100 L` max)* | `AF_Recipe_Controller.ic10` (`sbn`) |
| **Block 4 (`XFMR_4` — Green)** | `LED_RECIPE` | **Small LED Display** *(`1x Kit (Console)`)* | `AF_Recipe_Controller.ic10` (`sbn`) |
| **Block 4 (`XFMR_4` — Green)** | `LED_STATUS` | **Small LED Display** *(`1x Kit (Console)`)* | `AF_Recipe_Controller.ic10` (`sbn`) |
| **Block 4 (`XFMR_4` — Green)** | `LED_TEMP` | **Medium LED Display** *(`2x Kit (Console)`)* | `AF_Recipe_Controller.ic10` (`sbn`) |
| **Block 4 (`XFMR_4` — Green)** | `LED_PRESS` | **Medium LED Display** *(`2x Kit (Console)`)* | `AF_Recipe_Controller.ic10` (`sbn`) |
| **Block 5 (`XFMR_5` — Yellow)** | `ICE_CRUSHER` | Ice Crusher *(2-Port)* | `Ice_Demand_Controller.ic10` (`sbn`) |
| **Block 5 (`XFMR_5` — Yellow)** | `PA_BASE_WASTE` | Pipe Analyzer *(Base waste upstream)* | `Ice_Demand_Controller.ic10` (`lb`) |
| **Block 5 (`XFMR_5` — Yellow)** | `PUMP_BASE_WASTE` | Volume Pump *(Regular `10 L`)* | `Ice_Demand_Controller.ic10` (`sbn`) |

---

## Recommended Build & Commissioning Sequence
1. **Mine & Smelt:** Gather all raw ores and smelt the required **Iron, Copper, Silicon, Steel, Gold, Silver, and Electrum** ingots using [PreparingForAdvanceFurnace.md](./PreparingForAdvanceFurnace.md).
2. **Print Kits:** Fabricate all kits across the **Hydraulic Pipe Bender**, **Electronics Printer**, and **Autolathe** using [BillOfMaterials.md](./BillOfMaterials.md).
3. **Build Luna Steel Frame Chamber & Plumbing:** Construct the 6-sided welded Steel Frame cell with the Advanced Furnace mounted flush against the wall (using `Cable Coil (Heavy)` inside the cell), place all 5 piping subsystems from [Subsystem1-FurnaceChamber.md](./Subsystem1-FurnaceChamber.md)–[Subsystem5-InjectionManifold.md](./Subsystem5-InjectionManifold.md) and [HeatExhangerSubDiagram.md](./HeatExhangerSubDiagram.md), charge `COOLER`'s closed waste loop (`3x Medium Radiators`) to **`500–1,000 kPa` pure `N2`**, and set all `BPR_*`, `PR_*`, and pump dials before introducing gas.
4. **Wire Isolated Networks:** Install `XFMR_1`–`XFMR_5` and wire each control block per [New-Advanced-Furnace-Wiring.md](./New-Advanced-Furnace-Wiring.md), keeping each transformer's downstream data network isolated.
5. **Apply Labeller Names, Pressurize Chamber & Flash IC10 Chips:** Label all 22 batch-targeted devices, flash all 12 `Integrated Circuit (IC10)` chips, pre-charge `N2_CHAMBER` to `2,000–5,000 kPa` @ `20 °C` so `GAS_SENSOR_CHAMBER` stabilizes at `100–105 kPa` with `VP_CHAMBER` (`20–30 L`) running through `1x Medium Radiator` (`RAD_CHAMBER`), load Nitrogen/Oxite/Volatiles ice into `VEND_ICE`, and power on `VEND_ICE`.

---

## Startup & Commissioning Troubleshooting Checklist

### Pre-Flight Verification (Before Crushing Any Ice)
* **Regulator Dial Audit:**
  * Verify `PR_CHAMBER` is set to **`100 kPa`** and `BPR_CHAMBER` is set to **`105 kPa`** (`5 kPa` deadband).
  * Verify `PR_COOLER` (`d5` on `XFMR_2` **Blue**) is set to **`4,000 kPa`** and `PR_N2_RAW` (`d3` on `XFMR_3` **Purple**) is set to **`3,500 kPa`**.
  * Verify `BPR_N2`, `BPR_O2`, `BPR_H2`, and `BPR_CH4` are set to **`40,000 kPa` (`40 MPa`)**.
  * Verify `BPR_N2_HOT` is set to **`50,000 kPa` (`50 MPa`)** and `BPR_N2_COLD` is set to **`45,000 kPa` (`45 MPa`)**.
  * Verify `BPR_CO2` is set to **`5,000 kPa` (`5.0 MPa`)**.
  * Verify `BPR_N2O` and `BPR_POL` are set to **`1,500 kPa` (`1.5 MPa`)**.
  * Verify `BPR_BUS` is set to **`1,500 kPa` (`1.5 MPa`)** and all 6 manifold feed Pressure Regulators (`PR_O2`, `PR_CH4`, `PR_H2`, `PR_HOT`, `PR_COLD` @ **`2,500–5,000 kPa`**; `PR_N2O` @ **`1,200 kPa`**) are mounted at the manifold ahead of **strictly `1-Pipe (10 L)`** metering stubs.
* **Volume & Turbo Pump Flow Dials:**
  * Set `VP_CHAMBER` (Turbo) to **`20–30 L`** and leave powered continuously so `RAD_CHAMBER` (`1x Medium Radiator`) rejects radiant heat into Luna's vacuum.
  * Set all 7 filtration output pumps (`VP_N2`–`VP_POL`, Turbo) to **`100 L`**, `F_PUMP` (Turbo) to **`100 L`**, and `PUMP_N2_COLD` (Turbo) to **`100 L`**.
  * Set `PUMP_N2_OUT` (Regular) to **`10 L`** (maximizes Counterflow HX dwell time to hit `2,160 K`), `PUMP_BASE_WASTE` (Regular) to **`10 L`**, and `PUMP_EXH_OUT` (Turbo) to **`20–50 L`**.
* **Cooling Loops & Chamber Atmosphere Check:**
  * Verify `COOLER`'s closed waste loop (`3x Medium Radiators`) is charged to **`500–1,000 kPa` pure `N2`**.
  * Verify `GAS_SENSOR_CHAMBER` inside the furnace chamber reads **`100–105 kPa`** and **`20–40 °C`** (`100% N2`) before igniting the first furnace batch.
* **Logic Dial Mode:** Confirm `DIAL_RECIPE` is set to **`Mode = 9`** and turned to **`0` (Purge/Idle)** on initial power-up.

### Common Commissioning Symptoms & Fixes
* **Symptom: `LED_TEMP` or `LED_PRESS` stays blank (`0`) while `LED_RECIPE` and `LED_STATUS` work.**
  * Verify `LED_TEMP` and `LED_PRESS` were built as **Medium LED Displays** (`2x Kit (Console)` each -> `StructureConsoleLED8`), whereas `LED_RECIPE` and `LED_STATUS` were built as **Small LED Displays** (`1x Kit (Console)` each -> `StructureConsoleLED5`).
* **Symptom: `PUMP_BASE_WASTE` is not transferring `Pol` + `N2O` from your base atmospherics waste line into `MIX_BUS`.**
  * Verify both **`PA_BASE_WASTE`** (upstream Pipe Analyzer) and **`PUMP_BASE_WASTE`** (`10 L` Volume Pump) are labelled with exact case-sensitive names on the `XFMR_5` (**Yellow**) network.
  * Normal interlock behavior: `Ice_Demand_Controller.ic10` pauses `PUMP_BASE_WASTE` whenever `PA_BASE_WASTE ≤ 10 kPa` (empty upstream line), `PA_MIX_BUS_ICE ≥ 800 kPa` (reserving headroom for ice crushing), or `PA_MIX_BUS_ICE < 285 K` (preventing condensation).
* **Symptom: `AF_Recipe_Controller` displays Heating (`LED_STATUS` = `2`, `3`, or `4`), but `VALVE_CH4` / `VALVE_O2` / `VALVE_N2_HOT` / `VALVE_N2_COLD` never open.**
  * Check the 4 `10 L` stub Pipe Analyzers (`PA_STUB_CH4`, `PA_STUB_O2`, `PA_STUB_HOT`, `PA_STUB_COLD`)—`AF_Recipe_Controller.ic10` holds each valve closed until its `10 L` stub reaches **`≥ 2,000 kPa`**. Verify the upstream `PR_*` regulators are set to **`2,500–5,000 kPa`** and the stub analyzers are labelled with exact case-sensitive names on the `XFMR_4` (**Green**) network.
* **Symptom: `HTR_N2O` or `HTR_CO2` never turns on when its storage pipe is cold (`< 295 K`).**
  * Verify the dedicated Pipe Analyzers **`PA_HTR_N2O`** (on the `[Green]` `N2O` line) and **`PA_HTR_CO2`** (on the `[Grey]` `CO2` line) are labelled with exact case-sensitive names on the `XFMR_2` (**Blue**) network and that line pressure is **`> 5 kPa`**.
* **Symptom: `COOLER` is running, but `COOLER_LOOP` (`PA_COOL_LOOP`) is barely cooling down.**
  * Check `COOLER`'s **Waste** pipe loop with your Atmos Tablet—if the waste loop is at `0 kPa` (empty), `COOLER` cannot reject heat. Charge the waste loop to **`500–1,000 kPa` pure `N2`** and ensure all **3x Medium Radiators** (`RAD_COOLER`) are exposed to Luna's vacuum.
* **Symptom: `COOLER_LOOP` reached `≤ 291 K` (`18 °C`), but `PUMP_N2_COLD` won't transfer into `N2_COLD`.**
  * Verify `PUMP_N2_COLD` is a **`Kit (Turbo Volume Pump)`** (`StructureTurboVolumePump`) and labelled **`PUMP_N2_COLD`**, and that the Pipe Analyzer on the `N2_COLD` tank line is labelled **`PA_N2_COLD`** (`< 38,000 kPa`).
* **Symptom: Furnace chamber temperature climbs above `60 °C` (`333 K`) during high-temp smelting.**
  * Verify `VP_CHAMBER` (Turbo) is turned **On** (`20–30 L`) and `RAD_CHAMBER` (`1x Medium Radiator`) is exposed to Luna's `0 kPa` vacuum (not enclosed inside a frame). Increase `VP_CHAMBER` to `40–50 L` if running back-to-back `1,900 K` Astroloy batches.
* **Symptom: `VEND_ICE` is not dispensing ice into `ICE_CRUSHER`.**
  * Verify `VEND_ICE` is turned **On** (required both to keep ice refrigerated and to accept `RequestHash` commands).
  * Check `PA_MIX_BUS_ICE`—`Ice_Demand_Controller.ic10` holds dispensing whenever `MIX_BUS > 500 kPa` or `< 288 K`, or once all four storage lines (`PA_STORE_N2`, `PA_STORE_O2`, `PA_STORE_CH4`, `PA_STORE_H2`) reach `≥ 37,240 kPa` (`98%` of `38 MPa`).
* **Symptom: `N2_HOT` is not heating or `PUMP_N2_OUT` never turns on.**
  * Check that the Pipe Analyzer on the `N2_HOT` tank line is labelled **`PA_N2_HOT`** (case-sensitive) on the `XFMR_3` (**Purple**) network, and confirm `EXH_HOT` has at least `5 kPa` of hot exhaust (`PA_EXH_IN`) at least `25 K` hotter than `PA_N2_HOT`.
* **Symptom: Fuel/Oxidizer valves slam shut immediately during high-temp smelting.**
  * `AF_Manifold_Guard.ic10` detected both fuel (`CH4`/`H2`) and oxidizer (`O2`/`N2O`) inside `AF_IN` while manifold temperature was **`> 300 K`**. Purge `AF_IN` into the furnace (`SettingInput > 0`) or bleed residual hot gas before opening fuel and oxidizer valves simultaneously.
