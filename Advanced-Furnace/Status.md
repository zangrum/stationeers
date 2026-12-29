# Build & Commissioning Status — Stationeers Advanced Furnace System

## Verified Working In-Game
* **Block 1 (`XFMR_1` — Orange) Completely Verified:** `Filtration_7Unit.ic10` across all 7 Filtration Units (`N2`, `O2`, `H2`, `CH4`, `N2O`, `CO2`, `Pol`) and their `VP_*` output Turbo Volume Pumps (`100 L`) verified working with both Medium (`ItemGasFilter*M`) and Heavy (`ItemGasFilter*L`) filters.
* **Block 5 (`XFMR_5` — Yellow) Completely Verified:** Split controllers `Bus_Crusher_Waste_Controller.ic10` (`IC_WASTE`) and `Ice_Demand_Controller.ic10` (`IC_ICE`) coordinated via `MEM_WASTE_ACTIVE` and `MEM_CRUSHER_BUSY` verified working—draining `PA_BASE_WASTE` (`ON ≥ 15 kPa`, `OFF ≤ 2 kPa`) first and vending `ItemNitrice`, `ItemOxite`, and `ItemVolatiles` one batch at a time into `ICE_CRUSHER`.
* **Block 2 (`XFMR_2` — Blue) Storage & Bus Heaters Verified:** `Storage_Bus_Heaters.ic10` (`IC_STORAGE_TEMP` — zero screw pins) verified working on `HEATER_BUS`, `HTR_N2O`, and `HTR_CO2`.
* **Block 4 (`XFMR_4` — Green) Twin `TotalMoles` & Chamber Room Displays Verified:** `Gas_Telemetry_Displays.ic10` (`IC_TELEM`) verified working—broadcasting `TotalMoles` (`Mode = 13` `mol`) to all 9 twin `LED_GAS_*` display pairs plus `LED_ROOM_PRESS` (`Mode = 14` `Pa`) and `LED_ROOM_TEMP` (`Mode = 4` `°C`).
* **Block 4 (`XFMR_4` — Green) Manifold Safety Guard Configured:** `AF_Manifold_Guard.ic10` (`IC_GRD`) pins (`d0`–`d5`) set and labels verified (`PA_AF_IN`, `VALVE_O2`, `VALVE_CH4`, `VALVE_H2`, `VALVE_N2O`, `AF`). Passive safety interlock—not deliberately triggered in-game (hopefully never fires!).
* **Block 4 (`XFMR_4` — Green) Basic Advanced Furnace Smelting Completely Verified:**
  * **`IC_UI` (`AF_UI_Controller.ic10`, `92` lines):** Verified working—`DIAL_RECIPE` (`Mode = 11`: `0` = `EXPEL`, `1` = `PURGE`, `2`–`11` = Alloys; safe boot `1` `PURGE`), `BTN_CONFIRM` (`StructureEmergencyButton`, `1668452680`), `LED_PREVIEW`, `LED_PREP` text, and `MEM_*` writes. *(Target temps raised to `75%` of bounded windows — `987 K` Hastelloy — and `2,325 K` max bounded target for unbounded Steel/Electrum/Constantan; re-flash `IC_UI`.)*
  * **`IC_FURN` (`AF_Furnace_Controller.ic10`, `115` lines):** Verified working—`s furnace On 1`, `cold_spark` ignition, `need_heat` `0.5 * rTgtPress` floor + `N2_HOT` → `CH4`/`O2` fallback (`PA_STUB_HOT` Pressure `≥ 2,000 kPa` & Temp `> rTgtTemp`), `PR_HOT`/`PR_COLD` plug-fill gating (`PA_DISP_HOT ≥ 2,200 K`, `0 < PA_DISP_COLD ≤ 300 K`), `EXPEL` (`Open = 1`), `PURGE` (`Open = 0`), and `SW_EJECT` (`d5` Lever) ejecting ingots without purging gas.
  * **`IC_AF_LED` (`AF_Status_Displays.ic10`, `111` lines):** Verified working—`LED_PREP` color (**Red** `EXPEL`, **White** `PURGE`, **Green** ready, **Yellow** conditioning) plus live `LED_TEMP` and `LED_PRESS` values & colors.
  * **`IC_AF_STATUS` (`AF_Contents_Display.ic10`, `109` lines):** Verified working—`d0 = AF`, `d1 = CHUTE_DIV` (Chute Digital Flip Flop Splitter diverting unloaded ore on `EXPEL` + `3 s` ore-detect hold), `LED_FURN_STATE` (`EXPEL`/`READY`/`MELT`/`EMPTY`), `LED_REAGENTS` (live total `Reagents`), and `LED_CHUTE` (`DIVERT`/`ORE`/`CLEAR`).

---

## Remaining Features & Untested Chips (Next Items to Complete)

### 1. New Feature: Add Twin Pressure (`Pa` / `Mode = 14`) Displays Alongside the 9 Twin Molar Displays (`XFMR_4` — Green)
* **Goal:** Add a second pair of Medium LED Displays for each of the 9 gas storage headers (`LED_PRESS_N2`, `LED_PRESS_HOT`, `LED_PRESS_COLD`, `LED_PRESS_O2`, `LED_PRESS_H2`, `LED_PRESS_CH4`, `LED_PRESS_N2O`, `LED_PRESS_CO2`, `LED_PRESS_POL` — 1 set outside by the tank bank + 1 set inside the furnace control room = `18x Medium LED Display` / `36x Kit (Console)`), displaying **`Pressure` (`Mode = 14` `Pa`)** alongside the existing `TotalMoles` (`Mode = 13` `mol`) displays.
* **Implementation note:** Because `Gas_Telemetry_Displays.ic10` is already at `86` lines (near the `119`-line in-game editor cap), add a second telemetry IC housing on `XFMR_4` (**Green**) (e.g., `IC_TELEM_PRESS` running `Gas_Pressure_Displays.ic10`) reading the exact same 9 `PA_DISP_*` Pipe Analyzers (`lbn ... Pressure Average`) so no new Pipe Analyzers are needed.

### 2. In-Game IC10 Line-Length Cap (`≤ 119` Lines Total Including Blank Lines & Comments)
* **Resolved for all furnace scripts:** All 12 `.ic10` files now fit cleanly under **`≤ 115` total lines** (`AF_UI_Controller.ic10` `92`, `AF_Furnace_Controller.ic10` `115`, `AF_Status_Displays.ic10` `111`, `AF_Contents_Display.ic10` `109`).

### 3. Untested Chip #1 — `IC_COLD` (`Cold_Tank_Chiller.ic10` on `XFMR_2` — Blue)
* **Current status:** Tested once, **NOT cooling any gas yet**—likely because `PA_N2_RAW` has not yet built up to `MIN_RAW_KPA` (lowered from `10,000 kPa` to **`2,000 kPa` / `2 MPa`** in commit `fb31412`, which holds `PR_COOLER` closed), OR `COOLER`'s closed waste loop (`3x Medium Radiators`) needs `500–1,000 kPa` pure `N2` charged into it.
* **Test checklist:**
  1. Check `PA_N2_RAW` pressure—if below `2,000 kPa` (`2 MPa`), let `N2_RAW` fill past `2 MPa` (`T_N2O` is now a Large `50,000 L` tank, so `2 MPa` + `N2_COLD` + `N2_HOT` only produces `~0.28 MPa` of `N2O`).
  2. Verify `COOLER`'s closed waste loop (`3x Medium Radiators` `RAD_COOLER`) is charged to **`500–1,000 kPa` pure `N2`** (if `0 kPa`, `COOLER` cannot reject heat).
  3. Verify `PR_COOLER` (`4,000 kPa`), `PA_COOL_LOOP`, `COOLER`, `PUMP_N2_COLD` (`100 L`), and `PA_N2_COLD` (`16.42 mol` cap = `9,920 mol` tank) all have exact uppercase Labeller names on `XFMR_2` (**Blue**) and `IC_COLD` is powered **On**.

### 4. Needs Redesign — `IC_HX` (`HX_Controller.ic10` on `XFMR_3` — Purple)
* **Current status:** **Needs redesign.** Tested during furnace commissioning—encountered problems with the Counterflow Heat Exchanger loop (`PA_EXH_IN` filling up while `N2` loading was gated/stalled at `1.81 MPa < 2.0 MPa` `MIN_RAW_KPA`, and overall HX plumbing/control requires redesign before `N2_HOT` automation is reliable).
* **Notes / Next steps:**
  1. Audit `HX` piping, `PA_N2_RAW_HX` label/threshold (`2,000 kPa`), reheat loop behavior, and exhaust discharge path (`PUMP_EXH_OUT` / `PA_EXH_OUT ≤ 350 K` / `PA_MIX_BUS_HX < 1,000 kPa`).
  2. Confirm whether `N2_HOT` (`2,200+ K`) is best produced by a redesigned `HX` loop or an alternate heating strategy before updating `HeatExhangerSubDiagram.md` and `HX_Controller.ic10` (`91` lines).
  3. *(Note: Basic smelting works independently right now because `IC_FURN` falls back to `CH4`/`O2` whenever `PA_STUB_HOT` is cold or `< 2,000 kPa`.)*

### 5. ~~Basic Advanced Furnace Smelting (`IC_UI`, `IC_FURN`, `IC_AF_LED`, `IC_AF_STATUS`)~~ — Verified Working In-Game
* Moved to **Verified Working In-Game** above. *(Note: Keep `PR_O2`, `PR_CH4`, `PR_H2`, and `PR_N2O` manually **On**; `PR_HOT` and `PR_COLD` are now gated automatically by `IC_FURN`.)*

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
