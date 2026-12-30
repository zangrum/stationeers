# Build & Commissioning Status — Stationeers Advanced Furnace System

## Verified Working In-Game
* **Block 1 (`XFMR_1` — Orange) Completely Verified:** `Filtration_7Unit.ic10` across all 7 Filtration Units (`N2`, `O2`, `H2`, `CH4`, `N2O`, `CO2`, `Pol`) and their `VP_*` output Turbo Volume Pumps (`100 L`) verified working with both Medium (`ItemGasFilter*M`) and Heavy (`ItemGasFilter*L`) filters.
* **Block 5 (`XFMR_5` — Yellow) Completely Verified:** Split controllers `Bus_Crusher_Waste_Controller.ic10` (`IC_WASTE`) and `Ice_Demand_Controller.ic10` (`IC_ICE`) coordinated via `MEM_WASTE_ACTIVE` and `MEM_CRUSHER_BUSY` verified working—draining `PA_BASE_WASTE` (`ON ≥ 15 kPa`, `OFF ≤ 2 kPa`) first and vending `ItemNitrice`, `ItemOxite`, and `ItemVolatiles` one batch at a time into `ICE_CRUSHER`.
* **Block 2 (`XFMR_2` — Blue) Storage & Bus Heaters Verified:** `Storage_Bus_Heaters.ic10` (`IC_STORAGE_TEMP` — zero screw pins) verified working on `HEATER_BUS`, `HTR_N2O`, and `HTR_CO2`. *(Added `PA_RET` + Turbo `PUMP_RET` cooled return gate `≤ 350 K` / `> 5 kPa` for `RAD_N2_RET` → `N2_RAW`; re-flash `IC_STORAGE_TEMP` once wired.)*
* **Block 4 (`XFMR_4` — Green) Twin `TotalMoles` & Chamber Room Displays Verified:** `Gas_Telemetry_Displays.ic10` (`IC_TELEM`) verified working—broadcasting `TotalMoles` (`Mode = 13` `mol`) to all 9 twin `LED_GAS_*` display pairs plus `LED_ROOM_PRESS` (`Mode = 14` `Pa`) and `LED_ROOM_TEMP` (`Mode = 4` `°C`).
* **Block 4 (`XFMR_4` — Green) Manifold Safety Guard Configured:** `AF_Manifold_Guard.ic10` (`IC_GRD`) pins (`d0`–`d5`) set and labels verified (`PA_AF_IN`, `VALVE_O2`, `VALVE_CH4`, `VALVE_H2`, `VALVE_N2O`, `AF`). Passive safety interlock—not deliberately triggered in-game (hopefully never fires!).
* **Block 4 (`XFMR_4` — Green) Basic Advanced Furnace Smelting Completely Verified:**
  * **`IC_UI` (`AF_UI_Controller.ic10`):** Verified working—`DIAL_RECIPE` (`Mode = 11`: `0` = `EXPEL`, `1` = `PURGE`, `2`–`11` = Alloys; safe boot `1` `PURGE`), `BTN_CONFIRM` (`StructureEmergencyButton`, `1668452680`), `LED_PREVIEW`, `LED_PREP` text, and `MEM_*` writes. *(Target temps raised to `75%` of bounded windows — `987 K` Hastelloy — and `2,325 K` max bounded target for unbounded Steel/Electrum/Constantan; re-flash `IC_UI`.)*
  * **`IC_FURN` (`AF_Furnace_Controller.ic10`):** Verified working—`s furnace On 1`, `cold_spark` ignition, `need_heat` `0.5 * rTgtPress` floor + `N2_HOT` → `CH4`/`O2` fallback (`PA_STUB_HOT` Pressure `≥ 2,000 kPa` & Temp `> rTgtTemp`), `PR_HOT`/`PR_COLD` plug-fill gating (`PA_DISP_HOT ≥ rTgtTemp` & `rTgtTemp > 0`, `0 < PA_DISP_COLD ≤ 300 K` — re-flash `IC_FURN` for the dynamic `PR_HOT` gate), `EXPEL` (`Open = 1`), `PURGE` (`Open = 0`), and `SW_EJECT` (`d5` Lever) ejecting ingots without purging gas.
  * **`IC_AF_LED` (`AF_Status_Displays.ic10`):** Verified working—`LED_PREP` color (**Red** `EXPEL`, **White** `PURGE`, **Green** ready, **Yellow** conditioning) plus live `LED_TEMP` and `LED_PRESS` values & colors.
  * **`IC_AF_STATUS` (`AF_Contents_Display.ic10`):** Verified working—`d0 = AF`, `d1 = CHUTE_DIV` (Chute Digital Flip Flop Splitter diverting unloaded ore on `EXPEL` + `3 s` ore-detect hold), `LED_FURN_STATE` (`EXPEL`/`READY`/`MELT`/`EMPTY`), `LED_REAGENTS` (live total `Reagents`), and `LED_CHUTE` (`DIVERT`/`ORE`/`CLEAR`).

---

## Remaining Features & Untested Chips (Next Items to Complete)

### 1. New Feature: Add Twin Pressure (`Pa` / `Mode = 14`) Displays Alongside the 9 Twin Molar Displays (`XFMR_4` — Green)
* **Goal:** Add a second pair of Medium LED Displays for each of the 9 gas storage headers (`LED_PRESS_N2`, `LED_PRESS_HOT`, `LED_PRESS_COLD`, `LED_PRESS_O2`, `LED_PRESS_H2`, `LED_PRESS_CH4`, `LED_PRESS_N2O`, `LED_PRESS_CO2`, `LED_PRESS_POL` — 1 set outside by the tank bank + 1 set inside the furnace control room = `18x Medium LED Display` / `36x Kit (Console)`), displaying **`Pressure` (`Mode = 14` `Pa`)** alongside the existing `TotalMoles` (`Mode = 13` `mol`) displays.
* **Implementation note:** Add a second telemetry IC housing on `XFMR_4` (**Green**) (e.g., `IC_TELEM_PRESS` running `Gas_Pressure_Displays.ic10`) reading the exact same 9 `PA_DISP_*` Pipe Analyzers (`lbn ... Pressure Average`) so no new Pipe Analyzers are needed.

### 2. In-Game IC10 Line-Length Cap (`≤ 119` Lines Total Including Blank Lines & Comments)
* **Resolved:** All 13 `.ic10` scripts fit cleanly under the `≤ 115` target cap. *(Per-script line counts are intentionally omitted from docs so edits don't churn them.)*

### 3. Untested Chip #1 — `IC_COLD` (`Cold_Tank_Chiller.ic10` on `XFMR_2` — Blue)
* **Current status:** **Fixed whole-network `TotalMoles` cap — ready to re-flash & test!** Raised `MAX_COLD_PIPE_MOL 16.42` → **`MAX_COLD_MOL 9920.0`** in [Cold_Tank_Chiller.ic10](./Cold_Tank_Chiller.ic10) (`~3,973 kPa @ 291 K` in `6,040 L`, matching `PipeAnalyzer.TotalMoles` whole-network behavior). `MIN_RAW_KPA` is already **`2,000 kPa` (`2 MPa`)**.
* **Test checklist:**
  1. Check `PA_N2_RAW` pressure—if below `2,000 kPa` (`2 MPa`), let `N2_RAW` fill past `2 MPa` (`T_N2O` is now a Large `50,000 L` tank, so `2 MPa` + `N2_COLD` + `N2_HOT` only produces `~0.28 MPa` of `N2O`).
  2. Verify `COOLER`'s closed waste loop (`3x Medium Radiators` `RAD_COOLER`) is charged to **`500–1,000 kPa` pure `N2`** (if `0 kPa`, `COOLER` cannot reject heat).
  3. Verify `PR_COOLER` (`4,000 kPa`), `PA_COOL_LOOP`, `COOLER`, `PUMP_N2_COLD` (`100 L`), and `PA_N2_COLD` all have exact uppercase Labeller names on `XFMR_2` (**Blue**) and `IC_COLD` is powered **On**. Re-flash `IC_COLD` with the `9,920 mol` cap and confirm `Fill → Chill → Transfer` runs cleanly.
  4. **Check for waste-loop super-cooling:** Once `N2_COLD` is full/static and `COOLER` sits idle, monitor `COOLER`'s closed waste loop (`3x Medium Radiators` `RAD_COOLER`) in Luna's vacuum so the `500–1,000 kPa` pure `N2` charge doesn't super-cool toward `N2` liquefaction/freezing (`~63–77 K`) — plan a mitigation (e.g., waste-loop temp floor / Pipe Heater or drain-off / fewer radiators) if it drops too low.

### 4. Ready to Build & Test — `IC_HX` (`HX_Controller.ic10` on `XFMR_3` — Purple, Zero Screw Pins)
* **Current status:** **Redesigned & implemented (zero screw pins)** — ready to re-flash and test in-game! Full diagram in [HeatExhangerSubDiagram.md](./HeatExhangerSubDiagram.md).
* **Commissioning checklist:**
  1. Plumb **`HX1 → HX2 → HX3`** in direct series (1 insulated pipe between stages, zero inter-stage pumps), add manual always-On **`PR_EXH` (`1,500 kPa`) between `PA_EXH_IN` and `HX1`** (isolates `EXH_HOT` from `HX1–3`), add Small `6,000 L` **`N2_HX_BUF`** fed by **`PR_N2_RAW_FILL` (`3,500 kPa`)**, place **`PA_EXH_OUT` *upstream* of `BPR_EXH` (`200 kPa`)** before `PUMP_EXH_OUT`, upgrade **`PUMP_N2_OUT`** to **Turbo `100 L`**, add **`PA_N2_OUT`**, and add **`VALVE_N2_TO_HOT` / `VALVE_N2_TO_RAW`** (`StructureDigitalValve`, `-1280984102`) + **`RAD_N2_RET`** vacuum return (also fed by **`BPR_N2_HOT` @ `45 MPa`**) → **`PA_RET`** → **Turbo `PUMP_RET`** *(both wired to **`XFMR_2` Blue**, driven by `IC_STORAGE_TEMP`)* → `N2_RAW`.
  2. **Clear all `d0`–`d5` screws** on `IC_HX` and verify exact case-sensitive Labeller names: `PA_EXH_IN`, `PA_N2_OUT`, `PA_EXH_OUT`, `PA_N2_RAW_HX`, `PA_N2_HOT`, `PA_MIX_BUS_HX`, `PR_EXH`, `PR_N2_RAW`, `PR_REHEAT`, `PR_N2_RAW_FILL`, `BPR_EXH`, `VALVE_N2_TO_HOT`, `VALVE_N2_TO_RAW`, `PUMP_N2_OUT`, `PUMP_EXH_OUT`.
  3. Confirm: (a) cold start fills `N2_HOT` in `FRESH` mode (`VALVE_N2_TO_HOT` stays On while `PA_N2_HOT ≤ 2,000 kPa`); (b) `REHEAT` waits until `PA_N2_HOT > 50 mol` / `> 2,000 kPa` and `ΔT ≥ +200 K` (exits `≤ +100 K`); (c) `PUMP_N2_OUT` holds `ON ≥ 500 kPa` / `OFF ≤ 200 kPa` hysteresis; (d) `BPR_EXH` + `PUMP_EXH_OUT` only open when `PA_EXH_OUT ≤ 350 K` & `MIX_BUS < 1,000 kPa`; (e) `EXH_HOT ≥ 40 MPa` forces `FRESH` drain until `≤ 30 MPa`.
  4. **Reset helper (`IC_HX_RESET` / `HX_Reset.ic10`, new housing on `XFMR_3` Purple, `d0 = IC_HX`):** Runs **only while `IC_HX` is `Off`** (no-op when `IC_HX` is `On`). Restores all 6 Purple analyzers **On**, `BPR_N2_HOT` **On** @ `45,000 kPa`, isolates `PR_EXH` (**Off** @ `1,500 kPa` — `IC_HX` automatically turns `PR_EXH` back **On** when restarted), locks `PR_REHEAT` & `VALVE_N2_TO_HOT` **Off**, and checks analyzer pressures to safely clear `HX1–3`: cools hot trapped exhaust (`PA_EXH_OUT > 205 kPa` & `> 350 K`) via `N2_RAW` → `RAD_N2_RET` (if `PA_N2_RAW_HX ≥ 2,000 kPa`), drains cooled exhaust (`> 205 kPa`, `≤ 350 K`, `MIX_BUS < 1,000 kPa`) via `BPR_EXH` (`200 kPa`) + `PUMP_EXH_OUT` (`20 L/tick`), and clears residual `N2` (`PA_N2_OUT > 5 kPa`) to `RAD_N2_RET` → `N2_RAW` (`VALVE_N2_TO_RAW` + `PUMP_N2_OUT`). *(Leaves `EXH_HOT` and `N2_HOT` storage tanks untouched. Label `PR_EXH` and `BPR_N2_HOT` so both scripts manage them.)*
  5. **Root cause found for `VALVE_N2_TO_RAW` diverting too early & low `EXH` throughput:** (a) `PipeAnalyzer.TotalMoles` returns the **entire connected pipe+tank network** (`103 mol` at `117 kPa, 839 K`), not a single `10 L` pipe — fixed `HX_Controller.ic10` (`10.0` → **`6,040 mol`** cap, `0.50` → **`50 mol`** reheat floor). (b) `calc_flow` on `PUMP_EXH_OUT` computed `~19.9 L/tick` using `PA_EXH_OUT` (`487 kPa`, *upstream* of `BPR_EXH`), starving the lower-pressure stub *downstream* of `BPR_EXH` to `~0.445 mol/tick` — changed `PUMP_EXH_OUT` to full **`100 L/tick`** (`BPR_EXH` paces flow; `≤ 350 K` & `MIX_BUS < 1,000 kPa` guard unchanged). Re-flash `IC_HX` and verify `Input 1` throughput & `PA_N2_OUT` temp jump.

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

---

## Key Stationeers Prefab & Mode Reference (Verified via `F1`)
Moved to the dedicated root lookup file: **[F1-Prefab-Reference.md](../F1-Prefab-Reference.md)** *(includes `StructureDigitalValve` `-1280984102`, `StructureEmergencyButton` `1668452680`, `StructurePipeAnalysizer` `435685051`, `StructureRefrigeratedVendingMachine` `-1577831321`, ices, filters, and LED modes).*
