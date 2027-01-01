# Build & Commissioning Status — Stationeers Advanced Furnace System

## Verified Working In-Game
* **Block 1 (`XFMR_1` — Orange) Completely Verified:** `Filtration_7Unit.ic10` across all 7 Filtration Units (`N2`, `O2`, `H2`, `CH4`, `N2O`, `CO2`, `Pol`) and their `VP_*` output Turbo Volume Pumps (`100 L`) verified working with both Medium (`ItemGasFilter*M`) and Heavy (`ItemGasFilter*L`) filters.
* **Block 5 (`XFMR_5` — Yellow) Completely Verified:** Split controllers `Bus_Crusher_Waste_Controller.ic10` (`IC_WASTE`) and `Ice_Demand_Controller.ic10` (`IC_ICE`) coordinated via `MEM_WASTE_ACTIVE` and `MEM_CRUSHER_BUSY` verified working—draining `PA_BASE_WASTE` (`ON ≥ 15 kPa`, `OFF ≤ 2 kPa`) first and vending `ItemNitrice`, `ItemOxite`, and `ItemVolatiles` one batch at a time into `ICE_CRUSHER`.
* **Block 2 (`XFMR_2` — Blue) Storage & Bus Heaters Verified:** `Storage_Bus_Heaters.ic10` (`IC_STORAGE_TEMP` — zero screw pins) verified working on `HEATER_BUS`, `HTR_N2O`, and `HTR_CO2`. *(Added `PA_RET` + Turbo `PUMP_RET` cooled return gate `≤ 350 K` / `> 5 kPa` for `RAD_N2_RET` → `N2_RAW`; re-flash `IC_STORAGE_TEMP` once wired.)*
* **Block 2 (`XFMR_2` — Blue) Cold Tank Batch Chiller Verified:** `Cold_Tank_Chiller.ic10` (`IC_COLD` — zero screw pins) verified working with **`360 L` `StructureInsulatedInLineTankGas1x3`** (`-2106658858`) inside `COOLER_LOOP`, `min(9,920 mol, 10% × N2_RAW)` relative cap (`COLD_RAW_RATIO 0.10`), dynamic `min(3,500 kPa, PA_N2_RAW − 200 kPa)` batch target, and `COOLER` `Mode 1` / `Setting 290.0 K`. *(Re-flash `IC_COLD` for the new `10%` relative cap; keep an eye on `WastePIPE` idle super-cooling — observed `580 kPa, -64 °C` in Luna vacuum.)*
* **Block 6 (`XFMR_6` — Pink) Isolated Storage & Room Telemetry Split Documented:** `IC_TELEM` ([10-Gas-Telemetry/Gas_Telemetry_Displays.md](./10-Gas-Telemetry/Gas_Telemetry_Displays.md) / [Gas_Telemetry_Displays.ic10](./10-Gas-Telemetry/Gas_Telemetry_Displays.ic10)), **`IC_TELEM_2`** ([Gas_Telemetry_Extra.ic10](./10-Gas-Telemetry/Gas_Telemetry_Extra.ic10) for `EXH_HOT` `P`/`K`, `MIX_BUS` `P`/`K`, `N2_HOT` `K`, `N2_COLD` `K`, `N2_WARM` `mol`/`P`/`K`, `N2_BUFF` `mol`/`P`/`K`), `GAS_SENSOR_CHAMBER`, `9x PA_DISP_*`, `18x LED_GAS_*` (`Mode = 13` `mol`), `18x LED_PRESS_*` (`Mode = 14` `Pa`), and `LED_ROOM_PRESS`/`TEMP` live on **`XFMR_6` (Pink)**. *(Keep **`2x` duplicate `PA_DISP_HOT` & `PA_DISP_COLD`** on **Green** so `IC_FURN` keeps gating `PR_HOT`/`PR_COLD`! Control room rebuild & sign guide: [11-Control-Room/ControlRoom.md](./11-Control-Room/ControlRoom.md).)*
* **Block 4 (`XFMR_4` — Green) Manifold Safety Guard Configured:** `AF_Manifold_Guard.ic10` (`IC_GRD`) pins (`d0`–`d5`) set and labels verified (`PA_AF_IN`, `VALVE_O2`, `VALVE_CH4`, `VALVE_H2`, `VALVE_N2O`, `AF`). Passive safety interlock—not deliberately triggered in-game (hopefully never fires!).
* **Block 4 (`XFMR_4` — Green) Basic Advanced Furnace Smelting Completely Verified:**
  * **`IC_UI` (`AF_UI_Controller.ic10`):** Verified working—`DIAL_RECIPE` (`Mode = 11`: `0` = `EXPEL`, `1` = `PURGE`, `2`–`11` = Alloys; safe boot `1` `PURGE`), `BTN_CONFIRM` (`StructureLogicButton`, `491845673`), `LED_PREVIEW`, `LED_PREP` text, and `MEM_*` writes. *(Target temps raised to `75%` of bounded windows — `987 K` Hastelloy — and `2,325 K` max bounded target for unbounded Steel/Electrum/Constantan; switched `BTN_CONFIRM` to `StructureLogicButton` — re-flash `IC_UI`.)*
  * **`IC_FURN` (`AF_Furnace_Controller.ic10`):** Verified working *(including **Waspaloy `55 MPa`** smelt!)*—`s furnace On 1`, `cold_spark` ignition, `need_heat` `0.5 * rTgtPress` floor + `N2_HOT` → `CH4`/`O2` fallback (`PA_STUB_HOT` Pressure `≥ 2,000 kPa` & Temp `> rTgtTemp`), `need_press_hot` `N2_HOT` → `CH4`/`O2` fallback, `need_cool` continuous `PA_STUB_COLD ≥ 100 kPa` (eliminated `1.1 MPa` valve-chatter stall), `PR_HOT`/`PR_COLD` plug-fill gating (`PA_DISP_HOT ≥ rTgtTemp` & `rTgtTemp > 0`, `0 < PA_DISP_COLD ≤ 300 K`), `EXPEL` (`Open = 1`), `PURGE` (`Open = 0`), and `SW_EJECT` (`d5` Lever) ejecting ingots without purging gas.
  * **`IC_AF_LED` (`AF_Status_Displays.ic10`):** Verified working—`LED_PREP` color (**Red** `EXPEL`, **White** `PURGE`, **Green** ready, **Yellow** conditioning) plus live `LED_TEMP` and `LED_PRESS` values & colors.
  * **`IC_AF_STATUS` (`AF_Contents_Display.ic10`):** Verified working—`d0 = AF`, `d1 = CHUTE_DIV` (Chute Digital Flip Flop Splitter diverting unloaded ore on `EXPEL` + `3 s` ore-detect hold), `LED_FURN_STATE` (`EXPEL`/`READY`/`MELT`/`EMPTY`), `LED_REAGENTS` (live total `Reagents`), and `LED_CHUTE` (`DIVERT`/`ORE`/`CLEAR`).

---

## Remaining Features & Untested Chips (Next Items to Complete)

### 1. Tabled to Re-Verify: `Mode 14` (`× 1,000` `Pa`) Pressure Displays & `IC_AF_STATUS` `Inconel` = `EMPTY`/`0` (`XFMR_4` — Green)
* **`LED_PRESS_*` & `LED_ROOM_PRESS` (`IC_TELEM` / [Gas_Telemetry_Displays.ic10](./10-Gas-Telemetry/Gas_Telemetry_Displays.ic10)) + `LED_PRESS` (`IC_AF_LED` / [AF_Status_Displays.ic10](./09-Injection-Manifold-Furnace/AF_Status_Displays.ic10)):** `Mode 14` (`Pa`) expects raw `Pa` while `l ... Pressure` returns `kPa` (`26,000 kPa` read `26 kPa`). Added `× 1000.0` in both scripts (`LED_TEMP` = `Mode 3` `K`; `LED_PRESS` / `LED_ROOM_PRESS` / `LED_PRESS_*` = `Mode 14` `Pa`). **Tabled:** Re-flash both `IC_TELEM` and `IC_AF_LED` and confirm values show `MPa`/`kPa` correctly. *(Duplicate-housing blink between `Mode 0` and `Mode 3`/`14` already resolved in-game.)*
* **`IC_AF_STATUS` ([AF_Contents_Display.ic10](./09-Injection-Manifold-Furnace/AF_Contents_Display.ic10)) `Inconel` showed `EMPTY` / `LED_REAGENTS = 0` (ingots ejected fine):** **Tabled:** (1) Verify `d0 = Advanced Furnace` on `IC_AF_STATUS` after swapping scripts between housings; (2) if `RecipeHash` / `l ... Reagents` still returns `0`, replace `l rReag furnace Reagents` with an `lr d0 Contents <reagentHash>` sum once exact **Reagent names** from `F1` Stationpedia are confirmed (`Contents` is the `lr` `ReagentMode`, not a device Logic Variable).

### 2. In-Game IC10 Line-Length Cap (`≤ 119` Lines Total Including Blank Lines & Comments)
* **Resolved:** All 13 `.ic10` scripts fit cleanly under the `≤ 115` target cap. *(Per-script line counts are intentionally omitted from docs so edits don't churn them.)*

### 3. ~~Untested Chip #1 — `IC_COLD`~~ (`Cold_Tank_Chiller.ic10` on `XFMR_2` — Blue) — Verified Working In-Game
* Moved to **Verified Working In-Game** above.
* **Open follow-up (Luna vacuum):** Monitor `COOLER`'s closed waste loop (`WastePIPE` observed at `580 kPa, -64 °C` and dropping while idle with `3x Medium Radiators` `RAD_COOLER`) so `N2` doesn't approach liquefaction/freezing (`~63–77 K`) during long idle stretches.

### 4. Ready to Rebuild & Test — 3-Tier Bucket-Brigade HX (`XFMR_3` — Purple, Optional After Green!)
* **Standalone Exhaust Safety Broken Out (`08-Exhaust-Waste/`):** Large `50,000 L` `EXH_HOT` + **`BPR_EXH_HOT` (`45 MPa` → exterior Passive Vent on `01-Safety-Power/` Safety APC)** + **Passive Liquid Drain (`StructurePassiveLiquidDrain`, zero power/wires)** are now standalone and **kept permanently even after building `12-Heat-Exchanger/`**. Green (`09-Injection-Manifold-Furnace/`) runs immediately with zero HX built via `CH4`/`O2` fallback.
* **Current status:** **Implemented from [HeatExchangeRedesign.notes](./12-Heat-Exchanger/HeatExchangeRedesign.notes)** — full build diagram & Labeller checklist in [12-Heat-Exchanger/HeatExhangerSubDiagram.md](./12-Heat-Exchanger/HeatExhangerSubDiagram.md).
* **Tabled (Diagram Cleanup):** Break up the large HX Mermaid flowchart in [12-Heat-Exchanger/HeatExhangerSubDiagram.md](./12-Heat-Exchanger/HeatExhangerSubDiagram.md) into smaller readable sub-diagrams so each fits on one page.
* **4 IC Housings:** `IC_HX_FLOW` ([HX_Controller.ic10](./12-Heat-Exchanger/HX_Controller.ic10)), `IC_HX_LOAD` ([HX_Cascade_Load.ic10](./12-Heat-Exchanger/HX_Cascade_Load.ic10)), `IC_HX_ROUTE` ([HX_Cascade_Route.ic10](./12-Heat-Exchanger/HX_Cascade_Route.ic10)) — all zero screw pins — plus `IC_HX_RESET` ([HX_Reset.ic10](./12-Heat-Exchanger/HX_Reset.ic10), `d0 = IC_HX_FLOW`).
* **Coordinated via 2 Logic Memory chips:** `MEM_HX_STATE` (`0=IDLE 1=LOAD_EXH 2=LOAD_N2 3=PROC 4=ROUTE`) and `MEM_HX_PROC` (`0`/`1`).
* **Targets:** `N2_BUFF` `4,900–18,900 mol`; `N2_WARM` `4,900–18,900 mol` (`2×` Waspaloy); `N2_HOT` `2,500–12,000 mol` (`1.27×` Waspaloy, `38.7 MPa @ 2,325 K`). Hardware `MIX_BUS` inline tank + `PR` protects `MIX_BUS`.
* **Verify on first run:** (a) `PR_N2_RAW_FILL` fills `N2_BUFF` to `≥ 4,900 mol` even while `IC_HX_LOAD` idles; (b) `Batch → HX1–3 → Result` runs cleanly at `4.4 mol/t` and empties both `Batch` and `HX` to `≤ 5 kPa`; (c) post-pass routing populates `WARM` → `HOT` cleanly from empty, triggers `8`-tick overflow pulses above `MAX`, and drains `≤ 350 K` exhaust to `MIX_BUS`; (d) turning `IC_HX_FLOW` `Off` lets `IC_HX_RESET` stop all pumps/valves and zero `MEM_HX_STATE`/`MEM_HX_PROC`.

### 5. ~~Basic Advanced Furnace Smelting (`IC_UI`, `IC_FURN`, `IC_AF_LED`, `IC_AF_STATUS`)~~ — Verified Working In-Game
* Moved to **Verified Working In-Game** above. *(Note: Keep `PR_O2`, `PR_CH4`, `PR_H2`, and `PR_N2O` manually **On**; `PR_HOT` and `PR_COLD` are now gated automatically by `IC_FURN`.)*

### 7. ~~Untested Chip #5 — `IC_GRD`~~ (`AF_Manifold_Guard.ic10` on `XFMR_4` — Green) — Configured / Standby
* **Current status:** Pins set (`d0` = `PA_AF_IN`, `d1` = `VALVE_O2`, `d2` = `VALVE_CH4`, `d3` = `VALVE_H2`, `d4` = `VALVE_N2O`, `d5` = `AF`) and labels verified; passive safety guard meant to never trigger in normal operation.
* **Note:** Only needs review if it unexpectedly trips or fuel/oxidizer piping changes.

### 8. Future Upgrade — Liquid `N2O` Storage System (Rockets / High-Pressure `N2_RAW`)
* **Current status:** Deferred — `T_N2O` has been upgraded from a Small (`6,000 L`) to a **Large (`50,000 L`) Insulated Gas Tank**, covering `N2_COLD` (`9,920 mol`) + `N2_HOT` (`6,040 mol` cap) + `N2_HX_BUF` + Large `N2_RAW` *(re-check `N2O` margin when pushing `N2_RAW` higher)* without venting or liquid plumbing.
* **Goal:** Add liquid `N2O` storage before `T_N2O` reaches `0.8–1.5 MPa` (or before pushing Large `N2_RAW` toward `Ice_Demand_Controller.ic10`'s `37.24 MPa` cap, which generates `~85,173 mol` / `~4.20 MPa` of `N2O`) so surplus `N2O` is saved for rockets instead of vented via `BPR_N2O`.
* **Checklist:**
  1. Verify exact `N2O` condensation pressure at `295–298 K` in Stationpedia (`F1`) and keep `BPR_N2O` safely below it (or repurpose it as emergency relief above the condensation valve).
  2. Tap a **Condensation Valve** off the `T_N2O` gas line into insulated liquid pipes feeding an **Insulated Liquid Tank** (`< 6 MPa` pipe limit, kept above **`-21.7 °C` / `251.4 K`** freezing point).
  3. If feeding `PR_N2O` (`1.2 MPa`) back as gas, add a heated **Evaporation Chamber** or **Expansion Valve** + heat source to prevent flash-freezing during withdrawal.
  4. Watch `PA_STORE_N2` / `MAX_STORE_KPA` (`37.24 MPa`) in `Ice_Demand_Controller.ic10` so `VEND_ICE` doesn't over-crush Nitrice before liquid `N2O` storage is online.

### 9. Tabled — Power-Save Auto-Shutdown on Empty `EXPEL` (`XFMR_4` — Green)
* **Goal:** Turn off `AF`, `F_PUMP`, and current-state LEDs (`LED_TEMP`, `LED_PRESS`, `LED_FURN_STATE`, `LED_REAGENTS`, `LED_CHUTE`, plus optionally `LED_TGT_TEMP`/`LED_TGT_PRESS`) to save power when **`MEM_SEL_RECIPE == 0` (`EXPEL` confirmed via `BTN_CONFIRM`)** AND `Pressure <= 1.0 kPa` AND `Reagents == 0` AND `RecipeHash == 0`.
* **Keep `LED_PREVIEW` On (required):** **`LED_PREVIEW` must NOT turn off during power save** so you can still see your dial selection when turning everything back on (keep `LED_PREP` on as well).
* **Pending:** Requires light compaction in `AF_Furnace_Controller.ic10`, `AF_Status_Displays.ic10`, and `AF_Contents_Display.ic10` to stay within the in-game line cap (deferred until ready to revisit).

---

## Key Stationeers Prefab & Mode Reference (Verified via `F1`)
Moved to the dedicated root lookup file: **[F1-Prefab-Reference.md](../F1-Prefab-Reference.md)** *(includes `StructureDigitalValve` `-1280984102`, `StructureLogicButton` `491845673`, `StructureEmergencyButton` `1668452680`, `StructurePipeAnalysizer` `435685051`, `StructureRefrigeratedVendingMachine` `-1577831321`, ices, filters, and LED modes).*
