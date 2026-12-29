# Automated Advanced Furnace Controls, Memory Interface & Smelt Controllers

* **UI & Selection Script:** [AF_UI_Controller.ic10](./AF_UI_Controller.ic10) (`IC_UI`, `92` lines — Dial, Confirm Button, `LED_PREVIEW` & `LED_PREP` `STR(...)` Text)
* **Furnace Regulation Script:** [AF_Furnace_Controller.ic10](./AF_Furnace_Controller.ic10) (`IC_FURN`, `115` lines — Closed-Loop `± 25 K` / `± 250 kPa` Controller + `PA_STUB_HOT` Temp Check + `PR_HOT`/`PR_COLD` Plug Gating + Cold Start Spark + `EXPEL`/`PURGE` + `SW_EJECT` Lever)
* **Furnace Status & Color Script:** [AF_Status_Displays.ic10](./AF_Status_Displays.ic10) (`IC_AF_LED`, `111` lines — `LED_PREP` Color, `LED_TEMP` & `LED_PRESS` Values/Colors)
* **Contents & Chute Diverter Script:** [AF_Contents_Display.ic10](./AF_Contents_Display.ic10) (`IC_AF_STATUS`, `109` lines — `CHUTE_DIV` Flip-Flop Control, `LED_FURN_STATE`, `LED_REAGENTS`, `LED_CHUTE`)
* **Safety Watchdog Script:** [InputManifoldProtection.md](./InputManifoldProtection.md) (`IC_GRD` / `AF_Manifold_Guard.ic10`, `58` lines — Input Manifold Auto-Ignition Lockout)
* **Gas & Room Telemetry Script *(non-furnace, shares `XFMR_4` Green)*:** [Gas_Telemetry_Displays.ic10](./Gas_Telemetry_Displays.ic10) (`IC_TELEM`, `86` lines — Twin `TotalMoles` `Mode = 13` Gas Displays & Furnace Room Gauges)
* **Isolated Network:** Behind `XFMR_4` (`Transformer 4` — **Green** domain + **White** Data-Only port for `AF`) — see [New-Advanced-Furnace-Wiring.md](./New-Advanced-Furnace-Wiring.md)
* **Build Diagram:** [Subsystem 5: Furnace Injection Manifold & Telemetry](./Subsystem5-InjectionManifold.md)

---

## Overview & Modular Script Architecture
The three display-writing `XFMR_4` (**Green**) controllers (`IC_UI`, `IC_AF_LED`, `IC_AF_STATUS`, plus non-furnace `IC_TELEM`) target all three Medium LED Display variants (`StructureConsoleLED1x2Side`, `StructureConsoleLED1x2`, and `StructureConsoleLED1x2Back`) by exact Labeller name (`sbn`), so any mounting orientation works seamlessly. Furnace control is split across **5 single-purpose chips** (`IC_UI`, `IC_FURN`, `IC_AF_LED`, `IC_AF_STATUS`, `IC_GRD`), while tank/room telemetry (`IC_TELEM`) remains separate on the same **Green** bus:

1. **`AF_UI_Controller.ic10` (`IC_UI`, `92` lines — Operator Controls & Alloy Selection):**
   * Reads **`DIAL_RECIPE`** (`d0`, **`Mode = 11`** for `0`–`11`: `0` = **`EXPEL`**, `1` = **`PURGE`**, `2`–`11` = Alloys including **Astroloy** `10` and **Stellite** `11`; safe boot default = **`1` `PURGE`**) and **`<u>BTN_CONFIRM</u>`** (**Important Button** `StructureEmergencyButton` `1668452680`, read via `lbn`). No `AF` pin required.
   * Shows the unconfirmed dial selection in real time on **`<u>LED_PREVIEW</u>`** (`Mode = 10` string mode) in **Green (`Color = 2`)** when matching the active recipe or **Yellow (`Color = 5`)** while unconfirmed.
   * When **`<u>BTN_CONFIRM</u>`** is pressed, commits the confirmed recipe ID to **`<u>MEM_SEL_RECIPE</u>`**, writes target Kelvin temperature to **`<u>MEM_TGT_TEMP</u>`**, writes target kPa pressure to **`<u>MEM_TGT_PRESS</u>`**, and writes **`<u>LED_PREP</u>`**'s `On`, `Mode = 10`, and `Setting` packed ASCII `STR(...)` value (max `6` chars; leaving `Color` exclusively to `IC_AF_LED`).
2. **`AF_Furnace_Controller.ic10` (`IC_FURN`, `115` lines — Closed-Loop Temperature/Pressure Controller):**
   * Reads **`<u>MEM_TGT_TEMP</u>`**, **`<u>MEM_TGT_PRESS</u>`**, and **`<u>MEM_SEL_RECIPE</u>`** via `lbn` (`0` = `EXPEL`: evacuates gas **and** sets `Open = 1` to dump ores/reagents; `1` = `PURGE`: evacuates gas only with `Open = 0`; `2`–`11` = Active Smelt with `Open = 0`), plus **`SW_EJECT`** (`d5`, Lever / `Kit (Logic Switch)`, guarded by `bdns`) OR'd into `Open` so finished ingots can be dumped between loads without purging hot gas. Forces `s furnace On 1` every tick, gates **`<u>PR_HOT</u>`** (`PA_DISP_HOT ≥ 2,200 K`) and **`<u>PR_COLD</u>`** (`0 < PA_DISP_COLD ≤ 300 K`) to prevent trapping wrong-temp `N2` in the `10 L` plugs, checks **`PA_STUB_HOT`** Pressure (`≥ 2,000 kPa`) **and** Temperature (`> rTgtTemp`) with fallback to `CH4`/`O2` when unavailable, floors the `need_heat` combustion ceiling at `0.5 * rTgtPress`, and runs `cold_spark` (`s furnace Activate 1` when `rCurTemp < 573.15 K` and `rCurPress >= 50 kPa`) for enclosed cold starts (`Activate` is igniter spark only, not ingot eject). Actively regulates within **`± 12.5 K`** / **`-125 kPa` to `+250 kPa`** and trims over-pressure above **`+250 kPa`** with `F_PUMP`. No LED writes.
3. **`AF_Status_Displays.ic10` (`IC_AF_LED`, `111` lines — Furnace Status Values & Color Monitor):**
   * Reads **`AF`** (`d0`), **`<u>MEM_TGT_TEMP</u>`**, **`<u>MEM_TGT_PRESS</u>`**, and **`<u>MEM_SEL_RECIPE</u>`**.
   * Writes **`<u>LED_PREP</u>` `Color` only**: **Red (`Color = 4`)** in `EXPEL` (`0`), **White (`Color = 6`)** in `PURGE` (`1`), **Green (`Color = 2`)** when neither gauge is Red (**`≤ ± 21.25 K`** and **`≤ ± 212.5 kPa`**), or **Yellow (`Color = 5`)** while conditioning.
   * Writes **`<u>LED_TEMP</u>`** (`Mode = 0` `K`) and **`<u>LED_PRESS</u>`** (`Mode = 0` `kPa`): **White (`Color = 6`)** in `EXPEL`/`PURGE`, **Green (`Color = 2`)** within `50%` of `±` from target (**`≤ ± 12.5 K`** / **`≤ ± 125 kPa`**), **Yellow (`Color = 5`)** between `50%` and `85%` (**`12.5–21.25 K`** / **`125–212.5 kPa`**), and **Red (`Color = 4`)** within `15%` of edge or outside (**`> ± 21.25 K`** / **`> ± 212.5 kPa`**).
4. **`AF_Contents_Display.ic10` (`IC_AF_STATUS`, `109` lines — Contents, Ready State & Chute Diverter):**
   * Reads **`AF`** (`d0`: `RecipeHash`, `Reagents`), **`<u>MEM_SEL_RECIPE</u>`**, and **`CHUTE_DIV`** (`d1`, Chute Digital Flip Flop Splitter, guarded by `bdns`).
   * Sets `SettingOutput = 0` (disables auto-flip) and diverts incoming ore to the output chute (`Mode = 1`) whenever `EXPEL` (`0`) is active (`Mode = 0` straight to `AF` otherwise), with a `6`-tick (`~3 s`) `Occupied` hold timer.
   * Drives **`<u>LED_FURN_STATE</u>`** (`Mode = 10`: `EXPEL`/`READY`/`MELT`/`EMPTY`), **`<u>LED_REAGENTS</u>`** (`Mode = 0`: live total `Reagents` in `AF`), and **`<u>LED_CHUTE</u>`** (`Mode = 10`: `DIVERT`/`ORE`/`CLEAR`).
5. **`AF_Manifold_Guard.ic10` (`IC_GRD`, `58` lines — Input Manifold Safety Lockout):**
   * Monitors `PA_AF_IN` (`d0`) and slams `VALVE_O2` (`d1`), `VALVE_CH4` (`d2`), `VALVE_H2` (`d3`), and `VALVE_N2O` (`d4`) shut if fuel (`CH4`/`H2`) and oxidizer (`O2`/`N2O`) coexist inside `AF_IN` above `300 K`.
6. **`Gas_Telemetry_Displays.ic10` (`IC_TELEM`, `86` lines — Non-Furnace Tank & Room Telemetry):**
   * Broadcasts `TotalMoles` (`Mode = 13` `mol` unit display) from 9 dedicated Green-network Pipe Analyzers (`<u>PA_DISP_*</u>`) to 9 pairs of identically labelled Medium LED Displays (`<u>LED_GAS_*</u>` — 1 set outside by the tank bank, 1 set inside the furnace control room) so stored gas inventory is visible regardless of Small vs. Large tank size.
   * Reads `GAS_SENSOR_CHAMBER` (`d0`) inside the welded furnace room and drives **`<u>LED_ROOM_PRESS</u>`** (`Mode = 14` `Pa`, Green inside `95–110 kPa`) and **`<u>LED_ROOM_TEMP</u>`** (`Mode = 4` `°C`, Green `≤ 40 °C`).

---

## Alloy Dial (`DIAL_RECIPE`, `Mode = 11`) Lookup Table (`0`–`11`)

The complete `F1`-verified recipe table (exact `F1` windows, midpoint targets, ore ratios, and `± 25 K` / `± 250 kPa` color bands) lives in **[AlloyRecipes.md](./AlloyRecipes.md)** and must stay in sync with the 36-slot stack lookup table in [AF_UI_Controller.ic10](./AF_UI_Controller.ic10).

---

## Pinouts & Labeller Setup (`XFMR_4` — Green Domain)

### 1. `IC_UI` (`AF_UI_Controller.ic10`) Pinout
| Pin / Label | Diagram Tag | Device Type | Role |
  | :--- | :--- | :--- | :--- |
  | **`d0`** | `DIAL_RECIPE` | Logic Dial (`Kit (Logic I/O)`, **`Mode = 11`**) | Selects alloy preview `0`–`11` (`0` = Expel, `1` = Purge, `2`–`11` = Alloys). |
  | **Label `<u>BTN_CONFIRM</u>`** | `BTN_CONFIRM` | **Important Button** (`StructureEmergencyButton`, `1668452680`) | Read via `lbn`; confirms `DIAL_RECIPE`, updating `<u>LED_PREP</u>` hash and writing targets to Logic Memory. |
  | **Label `<u>MEM_TGT_TEMP</u>`** | `MEM_TGT_TEMP` | Logic Memory (`Kit (Logic Memory)`) | Stores confirmed target Kelvin temperature (`0` for Expel/Purge). |
  | **Label `<u>MEM_TGT_PRESS</u>`** | `MEM_TGT_PRESS` | Logic Memory (`Kit (Logic Memory)`) | Stores confirmed target kPa pressure (`0` for Expel/Purge). |
  | **Label `<u>MEM_SEL_RECIPE</u>`** | `MEM_SEL_RECIPE` | Logic Memory (`Kit (Logic Memory)`) | Stores confirmed recipe ID (`0`–`11`; boots to `1` = `PURGE`). |
  | **Label `<u>LED_PREVIEW</u>`** | `LED_PREVIEW` | **Medium LED Display** (`2x Kit (Console)`, `Mode = 10`) | Displays current `DIAL_RECIPE` label (`STR(...)`, max 6 chars: `EXPEL`, `PURGE`–`STELLT`), Green if matching active or Yellow if unconfirmed. |
  | **Label `<u>LED_PREP</u>`** | `LED_PREP` | **Medium LED Display** (`2x Kit (Console)`, `Mode = 10`) | Writes `On`, `Mode = 10`, and `Setting` packed ASCII `STR(...)` value only (`IC_AF_LED` owns `Color`). |

### 2. `IC_FURN` (`AF_Furnace_Controller.ic10`) Pinout
| Pin / Label | Diagram Tag | Device Type | Role |
  | :--- | :--- | :--- | :--- |
  | **`d0`** | `AF` | Advanced Furnace *(2-Port)* | Forces `On = 1`, reads `Temperature`/`Pressure`, sets `SettingInput`/`SettingOutput`/`Open` (`1` in `EXPEL` or when `SW_EJECT` is On), and triggers `Activate` (`cold_spark` ignition only). |
  | **`d1`** | `VALVE_CH4` | Digital Valve | Injects `10 L` `CH4` slugs for combustion heating (`2:1` `O2:CH4`). |
  | **`d2`** | `VALVE_O2` | Digital Valve | Injects `10 L` `O2` slugs paired with `VALVE_CH4`. |
  | **`d3`** | `VALVE_N2_HOT` | Digital Valve | Injects `10 L` `≥ 2,447.5 K` `N2_HOT` slugs to raise temp/pressure safely without fuel. |
  | **`d4`** | `VALVE_N2_COLD` | Digital Valve | Injects `10 L` `~18 °C` `N2_COLD` slugs to cool excess temperature while holding pressure. |
  | **`d5`** | `SW_EJECT` | Lever (`Kit (Logic Switch)`) | Reads `Setting` (guarded by `bdns`); OR'd with `EXPEL` (`0`) to hold `Open = 1` and dump ingots without purging gas. |
  | **Label `<u>MEM_TGT_TEMP</u>`** | `MEM_TGT_TEMP` | Logic Memory | Read via `lbn` for target Kelvin temperature. |
  | **Label `<u>MEM_TGT_PRESS</u>`** | `MEM_TGT_PRESS` | Logic Memory | Read via `lbn` for target kPa pressure. |
  | **Label `<u>MEM_SEL_RECIPE</u>`** | `MEM_SEL_RECIPE` | Logic Memory | Read via `lbn` (`0` = `EXPEL` opens mould `Open = 1`; `1` = `PURGE` keeps `Open = 0`). |
  | **Label `<u>PA_STUB_*</u>`** | `PA_STUB_O2` / `CH4` / `HOT` / `COLD` | 4x Pipe Analyzers *(on `10 L` stubs)* | Read via `lbn` to verify each `10 L` stub is `≥ 2,000 kPa` (and `PA_STUB_HOT` Temp `> rTgtTemp` for heating; else falls back to `CH4`/`O2`). |
  | **Label `<u>PR_HOT</u>` / `<u>PR_COLD</u>`** | `PR_HOT` / `PR_COLD` | 2x Pressure Regulators | Gated automatically via `sbn`: `PR_HOT` On when `PA_DISP_HOT ≥ 2,200 K`; `PR_COLD` On when `0 < PA_DISP_COLD ≤ 300 K`. |
  | **Label `<u>F_PUMP</u>`** | `F_PUMP` | Turbo Volume Pump (`100 L`) | Evacuates furnace exhaust during Expel (`0`), Purge (`1`), or over-pressure trim (`> +250 kPa`). |

### 3. `IC_AF_LED` (`AF_Status_Displays.ic10`) Pinout
| Pin / Label | Diagram Tag | Device Type | Role |
  | :--- | :--- | :--- | :--- |
  | **`d0`** | `AF` | Advanced Furnace *(2-Port)* | Reads live `Temperature` (`K`) and `Pressure` (`kPa`). |
  | **Label `<u>MEM_TGT_TEMP</u>`** | `MEM_TGT_TEMP` | Logic Memory | Read via `lbn` for target Kelvin temperature. |
  | **Label `<u>MEM_TGT_PRESS</u>`** | `MEM_TGT_PRESS` | Logic Memory | Read via `lbn` for target kPa pressure. |
  | **Label `<u>MEM_SEL_RECIPE</u>`** | `MEM_SEL_RECIPE` | Logic Memory | Read via `lbn` (`0` = Expel -> **Red** `LED_PREP`, White gauges; `1` = Purge -> White on all 3). |
  | **Label `<u>LED_PREP</u>`** | `LED_PREP` | **Medium LED Display** (`2x Kit (Console)`, `Mode = 10`) | Writes **`Color` only**: Red (`4`) in Expel, White (`6`) in Purge, Green (`2`) inside `±21.25 K` & `±212.5 kPa`, Yellow (`5`) conditioning. |
  | **Label `<u>LED_TEMP</u>`** | `LED_TEMP` | **Medium LED Display** (`2x Kit (Console)`, `Mode = 0`) | Live Kelvin gauge (`±25 K`): White (`6`) Purge, Green (`2`) `≤ ±12.5 K`, Yellow (`5`) `12.5–21.25 K`, Red (`4`) `> ±21.25 K`. |
  | **Label `<u>LED_PRESS</u>`** | `LED_PRESS` | **Medium LED Display** (`2x Kit (Console)`, `Mode = 0`) | Live kPa gauge (`±250 kPa`): White (`6`) Purge, Green (`2`) `≤ ±125 kPa`, Yellow (`5`) `125–212.5 kPa`, Red (`4`) `> ±212.5 kPa`. |

### 4. `IC_AF_STATUS` (`AF_Contents_Display.ic10`) Pinout
| Pin / Label | Diagram Tag | Device Type | Role |
  | :--- | :--- | :--- | :--- |
  | **`d0`** | `AF` | Advanced Furnace *(2-Port)* | Reads `RecipeHash` (`!= 0` = ready) and `Reagents` (live total ore/reagent count). |
  | **`d1`** | `CHUTE_DIV` | Chute Digital Flip Flop Splitter | Optional (`bdns`); sets `SettingOutput = 0`, `Mode = 0` (to `AF`) or `1` (divert on `EXPEL`), and reads slot `0` `Occupied` (`3 s` hold). |
  | **Label `<u>MEM_SEL_RECIPE</u>`** | `MEM_SEL_RECIPE` | Logic Memory | Read via `lbn` (`0` = `EXPEL` diverts chute & shows `EXPEL` / `DIVERT`). |
  | **Label `<u>LED_FURN_STATE</u>`** | `LED_FURN_STATE` | **Medium LED Display** (`2x Kit (Console)`, `Mode = 10`) | Shows `EXPEL` (**Red**), `READY` (**Green**), `MELT` (**Yellow**), or `EMPTY` (**White**). |
  | **Label `<u>LED_REAGENTS</u>`** | `LED_REAGENTS` | **Medium LED Display** (`2x Kit (Console)`, `Mode = 0`) | Live total `Reagents` inside `AF` (**White** `0`, **Yellow** melting, **Green** `READY`). |
  | **Label `<u>LED_CHUTE</u>`** | `LED_CHUTE` | **Medium LED Display** (`2x Kit (Console)`, `Mode = 10`) | Shows `DIVERT` (**Red**), `ORE` (**Yellow**, `3 s` hold), or `CLEAR` (**Green**). |

### 5. `IC_TELEM` (`Gas_Telemetry_Displays.ic10`) Pinout *(Non-Furnace Storage & Room Telemetry)*
| Pin / Label | Diagram Tag | Device Type | Role |
  | :--- | :--- | :--- | :--- |
  | **`d0`** | `GAS_SENSOR_CHAMBER` | Gas Sensor *(inside welded furnace chamber)* | Reads live furnace room `Pressure` (`100–105 kPa`) and `Temperature` (`≤ 313.15 K`). |
  | **Labels `<u>PA_DISP_*</u>` (9x)** | `PA_DISP_N2`, `HOT`, `COLD`, `O2`, `H2`, `CH4`, `N2O`, `CO2`, `POL` | 9x Pipe Analyzers *(on `XFMR_4` Green)* | Dedicated Green-network analyzers reading `TotalMoles` on each of the 9 tank headers. |
  | **Labels `<u>LED_GAS_*</u>` (18x)** | `LED_GAS_N2`, `HOT`, `COLD`, `O2`, `H2`, `CH4`, `N2O`, `CO2`, `POL` | 18x Medium LED Displays *(2x per gas, `Mode = 13` `mol`)* | Twin displays per gas (1 set at tank bank + 1 set in control room) updated simultaneously via `sbn`. |
  | **Label `<u>LED_ROOM_PRESS</u>`** | `LED_ROOM_PRESS` | Medium LED Display (`Mode = 14` `Pa`) | Control room gauge showing welded furnace chamber pressure (**Green** `95–110 kPa`, **Yellow** `80–95` / `110–120 kPa`, **Red** outside). |
  | **Label `<u>LED_ROOM_TEMP</u>`** | `LED_ROOM_TEMP` | Medium LED Display (`Mode = 4` `°C`) | Control room gauge showing welded furnace chamber temperature (**Green** `≤ 40 °C`, **Yellow** `40–60 °C`, **Red** `> 60 °C`). |

---

### Must Start `On` Checklist (`XFMR_4` — Green Domain)
None of the `XFMR_4` scripts power on these devices automatically — verify they are switched **`On`** before smelting:
* **IC Housings (5x):** `IC_UI`, `IC_FURN`, `IC_AF_LED`, `IC_GRD`, `IC_TELEM`.
* **Manifold Pressure Regulators (6x):** `PR_O2`, `PR_CH4`, `PR_H2`, `PR_HOT`, `PR_COLD` (`2,500–5,000 kPa`), `PR_N2O` (`1,200 kPa`) — required to pre-charge the `10 L` stubs `≥ 2,000 kPa`.
* **Pipe Analyzers (14x):** `PA_STUB_O2`, `PA_STUB_CH4`, `PA_STUB_HOT`, `PA_STUB_COLD`, `PA_AF_IN`, and all 9 `PA_DISP_*`.
* **Chamber Sensor (1x):** `GAS_SENSOR_CHAMBER`.
* **Controlled automatically by scripts (do not need manual `On`):** `AF` (now forced `On = 1` by `IC_FURN`), `PR_HOT`/`PR_COLD`, `VALVE_CH4`/`O2`/`N2_HOT`/`N2_COLD`, `F_PUMP`, `CHUTE_DIV`, and all 27 Medium LED Displays.
* **Cold-start ore note:** Because `cold_spark` triggers `s furnace Activate 1` while `< 573.15 K` (and `≥ 50 kPa`), drop ores **after** ignition clears cold start (or when `LED_PREP` turns **Green**).

---

## `IC_UI` (`AF_UI_Controller.ic10`) State Diagram & Reference

Because `AF_UI_Controller.ic10` is compacted to `92` lines using inline registers and a stack lookup table (with `LED_PREP` color moved to `IC_AF_LED`), this diagram and table map its exact runtime flow and memory layout.

### Runtime State Diagram

```mermaid
stateDiagram-v2
    [*] --> Boot
    state "Boot Init (r1=1 PURGE, r3=0, sp=0; push 36-slot stack table; MEM_SEL=1)" as Boot
    Boot --> MainLoop

    state MainLoop {
        [*] --> ReadInputs
        state "Read d0 (clamp 0..11 -> r0) & BTN_CONFIRM (-> r2)" as ReadInputs
        state "Update LED_PREVIEW (stack[r0+24]; Green 2 if r0==r1 else Yellow 5)" as UpdatePreview
        state "CheckConfirm (rising edge: r2 != 0 and r3 == 0)" as CheckConfirm
        state "CommitRecipe (r1=r0; r4=stack[r1]; r5=stack[r1+12]; write 3 MEM chips)" as CommitRecipe
        state "SavePrevBtn (r3=r2; lookup active hash stack[r1+24])" as SavePrevBtn
        state "Write LED_PREP (On/Mode=10/Setting only; IC_AF_LED owns Color)" as WritePrep

        ReadInputs --> UpdatePreview
        UpdatePreview --> CheckConfirm
        CheckConfirm --> CommitRecipe: Pressed (rising edge)
        CheckConfirm --> SavePrevBtn: Idle or held
        CommitRecipe --> SavePrevBtn
        SavePrevBtn --> WritePrep
        WritePrep --> [*]
    }

    MainLoop --> MainLoop: yield (next tick)
```

### Stack Lookup Layout (`get rX db idx`, 0-based)
* **Indices `0..11`:** Target Temperature in `K` (`0` = Expel, `1` = Purge through `11` = Stellite)
* **Indices `12..23`:** Target Pressure in `kPa` (`recipeId + 12`)
* **Indices `24..35`:** `Mode = 10` Alloy Name `STR("...")` octet-packed ASCII (max `6` chars, `recipeId + 24`)

### Register Map
| Register | Purpose |
| :--- | :--- |
| **`r0`** | Clamped dial value (`0..11` from `d0`) |
| **`r1`** | Confirmed active recipe ID (`0..11`, boots to `1` = `PURGE`) |
| **`r2` / `r3`** | Current / previous `BTN_CONFIRM` state (rising-edge detect) |
| **`r4` / `r5`** | Target Temperature (`K`) / Target Pressure (`kPa`) |
| **`r11` / `r12` / `r13`** | LED target name hash / string hash value / preview color code |
| **`r14`** | Scratch (stack index offset & preview match flag) |

---

## Segregated `XFMR_4` (Green) Architecture & Line Budget

### Can `Gas_Telemetry_Displays.ic10` Also Handle Furnace LED Colors?
**No** — adding both the 9 twin `Pressure` (`Mode = 14` `Pa`) displays **and** furnace LED color monitoring (`LED_PREP`, `LED_TEMP`, `LED_PRESS` + `MEM_TGT_*` + `AF` + 3 color bands) exceeds the `115`-line target (`119`-line in-game cap) and mixes unrelated storage telemetry with furnace control:

| Configuration | Estimated Lines | Fits `≤ 115`? | Notes |
| :--- | :---: | :---: | :--- |
| Current `Gas_Telemetry_Displays.ic10` *(9 `mol` + 2 room)* | `86` | Yes | Verified working in-game (unchanged). |
| + 9 `Pa` displays *(uncompacted, 3 lines each)* | `~114` | Barely | Zero headroom left for furnace color bands. |
| + 9 `Pa` displays *(compacted stack loop)* | `~80–90` | Yes | Fits `mol` + `Pa` + room gauges on **1 chip**, *no furnace logic*. |
| + 9 `Pa` displays + Furnace LED colors *(compacted)* | `~115–125+` | **No / Risky** | Exceeds target cap and couples storage telemetry to furnace control. |

**Implemented Split:** Added **`IC_AF_LED` (`AF_Status_Displays.ic10`, `111` lines)** and **`IC_AF_STATUS` (`AF_Contents_Display.ic10`, `109` lines)** so every furnace controller stays single-purpose and cleanly under `115` lines (`IC_UI` `92`, `IC_FURN` `115`, `IC_AF_LED` `111`, `IC_AF_STATUS` `109`, `IC_GRD` `58`).

### Active Role Split (`XFMR_4` — Green Network)

#### Furnace Control Scripts (5 Chips)
| Housing / Script | Lines | Single Responsibility | Pins / Labels |
| :--- | :---: | :--- | :--- |
| **`IC_UI`** (`AF_UI_Controller.ic10`) | `92` | Alloy selection (`0`=`EXPEL`, `1`=`PURGE`, `2`–`11`=Alloys), preview text, confirm button (`StructureEmergencyButton`), and Memory writer | `d0 = DIAL_RECIPE` (`Mode = 11`); `BTN_CONFIRM`, `MEM_TGT_TEMP`, `MEM_TGT_PRESS`, `MEM_SEL_RECIPE`, `LED_PREVIEW` (`Setting` + `Color`), `LED_PREP` (`Setting` hash only) |
| **`IC_FURN`** (`AF_Furnace_Controller.ic10`) | `115` | Closed-loop temp/pressure regulation, `On = 1`, `PA_STUB_HOT` temp check, `PR_HOT`/`PR_COLD` gating, `cold_spark`, `EXPEL`/`PURGE`, and `SW_EJECT` lever | `d0 = AF`, `d1 = VALVE_CH4`, `d2 = VALVE_O2`, `d3 = VALVE_N2_HOT`, `d4 = VALVE_N2_COLD`, `d5 = SW_EJECT`; `MEM_TGT_TEMP`, `MEM_TGT_PRESS`, `MEM_SEL_RECIPE`, `PA_STUB_*`, `PA_DISP_HOT`/`COLD`, `PR_HOT`/`COLD`, `F_PUMP` |
| **`IC_AF_LED`** (`AF_Status_Displays.ic10`) | `111` | All furnace status values & colors (`LED_PREP` color + `LED_TEMP` & `LED_PRESS` value/color) | `d0 = AF`; `MEM_TGT_TEMP`, `MEM_TGT_PRESS`, `MEM_SEL_RECIPE`, `LED_PREP` (`Color` only), `LED_TEMP` (`Setting` + `Color`), `LED_PRESS` (`Setting` + `Color`) |
| **`IC_AF_STATUS`** (`AF_Contents_Display.ic10`) *(New)* | `109` | Contents/ready state, `CHUTE_DIV` flip-flop diverter (`EXPEL` bypass), and chute ore detect (`3 s` hold) | `d0 = AF`, `d1 = CHUTE_DIV`; `MEM_SEL_RECIPE`, `LED_FURN_STATE`, `LED_REAGENTS`, `LED_CHUTE` |
| **`IC_GRD`** (`AF_Manifold_Guard.ic10`) *(Existing)* | `58` | Input manifold auto-ignition safety lockout (slams fuel & oxidizer valves shut if fuel + oxidizer coexist `> 300 K`) | `d0 = PA_AF_IN`, `d1 = VALVE_O2`, `d2 = VALVE_CH4`, `d3 = VALVE_H2`, `d4 = VALVE_N2O`, `d5 = AF` *(configured & verified on standby)* |

> **No write conflict on `LED_PREP`:** `IC_UI` writes `LED_PREP` `On`, `Mode = 10`, and `Setting` (alloy string hash), while `IC_AF_LED` writes **only** `LED_PREP` `Color` (`Red` in `EXPEL`, `White` in `PURGE`, `Green` within `± 21.25 K` & `± 212.5 kPa`, `Yellow` while conditioning).

#### Non-Furnace Telemetry on the Shared `XFMR_4` (Green) Network
| Housing / Script | Est. Lines | Single Responsibility | Notes |
| :--- | :---: | :--- | :--- |
| **`IC_TELEM`** (`Gas_Telemetry_Displays.ic10`) | `86` *(current)* / `~80–90` *(with `Pa` stack loop)* | Pure tank inventory & welded chamber room gauges (**not** part of furnace control) | Either keep `IC_TELEM` untouched and add `IC_TELEM_PRESS` (`Gas_Pressure_Displays.ic10`) for the 9 twin `Pa` displays, **or** refactor into a stack loop to run both `mol` (`Mode = 13`) and `Pa` (`Mode = 14`) on 1 chip. |

### `IC_GRD` (`AF_Manifold_Guard.ic10`) Pinout *(Furnace Safety Interlock)*
| Pin | Diagram Tag | Device Type | Role |
| :--- | :--- | :--- | :--- |
| **`d0`** | `PA_AF_IN` | Pipe Analyzer | Reads `AF_IN` `Temperature`, `RatioMethane`, `RatioHydrogen`, `RatioOxygen`, and `RatioNitrousOxide`. |
| **`d1`** | `VALVE_O2` | Digital Valve | Slammed shut (`On = 0`) if fuel + oxidizer coexist `> 300 K`. |
| **`d2`** | `VALVE_CH4` | Digital Valve | Slammed shut (`On = 0`) if fuel + oxidizer coexist `> 300 K`. |
| **`d3`** | `VALVE_H2` | Digital Valve | Slammed shut (`On = 0`) if fuel + oxidizer coexist `> 300 K`. |
| **`d4`** | `VALVE_N2O` | Digital Valve | Slammed shut (`On = 0`) if fuel + oxidizer coexist `> 300 K`. |
| **`d5`** | `AF` | Advanced Furnace *(2-Port)* | Pinned on `IC_GRD` (currently unused by script logic; spare reference). |
