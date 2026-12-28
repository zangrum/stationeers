# Build & Commissioning Status — Stationeers Advanced Furnace System

## Verified Working In-Game
* **Block 1 (`XFMR_1` — Orange) Completely Verified:** `Filtration_7Unit.ic10` across all 7 Filtration Units (`N2`, `O2`, `H2`, `CH4`, `N2O`, `CO2`, `Pol`) and their `VP_*` output Turbo Volume Pumps (`100 L`) verified working with both Medium (`ItemGasFilter*M`) and Heavy (`ItemGasFilter*L`) filters.
* **Block 5 (`XFMR_5` — Yellow) Completely Verified:** Split controllers `Bus_Crusher_Waste_Controller.ic10` (`IC_WASTE`) and `Ice_Demand_Controller.ic10` (`IC_ICE`) coordinated via `MEM_WASTE_ACTIVE` and `MEM_CRUSHER_BUSY` verified working—draining `PA_BASE_WASTE` (`ON ≥ 15 kPa`, `OFF ≤ 2 kPa`) first and vending `ItemNitrice`, `ItemOxite`, and `ItemVolatiles` one batch at a time into `ICE_CRUSHER`.
* **Block 2 (`XFMR_2` — Blue) Storage & Bus Heaters Verified:** `Storage_Bus_Heaters.ic10` (`IC_STORAGE_TEMP` — zero screw pins) verified working on `HEATER_BUS`, `HTR_N2O`, and `HTR_CO2`.
* **Block 4 (`XFMR_4` — Green) Twin `TotalMoles` & Chamber Room Displays Verified:** `Gas_Telemetry_Displays.ic10` (`IC_TELEM`) verified working—broadcasting `TotalMoles` (`Mode = 13` `mol`) to all 9 twin `LED_GAS_*` display pairs plus `LED_ROOM_PRESS` (`Mode = 14` `Pa`) and `LED_ROOM_TEMP` (`Mode = 4` `°C`).

---

## Remaining Features & Untested Chips (Next Items to Complete)

### 1. New Feature: Add Twin Pressure (`Pa` / `Mode = 14`) Displays Alongside the 9 Twin Molar Displays (`XFMR_4` — Green)
* **Goal:** Add a second pair of Medium LED Displays for each of the 9 gas storage headers (`LED_PRESS_N2`, `LED_PRESS_HOT`, `LED_PRESS_COLD`, `LED_PRESS_O2`, `LED_PRESS_H2`, `LED_PRESS_CH4`, `LED_PRESS_N2O`, `LED_PRESS_CO2`, `LED_PRESS_POL` — 1 set outside by the tank bank + 1 set inside the furnace control room = `18x Medium LED Display` / `36x Kit (Console)`), displaying **`Pressure` (`Mode = 14` `Pa`)** alongside the existing `TotalMoles` (`Mode = 13` `mol`) displays.
* **Implementation note:** Because `Gas_Telemetry_Displays.ic10` is already at `96` lines (near the `119`-line in-game editor cap), add a second telemetry IC housing on `XFMR_4` (**Green**) (e.g., `IC_TELEM_PRESS` running `Gas_Pressure_Displays.ic10`) reading the exact same 9 `PA_DISP_*` Pipe Analyzers (`lbn ... Pressure Average`) so no new Pipe Analyzers are needed.

### 2. In-Game IC10 Line-Length Cap (`≤ 119` Lines Total Including Blank Lines & Comments)
* **Issue:** The in-game IC10 editor truncates scripts past **119 total lines** (counting blank lines and `#` comments). Before testing `IC_UI` (`AF_UI_Controller.ic10`) and `IC_FURN` (`AF_Furnace_Controller.ic10`), both scripts must be trimmed or split to **`≤ 115` total lines**.

### 3. Untested Chip #1 — `IC_COLD` (`Cold_Tank_Chiller.ic10` on `XFMR_2` — Blue)
* **Current status:** Tested once, **NOT cooling any gas yet**—likely because `PA_N2_RAW` has not yet built up to the `MIN_RAW_KPA = 10,000 kPa` (`10 MPa`) reserve threshold (which holds `PR_COOLER` closed), OR `COOLER`'s closed waste loop (`3x Medium Radiators`) needs `500–1,000 kPa` pure `N2` charged into it.
* **Test checklist:**
  1. Check `PA_N2_RAW` pressure—if below `10,000 kPa` (`10 MPa`), either let `N2_RAW` fill past `10 MPa` or temporarily lower `MIN_RAW_KPA` in `Cold_Tank_Chiller.ic10` to test the `Fill -> Chill -> Transfer` cycle.
  2. Verify `COOLER`'s closed waste loop (`3x Medium Radiators` `RAD_COOLER`) is charged to **`500–1,000 kPa` pure `N2`** (if `0 kPa`, `COOLER` cannot reject heat).
  3. Verify `PR_COOLER` (`4,000 kPa`), `PA_COOL_LOOP`, `COOLER`, `PUMP_N2_COLD` (`100 L`), and `PA_N2_COLD` (`16.42 mol` cap = `9,920 mol` tank) all have exact uppercase Labeller names on `XFMR_2` (**Blue**) and `IC_COLD` is powered **On**.

### 4. Untested Chip #2 — `IC_HX` (`HX_Controller.ic10` on `XFMR_3` — Purple)
* **Current status:** Not yet tested in-game (`89` lines total — already fits `< 119` lines).
* **Test checklist:**
  1. Verify all `XFMR_3` (**Purple**) labels (`IC_HX`, `PA_N2_RAW_HX`, `PA_N2_HOT`, `PUMP_N2_OUT` @ `10 L`, `PUMP_EXH_OUT` @ `20–50 L`, `PA_MIX_BUS_HX`) and screw pins (`d0` = `PA_EXH_IN`, `d1` = `PA_N2_IN`, `d2` = `PA_EXH_OUT`, `d3` = `PR_N2_RAW` @ `3,500 kPa`, `d4` = `VALVE_REHEAT`).
  2. Verify `PR_N2_RAW` stays closed until `PA_N2_RAW_HX ≥ 10,000 kPa` (`10 MPa`), heats `N2` to `≥ 2,160 K`, and stops once `PA_N2_HOT` reaches `2.21 mol` (`1,336 mol` tank).
  3. Verify `PUMP_EXH_OUT` only discharges cooled exhaust into `MIX_BUS` when `PA_EXH_OUT ≤ 350 K` and `PA_MIX_BUS_HX < 1,000 kPa`.

### 5. Untested Chip #3 — `IC_UI` (`AF_UI_Controller.ic10` on `XFMR_4` — Green)
* **Current status:** Not yet tested in-game (**must trim to `≤ 115` total lines first**).
* **Test checklist:**
  1. Verify `DIAL_RECIPE` (`d0`, `Mode = 10` for `0`–`10`), `AF` (`d1`), `BTN_CONFIRM`, `MEM_TGT_TEMP`, `MEM_TGT_PRESS`, `MEM_SEL_RECIPE`, `LED_PREVIEW` (`Mode = 10`), and `LED_PREP` (`Mode = 10`) are wired and labelled on `XFMR_4` (**Green**).
  2. Turn `DIAL_RECIPE` (`0` = Purge through `10` = Stellite) and verify `LED_PREVIEW` updates live, then press `BTN_CONFIRM` and verify `LED_PREP` updates and writes target `K` / `kPa` to Logic Memory.

### 6. Untested Chip #4 — `IC_FURN` (`AF_Furnace_Controller.ic10` on `XFMR_4` — Green)
* **Current status:** Not yet tested in-game (**must trim to `≤ 115` total lines first**).
* **Test checklist:**
  1. Verify `AF` (`d0` — Green Power + White Data-Only port), `VALVE_CH4` (`d1`), `VALVE_O2` (`d2`), `VALVE_N2_HOT` (`d3`), `VALVE_N2_COLD` (`d4`), `F_PUMP` (`100 L`), `PA_STUB_O2`/`CH4`/`HOT`/`COLD`, `LED_TEMP` (`Mode = 4` `°C` or `K`), and `LED_PRESS` (`Mode = 2`/`14`) are wired and labelled on `XFMR_4` (**Green**).
  2. Confirm `LED_TEMP` and `LED_PRESS` display proper units and color (`Green`/`Yellow`/`Red`), and verify each `10 L` stub analyzer holds its valve closed until `≥ 2,000 kPa`.

### 7. Untested Chip #5 — `IC_GRD` (`AF_Manifold_Guard.ic10` on `XFMR_4` — Green)
* **Current status:** Not yet tested in-game.
* **Test checklist:**
  1. Verify `PA_AF_IN` (`d0`), `VALVE_O2` (`d1`), `VALVE_CH4` (`d2`), `VALVE_H2` (`d3`), `VALVE_N2O` (`d4`), and `AF` (`d5`) on `XFMR_4` (**Green**).
  2. Confirm `IC_GRD` slams fuel and oxidizer valves shut if both fuel (`CH4`/`H2`) and oxidizer (`O2`/`N2O`) coexist inside `AF_IN` above `300 K`.

---

## Key Stationeers Prefab & Mode Reference (Verified via `F1`)
* **Pipe Analyzer:** `StructurePipeAnalysizer` (`435685051`)
* **Refrigerated Vending Machine:** `StructureRefrigeratedVendingMachine` (`-1577831321`)
* **Ices:** `ItemNitrice` (`-1499471529`), `ItemOxite` (`-1805394113`), `ItemVolatiles` (`1253102035`)
* **Gas Filters:** Medium = `ItemGasFilter<Gas>M` (e.g. `ItemGasFilterNitrogenM`, `-632657357`); Heavy/Large = `ItemGasFilter<Gas>L` (e.g. `ItemGasFilterNitrogenL`)
* **Medium LED Displays:** `StructureConsoleLED1x2Side`, `StructureConsoleLED1x2`, `StructureConsoleLED1x2Back` (`Mode = 0` numeric, `Mode = 2` `kPa`, `Mode = 4` `°C`, `Mode = 10` string hash, `Mode = 13` `mol`, `Mode = 14` `Pa`)
