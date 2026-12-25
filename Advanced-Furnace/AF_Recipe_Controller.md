# Automated Advanced Furnace Controls, Memory Interface & Smelt Controllers

* **UI & Display Script:** [AF_UI_Controller.ic10](./AF_UI_Controller.ic10) (`IC_UI` — Dial, Confirm Button, `LED_PREVIEW` & `LED_PREP`)
* **Furnace Regulation Script:** [AF_Furnace_Controller.ic10](./AF_Furnace_Controller.ic10) (`IC_FURN` — Closed-Loop `± 90 K` / `± 0.9 MPa` Controller, `LED_TEMP` & `LED_PRESS`)
* **Safety Watchdog Script:** [InputManifoldProtection.md](./InputManifoldProtection.md) (`IC_GRD` / `AF_Manifold_Guard.ic10`)
* **Isolated Network:** Behind `XFMR_4` (`Transformer 4` — **Green** domain + **White** Data-Only port for `AF`) — see [New-Advanced-Furnace-Wiring.md](./New-Advanced-Furnace-Wiring.md)
* **Build Diagram:** [Subsystem 5: Furnace Injection Manifold & Telemetry](./Subsystem5-InjectionManifold.md)

---

## Overview & Modular Two-Script Architecture
Splitting the UI/controls from the furnace regulation loop keeps each IC10 script fast, deterministic, and well under Stationeers' 128-line limit, with **three Logic Memory chips** serving as the clean data interface between them:

1. **`AF_UI_Controller.ic10` (`IC_UI` — Operator Controls & Alloy Name Displays):**
   * Reads **`DIAL_RECIPE`** (`d0`, `Mode = 10` for `0`–`10` including separate **Astroloy** `9` and **Stellite** `10`) and **`<u>BTN_CONFIRM</u>`** (`Logic Button`).
   * Shows the unconfirmed dial selection in real time on **`<u>LED_PREVIEW</u>`** (`Medium LED Display`, `2x Kit (Console)`, `Mode = 10` string mode) in **Cyan (`Color = 7`)** (or **Yellow** while unconfirmed vs. active).
   * When **`<u>BTN_CONFIRM</u>`** is pressed, commits the confirmed recipe ID to **`<u>MEM_SEL_RECIPE</u>`**, writes the target Kelvin temperature to **`<u>MEM_TGT_TEMP</u>`**, writes the target kPa pressure to **`<u>MEM_TGT_PRESS</u>`**, and copies the alloy name onto **`<u>LED_PREP</u>`** (`Medium LED Display`, `2x Kit (Console)`).
   * Colors **`<u>LED_PREP</u>`** **Green (`Color = 2`)** when the Advanced Furnace is inside the smeltable readiness window (**`± 90 K`** and **`± 900 kPa` / `0.9 MPa`**) and ready to smelt ore, **Yellow (`Color = 5`)** while actively conditioning temperature/pressure, or **White (`Color = 6`)** in `PURGE`.
2. **`AF_Furnace_Controller.ic10` (`IC_FURN` — Closed-Loop Temperature/Pressure Controller & Gauge LEDs):**
   * Reads **`<u>MEM_TGT_TEMP</u>`** and **`<u>MEM_TGT_PRESS</u>`** (`0` = Purge/Idle; `> 0` = Active Smelt) and continuously adjusts `VALVE_CH4`, `VALVE_O2`, `VALVE_N2_HOT`, `VALVE_N2_COLD`, and `<u>F_PUMP</u>`—maintaining target temperature within **`± 90 K` (`180 K` span)** and pressure within **`± 900 kPa` (`1.8 MPa` span)** even as cold ore stacks drop into the chamber.
   * Updates **`<u>LED_TEMP</u>`** and **`<u>LED_PRESS</u>`** (`2x Medium LED Display`, `Mode = 0`) and colors each gauge independently:
     * **Green (`Color = 2`):** Within **`30%`** of the `180 K` / `1.8 MPa` tolerance band (**`± 27 K`** / **`± 270 kPa`**).
     * **Yellow (`Color = 5`):** Between **`30%` and `100%`** of the tolerance band (**`27–90 K`** / **`270–900 kPa`**).
     * **Red (`Color = 4`):** Outside **`100%`** of the tolerance band (**`> 90 K`** / **`> 900 kPa`**).

---

## Furnace Control, Memory & Telemetry Panel Diagram (`XFMR_4` — Green Domain)

```mermaid
flowchart LR
    XFMR_4["<b>Transformer 4 (XFMR_4)</b><br/>(Firewall: Red In -> Green Out)"]
    BUS_4["<b>Block 4 Shared Bus [Green]</b><br/>(Combined Power + IC10 Data)"]

    DIAL["<b>DIAL_RECIPE</b> (UI d0)<br/>Logic Dial (Mode = 10 | 0-10)"]
    BTN["<b><u>BTN_CONFIRM</u></b> (Batch lb)<br/>Logic Button (Confirm Selection)"]

    IC_UI["<b>IC_UI</b><br/>IC Housing (AF_UI_Controller.ic10)"]
    IC_FURN["<b>IC_FURN</b><br/>IC Housing (AF_Furnace_Controller.ic10)"]
    IC_GRD["<b>IC_GRD</b><br/>IC Housing (AF_Manifold_Guard.ic10)"]

    MEM_TEMP["<b><u>MEM_TGT_TEMP</u></b><br/>Logic Memory (Target K)"]
    MEM_PRESS["<b><u>MEM_TGT_PRESS</u></b><br/>Logic Memory (Target kPa)"]
    MEM_REC["<b><u>MEM_SEL_RECIPE</u></b><br/>Logic Memory (Active ID 0-10)"]

    LED_PREV["<b><u>LED_PREVIEW</u></b><br/>Medium LED Display (2x Kit Console)<br/><i>Mode=10 String</i> | Dial Preview"]
    LED_PREP["<b><u>LED_PREP</u></b><br/>Medium LED Display (2x Kit Console)<br/><i>Mode=10 String</i> | Prepared Ore + Ready Color"]
    LED_TEMP["<b><u>LED_TEMP</u></b><br/>Medium LED Display (2x Kit Console)<br/><i>Mode=0 Numeric</i> | Live K (Green/Yellow/Red)"]
    LED_PRESS["<b><u>LED_PRESS</u></b><br/>Medium LED Display (2x Kit Console)<br/><i>Mode=0 Numeric</i> | Live kPa (Green/Yellow/Red)"]

    AF["<b>AF (Advanced Furnace)</b> (UI d1 / Furn d0 / Grd d5)<br/>2-Port: Green Power + White Data-Only"]

    %% Power + Data Connections (Green)
    XFMR_4 -- "Power + Data [Green]" --> BUS_4
    BUS_4 -- "[Green]" --> DIAL
    BUS_4 -- "[Green]" --> BTN
    BUS_4 -- "[Green]" --> IC_UI
    BUS_4 -- "[Green]" --> IC_FURN
    BUS_4 -- "[Green]" --> IC_GRD
    BUS_4 -- "[Green]" --> MEM_TEMP
    BUS_4 -- "[Green]" --> MEM_PRESS
    BUS_4 -- "[Green]" --> MEM_REC
    BUS_4 -- "[Green]" --> LED_PREV
    BUS_4 -- "[Green]" --> LED_PREP
    BUS_4 -- "[Green]" --> LED_TEMP
    BUS_4 -- "[Green]" --> LED_PRESS
    BUS_4 -- "Power Port [Green]" --> AF
    BUS_4 -. "Data-Only Port [White]" .-> AF

    style XFMR_4 fill:#1b3826,stroke:#2ecc71,stroke-width:3px,color:#fff
    style BUS_4 fill:#1b3826,stroke:#2ecc71,stroke-width:3px,color:#fff
    style DIAL fill:#1b3826,stroke:#2ecc71,stroke-width:3px,color:#fff
    style BTN fill:#1b3826,stroke:#2ecc71,stroke-width:3px,color:#fff
    style MEM_TEMP fill:#2b1b36,stroke:#9b59b6,stroke-width:3px,color:#fff
    style MEM_PRESS fill:#2b1b36,stroke:#9b59b6,stroke-width:3px,color:#fff
    style MEM_REC fill:#2b1b36,stroke:#9b59b6,stroke-width:3px,color:#fff
    style LED_PREV fill:#16222f,stroke:#3498db,stroke-width:3px,color:#fff
    style LED_PREP fill:#16222f,stroke:#3498db,stroke-width:3px,color:#fff
    style LED_TEMP fill:#16222f,stroke:#3498db,stroke-width:3px,color:#fff
    style LED_PRESS fill:#16222f,stroke:#3498db,stroke-width:3px,color:#fff
    style AF fill:#1e242b,stroke:#e67e22,stroke-width:3px,color:#fff

    linkStyle 0,1,2,3,4,5,6,7,8,9,10,11,12,13 stroke:#2ecc71,stroke-width:3px
    linkStyle 14 stroke:#ecf0f1,stroke-width:3px,stroke-dasharray:6 4
```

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
| **Label `<u>BTN_CONFIRM</u>`** | `BTN_CONFIRM` | Logic Button (`Kit (Logic I/O)`) | Confirms `DIAL_RECIPE`, updating `<u>LED_PREP</u>` and writing targets to Logic Memory. |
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
| **Label `<u>MEM_TGT_TEMP</u>`** | `MEM_TGT_TEMP` | Logic Memory | Read via `lb` for target Kelvin temperature. |
| **Label `<u>MEM_TGT_PRESS</u>`** | `MEM_TGT_PRESS` | Logic Memory | Read via `lb` for target kPa pressure. |
| **Label `<u>PA_STUB_*</u>`** | `PA_STUB_O2` / `CH4` / `HOT` / `COLD` | 4x Pipe Analyzers *(on `10 L` stubs)* | Verifies each `10 L` stub is pre-charged `≥ 2,000 kPa` before opening its valve. |
| **Label `<u>F_PUMP</u>`** | `F_PUMP` | Turbo Volume Pump (`100 L`) | Evacuates furnace exhaust during Purge (`0`) or over-pressure trim (`> +900 kPa`). |
| **Label `<u>LED_TEMP</u>`** | `LED_TEMP` | **Medium LED Display** (`2x Kit (Console)`, `Mode = 0`) | Live Kelvin gauge: **Green** (`≤ ±27 K`), **Yellow** (`27–90 K`), **Red** (`> ±90 K`). |
| **Label `<u>LED_PRESS</u>`** | `LED_PRESS` | **Medium LED Display** (`2x Kit (Console)`, `Mode = 0`) | Live kPa gauge: **Green** (`≤ ±270 kPa`), **Yellow** (`270–900 kPa`), **Red** (`> ±900 kPa`). |

---

## Script 1: `AF_UI_Controller.ic10` (`IC_UI`)

```ic10
# Advanced Furnace UI, Confirm Button & Alloy Name Display Controller (IC_UI)
# Isolated Network: XFMR_4 (Green Domain + White Data-Only Port for AF)
#
# Device Pins:
# d0: DIAL_RECIPE (Logic Dial, Mode = 10 -> values 0-10)
# d1: AF          (Advanced Furnace)
#
# Batch-Targeted Devices on XFMR_4 (Use Labeller for exact names):
# - "BTN_CONFIRM"    (StructureLogicButton)
# - "MEM_TGT_TEMP"   (StructureLogicMemory - Target Kelvin)
# - "MEM_TGT_PRESS"  (StructureLogicMemory - Target kPa)
# - "MEM_SEL_RECIPE" (StructureLogicMemory - Active Recipe 0-10)
# - "LED_PREVIEW"    (StructureConsoleLED8 - Medium LED, Mode=10 String)
# - "LED_PREP"       (StructureConsoleLED8 - Medium LED, Mode=10 String + Ready Color)

alias dialRecipe d0
alias furnace    d1

define HASH_BTN      HASH("StructureLogicButton")
define NAME_BTN      HASH("BTN_CONFIRM")

define HASH_MEM      HASH("StructureLogicMemory")
define NAME_MEM_T    HASH("MEM_TGT_TEMP")
define NAME_MEM_P    HASH("MEM_TGT_PRESS")
define NAME_MEM_R    HASH("MEM_SEL_RECIPE")

define HASH_LED_MD   HASH("StructureConsoleLED8")
define NAME_LED_PREV HASH("LED_PREVIEW")
define NAME_LED_PREP HASH("LED_PREP")

# Colors: 2=Green (Ready), 5=Yellow (Conditioning / Unconfirmed), 6=White (Purge), 7=Cyan
define COL_GREEN     2
define COL_YELLOW    5
define COL_WHITE     6
define COL_CYAN      7

# Smeltable Readiness Window (+/- 90 K = 180 K band; +/- 900 kPa = 1.8 MPa band)
define READY_TEMP_K   90.0
define READY_PRESS_KP 900.0

# Registers
alias rDial       r0
alias rActive     r1
alias rBtn        r2
alias rPrevBtn    r3
alias rTgtTemp    r4
alias rTgtPress   r5
alias rStrHash    r6
alias rCurTemp    r7
alias rCurPress   r8
alias rDiff       r9
alias rReady      r10

move rActive  0
move rPrevBtn 0

# Initialize Medium LEDs to Mode 10 (String Hash Display) & reset Memory to Purge (0)
sbn HASH_LED_MD NAME_LED_PREV On   1
sbn HASH_LED_MD NAME_LED_PREV Mode 10
sbn HASH_LED_MD NAME_LED_PREP On   1
sbn HASH_LED_MD NAME_LED_PREP Mode 10
sbn HASH_LED_MD NAME_LED_PREP Setting HASH("PURGE")
sbn HASH_LED_MD NAME_LED_PREP Color   COL_WHITE
sbn HASH_MEM    NAME_MEM_T    Setting 0
sbn HASH_MEM    NAME_MEM_P    Setting 0
sbn HASH_MEM    NAME_MEM_R    Setting 0

main:
    yield
    l  rDial dialRecipe Setting
    lb rBtn  HASH_BTN NAME_BTN Setting Maximum

    # Lookup Dial Preview String Hash (0-10)
    move r0 rDial
    jal lookup_recipe
    sbn HASH_LED_MD NAME_LED_PREV Setting rStrHash

    # Highlight LED_PREVIEW Yellow if dial differs from active recipe, else Cyan
    beq rDial rActive prev_match
    sbn HASH_LED_MD NAME_LED_PREV Color COL_YELLOW
    j check_button
prev_match:
    sbn HASH_LED_MD NAME_LED_PREV Color COL_CYAN

check_button:
    # Rising-edge detect on BTN_CONFIRM (rBtn > 0 and rPrevBtn == 0)
    beqz rBtn btn_done
    bnez rPrevBtn btn_done

    move rActive rDial
    move r0 rActive
    jal lookup_recipe
    sbn HASH_LED_MD NAME_LED_PREP Setting rStrHash
    sbn HASH_MEM    NAME_MEM_T    Setting rTgtTemp
    sbn HASH_MEM    NAME_MEM_P    Setting rTgtPress
    sbn HASH_MEM    NAME_MEM_R    Setting rActive

btn_done:
    move rPrevBtn rBtn

    # Update LED_PREP Color: White for Purge (0), Green if ready (+/-90K & +/-0.9MPa), else Yellow
    beqz rActive prep_purge
    lb rTgtTemp  HASH_MEM NAME_MEM_T Average
    lb rTgtPress HASH_MEM NAME_MEM_P Average
    l  rCurTemp  furnace  Temperature
    l  rCurPress furnace  Pressure

    sub rDiff rCurTemp rTgtTemp
    abs rDiff rDiff
    sle rReady rDiff READY_TEMP_K

    sub rDiff rCurPress rTgtPress
    abs rDiff rDiff
    sle rDiff rDiff READY_PRESS_KP
    and rReady rReady rDiff

    beqz rReady prep_warming
    sbn HASH_LED_MD NAME_LED_PREP Color COL_GREEN
    j main

prep_warming:
    sbn HASH_LED_MD NAME_LED_PREP Color COL_YELLOW
    j main

prep_purge:
    sbn HASH_LED_MD NAME_LED_PREP Color COL_WHITE
    j main

# Subroutine: r0 = Recipe ID (0-10) -> sets rTgtTemp, rTgtPress, rStrHash
lookup_recipe:
    beq r0 1  l_steel
    beq r0 2  l_electrum
    beq r0 3  l_solder
    beq r0 4  l_invar
    beq r0 5  l_const
    beq r0 6  l_inconel
    beq r0 7  l_waspaloy
    beq r0 8  l_hasteloy
    beq r0 9  l_astroloy
    beq r0 10 l_stellite
    move rTgtTemp  0
    move rTgtPress 0
    move rStrHash  HASH("PURGE")
    j ra
l_steel:
    move rTgtTemp  1000
    move rTgtPress 2000
    move rStrHash  HASH("STEEL")
    j ra
l_electrum:
    move rTgtTemp  800
    move rTgtPress 1500
    move rStrHash  HASH("ELECTRUM")
    j ra
l_solder:
    move rTgtTemp  500
    move rTgtPress 1500
    move rStrHash  HASH("SOLDER")
    j ra
l_invar:
    move rTgtTemp  1350
    move rTgtPress 19000
    move rStrHash  HASH("INVAR")
    j ra
l_const:
    move rTgtTemp  1150
    move rTgtPress 21000
    move rStrHash  HASH("CONSTNTN")
    j ra
l_inconel:
    move rTgtTemp  1400
    move rTgtPress 24000
    move rStrHash  HASH("INCONEL")
    j ra
l_waspaloy:
    move rTgtTemp  1600
    move rTgtPress 52000
    move rStrHash  HASH("WASPALOY")
    j ra
l_hasteloy:
    move rTgtTemp  1100
    move rTgtPress 27000
    move rStrHash  HASH("HASTELOY")
    j ra
l_astroloy:
    move rTgtTemp  1900
    move rTgtPress 35000
    move rStrHash  HASH("ASTROLOY")
    j ra
l_stellite:
    move rTgtTemp  1900
    move rTgtPress 15000
    move rStrHash  HASH("STELLITE")
    j ra
```

---

## Script 2: `AF_Furnace_Controller.ic10` (`IC_FURN`)

```ic10
# Closed-Loop Advanced Furnace Temp/Pressure Regulator & Color Gauge Controller (IC_FURN)
# Isolated Network: XFMR_4 (Green Domain + White Data-Only Port for AF)
#
# Device Pins:
# d0: AF            (Advanced Furnace)
# d1: VALVE_CH4     (Digital Valve on 10 L CH4 stub)
# d2: VALVE_O2      (Digital Valve on 10 L O2 stub)
# d3: VALVE_N2_HOT  (Digital Valve on 10 L N2_HOT stub)
# d4: VALVE_N2_COLD (Digital Valve on 10 L N2_COLD stub)
#
# Batch-Targeted Devices on XFMR_4 (Use Labeller for exact names):
# - "MEM_TGT_TEMP"  (StructureLogicMemory - Target Kelvin from IC_UI)
# - "MEM_TGT_PRESS" (StructureLogicMemory - Target kPa from IC_UI)
# - "PA_STUB_O2"    (StructurePipeAnalysizer on 10 L O2 stub)
# - "PA_STUB_CH4"   (StructurePipeAnalysizer on 10 L CH4 stub)
# - "PA_STUB_HOT"   (StructurePipeAnalysizer on 10 L N2_HOT stub)
# - "PA_STUB_COLD"  (StructurePipeAnalysizer on 10 L N2_COLD stub)
# - "F_PUMP"        (StructureTurboVolumePump @ 100 L)
# - "LED_TEMP"      (StructureConsoleLED8 - Medium LED, Live K + Green/Yellow/Red)
# - "LED_PRESS"     (StructureConsoleLED8 - Medium LED, Live kPa + Green/Yellow/Red)

alias furnace  d0
alias vCH4     d1
alias vO2      d2
alias vHot     d3
alias vCold    d4

define HASH_MEM        HASH("StructureLogicMemory")
define NAME_MEM_T      HASH("MEM_TGT_TEMP")
define NAME_MEM_P      HASH("MEM_TGT_PRESS")

define HASH_PA         HASH("StructurePipeAnalysizer")
define NAME_STUB_O2    HASH("PA_STUB_O2")
define NAME_STUB_CH4   HASH("PA_STUB_CH4")
define NAME_STUB_HOT   HASH("PA_STUB_HOT")
define NAME_STUB_COLD  HASH("PA_STUB_COLD")

define HASH_PUMP_TURBO HASH("StructureTurboVolumePump")
define NAME_FPUMP      HASH("F_PUMP")

define HASH_LED_MD     HASH("StructureConsoleLED8")
define NAME_LED_TEMP   HASH("LED_TEMP")
define NAME_LED_PRESS  HASH("LED_PRESS")

# Colors: 2=Green (<=30% band), 4=Red (>100% band), 5=Yellow (30%-100% band), 6=White (Purge)
define COL_GREEN       2
define COL_RED         4
define COL_YELLOW      5
define COL_WHITE       6

# Tolerance Bands: 180 K total (+/- 90 K) & 1.8 MPa total (+/- 900 kPa)
# 30% Inner Green Zone: +/- 27 K (0.3 * 90) & +/- 270 kPa (0.3 * 900)
define MIN_STUB_KPA    2000.0
define T_BAND_30       27.0
define T_BAND_100      90.0
define P_BAND_30       270.0
define P_BAND_100      900.0

# Registers
alias rTgtTemp     r0
alias rTgtPress    r1
alias rCurTemp     r2
alias rCurPress    r3
alias rOpenCH4     r4
alias rOpenO2      r5
alias rOpenHot     r6
alias rOpenCold    r7
alias rFPumpOn     r8
alias rInSet       r9
alias rOutSet      r10
alias rDiffT       r11
alias rDiffP       r12
alias rColT        r13
alias rColP        r14
alias rTmp         r15

sbn HASH_LED_MD NAME_LED_TEMP  On   1
sbn HASH_LED_MD NAME_LED_TEMP  Mode 0
sbn HASH_LED_MD NAME_LED_PRESS On   1
sbn HASH_LED_MD NAME_LED_PRESS Mode 0

main:
    yield
    move rOpenCH4  0
    move rOpenO2   0
    move rOpenHot  0
    move rOpenCold 0
    move rFPumpOn  0
    move rInSet    100
    move rOutSet   0

    lb rTgtTemp  HASH_MEM NAME_MEM_T Setting Average
    lb rTgtPress HASH_MEM NAME_MEM_P Setting Average
    l  rCurTemp  furnace  Temperature
    l  rCurPress furnace  Pressure

    # If Target Temp <= 0 -> Purge Mode
    blez rTgtTemp purge_mode

    # Calculate absolute deviations |Cur - Tgt|
    sub rDiffT rCurTemp  rTgtTemp
    abs rDiffT rDiffT
    sub rDiffP rCurPress rTgtPress
    abs rDiffP rDiffP

    # Set LED_TEMP Color: Green <= 27 K, Yellow <= 90 K, Red > 90 K
    move rColT COL_GREEN
    ble  rDiffT T_BAND_30 set_col_p
    move rColT COL_YELLOW
    ble  rDiffT T_BAND_100 set_col_p
    move rColT COL_RED

set_col_p:
    # Set LED_PRESS Color: Green <= 270 kPa, Yellow <= 900 kPa, Red > 900 kPa
    move rColP COL_GREEN
    ble  rDiffP P_BAND_30 regulate
    move rColP COL_YELLOW
    ble  rDiffP P_BAND_100 regulate
    move rColP COL_RED

regulate:
    # 1. Trim over-pressure first if > Tgt + 900 kPa
    add rTmp rTgtPress P_BAND_100
    bgt rCurPress rTmp trim_overpress

    # 2. Cool if temperature > Tgt + 27 K (prevents drifting past +90 K)
    add rTmp rTgtTemp T_BAND_30
    bgt rCurTemp rTmp need_cool

    # 3. Heat if temperature < Tgt - 27 K (compensates immediately when cold ore drops in)
    sub rTmp rTgtTemp T_BAND_30
    blt rCurTemp rTmp need_heat

    # 4. Pressurize with N2_HOT if pressure < Tgt - 270 kPa
    sub rTmp rTgtPress P_BAND_30
    blt rCurPress rTmp need_press_hot

    # Inside inner 30% window on both Temp & Press -> Activate smelt if ingots loaded
    s furnace Activate 1
    j apply_outputs

need_heat:
    # Use CH4 + O2 combustion if pressure has >= 2,500 kPa headroom; else N2_HOT
    sub rTmp rTgtPress 2500.0
    bge rCurPress rTmp need_press_hot
    lb  rOpenCH4 HASH_PA NAME_STUB_CH4 Pressure Average
    lb  rOpenO2  HASH_PA NAME_STUB_O2  Pressure Average
    sge rOpenCH4 rOpenCH4 MIN_STUB_KPA
    sge rOpenO2  rOpenO2  MIN_STUB_KPA
    and rOpenCH4 rOpenCH4 rOpenO2
    move rOpenO2 rOpenCH4
    j apply_outputs

need_press_hot:
    lb  rOpenHot HASH_PA NAME_STUB_HOT Pressure Average
    sge rOpenHot rOpenHot MIN_STUB_KPA
    j apply_outputs

need_cool:
    lb  rOpenCold HASH_PA NAME_STUB_COLD Pressure Average
    sge rOpenCold rOpenCold MIN_STUB_KPA
    j apply_outputs

trim_overpress:
    move rOutSet  25
    move rFPumpOn 1
    j apply_outputs

purge_mode:
    move rColT    COL_WHITE
    move rColP    COL_WHITE
    move rInSet   0
    move rOutSet  100
    move rFPumpOn 1

apply_outputs:
    s   vCH4    On rOpenCH4
    s   vO2     On rOpenO2
    s   vHot    On rOpenHot
    s   vCold   On rOpenCold
    s   furnace SettingInput  rInSet
    s   furnace SettingOutput rOutSet
    sbn HASH_PUMP_TURBO NAME_FPUMP On rFPumpOn

    sbn HASH_LED_MD NAME_LED_TEMP  Setting rCurTemp
    sbn HASH_LED_MD NAME_LED_TEMP  Color   rColT
    sbn HASH_LED_MD NAME_LED_PRESS Setting rCurPress
    sbn HASH_LED_MD NAME_LED_PRESS Color   rColP
    j main
```
