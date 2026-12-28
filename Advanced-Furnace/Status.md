# Build & Commissioning Status — Stationeers Advanced Furnace System

## Verified Working In-Game
* **7-Gas Filtration Spine (`Filtration_7Unit.ic10` on `XFMR_1` Orange):** Verified working in-game. Reads filter slots `1` and `2` (skipping IC10 chip slot `0`) and auto-detects both Medium (`ItemGasFilter*M`) and Heavy (`ItemGasFilter*L`) filters, switching between `Mode = 1` (Active) and `Mode = 0` (Idle) and driving `VP_*` output Turbo Volume Pumps (`100 L`).
* **Refrigerated Vending Machine (`VEND_ICE`), Chute & Ice Crusher (`ICE_CRUSHER` on `XFMR_5` Yellow):** Verified working in-game using `StructureRefrigeratedVendingMachine` (`RequestHash` with `ItemNitrice`, `ItemOxite`, `ItemVolatiles`) and `lbns ... 0 Occupied` on `ICE_CRUSHER`.

## Known Issues & Next Items to Troubleshoot
1. **In-Game IC10 Line-Length Cap (`≤ 119` Lines Total Including Blank Lines & Comments):**
   * **Issue:** The in-game IC10 editor truncates scripts past **119 total lines** (counting blank lines and `#` comments). Several scripts—especially around the furnace controllers (`AF_UI_Controller.ic10` at ~179 lines, `AF_Furnace_Controller.ic10` at ~159 lines, `Cooler_BusHeater.ic10` at ~129 lines, and `Gas_Telemetry_Displays.ic10` at ~109 lines)—either exceed 119 lines or sit close to the limit and will fail/truncate until trimmed or split.
   * **Action when resuming:** Trim blank lines/comments or split any script over **115 lines** before pasting into the IC10 editor.
2. **Furnace Temperature & Pressure LED Display Modes (`LED_TEMP` & `LED_PRESS` in `AF_Furnace_Controller.ic10`):**
   * **Issue:** `LED_TEMP` and `LED_PRESS` are not in Temperature (`Mode = 4` `K` / `Mode = 3` `°C`) and Pressure (`Mode = 2` `kPa`) display modes (currently left in `Mode = 0` raw number and truncated by the 119-line paste cap).
   * **Action when resuming:** Flash the trimmed (`≤ 115`-line) `AF_Furnace_Controller.ic10` setting `Mode = 4` (`K`) on `LED_TEMP` and `Mode = 2` (`kPa`) on `LED_PRESS`.
3. **Split `XFMR_5` (Yellow) Controllers (`Bus_Crusher_Waste_Controller.ic10` + `Ice_Demand_Controller.ic10`):**
   * **Status:** Split into two ~75-line scripts coordinated via **`MEM_WASTE_ACTIVE`** and **`MEM_CRUSHER_BUSY`** (`2x Logic Memory`), using `max(CH4, H2)` for Volatiles tank comparison and `rSkipMask` empty-stock fallback.
   * **Test checklist:** Install `IC_WASTE` (`d0` = `PA_MIX_BUS_ICE`), add `MEM_WASTE_ACTIVE` and `MEM_CRUSHER_BUSY`, flash both scripts, and verify `PUMP_BASE_WASTE` drains `PA_BASE_WASTE` (`ON ≥ 15 kPa`, `OFF ≤ 2 kPa`) before `VEND_ICE` dispenses the lowest-pressure tank's ice.
4. **`Cooler_BusHeater.ic10` (`IC_COOL` on `XFMR_2` Blue):**
   * **Status:** Paused before verifying the `bnan` guards and `MIN_RAW_KPA = 4000.0` (`4.0 MPa` `N2_RAW` reserve buffer); also trim to `≤ 115` total lines before flashing.
   * **Test checklist:** Confirm `IC_COOL`'s housing power switch is **On** (not just Green LED from cable power), verify `COOLER`, `HEATER_BUS`, `HTR_N2O`, and `HTR_CO2` respond to the script, and confirm `PR_COOLER` (`d5`) stays `Off` until `PA_N2_RAW ≥ 4,000 kPa`.
5. **Twin `TotalMoles` Gas & Room Displays (`Gas_Telemetry_Displays.ic10` on `IC_TELEM` / `XFMR_4` Green):**
   * **Status:** Written (~109 lines) to broadcast `TotalMoles` (`Mode = 13` `mol` unit display) from 9 Green-network Pipe Analyzers (`PA_DISP_N2`..`POL`) to 9 pairs of identically labelled Medium LED Displays (`LED_GAS_N2`..`POL` — 1 set at tank bank + 1 set in control room) plus `LED_ROOM_PRESS` (`Mode = 2` `kPa`) and `LED_ROOM_TEMP` (`Mode = 4` `K` / `Mode = 0`) from `GAS_SENSOR_CHAMBER` (`d0`), addressing all three Medium LED variants (`StructureConsoleLED1x2Side`, `StructureConsoleLED1x2`, `StructureConsoleLED1x2Back`). Not yet tested in-game.
6. **Counterflow Heat Exchanger (`HX_Controller.ic10` on `IC_HX` / `XFMR_3` Purple) & Furnace Controllers (`AF_UI_Controller.ic10`, `AF_Furnace_Controller.ic10`, `AF_Manifold_Guard.ic10` on `XFMR_4` Green):**
   * **Status:** Not yet started troubleshooting in-game (must trim/split `AF_UI_Controller.ic10` and `AF_Furnace_Controller.ic10` to `≤ 119` total lines first).
   * **Test checklist:** Verify `PA_N2_RAW_HX` holds `PR_N2_RAW` closed until `N2_RAW ≥ 4,000 kPa`, verify `DIAL_RECIPE` (`Mode = 10`) + `BTN_CONFIRM` updates `LED_PREVIEW` and `LED_PREP`, and verify `10 L` stub analyzers (`PA_STUB_*`) gate the injection valves until `≥ 2,000 kPa`.

## Key Stationeers Prefab & Mode Reference (Verified via `F1`)
* **Pipe Analyzer:** `StructurePipeAnalysizer` (`435685051`)
* **Refrigerated Vending Machine:** `StructureRefrigeratedVendingMachine` (`-1577831321`)
* **Ices:** `ItemNitrice` (`-1499471529`), `ItemOxite` (`-1805394113`), `ItemVolatiles` (`1253102035`)
* **Gas Filters:** Medium = `ItemGasFilter<Gas>M` (e.g. `ItemGasFilterNitrogenM`, `-632657357`); Heavy/Large = `ItemGasFilter<Gas>L` (e.g. `ItemGasFilterNitrogenL`)
* **Medium LED Displays:** `StructureConsoleLED1x2Side`, `StructureConsoleLED1x2`, `StructureConsoleLED1x2Back` (`Mode = 0` numeric, `Mode = 2` `kPa`, `Mode = 3` `°C`, `Mode = 4` `K`, `Mode = 10` string hash, `Mode = 13` `mol`)
