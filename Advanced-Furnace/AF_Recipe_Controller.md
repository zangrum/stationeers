# Automated Advanced Furnace Controls, Memory Interface & Smelt Controllers

* **UI & Display Script:** [AF_UI_Controller.ic10](./AF_UI_Controller.ic10) (`IC_UI` — Dial, Confirm Button, `LED_PREVIEW` & `LED_PREP`)
* **Furnace Regulation Script:** [AF_Furnace_Controller.ic10](./AF_Furnace_Controller.ic10) (`IC_FURN` — Closed-Loop `± 90 K` / `± 0.9 MPa` Controller, `LED_TEMP` & `LED_PRESS`)
* **Gas & Room Telemetry Script:** [Gas_Telemetry_Displays.ic10](./Gas_Telemetry_Displays.ic10) (`IC_TELEM` — Twin `TotalMoles` `Mode = 13` Gas Displays & Furnace Room Gauges)
* **Safety Watchdog Script:** [InputManifoldProtection.md](./InputManifoldProtection.md) (`IC_GRD` / `AF_Manifold_Guard.ic10`)
* **Isolated Network:** Behind `XFMR_4` (`Transformer 4` — **Green** domain + **White** Data-Only port for `AF`) — see [New-Advanced-Furnace-Wiring.md](./New-Advanced-Furnace-Wiring.md)
* **Build Diagram:** [Subsystem 5: Furnace Injection Manifold & Telemetry](./Subsystem5-InjectionManifold.md)

---

## Overview & Modular Script Architecture
All four `XFMR_4` (**Green**) controllers target all three Medium LED Display variants (`StructureConsoleLED1x2Side`, `StructureConsoleLED1x2`, and `StructureConsoleLED1x2Back`) by exact Labeller name (`sbn`), so any mounting orientation works seamlessly:

1. **`AF_UI_Controller.ic10` (`IC_UI` — Operator Controls & Alloy Name Displays):**
   * Reads **`DIAL_RECIPE`** (`d0`, `Mode = 10` for `0`–`10` including separate **Astroloy** `9` and **Stellite** `10`) and **`<u>BTN_CONFIRM</u>`** (`Logic Button`, read via `lbn`).
   * Shows the unconfirmed dial selection in real time on **`<u>LED_PREVIEW</u>`** (`Mode = 10` string mode) in **Cyan (`Color = 7`)** (or **Yellow** while unconfirmed vs. active).
   * When **`<u>BTN_CONFIRM</u>`** is pressed, commits the confirmed recipe ID to **`<u>MEM_SEL_RECIPE</u>`**, writes the target Kelvin temperature to **`<u>MEM_TGT_TEMP</u>`**, writes the target kPa pressure to **`<u>MEM_TGT_PRESS</u>`**, and updates **`<u>LED_PREP</u>`**—which turns **Green (`Color = 2`)** when inside **`± 90 K`** and **`± 900 kPa` (`0.9 MPa`)**, **Yellow (`Color = 5`)** while conditioning, or **White (`Color = 6`)** in `PURGE`.
2. **`AF_Furnace_Controller.ic10` (`IC_FURN` — Closed-Loop Temperature/Pressure Controller & Gauge LEDs):**
   * Reads **`<u>MEM_TGT_TEMP</u>`** and **`<u>MEM_TGT_PRESS</u>`** via `lbn` (`0` = Purge/Idle; `> 0` = Active Smelt) and continuously regulates temperature within **`± 90 K` (`180 K` span)** and pressure within **`± 900 kPa` (`1.8 MPa` span)** even as cold ore stacks drop into the chamber.
   * Colors **`<u>LED_TEMP</u>`** and **`<u>LED_PRESS</u>`** independently: **Green (`Color = 2`)** within `± 27 K` / `± 270 kPa` (`≤ 30%` of band), **Yellow (`Color = 5`)** within `27–90 K` / `270–900 kPa` (`30–100%`), and **Red (`Color = 4`)** outside `> 90 K` / `> 900 kPa`.
3. **`Gas_Telemetry_Displays.ic10` (`IC_TELEM` — Twin `TotalMoles` Gas Inventory & Furnace Room Gauges):**
   * Broadcasts `TotalMoles` (`Mode = 13` `mol` unit display) from 9 dedicated Green-network Pipe Analyzers (`<u>PA_DISP_*</u>`) to 9 pairs of identically labelled Medium LED Displays (`<u>LED_GAS_*</u>` — 1 set outside by the tank bank, 1 set inside the furnace control room) so stored gas inventory is visible regardless of Small vs. Large tank size.
   * Reads `GAS_SENSOR_CHAMBER` (`d0`) inside the welded furnace room and drives **`<u>LED_ROOM_PRESS</u>`** (`Mode = 2` `kPa`, Green inside `95–110 kPa`) and **`<u>LED_ROOM_TEMP</u>`** (`Mode = 0` `K`, Green `≤ 313.15 K` / `40 °C`).

---

## Alloy Dial (`DIAL_RECIPE`, `Mode = 10`) Lookup Table (`0`–`10`)

| Dial Setting | LED String (`Mode = 10`) | Target Alloy / Mode | Target Temp (`K`) | Target Pressure (`kPa`) | Ore Ratio |
| :---: | :---: | :--- | :---: | :---: | :--- |
| **`0`** | `PURGE` | **Purge / Idle** | `0 K` | `0 kPa` | Evacuates chamber (`F_PUMP` On, `SettingOutput = 100`) |
| **`1`** | `STEEL` | **Steel** | `1,000 K` | `2,000 kPa` | `3x Iron` + `1x Coal` |
| **`2`** | `ELECTRUM` | **Electrum** | `800 K` | `1,500 kPa` | `1x Gold` + `1x Silver` |
| **`3`** | `SOLDER` | **Solder** | `500 K` | `1,500 kPa` | `1x Iron` + `1x Lead` |
| **`4`** | `INVAR` | **Invar** | `1,350 K` | `19,000 kPa` | `1x Iron` + `1x Nickel` |
| **`5`** | `CONSTNTN` | **Constantan** | `1,150 K` | `21,000 kPa` | `1x Copper` + `1x Nickel` |
| **`6`** | `INCONEL` | **Inconel** | `1,400 K` | `24,000 kPa` | `2x Nickel` + `1x Gold` + `1x Steel` |
| **`7`** | `WASPALOY` | **Waspaloy** | `1,600 K` | `52,000 kPa` | `2x Nickel` + `1x Silver` + `1x Lead` |
| **`8`** | `HASTELOY` | **Hastelloy** | `1,100 K` | `27,000 kPa` | `2x Nickel` + `1x Silver` + `1x Cobalt` |
| **`9`** | `ASTROLOY` | **Astroloy** | `1,900 K` | `35,000 kPa` | `2x Steel` + `1x Cobalt` + `1x Copper` |
| **`10`** | `STELLITE` | **Stellite** | `1,900 K` | `15,000 kPa` | `1x Silver` + `1x Silicon` + `2x Cobalt` |

---

## Pinouts & Labeller Setup (`XFMR_4` — Green Domain)

### 1. `IC_UI` (`AF_UI_Controller.ic10`) Pinout
| Pin / Label | Diagram Tag | Device Type | Role |
  | :--- | :--- | :--- | :--- |
  | **`d0`** | `DIAL_RECIPE` | Logic Dial (`Kit (Logic I/O)`, `Mode = 10`) | Selects alloy preview `0`–`10` (`0` = Purge, `1`–`10` = Alloys). |
  | **`d1`** | `AF` | Advanced Furnace *(2-Port)* | Reads `Temperature` & `Pressure` to color `<u>LED_PREP</u>` **Green** when ready (`± 90 K` & `± 0.9 MPa`). |
  | **Label `<u>BTN_CONFIRM</u>`** | `BTN_CONFIRM` | Logic Button (`Kit (Logic I/O)`) | Read via `lbn`; confirms `DIAL_RECIPE`, updating `<u>LED_PREP</u>` and writing targets to Logic Memory. |
  | **Label `<u>MEM_TGT_TEMP</u>`** | `MEM_TGT_TEMP` | Logic Memory (`Kit (Logic Memory)`) | Stores confirmed target Kelvin temperature (`0` for Purge). |
  | **Label `<u>MEM_TGT_PRESS</u>`** | `MEM_TGT_PRESS` | Logic Memory (`Kit (Logic Memory)`) | Stores confirmed target kPa pressure (`0` for Purge). |
  | **Label `<u>MEM_SEL_RECIPE</u>`** | `MEM_SEL_RECIPE` | Logic Memory (`Kit (Logic Memory)`) | Stores confirmed recipe ID (`0`–`10`). |
  | **Label `<u>LED_PREVIEW</u>`** | `LED_PREVIEW` | **Medium LED Display** (`2x Kit (Console)`, `Mode = 10`) | Displays current `DIAL_RECIPE` alloy name (`PURGE`–`STELLITE`). |
  | **Label `<u>LED_PREP</u>`** | `LED_PREP` | **Medium LED Display** (`2x Kit (Console)`, `Mode = 10`) | Displays confirmed alloy name; turns **Green** when furnace is inside `± 90 K` & `± 0.9 MPa` ready window. |

### 2. `IC_FURN` (`AF_Furnace_Controller.ic10`) Pinout
| Pin / Label | Diagram Tag | Device Type | Role |
  | :--- | :--- | :--- | :--- |
  | **`d0`** | `AF` | Advanced Furnace *(2-Port)* | Reads `Temperature`/`Pressure`, sets `SettingInput`/`SettingOutput`, and triggers `Activate` when inside target band. |
  | **`d1`** | `VALVE_CH4` | Digital Valve | Injects `10 L` `CH4` slugs for combustion heating (`2:1` `O2:CH4`). |
  | **`d2`** | `VALVE_O2` | Digital Valve | Injects `10 L` `O2` slugs paired with `VALVE_CH4`. |
  | **`d3`** | `VALVE_N2_HOT` | Digital Valve | Injects `10 L` `≥ 2,160 K` `N2_HOT` slugs to raise temp/pressure safely without fuel. |
  | **`d4`** | `VALVE_N2_COLD` | Digital Valve | Injects `10 L` `~18 °C` `N2_COLD` slugs to cool excess temperature while holding pressure. |
  | **Label `<u>MEM_TGT_TEMP</u>`** | `MEM_TGT_TEMP` | Logic Memory | Read via `lbn` for target Kelvin temperature. |
  | **Label `<u>MEM_TGT_PRESS</u>`** | `MEM_TGT_PRESS` | Logic Memory | Read via `lbn` for target kPa pressure. |
  | **Label `<u>PA_STUB_*</u>`** | `PA_STUB_O2` / `CH4` / `HOT` / `COLD` | 4x Pipe Analyzers *(on `10 L` stubs)* | Read via `lbn` to verify each `10 L` stub is pre-charged `≥ 2,000 kPa` before opening its valve. |
  | **Label `<u>F_PUMP</u>`** | `F_PUMP` | Turbo Volume Pump (`100 L`) | Evacuates furnace exhaust during Purge (`0`) or over-pressure trim (`> +900 kPa`). |
  | **Label `<u>LED_TEMP</u>`** | `LED_TEMP` | **Medium LED Display** (`2x Kit (Console)`, `Mode = 0`) | Live Kelvin gauge: **Green** (`≤ ±27 K`), **Yellow** (`27–90 K`), **Red** (`> ±90 K`). |
  | **Label `<u>LED_PRESS</u>`** | `LED_PRESS` | **Medium LED Display** (`2x Kit (Console)`, `Mode = 0`) | Live kPa gauge: **Green** (`≤ ±270 kPa`), **Yellow** (`270–900 kPa`), **Red** (`> ±900 kPa`). |

### 3. `IC_TELEM` (`Gas_Telemetry_Displays.ic10`) Pinout
| Pin / Label | Diagram Tag | Device Type | Role |
  | :--- | :--- | :--- | :--- |
  | **`d0`** | `GAS_SENSOR_CHAMBER` | Gas Sensor *(inside welded furnace chamber)* | Reads live furnace room `Pressure` (`100–105 kPa`) and `Temperature` (`≤ 313.15 K`). |
  | **Labels `<u>PA_DISP_*</u>` (9x)** | `PA_DISP_N2`, `HOT`, `COLD`, `O2`, `H2`, `CH4`, `N2O`, `CO2`, `POL` | 9x Pipe Analyzers *(on `XFMR_4` Green)* | Dedicated Green-network analyzers reading `TotalMoles` on each of the 9 tank headers. |
  | **Labels `<u>LED_GAS_*</u>` (18x)** | `LED_GAS_N2`, `HOT`, `COLD`, `O2`, `H2`, `CH4`, `N2O`, `CO2`, `POL` | 18x Medium LED Displays *(2x per gas, `Mode = 13` `mol`)* | Twin displays per gas (1 set at tank bank + 1 set in control room) updated simultaneously via `sbn`. |
  | **Label `<u>LED_ROOM_PRESS</u>`** | `LED_ROOM_PRESS` | Medium LED Display (`Mode = 2` `kPa`) | Control room gauge showing welded furnace chamber pressure (**Green** `95–110 kPa`). |
  | **Label `<u>LED_ROOM_TEMP</u>`** | `LED_ROOM_TEMP` | Medium LED Display (`Mode = 0` `K`) | Control room gauge showing welded furnace chamber temperature (**Green** `≤ 313.15 K`). |

---

## `IC_UI` (`AF_UI_Controller.ic10`) State Diagram & Reference

Because `AF_UI_Controller.ic10` was compacted to `103` lines using inline registers and a stack lookup table, this diagram and table map its exact runtime flow and memory layout.

### Runtime State Diagram

```mermaid
stateDiagram-v2
    [*] --> Boot
    state "Boot Init (r1=0, r3=0, sp=0; push 33-slot stack table; zero 3 MEM chips)" as Boot
    Boot --> MainLoop

    state MainLoop {
        [*] --> ReadInputs
        state "Read d0 (clamp 0..10 -> r0) & BTN_CONFIRM (-> r2)" as ReadInputs
        state "Update LED_PREVIEW (stack[r0+22]; Cyan if r0==r1 else Yellow)" as UpdatePreview
        state "CheckConfirm (rising edge: r2 != 0 and r3 == 0)" as CheckConfirm
        state "CommitRecipe (r1=r0; r4=stack[r1]; r5=stack[r1+11]; write 3 MEM chips)" as CommitRecipe
        state "SavePrevBtn (r3=r2; lookup active hash stack[r1+22])" as SavePrevBtn
        state "PrepPurge (LED_PREP color = White 6)" as PrepPurge
        state "CheckReady (|d1.T-r4|<=90 K & |d1.P-r5|<=900 kPa -> Green 2 else Yellow 5)" as CheckReady
        state "Write LED_PREP (Side / Mid / Back)" as WritePrep

        ReadInputs --> UpdatePreview
        UpdatePreview --> CheckConfirm
        CheckConfirm --> CommitRecipe: Pressed (rising edge)
        CheckConfirm --> SavePrevBtn: Idle or held
        CommitRecipe --> SavePrevBtn
        SavePrevBtn --> PrepPurge: r1 == 0 (PURGE)
        SavePrevBtn --> CheckReady: r1 != 0 (Alloy)
        PrepPurge --> WritePrep
        CheckReady --> WritePrep
        WritePrep --> [*]
    }

    MainLoop --> MainLoop: yield (next tick)
```

### Stack Lookup Layout (`get rX db idx`, 0-based)
* **Indices `0..10`:** Target Temperature in `K` (`0` = Purge through `10` = Stellite)
* **Indices `11..21`:** Target Pressure in `kPa` (`recipeId + 11`)
* **Indices `22..32`:** `Mode = 10` Alloy Name `HASH(...)` (`recipeId + 22`)

### Register Map
| Register | Purpose |
| :--- | :--- |
| **`r0`** | Clamped dial value (`0..10` from `d0`) |
| **`r1`** | Confirmed active recipe ID (`0..10`) |
| **`r2` / `r3`** | Current / previous `BTN_CONFIRM` state (rising-edge detect) |
| **`r4` / `r5`** | Target Temperature (`K`) / Target Pressure (`kPa`) |
| **`r6`** | Unused (spare) |
| **`r7` / `r8`** | Live `AF` (`d1`) Temperature (`K`) / Pressure (`kPa`) |
| **`r9`** | Absolute error scratch (`|cur - tgt|`) |
| **`r10`** | Ready flag (`1` if within `± 90 K` and `± 900 kPa`) |
| **`r11` / `r12` / `r13`** | LED target name hash / string hash value / color code |
| **`r14`** | Scratch (stack index offset & preview match flag) |
