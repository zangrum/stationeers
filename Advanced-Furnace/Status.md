# Build & Commissioning Status — Stationeers Advanced Furnace System

## Verified Working In-Game
* **Block 1 (`XFMR_1` — Orange) Completely Verified:** `Filtration_7Unit.ic10` across all 7 Filtration Units (`N2`, `O2`, `H2`, `CH4`, `N2O`, `CO2`, `Pol`) and their `VP_*` output Turbo Volume Pumps (`100 L`) verified working with both Medium (`ItemGasFilter*M`) and Heavy (`ItemGasFilter*L`) filters.
* **Block 5 (`XFMR_5` — Yellow) Completely Verified:** Split controllers `Bus_Crusher_Waste_Controller.ic10` (`IC_WASTE`) and `Ice_Demand_Controller.ic10` (`IC_ICE`) coordinated via `MEM_WASTE_ACTIVE` and `MEM_CRUSHER_BUSY` verified working—draining `PA_BASE_WASTE` (`ON ≥ 15 kPa`, `OFF ≤ 2 kPa`) first and vending `ItemNitrice`, `ItemOxite`, and `ItemVolatiles` one batch at a time into `ICE_CRUSHER`.
* **Block 2 (`XFMR_2` — Blue) Storage & Bus Heaters Verified:** `Storage_Bus_Heaters.ic10` (`IC_STORAGE_TEMP` — zero screw pins) verified working on `HEATER_BUS`, `HTR_N2O`, and `HTR_CO2`.
* **Block 4 (`XFMR_4` — Green) Twin `TotalMoles` & Chamber Room Displays Verified:** `Gas_Telemetry_Displays.ic10` (`IC_TELEM`) verified working—broadcasting `TotalMoles` (`Mode = 13` `mol`) to all 9 twin `LED_GAS_*` display pairs plus `LED_ROOM_PRESS` (`Mode = 14` `Pa`) and `LED_ROOM_TEMP` (`Mode = 4` `°C`).
* **Block 4 (`XFMR_4` — Green) Manifold Safety Guard Configured:** `AF_Manifold_Guard.ic10` (`IC_GRD`) pins (`d0`–`d5`) set and labels verified (`PA_AF_IN`, `VALVE_O2`, `VALVE_CH4`, `VALVE_H2`, `VALVE_N2O`, `AF`). Passive safety interlock—not deliberately triggered in-game (hopefully never fires!).

---

## Remaining Features & Untested Chips (Next Items to Complete)

### 1. New Feature: Add Twin Pressure (`Pa` / `Mode = 14`) Displays Alongside the 9 Twin Molar Displays (`XFMR_4` — Green)
* **Goal:** Add a second pair of Medium LED Displays for each of the 9 gas storage headers (`LED_PRESS_N2`, `LED_PRESS_HOT`, `LED_PRESS_COLD`, `LED_PRESS_O2`, `LED_PRESS_H2`, `LED_PRESS_CH4`, `LED_PRESS_N2O`, `LED_PRESS_CO2`, `LED_PRESS_POL` — 1 set outside by the tank bank + 1 set inside the furnace control room = `18x Medium LED Display` / `36x Kit (Console)`), displaying **`Pressure` (`Mode = 14` `Pa`)** alongside the existing `TotalMoles` (`Mode = 13` `mol`) displays.
* **Implementation note:** Because `Gas_Telemetry_Displays.ic10` is already at `86` lines (near the `119`-line in-game editor cap), add a second telemetry IC housing on `XFMR_4` (**Green**) (e.g., `IC_TELEM_PRESS` running `Gas_Pressure_Displays.ic10`) reading the exact same 9 `PA_DISP_*` Pipe Analyzers (`lbn ... Pressure Average`) so no new Pipe Analyzers are needed.

### 2. In-Game IC10 Line-Length Cap (`≤ 119` Lines Total Including Blank Lines & Comments)
* **Resolved for all furnace scripts:** All 11 `.ic10` files now fit cleanly under **`≤ 115` total lines** after adding `0` = `EXPEL` / `1` = `PURGE` / `2`–`11` = Alloys: `AF_UI_Controller.ic10` (`IC_UI`, **`92`** lines), `AF_Furnace_Controller.ic10` (`IC_FURN`, **`115`** lines), and `AF_Status_Displays.ic10` (`IC_AF_LED`, **`111`** lines).

### 3. Untested Chip #1 — `IC_COLD` (`Cold_Tank_Chiller.ic10` on `XFMR_2` — Blue)
* **Current status:** Tested once, **NOT cooling any gas yet**—likely because `PA_N2_RAW` has not yet built up to `MIN_RAW_KPA` (lowered from `10,000 kPa` to **`2,000 kPa` / `2 MPa`** in commit `fb31412`, which holds `PR_COOLER` closed), OR `COOLER`'s closed waste loop (`3x Medium Radiators`) needs `500–1,000 kPa` pure `N2` charged into it.
* **Test checklist:**
  1. Check `PA_N2_RAW` pressure—if below `2,000 kPa` (`2 MPa`), let `N2_RAW` fill past `2 MPa` (`T_N2O` is now a Large `50,000 L` tank, so `2 MPa` + `N2_COLD` + `N2_HOT` only produces `~0.28 MPa` of `N2O`).
  2. Verify `COOLER`'s closed waste loop (`3x Medium Radiators` `RAD_COOLER`) is charged to **`500–1,000 kPa` pure `N2`** (if `0 kPa`, `COOLER` cannot reject heat).
  3. Verify `PR_COOLER` (`4,000 kPa`), `PA_COOL_LOOP`, `COOLER`, `PUMP_N2_COLD` (`100 L`), and `PA_N2_COLD` (`16.42 mol` cap = `9,920 mol` tank) all have exact uppercase Labeller names on `XFMR_2` (**Blue**) and `IC_COLD` is powered **On**.

### 4. Untested Chip #2 — `IC_HX` (`HX_Controller.ic10` on `XFMR_3` — Purple)
* **Current status:** Not yet tested in-game (`91` lines total — already fits `< 119` lines).
* **Test checklist:**
  1. Verify all `XFMR_3` (**Purple**) labels (`IC_HX`, `PA_N2_RAW_HX`, `PA_N2_HOT`, `PUMP_N2_OUT` @ `10 L`, `PUMP_EXH_OUT` @ `20–50 L`, `PA_MIX_BUS_HX`) and screw pins (`d0` = `PA_EXH_IN`, `d1` = `PA_N2_IN`, `d2` = `PA_EXH_OUT`, `d3` = `PR_N2_RAW` @ `3,500 kPa`, `d4` = `VALVE_REHEAT`).
  2. Verify `PR_N2_RAW` stays closed until `PA_N2_RAW_HX ≥ 2,000 kPa` (`2 MPa`, lowered from `10,000 kPa` in commit `fb31412`), heats `N2` to `≥ 2,447.5 K`, and stops once `PA_N2_HOT` reaches `2.21 mol` (`1,336 mol` tank).
  3. Verify `PUMP_EXH_OUT` only discharges cooled exhaust into `MIX_BUS` when `PA_EXH_OUT ≤ 350 K` and `PA_MIX_BUS_HX < 1,000 kPa`.

### 5. Untested Chip #3 — `IC_UI` (`AF_UI_Controller.ic10` on `XFMR_4` — Green)
* **Current status:** **`92` lines** (alloy selection, `LED_PREVIEW`, `LED_PREP` string hash only, and Memory writer; `d1` `AF` read & `LED_PREP` color moved to `IC_AF_LED`). Updated `BTN_CONFIRM` prefab hash from `StructureLogicButton` (`491845673`) to `StructureEmergencyButton` (`1668452680`), added **`0` = `EXPEL`**, shifted **`1` = `PURGE`** and **`2`–`11` = Alloys** (`DIAL_RECIPE` now **`Mode = 11`**), and set safe boot default to **`1` (`PURGE`)**; ready to re-flash and test in-game.
* **Test checklist:**
  1. Set `DIAL_RECIPE` (`d0`) to **`Mode = 11`** (`0` = `EXPEL`, `1` = `PURGE`, `2` = `STEEL` through `11` = `STELLT`), and verify `BTN_CONFIRM`, `MEM_TGT_TEMP`, `MEM_TGT_PRESS`, `MEM_SEL_RECIPE`, `LED_PREVIEW` (`Mode = 10`), and `LED_PREP` (`Mode = 10`) are wired and labelled on `XFMR_4` (**Green**). *(No `d1` pin required.)*
  2. Turn `DIAL_RECIPE` (`0`–`11`) and verify `LED_PREVIEW` updates live (Green when matching active, Yellow otherwise), then press `BTN_CONFIRM` and verify `LED_PREP` string updates and writes target `K` / `kPa` / recipe ID to Logic Memory.

### 6. Untested Chip #4 — `IC_FURN` (`AF_Furnace_Controller.ic10` on `XFMR_4` — Green)
* **Current status:** **`115` lines** (pure closed-loop temp/pressure regulation; `LED_TEMP` & `LED_PRESS` moved to `IC_AF_LED`). Added `s furnace On 1`, `need_heat` `0.5 * rTgtPress` floor + **`N2_HOT` → `CH4`/`O2` fallback** (now checks **`PA_STUB_HOT` Pressure `≥ 2,000 kPa` AND Temperature `> rTgtTemp`**), **`PR_HOT` / `PR_COLD` plug-fill gating** (`PA_DISP_HOT ≥ 2,200 K` → `PR_HOT On`, `0 < PA_DISP_COLD ≤ 300 K` → `PR_COLD On`), `cold_spark` (`< 573.15 K`, `≥ 50 kPa`), and **`d5 = SW_EJECT`** (`Setting`) OR'd with **`0` = `EXPEL`** for `s furnace Open`; ready to re-flash and test in-game.
* **Test checklist:**
  1. Verify `AF` (`d0` — Green Power + White Data-Only port), `VALVE_CH4` (`d1`), `VALVE_O2` (`d2`), `VALVE_N2_HOT` (`d3`), `VALVE_N2_COLD` (`d4`), **`SW_EJECT` (`d5`, Lever / `Kit (Logic Switch)`)**, `F_PUMP` (`100 L`), `PA_STUB_O2`/`CH4`/`HOT`/`COLD`, **`PR_HOT`**, and **`PR_COLD`** are wired and labelled on `XFMR_4` (**Green**). *(Safe if `d5` is temporarily unset via `bdns`.)*
  2. Confirm `PR_HOT` stays **Off** until `PA_DISP_HOT ≥ 2,200 K` and `PR_COLD` turns **On** when `0 < PA_DISP_COLD ≤ 300 K`; valves stay closed until their `10 L` stub reaches `≥ 2,000 kPa` (and `PA_STUB_HOT > rTgtTemp` for heating); `PURGE` (`1`) evacuates gas only (`Open = 0`), `EXPEL` (`0`) evacuates gas and opens the mould (`Open = 1`), and flipping **`SW_EJECT`** (`d5`) ejects ingots without purging gas.

### 6b. Untested Chip #4b — `IC_AF_LED` (`AF_Status_Displays.ic10` on `XFMR_4` — Green, New Housing)
* **Current status:** **`111` lines** (`0` = `EXPEL` sets `LED_PREP` **Red** / gauges **White**; `1` = `PURGE` sets all 3 **White**; `2`–`11` = Alloys); ready to re-flash and test in-game.
* **Test checklist:**
  1. Install and label `IC_AF_LED`, set **`d0` = `AF`**, and verify `MEM_TGT_TEMP`, `MEM_TGT_PRESS`, `MEM_SEL_RECIPE`, `LED_PREP`, `LED_TEMP`, and `LED_PRESS` are on `XFMR_4` (**Green**).
  2. Confirm `LED_PREP` color (White Purge / Yellow conditioning / Green ready within `±21.25 K` & `±212.5 kPa`) and `LED_TEMP`/`LED_PRESS` live values & colors (`Green` `≤12.5 K`/`125 kPa`, `Yellow` `12.5–21.25 K`/`125–212.5 kPa`, `Red` `>21.25 K`/`212.5 kPa`) update cleanly without conflicting with `IC_UI`'s `LED_PREP` text.

### 7. ~~Untested Chip #5 — `IC_GRD`~~ (`AF_Manifold_Guard.ic10` on `XFMR_4` — Green) — Configured / Standby
* **Current status:** Pins set (`d0` = `PA_AF_IN`, `d1` = `VALVE_O2`, `d2` = `VALVE_CH4`, `d3` = `VALVE_H2`, `d4` = `VALVE_N2O`, `d5` = `AF`) and labels verified; passive safety guard meant to never trigger in normal operation.
* **Note:** Only needs review if it unexpectedly trips or fuel/oxidizer piping changes.

### 8. Future Upgrade — Liquid `N2O` Storage System (Rockets / High-Pressure `N2_RAW`)
* **Current status:** Deferred — `T_N2O` has been upgraded from a Small (`6,000 L`) to a **Large (`50,000 L`) Insulated Gas Tank**, covering `N2_COLD` (`9,920 mol`) + `N2_HOT` (`1,336 mol`) + Large `N2_RAW` up to `~2 MPa` (`~0.28 MPa` `N2O`), `4 MPa` (`~0.51 MPa` `N2O`), or `10 MPa` (`~1.17 MPa` `N2O`) with zero venting or liquid plumbing.
* **Goal:** Add liquid `N2O` storage before `T_N2O` reaches `0.8–1.5 MPa` (or before pushing Large `N2_RAW` toward `Ice_Demand_Controller.ic10`'s `37.24 MPa` cap, which generates `~85,173 mol` / `~4.20 MPa` of `N2O`) so surplus `N2O` is saved for rockets instead of vented via `BPR_N2O`.
* **Checklist:**
  1. Verify exact `N2O` condensation pressure at `295–298 K` in Stationpedia (`F1`) and keep `BPR_N2O` safely below it (or repurpose it as emergency relief above the condensation valve).
  2. Tap a **Condensation Valve** off the `T_N2O` gas line into insulated liquid pipes feeding an **Insulated Liquid Tank** (`< 6 MPa` pipe limit, kept above **`-21.7 °C` / `251.4 K`** freezing point).
  3. If feeding `PR_N2O` (`1.2 MPa`) back as gas, add a heated **Evaporation Chamber** or **Expansion Valve** + heat source to prevent flash-freezing during withdrawal.
  4. Watch `PA_STORE_N2` / `MAX_STORE_KPA` (`37.24 MPa`) in `Ice_Demand_Controller.ic10` so `VEND_ICE` doesn't over-crush Nitrice before liquid `N2O` storage is online.

---

## Key Stationeers Prefab & Mode Reference (Verified via `F1`)
* **Pipe Analyzer:** `StructurePipeAnalysizer` (`435685051`)
* **Refrigerated Vending Machine:** `StructureRefrigeratedVendingMachine` (`-1577831321`)
* **Ices:** `ItemNitrice` (`-1499471529`), `ItemOxite` (`-1805394113`), `ItemVolatiles` (`1253102035`)
* **Gas Filters:** Medium = `ItemGasFilter<Gas>M` (e.g. `ItemGasFilterNitrogenM`, `-632657357`); Heavy/Large = `ItemGasFilter<Gas>L` (e.g. `ItemGasFilterNitrogenL`)
* **Important Button (`BTN_CONFIRM`):** `StructureEmergencyButton` (`1668452680`) *(distinct from standard Logic Button `StructureLogicButton`, `491845673`)*
* **Medium LED Displays:** `StructureConsoleLED1x2Side`, `StructureConsoleLED1x2`, `StructureConsoleLED1x2Back` (`Mode = 0` numeric, `Mode = 2` `kPa`, `Mode = 4` `°C`, `Mode = 10` string hash, `Mode = 13` `mol`, `Mode = 14` `Pa`)
