# Automated Advanced Furnace Controls, Memory Interface & Smelt Controllers

* **UI & Selection Script:** [AF_UI_Controller.ic10](./AF_UI_Controller.ic10) (`IC_UI`, `89` lines — Dial, Confirm Button, `LED_PREVIEW` & `LED_PREP` `STR(...)` Text)
* **Furnace Regulation Script:** [AF_Furnace_Controller.ic10](./AF_Furnace_Controller.ic10) (`IC_FURN`, `99` lines — Closed-Loop `± 25 K` / `± 250 kPa` Controller)
* **Furnace Status & Color Script:** [AF_Status_Displays.ic10](./AF_Status_Displays.ic10) (`IC_AF_LED`, `108` lines — `LED_PREP` Color, `LED_TEMP` & `LED_PRESS` Values/Colors)
* **Safety Watchdog Script:** [InputManifoldProtection.md](./InputManifoldProtection.md) (`IC_GRD` / `AF_Manifold_Guard.ic10`, `58` lines — Input Manifold Auto-Ignition Lockout)
* **Gas & Room Telemetry Script *(non-furnace, shares `XFMR_4` Green)*:** [Gas_Telemetry_Displays.ic10](./Gas_Telemetry_Displays.ic10) (`IC_TELEM`, `86` lines — Twin `TotalMoles` `Mode = 13` Gas Displays & Furnace Room Gauges)
* **Isolated Network:** Behind `XFMR_4` (`Transformer 4` — **Green** domain + **White** Data-Only port for `AF`) — see [New-Advanced-Furnace-Wiring.md](./New-Advanced-Furnace-Wiring.md)
* **Build Diagram:** [Subsystem 5: Furnace Injection Manifold & Telemetry](./Subsystem5-InjectionManifold.md)

---

## Overview & Modular Script Architecture
The three display-writing `XFMR_4` (**Green**) controllers (`IC_UI`, `IC_AF_LED`, and non-furnace `IC_TELEM`) target all three Medium LED Display variants (`StructureConsoleLED1x2Side`, `StructureConsoleLED1x2`, and `StructureConsoleLED1x2Back`) by exact Labeller name (`sbn`), so any mounting orientation works seamlessly. Furnace control is split across **4 single-purpose chips** (`IC_UI`, `IC_FURN`, `IC_AF_LED`, `IC_GRD`), while tank/room telemetry (`IC_TELEM`) remains separate on the same **Green** bus:

1. **`AF_UI_Controller.ic10` (`IC_UI`, `89` lines — Operator Controls & Alloy Selection):**
   * Reads **`DIAL_RECIPE`** (`d0`, `Mode = 10` for `0`–`10` including separate **Astroloy** `9` and **Stellite** `10`) and **`<u>BTN_CONFIRM</u>`** (`Logic Button`, read via `lbn`). No `AF` pin required.
   * Shows the unconfirmed dial selection in real time on **`<u>LED_PREVIEW</u>`** (`Mode = 10` string mode) in **Green (`Color = 2`)** when matching the active recipe or **Yellow (`Color = 5`)** while unconfirmed.
   * When **`<u>BTN_CONFIRM</u>`** is pressed, commits the confirmed recipe ID to **`<u>MEM_SEL_RECIPE</u>`**, writes target Kelvin temperature to **`<u>MEM_TGT_TEMP</u>`**, writes target kPa pressure to **`<u>MEM_TGT_PRESS</u>`**, and writes **`<u>LED_PREP</u>`**'s `On`, `Mode = 10`, and `Setting` packed ASCII `STR(...)` value (max `6` chars; leaving `Color` exclusively to `IC_AF_LED`).
2. **`AF_Furnace_Controller.ic10` (`IC_FURN`, `99` lines — Closed-Loop Temperature/Pressure Controller):**
   * Reads **`<u>MEM_TGT_TEMP</u>`** and **`<u>MEM_TGT_PRESS</u>`** via `lbn` (`0` = Purge/Idle; `> 0` = Active Smelt). Actively regulates within **`± 12.5 K`** / **`-125 kPa` to `+250 kPa`** (tightest alloy windows: `50 K` Hastelloy = `± 25 K`, `500 kPa` Inconel = `± 250 kPa`), trims over-pressure above **`+250 kPa`** with `F_PUMP`, and calls `Activate` once inside band. No LED writes.
3. **`AF_Status_Displays.ic10` (`IC_AF_LED`, `108` lines — Furnace Status Values & Color Monitor):**
   * Reads **`AF`** (`d0`), **`<u>MEM_TGT_TEMP</u>`**, **`<u>MEM_TGT_PRESS</u>`**, and **`<u>MEM_SEL_RECIPE</u>`**.
   * Writes **`<u>LED_PREP</u>` `Color` only**: **White (`Color = 6`)** in `PURGE`, **Green (`Color = 2`)** when neither gauge is Red (**`≤ ± 21.25 K`** and **`≤ ± 212.5 kPa`**), or **Yellow (`Color = 5`)** while conditioning.
   * Writes **`<u>LED_TEMP</u>`** (`Mode = 0` `K`) and **`<u>LED_PRESS</u>`** (`Mode = 0` `kPa`): **White (`Color = 6`)** in `PURGE`, **Green (`Color = 2`)** within `50%` of `±` from target (**`≤ ± 12.5 K`** / **`≤ ± 125 kPa`**), **Yellow (`Color = 5`)** between `50%` and `85%` (**`12.5–21.25 K`** / **`125–212.5 kPa`**), and **Red (`Color = 4`)** within `15%` of edge or outside (**`> ± 21.25 K`** / **`> ± 212.5 kPa`**).
4. **`AF_Manifold_Guard.ic10` (`IC_GRD`, `58` lines — Input Manifold Safety Lockout):**
   * Monitors `PA_AF_IN` (`d0`) and slams `VALVE_O2` (`d1`), `VALVE_CH4` (`d2`), `VALVE_H2` (`d3`), and `VALVE_N2O` (`d4`) shut if fuel (`CH4`/`H2`) and oxidizer (`O2`/`N2O`) coexist inside `AF_IN` above `300 K`.
5. **`Gas_Telemetry_Displays.ic10` (`IC_TELEM`, `86` lines — Non-Furnace Tank & Room Telemetry):**
   * Broadcasts `TotalMoles` (`Mode = 13` `mol` unit display) from 9 dedicated Green-network Pipe Analyzers (`<u>PA_DISP_*</u>`) to 9 pairs of identically labelled Medium LED Displays (`<u>LED_GAS_*</u>` — 1 set outside by the tank bank, 1 set inside the furnace control room) so stored gas inventory is visible regardless of Small vs. Large tank size.
   * Reads `GAS_SENSOR_CHAMBER` (`d0`) inside the welded furnace room and drives **`<u>LED_ROOM_PRESS</u>`** (`Mode = 14` `Pa`, Green inside `95–110 kPa`) and **`<u>LED_ROOM_TEMP</u>`** (`Mode = 4` `°C`, Green `≤ 40 °C`).

---

## Alloy Dial (`DIAL_RECIPE`, `Mode = 10`) Lookup Table (`0`–`10`)

The complete `F1`-verified recipe table (exact `F1` windows, midpoint targets, ore ratios, and `± 25 K` / `± 250 kPa` color bands) lives in **[AlloyRecipes.md](./AlloyRecipes.md)** and must stay in sync with the 33-slot stack lookup table in [AF_UI_Controller.ic10](./AF_UI_Controller.ic10).

---

## Pinouts & Labeller Setup (`XFMR_4` — Green Domain)

### 1. `IC_UI` (`AF_UI_Controller.ic10`) Pinout
| Pin / Label | Diagram Tag | Device Type | Role |
  | :--- | :--- | :--- | :--- |
  | **`d0`** | `DIAL_RECIPE` | Logic Dial (`Kit (Logic I/O)`, `Mode = 10`) | Selects alloy preview `0`–`10` (`0` = Purge, `1`–`10` = Alloys). |
  | **Label `<u>BTN_CONFIRM</u>`** | `BTN_CONFIRM` | Logic Button (`Kit (Logic I/O)`) | Read via `lbn`; confirms `DIAL_RECIPE`, updating `<u>LED_PREP</u>` hash and writing targets to Logic Memory. |
  | **Label `<u>MEM_TGT_TEMP</u>`** | `MEM_TGT_TEMP` | Logic Memory (`Kit (Logic Memory)`) | Stores confirmed target Kelvin temperature (`0` for Purge). |
  | **Label `<u>MEM_TGT_PRESS</u>`** | `MEM_TGT_PRESS` | Logic Memory (`Kit (Logic Memory)`) | Stores confirmed target kPa pressure (`0` for Purge). |
  | **Label `<u>MEM_SEL_RECIPE</u>`** | `MEM_SEL_RECIPE` | Logic Memory (`Kit (Logic Memory)`) | Stores confirmed recipe ID (`0`–`10`). |
  | **Label `<u>LED_PREVIEW</u>`** | `LED_PREVIEW` | **Medium LED Display** (`2x Kit (Console)`, `Mode = 10`) | Displays current `DIAL_RECIPE` alloy label (`STR(...)`, max 6 chars: `PURGE`–`STELLT`), Green if matching active or Yellow if unconfirmed. |
  | **Label `<u>LED_PREP</u>`** | `LED_PREP` | **Medium LED Display** (`2x Kit (Console)`, `Mode = 10`) | Writes `On`, `Mode = 10`, and `Setting` packed ASCII `STR(...)` value only (`IC_AF_LED` owns `Color`). |

### 2. `IC_FURN` (`AF_Furnace_Controller.ic10`) Pinout
| Pin / Label | Diagram Tag | Device Type | Role |
  | :--- | :--- | :--- | :--- |
  | **`d0`** | `AF` | Advanced Furnace *(2-Port)* | Reads `Temperature`/`Pressure`, sets `SettingInput`/`SettingOutput`, and triggers `Activate` when inside target band. |
  | **`d1`** | `VALVE_CH4` | Digital Valve | Injects `10 L` `CH4` slugs for combustion heating (`2:1` `O2:CH4`). |
  | **`d2`** | `VALVE_O2` | Digital Valve | Injects `10 L` `O2` slugs paired with `VALVE_CH4`. |
  | **`d3`** | `VALVE_N2_HOT` | Digital Valve | Injects `10 L` `≥ 2,447.5 K` `N2_HOT` slugs to raise temp/pressure safely without fuel. |
  | **`d4`** | `VALVE_N2_COLD` | Digital Valve | Injects `10 L` `~18 °C` `N2_COLD` slugs to cool excess temperature while holding pressure. |
  | **Label `<u>MEM_TGT_TEMP</u>`** | `MEM_TGT_TEMP` | Logic Memory | Read via `lbn` for target Kelvin temperature. |
  | **Label `<u>MEM_TGT_PRESS</u>`** | `MEM_TGT_PRESS` | Logic Memory | Read via `lbn` for target kPa pressure. |
  | **Label `<u>PA_STUB_*</u>`** | `PA_STUB_O2` / `CH4` / `HOT` / `COLD` | 4x Pipe Analyzers *(on `10 L` stubs)* | Read via `lbn` to verify each `10 L` stub is pre-charged `≥ 2,000 kPa` before opening its valve. |
  | **Label `<u>F_PUMP</u>`** | `F_PUMP` | Turbo Volume Pump (`100 L`) | Evacuates furnace exhaust during Purge (`0`) or over-pressure trim (`> +250 kPa`). |

### 3. `IC_AF_LED` (`AF_Status_Displays.ic10`) Pinout
| Pin / Label | Diagram Tag | Device Type | Role |
  | :--- | :--- | :--- | :--- |
  | **`d0`** | `AF` | Advanced Furnace *(2-Port)* | Reads live `Temperature` (`K`) and `Pressure` (`kPa`). |
  | **Label `<u>MEM_TGT_TEMP</u>`** | `MEM_TGT_TEMP` | Logic Memory | Read via `lbn` for target Kelvin temperature. |
  | **Label `<u>MEM_TGT_PRESS</u>`** | `MEM_TGT_PRESS` | Logic Memory | Read via `lbn` for target kPa pressure. |
  | **Label `<u>MEM_SEL_RECIPE</u>`** | `MEM_SEL_RECIPE` | Logic Memory | Read via `lbn` (`0` = Purge -> White on all 3 displays). |
  | **Label `<u>LED_PREP</u>`** | `LED_PREP` | **Medium LED Display** (`2x Kit (Console)`, `Mode = 10`) | Writes **`Color` only**: White (`6`) in Purge, Green (`2`) inside `±21.25 K` & `±212.5 kPa`, Yellow (`5`) conditioning. |
  | **Label `<u>LED_TEMP</u>`** | `LED_TEMP` | **Medium LED Display** (`2x Kit (Console)`, `Mode = 0`) | Live Kelvin gauge (`±25 K`): White (`6`) Purge, Green (`2`) `≤ ±12.5 K`, Yellow (`5`) `12.5–21.25 K`, Red (`4`) `> ±21.25 K`. |
  | **Label `<u>LED_PRESS</u>`** | `LED_PRESS` | **Medium LED Display** (`2x Kit (Console)`, `Mode = 0`) | Live kPa gauge (`±250 kPa`): White (`6`) Purge, Green (`2`) `≤ ±125 kPa`, Yellow (`5`) `125–212.5 kPa`, Red (`4`) `> ±212.5 kPa`. |

### 4. `IC_TELEM` (`Gas_Telemetry_Displays.ic10`) Pinout *(Non-Furnace Storage & Room Telemetry)*
| Pin / Label | Diagram Tag | Device Type | Role |
  | :--- | :--- | :--- | :--- |
  | **`d0`** | `GAS_SENSOR_CHAMBER` | Gas Sensor *(inside welded furnace chamber)* | Reads live furnace room `Pressure` (`100–105 kPa`) and `Temperature` (`≤ 313.15 K`). |
  | **Labels `<u>PA_DISP_*</u>` (9x)** | `PA_DISP_N2`, `HOT`, `COLD`, `O2`, `H2`, `CH4`, `N2O`, `CO2`, `POL` | 9x Pipe Analyzers *(on `XFMR_4` Green)* | Dedicated Green-network analyzers reading `TotalMoles` on each of the 9 tank headers. |
  | **Labels `<u>LED_GAS_*</u>` (18x)** | `LED_GAS_N2`, `HOT`, `COLD`, `O2`, `H2`, `CH4`, `N2O`, `CO2`, `POL` | 18x Medium LED Displays *(2x per gas, `Mode = 13` `mol`)* | Twin displays per gas (1 set at tank bank + 1 set in control room) updated simultaneously via `sbn`. |
  | **Label `<u>LED_ROOM_PRESS</u>`** | `LED_ROOM_PRESS` | Medium LED Display (`Mode = 14` `Pa`) | Control room gauge showing welded furnace chamber pressure (**Green** `95–110 kPa`, **Yellow** `80–95` / `110–120 kPa`, **Red** outside). |
  | **Label `<u>LED_ROOM_TEMP</u>`** | `LED_ROOM_TEMP` | Medium LED Display (`Mode = 4` `°C`) | Control room gauge showing welded furnace chamber temperature (**Green** `≤ 40 °C`, **Yellow** `40–60 °C`, **Red** `> 60 °C`). |

---

## `IC_UI` (`AF_UI_Controller.ic10`) State Diagram & Reference

Because `AF_UI_Controller.ic10` is compacted to `89` lines using inline registers and a stack lookup table (with `LED_PREP` color moved to `IC_AF_LED`), this diagram and table map its exact runtime flow and memory layout.

### Runtime State Diagram

```mermaid
stateDiagram-v2
    [*] --> Boot
    state "Boot Init (r1=0, r3=0, sp=0; push 33-slot stack table; zero 3 MEM chips)" as Boot
    Boot --> MainLoop

    state MainLoop {
        [*] --> ReadInputs
        state "Read d0 (clamp 0..10 -> r0) & BTN_CONFIRM (-> r2)" as ReadInputs
        state "Update LED_PREVIEW (stack[r0+22]; Green 2 if r0==r1 else Yellow 5)" as UpdatePreview
        state "CheckConfirm (rising edge: r2 != 0 and r3 == 0)" as CheckConfirm
        state "CommitRecipe (r1=r0; r4=stack[r1]; r5=stack[r1+11]; write 3 MEM chips)" as CommitRecipe
        state "SavePrevBtn (r3=r2; lookup active hash stack[r1+22])" as SavePrevBtn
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
* **Indices `0..10`:** Target Temperature in `K` (`0` = Purge through `10` = Stellite)
* **Indices `11..21`:** Target Pressure in `kPa` (`recipeId + 11`)
* **Indices `22..32`:** `Mode = 10` Alloy Name `STR("...")` octet-packed ASCII (max `6` chars, `recipeId + 22`)

### Register Map
| Register | Purpose |
| :--- | :--- |
| **`r0`** | Clamped dial value (`0..10` from `d0`) |
| **`r1`** | Confirmed active recipe ID (`0..10`) |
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

**Implemented Split:** Added **1 new IC10 housing (`IC_AF_LED` — `AF_Status_Displays.ic10`, `108` lines)** dedicated to furnace status displays and colors. Removing LED display/color code from `AF_UI_Controller.ic10` (`89` lines) and `AF_Furnace_Controller.ic10` (`99` lines) makes every furnace controller single-purpose and comfortably under `115` lines.

### Active Role Split (`XFMR_4` — Green Network)

#### Furnace Control Scripts (4 Chips)
| Housing / Script | Lines | Single Responsibility | Pins / Labels |
| :--- | :---: | :--- | :--- |
| **`IC_UI`** (`AF_UI_Controller.ic10`) | `88` | Alloy selection, preview text, confirm button, and Memory writer (`d1` `AF` read & `LED_PREP` color removed) | `d0 = DIAL_RECIPE`; `BTN_CONFIRM`, `MEM_TGT_TEMP`, `MEM_TGT_PRESS`, `MEM_SEL_RECIPE`, `LED_PREVIEW` (`Setting` + `Color`), `LED_PREP` (`Setting` hash only) |
| **`IC_FURN`** (`AF_Furnace_Controller.ic10`) | `99` | Pure closed-loop temp/pressure regulation (`LED_TEMP` / `LED_PRESS` removed) | `d0 = AF`, `d1 = VALVE_CH4`, `d2 = VALVE_O2`, `d3 = VALVE_N2_HOT`, `d4 = VALVE_N2_COLD`; `MEM_TGT_TEMP`, `MEM_TGT_PRESS`, `PA_STUB_*`, `F_PUMP` |
| **`IC_AF_LED`** (`AF_Status_Displays.ic10`) *(New)* | `108` | All furnace status values & colors (`LED_PREP` color + `LED_TEMP` & `LED_PRESS` value/color) | `d0 = AF`; `MEM_TGT_TEMP`, `MEM_TGT_PRESS`, `MEM_SEL_RECIPE`, `LED_PREP` (`Color` only), `LED_TEMP` (`Setting` + `Color`), `LED_PRESS` (`Setting` + `Color`) |
| **`IC_GRD`** (`AF_Manifold_Guard.ic10`) *(Existing)* | `58` | Input manifold auto-ignition safety lockout (slams fuel & oxidizer valves shut if fuel + oxidizer coexist `> 300 K`) | `d0 = PA_AF_IN`, `d1 = VALVE_O2`, `d2 = VALVE_CH4`, `d3 = VALVE_H2`, `d4 = VALVE_N2O`, `d5 = AF` *(configured & verified on standby)* |

> **No write conflict on `LED_PREP`:** `IC_UI` writes `LED_PREP` `On`, `Mode = 10`, and `Setting` (alloy string hash), while `IC_AF_LED` writes **only** `LED_PREP` `Color` (`White` in `PURGE`, `Green` within `± 21.25 K` & `± 212.5 kPa`, `Yellow` while conditioning).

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
