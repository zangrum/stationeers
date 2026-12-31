# Stationeers — Automated Advanced Furnace & 7-Gas Conditioning System

A complete, modular **Advanced Furnace** smelting, thermal battery, automated ice-demand & base-waste feeding, twin-wall `TotalMoles` gas telemetry, and non-blocking **7-gas separation** architecture built for **Stationeers (Gases Update: Methane + Hydrogen)** on **Luna**.

## System Highlights
* **Actively Cooled `100–105 kPa` Nitrogen Furnace Chamber (Chute & Cable Protection):** Encloses the Advanced Furnace inside a 6-sided welded Steel Frame cavity pressurized to **`100–105 kPa` pure Nitrogen** (`PR_CHAMBER` @ `100 kPa`, `BPR_CHAMBER` @ `105 kPa`, `N2_CHAMBER` @ `2,000–5,000 kPa`, `GAS_SENSOR_CHAMBER`) with a continuous **`20–30 L` Turbo Volume Pump (`VP_CHAMBER`)** circulating warm chamber Nitrogen through **`1x Kit (Medium Radiator)` (`RAD_CHAMBER`)** in Luna's vacuum—providing active convective cooling (`20–40 °C`) so chutes and Heavy Cables never melt from radiant heat.
* **Split UI/Controls, Closed-Loop Smelting, Status Colors & Twin-Wall Telemetry (`XFMR_4` Green):**
  * **`<u>IC_UI</u>` (`AF_UI_Controller.ic10`):** Reads **`DIAL_RECIPE`** (**`Mode = 11`**, `0` = **`EXPEL`**, `1` = **`PURGE`**, `2`–`11` = Alloys with **Astroloy** `10` and **Stellite** `11`; boots to `1` `PURGE`) to preview on **`<u>LED_PREVIEW</u>`** (`Medium LED Display`), and on **`<u>BTN_CONFIRM</u>`** (**Logic Button**, `StructureLogicButton` `491845673`) writes target temperature/pressure/recipe ID to **`<u>MEM_TGT_TEMP</u>`**, **`<u>MEM_TGT_PRESS</u>`**, and **`<u>MEM_SEL_RECIPE</u>`** while updating **`<u>LED_PREP</u>`**'s string hash only.
  * **`<u>IC_FURN</u>` (`AF_Furnace_Controller.ic10`):** Reads **`<u>MEM_TGT_TEMP</u>`**, **`<u>MEM_TGT_PRESS</u>`**, **`<u>MEM_SEL_RECIPE</u>`**, and **`SW_EJECT`** (`d5` Lever / `Kit (Logic Switch)`); forces `AF` `On = 1`, gates `PR_HOT` (`PA_DISP_HOT ≥ rTgtTemp` & `rTgtTemp > 0`) / `PR_COLD` (`0 < PA_DISP_COLD ≤ 300 K`), checks `PA_STUB_HOT` temp with `CH4`/`O2` fallback, supports `EXPEL` (`0`, gas + `Open = 1`), `PURGE` (`1`, gas only / `Open = 0`), `SW_EJECT` (`Open = 1` without purging gas), `cold_spark` (`< 573.15 K`, `≥ 50 kPa`), and regulates inside **`± 12.5 K`** / **`-125 kPa` to `+250 kPa`** (no LED writes).
  * **`<u>IC_AF_LED</u>` (`AF_Status_Displays.ic10`):** Owns all furnace status colors and gauge values—coloring **`<u>LED_PREP</u>`** (`Color` only: **Red** Expel, **White** Purge, **Green** ready within **`± 21.25 K`** & **`± 212.5 kPa`**, **Yellow** conditioning) and driving **`<u>LED_TEMP</u>`** / **`<u>LED_PRESS</u>`** (`Mode = 0` `K`/`kPa`: **Green** `≤ ± 12.5 K` / `± 125 kPa`, **Yellow** `12.5–21.25 K` / `125–212.5 kPa`, **Red** `> ± 21.25 K` / `> ± 212.5 kPa`).
  * **`<u>IC_AF_STATUS</u>` (`AF_Contents_Display.ic10`):** Monitors `AF` `RecipeHash`/`Reagents` and `CHUTE_DIV` (`d1` Chute Digital Flip Flop Splitter — diverts ore to output chute on `EXPEL` with `3 s` ore-detect hold), driving **`<u>LED_FURN_STATE</u>`** (`EXPEL`/`READY`/`MELT`/`EMPTY`), **`<u>LED_REAGENTS</u>`** (live count), and **`<u>LED_CHUTE</u>`** (`DIVERT`/`ORE`/`CLEAR`).
  * **`<u>IC_TELEM</u>` (`Gas_Telemetry_Displays.ic10` — Non-Furnace):** Reads **`TotalMoles`** (`Mode = 13` `mol` unit display) from 9 dedicated Green-network Pipe Analyzers (`<u>PA_DISP_*</u>`) and broadcasts simultaneously (`sbn`) to **9 pairs of identically labelled Medium LED Displays (`18x` total — 1 set outside by the tank bank, 1 set inside the furnace control room)** so stored gas inventory is accurate across both Small (`6,000 L`) and Large (`50,000 L`+) tanks, while also driving **`<u>LED_ROOM_PRESS</u>`** (`Mode = 14` `Pa`) and **`<u>LED_ROOM_TEMP</u>`** (`Mode = 4` `°C`) from `GAS_SENSOR_CHAMBER`.
* **Uniform `1-Pipe (10 L)` Metering Stubs + Pre-Charge Verification (`<u>PA_STUB_*</u>`):** Mounts all 6 manifold Pressure Regulators (`PR_*`) directly at the Furnace Injection Manifold separated from their Digital Valves (`VALVE_*`) by **strictly `1-Pipe (10 L)`** each, with batch-named Pipe Analyzers (`<u>PA_STUB_O2</u>`, `<u>PA_STUB_CH4</u>`, `<u>PA_STUB_HOT</u>`, `<u>PA_STUB_COLD</u>`) verifying each `10 L` slug has recharged to **`≥ 2,000 kPa`** before opening its valve.
* **100% Pipe-Analyzer Telemetry, `2,000 kPa` `N2_RAW` Reserve & Mole Caps:** Every pressure, temperature, and mole check across all 13 `.ic10` scripts reads a dedicated **Pipe Analyzer (`StructurePipeAnalysizer`)** on the pipe itself—holding fresh thermal draws until `N2_RAW` reaches **`≥ 2,000 kPa` (`2 MPa`)** (`<u>PA_N2_RAW</u>` on `XFMR_2` Blue and `<u>PA_N2_RAW_HX</u>` on `XFMR_3` Purple) and capping `N2_COLD` at **`9,920 mol`** and `N2_HOT` at **`6,040 mol`** (whole-network `TotalMoles`).
* **Two-Script Priority Base Waste Recovery & One-Batch-at-a-Time Ice Vending (`XFMR_5` Yellow):**
  * **`<u>IC_WASTE</u>` (`Bus_Crusher_Waste_Controller.ic10`):** Drains base atmospherics waste (`<u>PA_BASE_WASTE</u>` `ON ≥ 15 kPa`, `OFF ≤ 2 kPa`) via `<u>PUMP_BASE_WASTE</u>` (`10 L`), manages `<u>ICE_CRUSHER</u>` (`lbns ... 0 Occupied`), and publishes status flags to **`<u>MEM_WASTE_ACTIVE</u>`** and **`<u>MEM_CRUSHER_BUSY</u>`**.
  * **`<u>IC_ICE</u>` (`Ice_Demand_Controller.ic10`):** Waits until both **`<u>MEM_WASTE_ACTIVE</u> == 0`** and **`<u>MEM_CRUSHER_BUSY</u> == 0`**, then dispenses whichever ice stack (**`ItemNitrice`**, **`ItemOxite`**, or **`ItemVolatiles`**) corresponds to the lowest-pressure storage tank (`PA_STORE_N2`, `PA_STORE_O2`, `max(PA_STORE_CH4, PA_STORE_H2)`) with empty-stock fallback (`rSkipMask`), halting at `38 MPa`.
* **Dual-Tank Nitrogen Thermal Battery (Best-Effort Hot / `18 °C` Guaranteed Cold):** Recovers furnace exhaust heat via a **3-stage continuous-flow Counterflow Heat Exchanger** (`HX1 → HX2 → HX3`, `<u>PA_N2_RAW_HX</u>` ≥ `2,000 kPa` → `N2_HX_BUF` → 4x Turbo `100 L` pumps at `4.0`/`4.4 mol/tick`, zero active-loop regulators, no `REHEAT`, `VALVE_EXH_TO_BUS`/`LOOP` + `VALVE_N2_TO_HOT`/`RAW` diverters, `≤ min(6,040, 10% N2_RAW)` cap, zero-gas-loss `RAD_N2_RET` return to `N2_RAW`, plus `IC_HX_RESET` / `HX_Reset.ic10`) and chills `N2_COLD` via a **Zero-Screw-Pin Closed-Loop Batch Air Conditioner** (`<u>IC_COLD</u>`: `<u>PA_N2_RAW</u>` ≥ `2,000 kPa` + `<u>COOLER</u>` + `<u>PR_COOLER</u>` @ `4,000 kPa` + `<u>PA_COOL_LOOP</u>` + `<u>PUMP_N2_COLD</u>` + `<u>PA_N2_COLD</u>`).
* **Transformer-Isolated Data Networks (`XFMR_1`–`XFMR_5`):** Separates all ten IC10 housing controllers behind dedicated **Small Transformers** using a strict **1-color-per-isolation-domain** wiring standard and duplicate Pipe Analyzers (`<u>PA_MIX_BUS</u>`, `<u>PA_MIX_BUS_HX</u>`, `PA_MIX_BUS_ICE`, `<u>PA_N2_RAW</u>`, `<u>PA_N2_RAW_HX</u>`, `<u>PA_DISP_*</u>`).

---

## Repository Documentation Index (16 Markdown Files + 15 `.ic10` Scripts)

### 1. Pre-Build Planning & Fabrication
* **[PreparingForAdvanceFurnace.md](./PreparingForAdvanceFurnace.md)** — Complete raw ore mining stacks, ingot smelting list, `3×` insulated pipe (`456`), plain radiator pipe (`15`), and heavy cable (`450`) distance breakdowns, and printer-by-printer crafting queues.
* **[BillOfMaterials.md](./BillOfMaterials.md)** — Consolidated checkable Master Fabrication Totals (`32x Kit (Pipe Analyzer)`, `54x Kit (Console)` for `27x Medium LED Display`, `5x Kit (Logic Memory)`, `2x Kit (Logic I/O)`, `12x Kit (IC Housing)`, `19x IC10`), itemized `Kit (...)` counts, and complete file checklist.

### 2. Modular Piping & Subsystem Build Pages
* **[New-Advanced-Furnace.md](./New-Advanced-Furnace.md)** — Master Overview & Navigation Hub showing cross-subsystem pipe runs.
* **[Subsystem1-FurnaceChamber.md](./Subsystem1-FurnaceChamber.md)** — Build diagram & setup for the `100–105 kPa` Actively Cooled Luna Nitrogen Furnace Chamber (`AF`, `F_PUMP`, `N2_CHAMBER`, `PR_CHAMBER`, `BPR_CHAMBER`, `VP_CHAMBER`, `RAD_CHAMBER`, `GAS_SENSOR_CHAMBER`).
* **[Subsystem2-FiltrationSpine.md](./Subsystem2-FiltrationSpine.md)** — Build diagram & setup for the Refrigerated Ice Feed, Base Waste Recovery (`PA_BASE_WASTE` + `PUMP_BASE_WASTE`) & 7-Gas Filtration Spine (`VEND_ICE`, `ICE_CRUSHER`, `MIX_BUS`, `MIX_BUS_BUF`, `HEATER_BUS`, 3x `PA_MIX_BUS*`, `COND_BUS`, `BPR_BUS`, 7x Filtration Units, `WASTE_BUS`).
* **[Subsystem3-PureGasStorage.md](./Subsystem3-PureGasStorage.md)** — Build diagram & setup for Pure Gas Storage, Dedicated Heater Analyzers & Dual `N2_RAW` Reserve Analyzers (`VP_*`, `BPR_*`, `PA_STORE_*`, `PA_HTR_N2O` + `HTR_N2O`, `PA_HTR_CO2` + `HTR_CO2`, 7x tanks, `PA_N2_RAW`, `PA_N2_RAW_HX`).
* **[Subsystem4-ThermalConditioning.md](./Subsystem4-ThermalConditioning.md)** — Build diagram & setup for Nitrogen Thermal Conditioning (`IC_COLD`, `PA_N2_RAW`, `PA_N2_RAW_HX`, `PR_COOLER`, `COOLER`, `PA_COOL_LOOP`, `PUMP_N2_COLD`, `PA_N2_COLD` @ `9,920 mol`, `N2_COLD`, `BPR_N2_COLD`, `RAD_COOLER`, `PA_N2_HOT` @ `6,040 mol`, `N2_HOT`, `BPR_N2_HOT`).
* **[Subsystem5-InjectionManifold.md](./Subsystem5-InjectionManifold.md)** — Build diagram & setup for the `1-Pipe (10 L)` Uniform Metering Stubs, Manifold Safety, Logic Memory Interface, `CHUTE_DIV` diverter & 27-Screen Medium LED Telemetry Wall (`PR_*`, `PA_STUB_*`, `VALVE_*`, `AF_IN`, `PA_AF_IN`, `COND_VALVE`, `DIAL_RECIPE`, `BTN_CONFIRM`, `SW_EJECT`, `CHUTE_DIV`, 3x `MEM_*`, 9x `PA_DISP_*`, 27x Medium LED Displays).
* **[HeatExhangerSubDiagram.md](./HeatExhangerSubDiagram.md)** — 3-tier bucket-brigade Counterflow HX (`Batch → HX1–3 → Result`, `N2_HOT`/`N2_WARM`/`N2_BUFF`, `IC_HX_FLOW`, `IC_HX_LOAD`, `IC_HX_ROUTE`, `IC_HX_RESET`, `RAD_N2_RET`).
* **[F1-Prefab-Reference.md](../F1-Prefab-Reference.md)** — Central lookup table for all `F1`-verified prefab names, hashes, and LED display modes.

### 3. Wiring & IC10 Automation Scripts
* **[New-Advanced-Furnace-Wiring.md](./New-Advanced-Furnace-Wiring.md)** — Transformer-isolated wiring diagrams (`XFMR_1`–`XFMR_5`), domain-based wire color standard, and 64-item Labeller checklist.
* **[FiltrationSpineController.md](./FiltrationSpineController.md)** (`Filtration_7Unit.ic10`) — Internal IC10 controller (`On = 1`, `Mode = 1` Active / `0` Idle, Medium `...M` & Heavy `...L` filters) for all 7 Filtration Units and their paired `VP_*` output Turbo Volume Pumps.
* **[Cooler_BusHeater.md](./Cooler_BusHeater.md)** (`Cold_Tank_Chiller.ic10` & `Storage_Bus_Heaters.ic10`) — Zero-screw-pin Labeller setup and two-script split for `IC_COLD` (`9,920 mol` batch chiller + `≥ 2,000 kPa` `N2_RAW` reserve) and `IC_STORAGE_TEMP` (`HEATER_BUS` `293–295 K`, `HTR_N2O` & `HTR_CO2` `295–298 K`).
* **[IceDemandController.md](./IceDemandController.md)** (`Bus_Crusher_Waste_Controller.ic10` & `Ice_Demand_Controller.ic10`) — Two-script `XFMR_5` automation for base atmospherics waste recovery (`ON ≥ 15 kPa`, `OFF ≤ 2 kPa`), Ice Crusher safety (`lbns ... 0 Occupied`), and one-batch-at-a-time ice vending (`ItemNitrice`, `ItemOxite`, `ItemVolatiles`).
* **[InputManifoldProtection.md](./InputManifoldProtection.md)** (`AF_Manifold_Guard.ic10`) — Auto-ignition safety lockout monitoring `AF_IN` to prevent premature `CH4`/`H2` + `O2`/`N2O` combustion above `300 K`.
* **[AF_Recipe_Controller.md](./AF_Recipe_Controller.md)** (`AF_UI_Controller.ic10`, `AF_Furnace_Controller.ic10`, `AF_Status_Displays.ic10`, `AF_Contents_Display.ic10`, `AF_Manifold_Guard.ic10`) — Segregated `XFMR_4` (Green) furnace control (`IC_UI`, `IC_FURN`, `IC_AF_LED`, `IC_AF_STATUS`, `IC_GRD`) and `IC_UI` state diagram.
* **[Gas_Telemetry_Displays.md](./Gas_Telemetry_Displays.md)** (`Gas_Telemetry_Displays.ic10`) — Isolated `XFMR_6` (Pink) gas storage & furnace chamber telemetry (`IC_TELEM`, 9x `PA_DISP_*`, 18x `LED_GAS_*`, 18x `LED_PRESS_*`, `LED_ROOM_PRESS`/`TEMP`).
* **[ControlRoom.md](./ControlRoom.md)** — Standalone control room rebuild guide with all 27 LEDs, operator controls, signs for every LED, 4x dial choice signs (3 per sign), and 4x paired required ore signs.
* **[AlloyRecipes.md](./AlloyRecipes.md)** — `F1`-verified alloy smelting windows, controller target midpoints (`0`–`11`), ore ratios, and `± 25 K` / `± 250 kPa` color bands.

---

## Pipe Color Legend (Gas Identification)
All insulated pipes (and plain exterior radiator pipes) are spray-painted to match the **Stationeers Pipe Color Coding Standard** so every gas line can be traced visually at a glance:

| Pipe Paint Color / Pattern | Assigned Gas / Line Type | System Locations |
| :--- | :--- | :--- |
| **Purple** | **High-Temperature Exhaust** | `AF` → `F_PUMP` → `EXH_HOT` → `HX` Hot Inlet (`Top 1`). |
| **Brown** | **Unfiltered Mixed Gas (`MIX_BUS`)** | `ICE_CRUSHER`, `PUMP_BASE_WASTE` (`< 800 kPa`), & cooled `HX` outlet (`≤ 350 K` via `PUMP_EXH_OUT`) → `MIX_BUS` → 7x Filtration Intakes. |
| **Black** | **Ambient Nitrogen (`N2`)** | `N2_CHAMBER` cooling/pressure loop (`100–105 kPa` + `1x Medium Radiator`), `N2_RAW` buffer (`≥ 2,000 kPa` reserve) → `PA_N2_RAW_HX` → `PR_N2_RAW_FILL` (`3,500 kPa`) → `N2_HX_BUF` → `PA_N2_RAW_BUF` → `PUMP_N2_IN` (`HX3`) & `PA_N2_RAW` → `PR_COOLER` (`4,000 kPa`), plus `COOLER` closed waste loop (`500–1,000 kPa` `N2` + `3x Medium Radiators`). |
| **Black / Red** *(Alternating)* | **Hot Nitrogen (`N2_HOT`)** | `HX1` heated outlet (`PA_N2_OUT` → Turbo `PUMP_N2_OUT` @ `4.4 mol/t`) → `VALVE_N2_TO_HOT` → `PA_N2_HOT` (`≤ 6,040 mol`) → `N2_HOT` (`6,040 mol` best-effort + `BPR_N2_HOT` @ `45 MPa` → `RAD_N2_RET` → `N2_RAW`) → `PR_HOT` → `10 L` Stub (`PA_STUB_HOT`) → `VALVE_N2_HOT`. |
| **Black / Blue** *(Alternating)* | **Cold Nitrogen (`N2_COLD`)** | `COOLER_LOOP` (`PA_COOL_LOOP` ≤ `291 K`) → `PUMP_N2_COLD` (`100 L` Turbo) → `PA_N2_COLD` (`≤ 9,920 mol`) → `N2_COLD` (`9,920 mol` @ `~18 °C` + `BPR_N2_COLD` @ `45 MPa`) → `PR_COLD` → `10 L` Stub (`PA_STUB_COLD`) → `VALVE_N2_COLD`. |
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
| **Red** *(Solid)* | **Main Heavy Power Trunk** | Unisolated station power feeding the `Input` side of `XFMR_1`–`XFMR_6` and continuous chamber cooling turbo pump `VP_CHAMBER`. |
| **Orange** *(Solid)* | **Combined Power + Data** | **`XFMR_1` Domain:** Powers & connects all 7 Filtration Units and their 7 `VP_*` output Turbo Volume Pumps. |
| **Blue** *(Solid)* | **Combined Power + Data** | **`XFMR_2` Domain (Zero Screw Pins):** Powers & connects `IC_COLD`, `IC_STORAGE_TEMP`, `COOLER`, `PR_COOLER`, `PUMP_N2_COLD` (Turbo), `HEATER_BUS`, `PA_HTR_N2O`, `HTR_N2O`, `PA_HTR_CO2`, `HTR_CO2`, `PA_COOL_LOOP`, `PA_N2_COLD`, `PA_N2_RAW`, and `PA_MIX_BUS`. |
| **Purple** *(Solid)* | **Combined Power + Data** | **`XFMR_3` Domain:** Powers & connects `IC_HX`, `IC_HX_RESET` (`d0 = IC_HX`), all 7 analyzers (`PA_EXH_IN`/`OUT`, `PA_N2_RAW_HX`/`BUF`, `PA_N2_OUT`, `PA_N2_HOT`, `PA_MIX_BUS_HX`), 4x Turbo pumps (`PUMP_EXH_IN`/`OUT`, `PUMP_N2_IN`/`OUT`), 4x Digital Valves (`VALVE_EXH_TO_BUS`/`LOOP`, `VALVE_N2_TO_HOT`/`RAW`), `PR_N2_RAW_FILL` (`3,500 kPa`), and `BPR_N2_HOT` (`45 MPa`). |
| **Green** *(Solid)* | **Combined Power + Data** | **`XFMR_4` Domain:** Powers & connects `IC_UI`, `IC_FURN`, `IC_AF_LED`, `IC_AF_STATUS`, `IC_GRD`, `F_PUMP` (Turbo), `CHUTE_DIV`, 6x manifold `VALVE_*`, `PR_HOT`/`PR_COLD`, `PA_AF_IN`, 4x `PA_STUB_*`, Green copies of `PA_DISP_HOT`/`COLD`, `DIAL_RECIPE`, `BTN_CONFIRM`, `SW_EJECT` (`IC_FURN` `d5`), 3x `MEM_*`, and the 7 furnace Medium LED Displays. |
| **Yellow** *(Solid)* | **Combined Power + Data** | **`XFMR_5` Domain:** Powers & connects `IC_WASTE`, `IC_ICE`, `MEM_WASTE_ACTIVE`, `MEM_CRUSHER_BUSY`, `VEND_ICE`, `ICE_CRUSHER` (`Power` port), `PA_BASE_WASTE`, `PUMP_BASE_WASTE` (`10 L`), and storage demand `PA_*` analyzers. |
| **Pink** *(Solid)* | **Combined Power + Data** | **`XFMR_6` Domain:** Isolated non-furnace telemetry — `IC_TELEM`, `GAS_SENSOR_CHAMBER`, 9x `PA_DISP_*` (incl. duplicates of `HOT`/`COLD`), 18x `LED_GAS_*` (`Mode = 13` `mol`), 18x `LED_PRESS_*` (`Mode = 14` `Pa`), `LED_ROOM_PRESS`, and `LED_ROOM_TEMP`. |
| **White** *(Dashed)* | **Data-Only Port** | Dedicated logic-only connections for 2-port machines (`Advanced Furnace` on `XFMR_4` and `ICE_CRUSHER` on `XFMR_5`) that have separate `Power` and `Data` ports. |

---

## Quick Labeller Reference (All 64 Case-Sensitive Components & IC Housings)
Every component **<u>underlined</u>** in the diagrams **must** be named with a **Labeller** using these exact strings before powering on the IC housings:

| Isolated Domain | Exact Labeller Name | Device Type | Script / Purpose |
| :--- | :--- | :--- | :--- |
| **Block 2 (`XFMR_2` — Blue)** | `IC_COLD` | **IC Housing** *(Zero Screw Pins)* | Runs `Cold_Tank_Chiller.ic10` |
| **Block 2 (`XFMR_2` — Blue)** | `IC_STORAGE_TEMP` | **IC Housing** *(Zero Screw Pins)* | Runs `Storage_Bus_Heaters.ic10` |
| **Block 2 (`XFMR_2` — Blue)** | `PA_COOL_LOOP` | Pipe Analyzer *(on `COOLER` loop)* | `Cold_Tank_Chiller.ic10` (`lbn`) |
| **Block 2 (`XFMR_2` — Blue)** | `COOLER` | Medium Air Conditioner | `Cold_Tank_Chiller.ic10` (`sbn`) |
| **Block 2 (`XFMR_2` — Blue)** | `PA_N2_RAW` | Pipe Analyzer *(upstream of `PR_COOLER`)* | `Cold_Tank_Chiller.ic10` (`lbn` `≥ 2 MPa`) |
| **Block 2 (`XFMR_2` — Blue)** | `PR_COOLER` | Pressure Regulator *(`4,000 kPa`)* | `Cold_Tank_Chiller.ic10` (`sbn`) |
| **Block 2 (`XFMR_2` — Blue)** | `PA_N2_COLD` | Pipe Analyzer *(on `N2_COLD` tank line)* | `Cold_Tank_Chiller.ic10` (`lbn` `≤ 9,920 mol`) |
| **Block 2 (`XFMR_2` — Blue)** | `PUMP_N2_COLD` | **Turbo Volume Pump** *(`100 L` max)* | `Cold_Tank_Chiller.ic10` (`sbn`) |
| **Block 2 (`XFMR_2` — Blue)** | `PA_MIX_BUS` | Pipe Analyzer *(on `MIX_BUS`)* | `Storage_Bus_Heaters.ic10` (`lbn`) |
| **Block 2 (`XFMR_2` — Blue)** | `HEATER_BUS` | Pipe Heater *(on `MIX_BUS`)* | `Storage_Bus_Heaters.ic10` (`sbn` `293–295 K`) |
| **Block 2 (`XFMR_2` — Blue)** | `PA_HTR_N2O` | Pipe Analyzer *(on `[Green]` `N2O` pipe)* | `Storage_Bus_Heaters.ic10` (`lbn`) |
| **Block 2 (`XFMR_2` — Blue)** | `HTR_N2O` | Pipe Heater *(on `[Green]` `N2O` pipe)* | `Storage_Bus_Heaters.ic10` (`sbn` `295–298 K`) |
| **Block 2 (`XFMR_2` — Blue)** | `PA_HTR_CO2` | Pipe Analyzer *(on `[Grey]` `CO2` pipe)* | `Storage_Bus_Heaters.ic10` (`lbn`) |
| **Block 2 (`XFMR_2` — Blue)** | `HTR_CO2` | Pipe Heater *(on `[Grey]` `CO2` pipe)* | `Storage_Bus_Heaters.ic10` (`sbn` `295–298 K`) |
| **Block 3 (`XFMR_3` — Purple)** | `IC_HX` / `IC_HX_RESET` | **2x IC Housings** | `HX_Controller.ic10` (zero pins) & `HX_Reset.ic10` (`d0 = IC_HX`) |
| **Block 3 (`XFMR_3` — Purple)** | `PR_N2_RAW_FILL` / `BPR_N2_HOT` | Pressure Reg / BPR | `PR_N2_RAW_FILL` (`3,500 kPa`: `N2_HX_BUF` fill); `BPR_N2_HOT` (`45 MPa`: kept On) |
| **Block 3 (`XFMR_3` — Purple)** | `PA_N2_RAW_HX` / `PA_N2_RAW_BUF` | 2x Pipe Analyzers | `HX_Controller.ic10` (`≥ 2 MPa`, `10%` cap, `BUF` `T`/`P`) |
| **Block 3 (`XFMR_3` — Purple)** | `PA_N2_HOT` | Pipe Analyzer *(on `N2_HOT` tank line)* | `HX_Controller.ic10` (`≤ min(6,040, 10% N2_RAW)`) |
| **Block 3 (`XFMR_3` — Purple)** | `PUMP_EXH_IN` / `PUMP_EXH_OUT` | 2x **Turbo Volume Pump** *(`100 L` max)* | `HX_Controller.ic10` (`4.0 mol/t` dynamic); `OUT` drains on reset |
| **Block 3 (`XFMR_3` — Purple)** | `PUMP_N2_IN` / `PUMP_N2_OUT` | 2x **Turbo Volume Pump** *(`100 L` max)* | `HX_Controller.ic10` (`4.4 mol/t` dynamic); `Off` on reset |
| **Block 3 (`XFMR_3` — Purple)** | `VALVE_EXH_TO_BUS` / `VALVE_EXH_TO_LOOP` | 2x Digital Valve *(`-1280984102`)* | `HX_Controller.ic10` (`≤ 350 K` vs recirculate) & `HX_Reset.ic10` |
| **Block 3 (`XFMR_3` — Purple)** | `VALVE_N2_TO_HOT` / `VALVE_N2_TO_RAW` | 2x Digital Valve *(`-1280984102`)* | `HX_Controller.ic10` diverter |
| **Block 3 (`XFMR_3` — Purple)** | `PA_MIX_BUS_HX` | Pipe Analyzer *(Duplicate #2)* | `HX_Controller.ic10` (`lbn`) |
| **Block 4 (`XFMR_4` — Green)** | `IC_UI` / `IC_FURN` / `IC_AF_LED` / `IC_AF_STATUS` / `IC_GRD` | **5x IC Housings** | Run `AF_UI`, `AF_Furnace`, `AF_Status_Displays`, `AF_Contents_Display`, & `AF_Manifold_Guard` |
| **Block 4 (`XFMR_4` — Green)** | `CHUTE_DIV` | Chute Digital Flip Flop Splitter | `AF_Contents_Display.ic10` (`d1`, ore detect `3 s` hold & `EXPEL` divert) |
| **Block 4 (`XFMR_4` — Green)** | `LED_FURN_STATE` / `LED_REAGENTS` / `LED_CHUTE` | 3x **Medium LED Display** *(`Mode = 10` / `0` / `10`)* | `AF_Contents_Display.ic10` (`sbn`: `EXPEL`/`READY`/`MELT`/`EMPTY`, `Reagents`, `DIVERT`/`ORE`/`CLEAR`) |
| **Block 4 (`XFMR_4` — Green)** | `BTN_CONFIRM` | **Logic Button** (`StructureLogicButton`, `491845673`) | `AF_UI_Controller.ic10` (`lbn`) |
| **Block 4 (`XFMR_4` — Green)** | `SW_EJECT` | **Lever** (`Kit (Logic Switch)`) | `AF_Furnace_Controller.ic10` (`d5`, `Setting` → `Open = 1` without purging gas) |
| **Block 4 (`XFMR_4` — Green)** | `MEM_TGT_TEMP` / `MEM_TGT_PRESS` / `MEM_SEL_RECIPE` | 3x Logic Memory *(`Kit (Logic Memory)`)* | `AF_UI_Controller.ic10` / `AF_Furnace_Controller.ic10` / `AF_Status_Displays.ic10` |
| **Block 4 (`XFMR_4` — Green)** | `LED_PREVIEW` / `LED_PREP` | 2x **Medium LED Display** *(`Mode = 10`)* | `AF_UI_Controller.ic10` (`sbn` text) + `AF_Status_Displays.ic10` (`LED_PREP` `Color`) |
| **Block 4 (`XFMR_4` — Green)** | `PA_STUB_O2` / `CH4` / `HOT` / `COLD` | 4x Pipe Analyzers *(on `10 L` stubs)* | `AF_Furnace_Controller.ic10` (`lbn`) |
| **Block 4 (`XFMR_4` — Green)** | `F_PUMP` | **Turbo Volume Pump** *(`100 L` max)* | `AF_Furnace_Controller.ic10` (`sbn`) |
| **Block 4 (`XFMR_4` — Green)** | `LED_TEMP` / `LED_PRESS` | 2x **Medium LED Display** *(`Mode = 0` `K` / `kPa`)* | `AF_Status_Displays.ic10` (`sbn`) |
| **Block 4 (`XFMR_4` — Green)** | `PA_DISP_HOT` / `PA_DISP_COLD` *(2x)* | 2x Pipe Analyzers *(Green copies)* | `AF_Furnace_Controller.ic10` (`PR_HOT`/`PR_COLD` temp gating) |
| **Block 6 (`XFMR_6` — Pink)** | `IC_TELEM` | **IC Housing** | `Gas_Telemetry_Displays.ic10` (`d0 = GAS_SENSOR_CHAMBER`) |
| **Block 6 (`XFMR_6` — Pink)** | `PA_DISP_N2` .. `POL` *(9x)* | 9x Pipe Analyzers *(incl. duplicates of `HOT`/`COLD`)* | `Gas_Telemetry_Displays.ic10` (`lbn` `TotalMoles` & `Pressure`) |
| **Block 6 (`XFMR_6` — Pink)** | `LED_GAS_N2` .. `POL` *(18x)* | 18x **Medium LED Display** *(2x per gas, `Mode = 13`)* | `Gas_Telemetry_Displays.ic10` (`sbn`) |
| **Block 6 (`XFMR_6` — Pink)** | `LED_PRESS_N2` .. `POL` *(18x)* | 18x **Medium LED Display** *(2x per gas, `Mode = 14`)* | `Gas_Telemetry_Displays.ic10` (`sbn`) |
| **Block 6 (`XFMR_6` — Pink)** | `LED_ROOM_PRESS` / `LED_ROOM_TEMP` | 2x **Medium LED Display** *(`Mode = 14` Pa / `Mode = 4` °C)* | `Gas_Telemetry_Displays.ic10` (`sbn`) |
| **Block 5 (`XFMR_5` — Yellow)** | `IC_WASTE` / `IC_ICE` | **2x IC Housings** | Run `Bus_Crusher_Waste` & `Ice_Demand` |
| **Block 5 (`XFMR_5` — Yellow)** | `MEM_WASTE_ACTIVE` / `MEM_CRUSHER_BUSY` | 2x Logic Memory *(`Kit (Logic Memory)`)* | `Bus_Crusher_Waste` (`sbn`) / `Ice_Demand` (`lbn`) |
| **Block 5 (`XFMR_5` — Yellow)** | `VEND_ICE` | Refrigerated Vending Machine | `Ice_Demand_Controller.ic10` (`sbn` `RequestHash`) |
| **Block 5 (`XFMR_5` — Yellow)** | `ICE_CRUSHER` | Ice Crusher *(2-Port)* | `Bus_Crusher_Waste_Controller.ic10` (`sbn`, `lbns`) |
| **Block 5 (`XFMR_5` — Yellow)** | `PA_BASE_WASTE` | Pipe Analyzer *(Base waste upstream)* | `Bus_Crusher_Waste_Controller.ic10` (`lbn`) |
| **Block 5 (`XFMR_5` — Yellow)** | `PUMP_BASE_WASTE` | Volume Pump *(Regular `10 L`)* | `Bus_Crusher_Waste_Controller.ic10` (`sbn`) |

---

## Recommended Build & Commissioning Sequence
1. **Mine & Smelt:** Gather all raw ores and smelt the required **Iron, Copper, Silicon, Steel, Gold, Silver, and Electrum** ingots using [PreparingForAdvanceFurnace.md](./PreparingForAdvanceFurnace.md).
2. **Print Kits:** Fabricate all kits across the **Hydraulic Pipe Bender**, **Electronics Printer**, and **Autolathe** using [BillOfMaterials.md](./BillOfMaterials.md).
3. **Build Luna Steel Frame Chamber & Plumbing:** Construct the 6-sided welded Steel Frame cell with the Advanced Furnace mounted flush against the wall (using `Cable Coil (Heavy)` inside the cell), place all 5 piping subsystems from [Subsystem1-FurnaceChamber.md](./Subsystem1-FurnaceChamber.md)–[Subsystem5-InjectionManifold.md](./Subsystem5-InjectionManifold.md) and [HeatExhangerSubDiagram.md](./HeatExhangerSubDiagram.md), charge `COOLER`'s closed waste loop (`3x Medium Radiators`) to **`500–1,000 kPa` pure `N2`**, and set all `BPR_*`, `PR_*`, and pump dials before introducing gas.
4. **Wire Isolated Networks:** Install `XFMR_1`–`XFMR_5` and wire each control block per [New-Advanced-Furnace-Wiring.md](./New-Advanced-Furnace-Wiring.md), keeping each transformer's downstream data network isolated.
5. **Apply Labeller Names, Pressurize Chamber & Flash IC10 Chips:** Label all 64 batch-targeted devices and IC housings, flash all 19 `Integrated Circuit (IC10)` chips, pre-charge `N2_CHAMBER` to `2,000–5,000 kPa` @ `20 °C` so `GAS_SENSOR_CHAMBER` stabilizes at `100–105 kPa` with `VP_CHAMBER` (`20–30 L`) running through `1x Medium Radiator` (`RAD_CHAMBER`), load `ItemNitrice`, `ItemOxite`, and `ItemVolatiles` ice into `VEND_ICE`, and power on all IC housings.

---

## Startup & Commissioning Troubleshooting Checklist

### Pre-Flight Verification (Before Crushing Any Ice)
* **Regulator Dial Audit:**
  * Verify `PR_CHAMBER` is set to **`100 kPa`** and `BPR_CHAMBER` is set to **`105 kPa`** (`5 kPa` deadband).
  * Verify `PR_COOLER` (on `XFMR_2` **Blue**) is set to **`4,000 kPa`**, and **`PR_N2_RAW_FILL`** on `XFMR_3` (**Purple**) is set to **`3,500 kPa`** *(all active HX flow is driven by Turbo pumps `PUMP_EXH_IN`/`OUT` & `PUMP_N2_IN`/`OUT`)*.
  * Verify `BPR_N2`, `BPR_O2`, `BPR_H2`, and `BPR_CH4` are set to **`40,000 kPa` (`40 MPa`)**.
  * Verify `BPR_N2_HOT` is set to **`45,000 kPa` (`45 MPa`)** *(feeds `RAD_N2_RET` → `PA_RET` → `PUMP_RET` → `N2_RAW`)* and `BPR_N2_COLD` is set to **`45,000 kPa` (`45 MPa`)**.
  * Verify `BPR_CO2` is set to **`5,000 kPa` (`5.0 MPa`)**.
  * Verify `BPR_N2O` and `BPR_POL` are set to **`1,500 kPa` (`1.5 MPa`)**.
  * Verify `BPR_BUS` is set to **`1,500 kPa` (`1.5 MPa`)** and all 6 manifold feed Pressure Regulators (`PR_O2`, `PR_CH4`, `PR_H2`, `PR_HOT`, `PR_COLD` @ **`2,500–5,000 kPa`**; `PR_N2O` @ **`1,200 kPa`**) are mounted at the manifold ahead of **strictly `1-Pipe (10 L)`** metering stubs.
* **Volume & Turbo Pump Flow Dials:**
  * Set `VP_CHAMBER` (Turbo) to **`20–30 L`** and leave powered continuously so `RAD_CHAMBER` (`1x Medium Radiator`) rejects radiant heat into Luna's vacuum.
  * Set all 7 filtration output pumps (`VP_N2`–`VP_POL`, Turbo) to **`100 L`**, `F_PUMP` (Turbo) to **`100 L`**, and `PUMP_N2_COLD` (Turbo) to **`100 L`**.
  * Set `PUMP_N2_OUT` (**Turbo**) and `PUMP_EXH_OUT` (**Turbo**) — `HX_Controller.ic10` writes dynamic ideal-gas `L/tick` automatically (`4.4` / `4.0 mol/tick`); set `PUMP_BASE_WASTE` (Regular) to **`10 L`**.
* **Cooling Loops & Chamber Atmosphere Check:**
  * Verify `COOLER`'s closed waste loop (`3x Medium Radiators`) is charged to **`500–1,000 kPa` pure `N2`**.
  * Verify `GAS_SENSOR_CHAMBER` inside the furnace chamber reads **`100–105 kPa`** and **`20–40 °C`** (`100% N2`) before igniting the first furnace batch.
* **Must Start `On` (`XFMR_4` — Green):** Manually verify **all 5 furnace IC housings** (`IC_UI`, `IC_FURN`, `IC_AF_LED`, `IC_AF_STATUS`, `IC_GRD`), **the 4 manual manifold `PR_*` regulators** (`PR_O2`/`CH4`/`H2` @ `2,500–5,000 kPa`; `PR_N2O` @ `1,200 kPa`), **all 7 Green Pipe Analyzers** (`PA_STUB_*`, `PA_AF_IN`, Green copies of `PA_DISP_HOT`/`COLD`) are powered **On**. (`AF`, `PR_HOT`/`PR_COLD`, `VALVE_*`, `F_PUMP`, `CHUTE_DIV`, and all 7 Green furnace LEDs are switched on automatically by script.)
* **Must Start `On` (`XFMR_6` — Pink):** Verify **`IC_TELEM`**, **9x Pink `PA_DISP_*`**, and **`GAS_SENSOR_CHAMBER`** are powered **On** — see [Gas_Telemetry_Displays.md](./Gas_Telemetry_Displays.md).
* **Logic Dial Mode:** Confirm `DIAL_RECIPE` is set to **`Mode = 11`** (supports `0` = `EXPEL`, `1` = `PURGE`, `2`–`11` = Alloys through Stellite) and parked at **`1` (`PURGE`)** on initial power-up (do **not** park on `0` `EXPEL`). Verify `SW_EJECT` (`d5` on `IC_FURN`) starts **Off** so ingots remain in the furnace until ready to eject.

### Permanently `On` Devices (Manual Power Lookup Table)
None of the `.ic10` scripts turn these devices `On` — switch every item below **`On` manually** and leave it on permanently:

| Domain / Network | Category | Devices That Must Stay Permanently **`On`** | Setpoint / Notes |
| :--- | :--- | :--- | :--- |
| **Main Power (`Red` / Chamber)** | Transformers | **`XFMR_1`**, **`XFMR_2`**, **`XFMR_3`**, **`XFMR_4`**, **`XFMR_5`** | Feed all 5 isolated domains. |
| **Main Power (`Red` / Chamber)** | Chamber Pump & Regulators | **`VP_CHAMBER`** (`Turbo`), **`PR_CHAMBER`**, **`BPR_CHAMBER`** | `20–30 L`, `100 kPa`, `105 kPa`. |
| **Block 1 (`XFMR_1` — Orange)** | Filtration | *(All 7 Filtration Units + 7 `VP_*` pumps self-switch via `Filtration_7Unit.ic10`)* | Make sure each unit's internal IC10 housing is enabled. |
| **Block 2 (`XFMR_2` — Blue)** | IC Housings | **`IC_COLD`**, **`IC_STORAGE_TEMP`** | Zero screw pins. |
| **Block 2 (`XFMR_2` — Blue)** | Pipe Analyzers | **`PA_COOL_LOOP`**, **`PA_N2_RAW`**, **`PA_N2_COLD`**, **`PA_MIX_BUS`**, **`PA_HTR_N2O`**, **`PA_HTR_CO2`**, **`PA_RET`** | All 7 analyzers on Blue. |
| **Block 2 (`XFMR_2` — Blue)** | Relief Regulators | **`BPR_N2_COLD`**, **`BPR_BUS`**, storage **`BPR_N2`/`O2`/`H2`/`CH4`/`CO2`/`N2O`/`POL`** | `45 MPa`, `1.5 MPa`, `40 / 5 / 1.5 MPa` *(wire to nearest bus / Red)*. |
| **Block 3 (`XFMR_3` — Purple)** | IC Housings | **`IC_HX`**, **`IC_HX_RESET`** | `IC_HX` zero pins; `IC_HX_RESET` `d0 = IC_HX` (runs only when `IC_HX` is `Off`). |
| **Block 3 (`XFMR_3` — Purple)** | Pipe Analyzers | **`PA_EXH_IN`**, **`PA_EXH_OUT`**, **`PA_N2_RAW_HX`**, **`PA_N2_RAW_BUF`**, **`PA_N2_OUT`**, **`PA_N2_HOT`**, **`PA_MIX_BUS_HX`** | All 7 analyzers on Purple *(also enforced `On` by `IC_HX_RESET`)*. |
| **Block 3 (`XFMR_3` — Purple)** | Managed Safety Reg | **`BPR_N2_HOT`** | **`45 MPa`** *(enforced `On` by `IC_HX_RESET`; all active HX flow uses Turbo pumps & diverters)*. |
| **Block 4 (`XFMR_4` — Green)** | IC Housings | **`IC_UI`**, **`IC_FURN`**, **`IC_AF_LED`**, **`IC_AF_STATUS`**, **`IC_GRD`** | All 5 furnace housings on Green. |
| **Block 4 (`XFMR_4` — Green)** | Manual Manifold Regs | **`PR_O2`**, **`PR_CH4`**, **`PR_H2`**, **`PR_N2O`** | `2,500–5,000 kPa` (`O2`/`CH4`/`H2`); `1,200 kPa` (`N2O`). *(`PR_HOT`/`PR_COLD` are script-gated.)* |
| **Block 4 (`XFMR_4` — Green)** | Analyzers | **`PA_STUB_O2`/`CH4`/`HOT`/`COLD`**, **`PA_AF_IN`**, **`PA_DISP_HOT`/`COLD` (Green)** | 7 analyzers on Green. |
| **Block 6 (`XFMR_6` — Pink)** | Telemetry | **`IC_TELEM`**, **9x `PA_DISP_*` (Pink)**, **`GAS_SENSOR_CHAMBER`** | Isolated storage & room telemetry — see [Gas_Telemetry_Displays.md](./Gas_Telemetry_Displays.md). |
| **Block 5 (`XFMR_5` — Yellow)** | IC Housings | **`IC_WASTE`**, **`IC_ICE`** | Both housings on Yellow. |
| **Block 5 (`XFMR_5` — Yellow)** | Pipe Analyzers | **`PA_STORE_N2`/`O2`/`CH4`/`H2`**, **`PA_MIX_BUS_ICE`**, **`PA_BASE_WASTE`** | All 6 analyzers on Yellow. |

> **Auto-controlled by scripts (do NOT need manual `On`):** `AF` (`IC_FURN`), `PR_HOT`/`PR_COLD` (`IC_FURN`), `VALVE_CH4`/`O2`/`N2_HOT`/`N2_COLD` (`IC_FURN`/`IC_GRD`), `F_PUMP` (`IC_FURN`), `CHUTE_DIV` (`IC_AF_STATUS`), all `27` Medium LED Displays, `PR_COOLER`/`COOLER`/`PUMP_N2_COLD` (`IC_COLD`), `HEATER_BUS`/`HTR_N2O`/`HTR_CO2`/`PUMP_RET` (`IC_STORAGE_TEMP`), `PR_N2_RAW_FILL`/`PUMP_EXH_IN`/`PUMP_EXH_OUT`/`PUMP_N2_IN`/`PUMP_N2_OUT`/`VALVE_EXH_TO_BUS`/`VALVE_EXH_TO_LOOP`/`VALVE_N2_TO_HOT`/`VALVE_N2_TO_RAW` (`IC_HX`), `PUMP_BASE_WASTE`/`ICE_CRUSHER` (`IC_WASTE`), and `VEND_ICE` (`IC_ICE`).

### Common Commissioning Symptoms & Fixes
* **Symptom: `PR_COOLER` or `PR_N2_RAW_FILL` stays closed (`On = 0`) right after cold startup.**
  * Normal reserve-buffer behavior: Both `Cold_Tank_Chiller.ic10` (`PA_N2_RAW`) and `HX_Controller.ic10` (`PA_N2_RAW_HX`) hold fresh Nitrogen draws until `N2_RAW` builds at least **`2,000 kPa` (`2 MPa`)**, and cap at `PA_N2_COLD` `9,920 mol` or `PA_N2_HOT` `6,040 mol`.
* **Symptom: `LED_PREVIEW` or `LED_PREP` displays a large number instead of the alloy name (`STEEL`, `STELLITE`, etc.).**
  * `AF_UI_Controller.ic10` sets `Mode = 10` (string hash display) across all three Medium LED Display variants (`StructureConsoleLED1x2Side`, `StructureConsoleLED1x2`, `StructureConsoleLED1x2Back`)—make sure both `LED_PREVIEW` and `LED_PREP` are labelled before turning `IC_UI` on.
* **Symptom: Pressing `BTN_CONFIRM` does not update `LED_PREP` or start heating/pressurizing the furnace.**
  * Verify `BTN_CONFIRM`, `MEM_TGT_TEMP`, `MEM_TGT_PRESS`, and `MEM_SEL_RECIPE` are labelled with exact case-sensitive names on the `XFMR_4` (**Green**) network and both `IC_UI` and `IC_FURN` are turned **On**.
* **Symptom: `PUMP_BASE_WASTE` is not transferring `Pol` + `N2O` from your base atmospherics waste line into `MIX_BUS`.**
  * Verify **`PA_BASE_WASTE`**, **`PUMP_BASE_WASTE`**, **`MEM_WASTE_ACTIVE`**, and **`MEM_CRUSHER_BUSY`** are labelled with exact case-sensitive names on the `XFMR_5` (**Yellow**) network and both `IC_WASTE` (`Bus_Crusher_Waste_Controller.ic10`) and `IC_ICE` (`Ice_Demand_Controller.ic10`) are turned **On**.
  * Normal hysteresis behavior: `Bus_Crusher_Waste_Controller.ic10` turns `PUMP_BASE_WASTE` **On** when `PA_BASE_WASTE ≥ 15 kPa` and drains down to **`≤ 2 kPa`**, pausing whenever `PA_MIX_BUS_ICE ≥ 800 kPa` or `< 285 K` (when `> 10 kPa`).
* **Symptom: `IC_FURN` wants to heat/cool, but `VALVE_CH4` / `VALVE_O2` / `VALVE_N2_HOT` / `VALVE_N2_COLD` never open.**
  * Check the 4 `10 L` stub Pipe Analyzers (`PA_STUB_CH4`, `PA_STUB_O2`, `PA_STUB_HOT`, `PA_STUB_COLD`)—`AF_Furnace_Controller.ic10` holds each valve closed until its `10 L` stub reaches **`≥ 2,000 kPa`**. Verify the upstream `PR_*` regulators are set to **`2,500–5,000 kPa`** and the stub analyzers are labelled on the `XFMR_4` (**Green**) network.
* **Symptom: `HTR_N2O` or `HTR_CO2` never turns on when its storage pipe is cold (`< 295 K`).**
  * Verify `IC_STORAGE_TEMP`, **`PA_HTR_N2O`**, **`HTR_N2O`**, **`PA_HTR_CO2`**, and **`HTR_CO2`** are labelled with exact case-sensitive names on the `XFMR_2` (**Blue**) network, `IC_STORAGE_TEMP` is turned **On**, and line pressure is **`> 5 kPa`**.
* **Symptom: `COOLER` is running, but `COOLER_LOOP` (`PA_COOL_LOOP`) is barely cooling down.**
  * Check `COOLER`'s **Waste** pipe loop with your Atmos Tablet—if the waste loop is at `0 kPa` (empty), `COOLER` cannot reject heat. Charge the waste loop to **`500–1,000 kPa` pure `N2`** and ensure all **3x Medium Radiators** (`RAD_COOLER`) are exposed to Luna's vacuum.
* **Symptom: `VEND_ICE` is not dispensing ice into `ICE_CRUSHER`.**
  * Verify `VEND_ICE` is on `XFMR_5` (**Yellow**), stocked with `ItemNitrice`, `ItemOxite`, or `ItemVolatiles`, and check `MEM_WASTE_ACTIVE` (`0`) and `MEM_CRUSHER_BUSY` (`0`).
* **Symptom: Fuel/Oxidizer valves slam shut immediately during high-temp smelting.**
  * `AF_Manifold_Guard.ic10` detected both fuel (`CH4`/`H2`) and oxidizer (`O2`/`N2O`) inside `AF_IN` while manifold temperature was **`> 300 K`**. Purge `AF_IN` into the furnace (`SettingInput > 0`) or bleed residual hot gas before opening fuel and oxidizer valves simultaneously.
