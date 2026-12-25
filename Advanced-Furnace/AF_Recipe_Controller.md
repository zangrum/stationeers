# Automated Advanced Furnace Alloy Recipe & Telemetry Controller (`AF_Recipe_Controller.ic10`)

* **Script File:** [AF_Recipe_Controller.ic10](./AF_Recipe_Controller.ic10)
* **Isolated Network:** Behind `XFMR_4` (`Transformer 4` — **Green** domain + **White** Data-Only port for `Advanced Furnace`) — see [New-Advanced-Furnace-Wiring.md](./New-Advanced-Furnace-Wiring.md)
* **Build Diagram:** [Subsystem 5: Furnace Injection Manifold & Telemetry](./Subsystem5-InjectionManifold.md)

## Overview & Hardware Purpose
This controller turns your **Advanced Furnace** into a one-dial automated alloy smelter on the isolated `XFMR_4` (**Green**) network:
1. **Single-Dial Alloy Selection (`DIAL_RECIPE`, `d0`, `Mode = 9`):** Turn the Logic Dial (`0`–`9`) to select your target alloy. Turning back to `0` (`Purge / Idle`) immediately closes all manifold valves, turns on `<u>F_PUMP</u>` (`100 L` Turbo Volume Pump), and opens `AF` `SettingOutput` (`100`) to evacuate the furnace chamber into `EXH_HOT` → Counterflow HX.
2. **Uniform `1-Pipe (10 L)` Metering Stub Pre-Charge Verification (`<u>PA_STUB_*</u>`):** Before opening `VALVE_CH4`, `VALVE_O2`, `VALVE_N2_HOT`, or `VALVE_N2_COLD`, the script reads **`<u>PA_STUB_CH4</u>`**, **`<u>PA_STUB_O2</u>`**, **`<u>PA_STUB_HOT</u>`**, and **`<u>PA_STUB_COLD</u>`** via `lb`—holding the valve closed until its `10 L` stub reaches **`≥ 2,000 kPa`** so every injection burst delivers an exact, repeatable molar slug.
3. **Live 4-Screen LED Telemetry Wall (`2x Small LED Display` + `2x Medium LED Display`):**
   * **`<u>LED_RECIPE</u>` (`Small LED Display` — `1x Kit (Console)`, `StructureConsoleLED5`):** Displays active dial selection (`0`–`9`).
   * **`<u>LED_STATUS</u>` (`Small LED Display` — `1x Kit (Console)`, `StructureConsoleLED5`):** Displays current state code (`0` = Idle/Purge, `1` = Heating Fuel+O2, `2` = Heating Hot N2, `3` = Cooling Cold N2, `4` = Ready / Holding Window).
   * **`<u>LED_TEMP</u>` (`Medium LED Display` — `2x Kit (Console)`, `StructureConsoleLED8`):** Displays live Advanced Furnace internal temperature (`K`) without truncating 4-digit temperatures.
   * **`<u>LED_PRESS</u>` (`Medium LED Display` — `2x Kit (Console)`, `StructureConsoleLED8`):** Displays live Advanced Furnace internal pressure (`kPa`) without truncating 5-digit pressures.

---

## Furnace Control & Telemetry Panel Diagram (`XFMR_4` — Green Domain)

```mermaid
flowchart LR
    XFMR_4["<b>Transformer 4 (XFMR_4)</b><br/>(Firewall: Red In -> Green Out)"]
    BUS_4["<b>Block 4 Shared Bus [Green]</b><br/>(Combined Power + IC10 Data)"]

    DIAL["<b>DIAL_RECIPE</b> (d0)<br/>Logic Dial (Mode = 9)"]
    IC_REC["<b>IC_REC</b><br/>IC Housing (AF_Recipe_Controller.ic10)"]
    IC_GRD["<b>IC_GRD</b><br/>IC Housing (AF_Manifold_Guard.ic10)"]

    LED_REC["<b><u>LED_RECIPE</u></b><br/>Small LED Display (1x Kit Console)<br/><i>StructureConsoleLED5</i> | 0-9"]
    LED_STAT["<b><u>LED_STATUS</u></b><br/>Small LED Display (1x Kit Console)<br/><i>StructureConsoleLED5</i> | State 0-4"]
    LED_TEMP["<b><u>LED_TEMP</u></b><br/>Medium LED Display (2x Kit Console)<br/><i>StructureConsoleLED8</i> | Kelvin (K)"]
    LED_PRESS["<b><u>LED_PRESS</u></b><br/>Medium LED Display (2x Kit Console)<br/><i>StructureConsoleLED8</i> | Pressure (kPa)"]

    AF["<b>AF (Advanced Furnace)</b> (Rec d1 / Grd d5)<br/>2-Port: Green Power + White Data-Only"]

    %% Power + Data Connections (Green)
    XFMR_4 -- "Power + Data [Green]" --> BUS_4
    BUS_4 -- "[Green]" --> DIAL
    BUS_4 -- "[Green]" --> IC_REC
    BUS_4 -- "[Green]" --> IC_GRD
    BUS_4 -- "[Green]" --> LED_REC
    BUS_4 -- "[Green]" --> LED_STAT
    BUS_4 -- "[Green]" --> LED_TEMP
    BUS_4 -- "[Green]" --> LED_PRESS
    BUS_4 -- "Power Port [Green]" --> AF
    BUS_4 -. "Data-Only Port [White]" .-> AF

    style XFMR_4 fill:#1b3826,stroke:#2ecc71,stroke-width:3px,color:#fff
    style BUS_4 fill:#1b3826,stroke:#2ecc71,stroke-width:3px,color:#fff
    style DIAL fill:#1b3826,stroke:#2ecc71,stroke-width:3px,color:#fff
    style LED_REC fill:#16222f,stroke:#3498db,stroke-width:3px,color:#fff
    style LED_STAT fill:#16222f,stroke:#3498db,stroke-width:3px,color:#fff
    style LED_TEMP fill:#16222f,stroke:#3498db,stroke-width:3px,color:#fff
    style LED_PRESS fill:#16222f,stroke:#3498db,stroke-width:3px,color:#fff
    style AF fill:#1e242b,stroke:#e67e22,stroke-width:3px,color:#fff

    linkStyle 0,1,2,3,4,5,6,7,8 stroke:#2ecc71,stroke-width:3px
    linkStyle 9 stroke:#ecf0f1,stroke-width:3px,stroke-dasharray:6 4
```

---

## Alloy Dial (`DIAL_RECIPE`, `Mode = 9`) Lookup Table

| Dial Setting | Target Alloy / Mode | Target Temp (`K`) | Target Pressure (`kPa`) | Ore Ratio |
| :---: | :--- | :---: | :---: | :--- |
| **`0`** | **Purge / Idle** | `0 K` | `0 kPa` | Evacuates chamber (`F_PUMP` On, `SettingOutput = 100`) |
| **`1`** | **Steel** | `1,000 K` | `2,000 kPa` | `3x Iron` + `1x Coal` |
| **`2`** | **Electrum** | `800 K` | `1,500 kPa` | `1x Gold` + `1x Silver` |
| **`3`** | **Solder** | `500 K` | `1,500 kPa` | `1x Iron` + `1x Lead` |
| **`4`** | **Invar** | `1,350 K` | `19,000 kPa` | `1x Iron` + `1x Nickel` |
| **`5`** | **Constantan** | `1,150 K` | `21,000 kPa` | `1x Copper` + `1x Nickel` |
| **`6`** | **Inconel** | `1,400 K` | `24,000 kPa` | `2x Nickel` + `1x Gold` + `1x Steel` |
| **`7`** | **Waspaloy** | `1,600 K` | `52,000 kPa` | `2x Nickel` + `1x Silver` + `1x Lead` |
| **`8`** | **Hastelloy** | `1,100 K` | `27,000 kPa` | `2x Nickel` + `1x Silver` + `1x Cobalt` |
| **`9`** | **Astroloy / Stellite** | `1,900 K` | `35,000 kPa` | Astroloy: `2x Steel` + `1x Cobalt` + `1x Copper` *(Stellite: `1x Silver` + `1x Silicon` + `2x Cobalt`)* |

---

## Pinout & Labeller Setup (`XFMR_4` — Green Domain)

| Pin / Label | Diagram Tag | Device Type | Role |
| :--- | :--- | :--- | :--- |
| **`d0`** | `DIAL_RECIPE` | Logic Dial (`Kit (Logic I/O)`, `Mode = 9`) | Selects alloy recipe `0`–`9`. |
| **`d1`** | `AF` | Advanced Furnace *(2-Port: Green Power + White Data)* | Reads `Temperature`/`Pressure`, sets `SettingInput`/`SettingOutput`, and triggers `Activate` when recipe window is met. |
| **`d2`** | `VALVE_CH4` | Digital Valve | Injects `10 L` `CH4` slugs for combustion heating (`2:1` `O2:CH4`). |
| **`d3`** | `VALVE_O2` | Digital Valve | Injects `10 L` `O2` slugs paired with `VALVE_CH4`. |
| **`d4`** | `VALVE_N2_HOT` | Digital Valve | Injects `10 L` `≥ 2,160 K` `N2_HOT` slugs to raise pressure/temp safely without adding fuel. |
| **`d5`** | `VALVE_N2_COLD` | Digital Valve | Injects `10 L` `~18 °C` `N2_COLD` slugs to trim excess temperature while building pressure. |
| **Label `<u>PA_STUB_O2</u>`** | `PA_STUB_O2` | Pipe Analyzer *(on `10 L` `O2` stub)* | Verifies `O2` stub pressure `≥ 2,000 kPa` before opening `VALVE_O2`. |
| **Label `<u>PA_STUB_CH4</u>`** | `PA_STUB_CH4` | Pipe Analyzer *(on `10 L` `CH4` stub)* | Verifies `CH4` stub pressure `≥ 2,000 kPa` before opening `VALVE_CH4`. |
| **Label `<u>PA_STUB_HOT</u>`** | `PA_STUB_HOT` | Pipe Analyzer *(on `10 L` `N2_HOT` stub)* | Verifies `N2_HOT` stub pressure `≥ 2,000 kPa` before opening `VALVE_N2_HOT`. |
| **Label `<u>PA_STUB_COLD</u>`** | `PA_STUB_COLD` | Pipe Analyzer *(on `10 L` `N2_COLD` stub)* | Verifies `N2_COLD` stub pressure `≥ 2,000 kPa` before opening `VALVE_N2_COLD`. |
| **Label `<u>F_PUMP</u>`** | `F_PUMP` | Turbo Volume Pump (`100 L`) | Evacuates furnace exhaust into `EXH_HOT` during Purge (`Dial = 0`) or over-pressure trim. |
| **Label `<u>LED_RECIPE</u>`** | `LED_RECIPE` | **Small LED Display** (`1x Kit (Console)`, `StructureConsoleLED5`) | Displays active recipe number (`0`–`9`). |
| **Label `<u>LED_STATUS</u>`** | `LED_STATUS` | **Small LED Display** (`1x Kit (Console)`, `StructureConsoleLED5`) | Displays state code (`0` = Purge/Idle, `1` = Fuel Heat, `2` = Hot N2, `3` = Cold N2, `4` = Ready). |
| **Label `<u>LED_TEMP</u>`** | `LED_TEMP` | **Medium LED Display** (`2x Kit (Console)`, `StructureConsoleLED8`) | Displays live furnace Kelvin temperature (`K`). |
| **Label `<u>LED_PRESS</u>`** | `LED_PRESS` | **Medium LED Display** (`2x Kit (Console)`, `StructureConsoleLED8`) | Displays live furnace pressure (`kPa`). |

---

## IC10 Code (`AF_Recipe_Controller.ic10`)

```ic10
# Automated Advanced Furnace Alloy Recipe & 4-Screen LED Telemetry Controller
# Isolated Network: XFMR_4 (Green Domain + White Data-Only Port for AF)
#
# Device Pins:
# d0: DIAL_RECIPE   (Logic Dial, Mode = 9)
# d1: AF            (Advanced Furnace)
# d2: VALVE_CH4     (Digital Valve on 10 L CH4 stub)
# d3: VALVE_O2      (Digital Valve on 10 L O2 stub)
# d4: VALVE_N2_HOT  (Digital Valve on 10 L N2_HOT stub)
# d5: VALVE_N2_COLD (Digital Valve on 10 L N2_COLD stub)
#
# Batch-Targeted Devices on XFMR_4 (Use Labeller for exact names):
# - "PA_STUB_O2"   (StructurePipeAnalysizer on 10 L O2 stub)
# - "PA_STUB_CH4"  (StructurePipeAnalysizer on 10 L CH4 stub)
# - "PA_STUB_HOT"  (StructurePipeAnalysizer on 10 L N2_HOT stub)
# - "PA_STUB_COLD" (StructurePipeAnalysizer on 10 L N2_COLD stub)
# - "F_PUMP"       (StructureTurboVolumePump @ 100 L)
# - "LED_RECIPE"   (StructureConsoleLED5 - Small LED Display, 1x Kit Console)
# - "LED_STATUS"   (StructureConsoleLED5 - Small LED Display, 1x Kit Console)
# - "LED_TEMP"     (StructureConsoleLED8 - Medium LED Display, 2x Kit Console)
# - "LED_PRESS"    (StructureConsoleLED8 - Medium LED Display, 2x Kit Console)

alias dialRecipe d0
alias furnace    d1
alias vCH4       d2
alias vO2        d3
alias vHot       d4
alias vCold      d5

define HASH_PA         HASH("StructurePipeAnalysizer")
define NAME_STUB_O2    HASH("PA_STUB_O2")
define NAME_STUB_CH4   HASH("PA_STUB_CH4")
define NAME_STUB_HOT   HASH("PA_STUB_HOT")
define NAME_STUB_COLD  HASH("PA_STUB_COLD")

define HASH_PUMP_TURBO HASH("StructureTurboVolumePump")
define NAME_FPUMP      HASH("F_PUMP")

define HASH_LED_SM     HASH("StructureConsoleLED5")
define HASH_LED_MD     HASH("StructureConsoleLED8")
define NAME_LED_REC    HASH("LED_RECIPE")
define NAME_LED_STAT   HASH("LED_STATUS")
define NAME_LED_TEMP   HASH("LED_TEMP")
define NAME_LED_PRESS  HASH("LED_PRESS")

define MIN_STUB_KPA    2000.0   # Require 10 L stub >= 2,000 kPa before opening valve
define TEMP_BAND_K     60.0     # Acceptable +/- temperature window around target
define PRESS_BAND_KPA  1500.0   # Acceptable +/- pressure window around target

# Registers
alias rRecipe      r0
alias rCurTemp     r1
alias rCurPress    r2
alias rTgtTemp     r3
alias rTgtPress    r4
alias rStatus      r5   # 0=Purge, 1=FuelHeat, 2=HotN2, 3=ColdN2, 4=Ready
alias rOpenCH4     r6
alias rOpenO2      r7
alias rOpenHot     r8
alias rOpenCold    r9
alias rFPumpOn     r10
alias rInSetting   r11
alias rOutSetting  r12
alias rTmp         r13
alias rTmp2        r14

# Turn on all 4 LED displays once at startup
sbn HASH_LED_SM NAME_LED_REC   On 1
sbn HASH_LED_SM NAME_LED_STAT  On 1
sbn HASH_LED_MD NAME_LED_TEMP  On 1
sbn HASH_LED_MD NAME_LED_PRESS On 1

main:
    yield
    move rOpenCH4    0
    move rOpenO2     0
    move rOpenHot    0
    move rOpenCold   0
    move rFPumpOn    0
    move rInSetting  100
    move rOutSetting 0

    l rRecipe   dialRecipe Setting
    l rCurTemp  furnace    Temperature
    l rCurPress furnace    Pressure

    # Lookup target Temperature (K) and Pressure (kPa) for Dial 0-9
    beq rRecipe 1 rec_steel
    beq rRecipe 2 rec_electrum
    beq rRecipe 3 rec_solder
    beq rRecipe 4 rec_invar
    beq rRecipe 5 rec_constantan
    beq rRecipe 6 rec_inconel
    beq rRecipe 7 rec_waspaloy
    beq rRecipe 8 rec_hastelloy
    beq rRecipe 9 rec_astroloy

rec_purge:
    move rStatus     0
    move rInSetting  0
    move rOutSetting 100
    move rFPumpOn    1
    j apply_outputs

rec_steel:
    move rTgtTemp  1000.0
    move rTgtPress 2000.0
    j control_loop

rec_electrum:
    move rTgtTemp  800.0
    move rTgtPress 1500.0
    j control_loop

rec_solder:
    move rTgtTemp  500.0
    move rTgtPress 1500.0
    j control_loop

rec_invar:
    move rTgtTemp  1350.0
    move rTgtPress 19000.0
    j control_loop

rec_constantan:
    move rTgtTemp  1150.0
    move rTgtPress 21000.0
    j control_loop

rec_inconel:
    move rTgtTemp  1400.0
    move rTgtPress 24000.0
    j control_loop

rec_waspaloy:
    move rTgtTemp  1600.0
    move rTgtPress 52000.0
    j control_loop

rec_hastelloy:
    move rTgtTemp  1100.0
    move rTgtPress 27000.0
    j control_loop

rec_astroloy:
    move rTgtTemp  1900.0
    move rTgtPress 35000.0

control_loop:
    # Check if temperature is below (Target - Band)
    sub rTmp rTgtTemp TEMP_BAND_K
    blt rCurTemp rTmp need_heat

    # Check if temperature is above (Target + Band) -> cool with N2_COLD
    add rTmp rTgtTemp TEMP_BAND_K
    bgt rCurTemp rTmp need_cool

    # Temperature is inside target band -> check pressure window
    sub rTmp rTgtPress PRESS_BAND_KPA
    blt rCurPress rTmp need_press_hot

    add rTmp rTgtPress PRESS_BAND_KPA
    bgt rCurPress rTmp trim_overpress

    # Both Temperature and Pressure are inside target recipe window!
    move rStatus 4
    s furnace Activate 1
    j apply_outputs

need_heat:
    # Use Fuel + O2 combustion if pressure is well below target; otherwise use N2_HOT
    sub rTmp rTgtPress 3000.0
    bge rCurPress rTmp need_press_hot

    move rStatus 1
    lb rTmp  HASH_PA NAME_STUB_CH4 Pressure Average
    lb rTmp2 HASH_PA NAME_STUB_O2  Pressure Average
    sge rTmp  rTmp  MIN_STUB_KPA
    sge rTmp2 rTmp2 MIN_STUB_KPA
    and rOpenCH4 rTmp rTmp2
    move rOpenO2 rOpenCH4
    j apply_outputs

need_press_hot:
    move rStatus 2
    lb rTmp HASH_PA NAME_STUB_HOT Pressure Average
    sge rOpenHot rTmp MIN_STUB_KPA
    j apply_outputs

need_cool:
    move rStatus 3
    lb rTmp HASH_PA NAME_STUB_COLD Pressure Average
    sge rOpenCold rTmp MIN_STUB_KPA
    j apply_outputs

trim_overpress:
    move rStatus     3
    move rOutSetting 25
    move rFPumpOn    1

apply_outputs:
    s   vCH4    On rOpenCH4
    s   vO2     On rOpenO2
    s   vHot    On rOpenHot
    s   vCold   On rOpenCold
    s   furnace SettingInput  rInSetting
    s   furnace SettingOutput rOutSetting
    sbn HASH_PUMP_TURBO NAME_FPUMP On rFPumpOn

    # Update 2x Small LEDs (LED_RECIPE, LED_STATUS) & 2x Medium LEDs (LED_TEMP, LED_PRESS)
    sbn HASH_LED_SM NAME_LED_REC   Setting rRecipe
    sbn HASH_LED_SM NAME_LED_STAT  Setting rStatus
    sbn HASH_LED_MD NAME_LED_TEMP  Setting rCurTemp
    sbn HASH_LED_MD NAME_LED_PRESS Setting rCurPress

    j main
```
