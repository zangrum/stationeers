# Recipe-Driven Advanced Furnace Smelting Controller (`AF_Recipe_Controller.ic10`)

* **Script File:** [AF_Recipe_Controller.ic10](./AF_Recipe_Controller.ic10)
* **Isolated Network:** Behind `XFMR_4` (`Transformer 4` — **Green** domain) — see [New-Advanced-Furnace-Wiring.md](./New-Advanced-Furnace-Wiring.md)

## Overview & Purpose
`AF_Recipe_Controller.ic10` automates alloy smelting in the **Advanced Furnace** using a **Logic Dial** (`0`–`9`), a **Methane (`CH4`) + Oxygen (`O2`)** combustion boost stage, and your dual-tank **Nitrogen (`N2_HOT` / `N2_COLD`)** thermal battery—paired with **uniform `1-Pipe (10 L)` metered injection stubs** and a **4-screen LED Console telemetry wall**.

* **Uniform `1-Pipe (10 L)` Metered Stubs + Pre-Charge Verification:** Each manifold Pressure Regulator (`PR_*`, set to **`2,500–5,000 kPa`**) mounts directly at the Furnace Injection Manifold separated from its Digital Valve (`VALVE_*`) by **strictly 1 single insulated pipe segment (`10 L`)** fitted with a batch-named **Pipe Analyzer** (`<u>PA_STUB_CH4</u>`, `<u>PA_STUB_O2</u>`, `<u>PA_STUB_HOT</u>`, `<u>PA_STUB_COLD</u>`). `AF_Recipe_Controller.ic10` verifies each stub has recharged to **`≥ 2,000 kPa`** before opening its valve so every pulse injects an identical, full-pressure `10 L` molar slug.
* **Two-Stage Thermal Regulation:** Uses pulsed `2:1` `CH4:O2` combustion bursts for rapid high-temperature climbs (`> 1,300 K`), then switches to flameless `N2_HOT` (`≥ 2,160 K`) and `N2_COLD` (`~18 °C`) trimming so tight temperature bands (such as **Hastelloy** `950–1,000 K`) never overshoot.
* **Precision Pressure Control:** Uses `N2_HOT`/`N2_COLD` injection to build pressure and throttles the Advanced Furnace's internal output pump (`SettingOutput` from `25 L` down to `3 L` near target) while running the **`<u>F_PUMP</u>` Turbo Volume Pump** (`100 L` max) to nail narrow pressure windows like **Inconel** (`23.55–23.95 MPa`).
* **4-Screen LED Telemetry Wall:** Drives four batch-named **Console LED Displays** (`<u>LED_RECIPE</u>`, `<u>LED_STATUS</u>`, `<u>LED_TEMP</u>`, `<u>LED_PRESS</u>`) without consuming any IC Housing screw pins (`d0`–`d5`).

---

## Alloy Recipe Lookup Table (`Dial` Setting `0`–`9`)

Set your **Logic Dial** (`d0`) to `Mode = 9`. Each position targets the midpoint of that alloy's valid temperature and pressure window:

| Dial (`d0`) | Alloy / Mode | Required Ores / Ingots | Target Temp (`K`) | Safe Temp Band (`K`) | Target Press (`MPa`) | Safe Press Band (`MPa`) |
| :---: | :--- | :--- | :---: | :---: | :---: | :---: |
| **`0`** | **Idle / Purge** | *(Evacuates chamber)* | `0 K` | — | `0.0 MPa` | `0.0 MPa` |
| **`1`** | **Steel** *(also Iron/Si/Ni)* | `3 Iron + 1 Coal` | `1,100 K` | `950 – 5,000 K` | `2.0 MPa` | `1.2 – 50.0 MPa` |
| **`2`** | **Electrum** | `1 Gold + 1 Silver` | `800 K` | `650 – 5,000 K` | `1.6 MPa` | `0.9 – 2.3 MPa` |
| **`3`** | **Solder** | `1 Iron + 1 Lead` | `450 K` | `370 – 530 K` | `2.0 MPa` | `1.2 – 50.0 MPa` |
| **`4`** | **Invar** | `1 Iron + 1 Nickel` | `1,350 K` | `1,220 – 1,480 K` | `19.0 MPa` | `18.2 – 19.8 MPa` |
| **`5`** | **Constantan** | `1 Copper + 1 Nickel` | `1,200 K` | `1,050 – 9,500 K` | `22.0 MPa` | `20.5 – 50.0 MPa` |
| **`6`** | **Inconel** | `2 Gold + 1 Nickel + 1 Steel` | `900 K` | `650 – 5,000 K` | `23.75 MPa` | `23.55 – 23.95 MPa` |
| **`7`** | **Waspaloy** | `2 Lead + 1 Silver + 1 Nickel` | `600 K` | `430 – 770 K` | `52.0 MPa` | `50.5 – 55.0 MPa` |
| **`8`** | **Hastelloy** | `2 Silver + 1 Nickel + 1 Cobalt` | `975 K` | `955 – 995 K` | `27.5 MPa` | `25.5 – 29.5 MPa` |
| **`9`** | **Astroloy** *(or Stellite)* | `2 Steel + 1 Copper + 1 Cobalt` | `1,900 K` | `1,820 – 5,000 K` | `35.0 MPa` | `30.5 – 39.5 MPa` |

> **Smelting Stellite (`2 Silicon + 1 Silver + 1 Cobalt`):** Stellite requires `≥ 1,800 K` and `10–20 MPa`. Select **Dial `9`** until `LED_TEMP` reaches `1,900 K`, then switch to **Dial `0` (Purge)**—as `LED_PRESS` bleeds down past `20.0 MPa` (into `10–20 MPa`), press the furnace's manual **Activate** button (or flip back to Dial `9` once inside `10–20 MPa`) while temperature is still `> 1,800 K`.

---

## Special Setup & Labeller Instructions (`XFMR_4` — Green Network)

### 1. IC Housing Pinout (`d0`–`d5`)
Wire the 6 screw pins on the **IC Housing** (`XFMR_4` network) to the following devices:

| Pin | Diagram Tag | Device Type | Role |
| :--- | :--- | :--- | :--- |
| **`d0`** | `DIAL_RECIPE` | Logic Dial (`Mode = 9`) | Selects active recipe (`0` = Purge, `1`–`9` = Alloys). |
| **`d1`** | `AF` | Advanced Furnace | Reads `Temperature`/`Pressure`/`RatioMethane`/`RatioOxygen`; sets `SettingInput`, `SettingOutput`, and `Activate`. |
| **`d2`** | `VALVE_CH4` | Digital Valve | Meters Methane (`CH4`) from `10 L` stub (`<u>PA_STUB_CH4</u>`) into `AF_IN`. |
| **`d3`** | `VALVE_O2` | Digital Valve | Meters Oxygen (`O2`) from `10 L` stub (`<u>PA_STUB_O2</u>`) into `AF_IN`. |
| **`d4`** | `VALVE_N2_HOT` | Digital Valve | Meters `N2_HOT` from `10 L` stub (`<u>PA_STUB_HOT</u>`) into `AF_IN`. |
| **`d5`** | `VALVE_N2_COLD` | Digital Valve | Meters `N2_COLD` from `10 L` stub (`<u>PA_STUB_COLD</u>`) into `AF_IN`. |

### 2. Labeller Names for Batch-Controlled (`lb` / `sbn`) Devices
Use a **Labeller** with the **exact** case-sensitive names below for the 4 stub Pipe Analyzers, exhaust turbo pump, and 4 LED Console displays on the `XFMR_4` (**Green**) network:

| Device Type | Exact Labeller Name | Role / Display Mode |
| :--- | :--- | :--- |
| **Pipe Analyzer** *(on `PR_CH4`→`VALVE_CH4` `10 L` stub)* | `<u>PA_STUB_CH4</u>` | Verifies `CH4` `10 L` stub is charged `≥ 2,000 kPa` before opening `VALVE_CH4` (and requires `<u>PA_STUB_O2</u> ≥ 2,000 kPa` so combustion bursts stay balanced). |
| **Pipe Analyzer** *(on `PR_O2`→`VALVE_O2` `10 L` stub)* | `<u>PA_STUB_O2</u>` | Verifies `O2` `10 L` stub is charged `≥ 2,000 kPa` before opening `VALVE_O2`. |
| **Pipe Analyzer** *(on `PR_HOT`→`VALVE_N2_HOT` `10 L` stub)* | `<u>PA_STUB_HOT</u>` | Verifies `N2_HOT` `10 L` stub is charged `≥ 2,000 kPa` before opening `VALVE_N2_HOT`. |
| **Pipe Analyzer** *(on `PR_COLD`→`VALVE_N2_COLD` `10 L` stub)* | `<u>PA_STUB_COLD</u>` | Verifies `N2_COLD` `10 L` stub is charged `≥ 2,000 kPa` before opening `VALVE_N2_COLD`. |
| **Turbo Volume Pump** | `<u>F_PUMP</u>` | Must be **`StructureTurboVolumePump`** (`Kit (Turbo Volume Pump)`), set to **100 L**. Runs automatically whenever the furnace bleeds exhaust (`SettingOutput > 0`). |
| **Console LED Display** | `<u>LED_RECIPE</u>` | Displays active Dial index (`0`–`9`). Color: **Blue (`0`)** when idle, **White (`6`)** when active. |
| **Console LED Display** | `<u>LED_STATUS</u>` | Displays numeric status code (`0`–`6`, `99`). Color changes dynamically by state. |
| **Console LED Display** | `<u>LED_TEMP</u>` | Displays current furnace temperature in **Kelvin (`K`)**. Color: **Red (`4`)** if too cold, **Orange (`3`)** if too hot, **Green (`2`)** in-band. |
| **Console LED Display** | `<u>LED_PRESS</u>` | Displays current furnace pressure in **kPa**. Color: **Yellow (`5`)** if too low, **Orange (`3`)** if too high, **Green (`2`)** in-band, **Red (`4`)** if `> 56 MPa`. |

> **Regulator Dial Setting Note:** Because `AF_Recipe_Controller.ic10` waits for each `10 L` stub to reach **`≥ 2,000 kPa`** (`MIN_STUB_KPA`) before opening its valve, set `PR_CH4`, `PR_O2`, `PR_HOT`, and `PR_COLD` to **`2,500–5,000 kPa`** (`≥ 2,500 kPa` so they fill past `2,000 kPa` within 1–2 ticks).

### 3. `LED_STATUS` Numeric Code Reference

| Code on `LED_STATUS` | LED Color | Meaning |
| :---: | :---: | :--- |
| **`0`** | **Blue (`0`)** | **Idle / Chamber Evacuated** (`Dial = 0` and chamber `< 1 kPa`). |
| **`1`** | **Yellow (`5`)** | **Purging / Bleeding Pressure** (`Dial = 0` evacuation or venting excess pressure). |
| **`2`** | **Red (`4`)** | **Heating (`CH4 + O2` Combustion Boost)** (climbing rapidly toward `> 1,300 K`; waits until both `CH4` & `O2` stubs are `≥ 2,000 kPa`). |
| **`3`** | **Orange (`3`)** | **Heating (`N2_HOT` Flameless Trim)** (raising temperature cleanly once `PA_STUB_HOT ≥ 2,000 kPa`). |
| **`4`** | **Blue (`0`)** | **Cooling (`N2_COLD` Trim)** (lowering temperature cleanly once `PA_STUB_COLD ≥ 2,000 kPa`). |
| **`5`** | **Yellow (`5`)** | **Pressurizing (`N2_HOT` / `N2_COLD`)** (temperature is in-band; building chamber pressure once stub `≥ 2,000 kPa`). |
| **`6`** | **Green (`2`)** | **Ready / Smelting (`Activate = 1`)** (both Temperature and Pressure are inside target band). |
| **`99`** | **Red (`4`)** | **Over-Pressure Emergency Bleed** (`Pressure > 56,000 kPa` safety lockout). |

---

## IC10 Code (`AF_Recipe_Controller.ic10`)

```ic10
# Recipe-Driven Advanced Furnace Controller with 10L Stub Pre-Charge Verification & 4 LEDs
# Matches New-Advanced-Furnace-Wiring.md (XFMR_4) & AF_Recipe_Controller.md
#
# Device Pins:
# d0: DIAL_RECIPE   (Logic Dial, Mode = 9)
# d1: AF            (Advanced Furnace)
# d2: VALVE_CH4     (Digital Valve - 10L CH4 Stub -> AF_IN)
# d3: VALVE_O2      (Digital Valve - 10L O2 Stub -> AF_IN)
# d4: VALVE_N2_HOT  (Digital Valve - 10L N2_HOT Stub -> AF_IN)
# d5: VALVE_N2_COLD (Digital Valve - 10L N2_COLD Stub -> AF_IN)

alias dialRecipe d0
alias af         d1
alias vCH4       d2
alias vO2        d3
alias vN2Hot     d4
alias vN2Cold    d5

# Batch-Targeted Pipe Analyzers on 1-Pipe (10L) Metering Stubs (XFMR_4 Green Network)
define HASH_PA        HASH("StructurePipeAnalysizer")
define NAME_STUB_CH4  HASH("PA_STUB_CH4")
define NAME_STUB_O2   HASH("PA_STUB_O2")
define NAME_STUB_HOT  HASH("PA_STUB_HOT")
define NAME_STUB_COLD HASH("PA_STUB_COLD")

# Minimum 10L Stub Pre-Charge Pressure (kPa) before opening any valve
# Set PR_CH4, PR_O2, PR_HOT, PR_COLD to 2,500 - 5,000 kPa
define MIN_STUB_KPA   2000.0

# Batch-Targeted Exhaust Turbo Pump & 4 LED Consoles (XFMR_4 Green Network)
define HASH_PUMP      HASH("StructureTurboVolumePump")
define NAME_FPUMP     HASH("F_PUMP")

define HASH_LED       HASH("StructureConsoleLED5")
define NAME_LED_REC   HASH("LED_RECIPE")
define NAME_LED_STAT  HASH("LED_STATUS")
define NAME_LED_TEMP  HASH("LED_TEMP")
define NAME_LED_PRES  HASH("LED_PRESS")

# Stationeers Console LED Color Constants
define COL_BLUE       0
define COL_GREEN      2
define COL_ORANGE     3
define COL_RED        4
define COL_YELLOW     5
define COL_WHITE      6

# Hard Safety Ceiling (Furnace bursts at 60 MPa)
define HARD_MAX_KPA   56000.0

# Registers
alias rRecipe    r0
alias rTgtTemp   r1
alias rMinTemp   r2
alias rMaxTemp   r3
alias rTgtPress  r4
alias rMinPress  r5
alias rMaxPress  r6
alias rCurTemp   r7
alias rCurPress  r8
alias rOutFlow   r9
alias rInFlow    r10
alias rFuelOpen  r11
alias rOxOpen    r12
alias rHotOpen   r13
alias rColdOpen  r14
alias rStatus    r15

main:
    yield
    move rFuelOpen 0
    move rOxOpen   0
    move rHotOpen  0
    move rColdOpen 0
    move rInFlow   0
    move rOutFlow  0
    move rStatus   0

    l rRecipe   dialRecipe Setting
    round rRecipe rRecipe
    l rCurTemp  af Temperature
    l rCurPress af Pressure

    # Hard over-pressure emergency bleed (> 56 MPa)
    bgt rCurPress HARD_MAX_KPA emergency_bleed

    # Dispatch recipe parameters (0 = Purge/Idle, 1-9 = Alloys)
    beq rRecipe 0 mode_purge
    beq rRecipe 1 rec_steel
    beq rRecipe 2 rec_electrum
    beq rRecipe 3 rec_solder
    beq rRecipe 4 rec_invar
    beq rRecipe 5 rec_constantan
    beq rRecipe 6 rec_inconel
    beq rRecipe 7 rec_waspaloy
    beq rRecipe 8 rec_hastelloy
    beq rRecipe 9 rec_astroloy
    j mode_purge

# --- Recipe Definitions (Temps in K, Pressures in kPa) ---
rec_steel:      # 900K+, 1-100 MPa
    move rTgtTemp 1100.0
    move rMinTemp 950.0
    move rMaxTemp 5000.0
    move rTgtPress 2000.0
    move rMinPress 1200.0
    move rMaxPress 50000.0
    j control_loop

rec_electrum:   # 600K+, 0.8-2.4 MPa
    move rTgtTemp 800.0
    move rMinTemp 650.0
    move rMaxTemp 5000.0
    move rTgtPress 1600.0
    move rMinPress 900.0
    move rMaxPress 2300.0
    j control_loop

rec_solder:     # 350-550K, 1-100 MPa
    move rTgtTemp 450.0
    move rMinTemp 370.0
    move rMaxTemp 530.0
    move rTgtPress 2000.0
    move rMinPress 1200.0
    move rMaxPress 50000.0
    j control_loop

rec_invar:      # 1200-1500K, 18-20 MPa
    move rTgtTemp 1350.0
    move rMinTemp 1220.0
    move rMaxTemp 1480.0
    move rTgtPress 19000.0
    move rMinPress 18200.0
    move rMaxPress 19800.0
    j control_loop

rec_constantan: # 1000-10000K, 20-100 MPa
    move rTgtTemp 1200.0
    move rMinTemp 1050.0
    move rMaxTemp 9500.0
    move rTgtPress 22000.0
    move rMinPress 20500.0
    move rMaxPress 50000.0
    j control_loop

rec_inconel:    # 600K+, 23.5-24.0 MPa (Tight pressure band)
    move rTgtTemp 900.0
    move rMinTemp 650.0
    move rMaxTemp 5000.0
    move rTgtPress 23750.0
    move rMinPress 23550.0
    move rMaxPress 23950.0
    j control_loop

rec_waspaloy:   # 400-800K, 50-100 MPa
    move rTgtTemp 600.0
    move rMinTemp 430.0
    move rMaxTemp 770.0
    move rTgtPress 52000.0
    move rMinPress 50500.0
    move rMaxPress 55000.0
    j control_loop

rec_hastelloy:  # 950-1000K, 25-30 MPa (Tight temp band)
    move rTgtTemp 975.0
    move rMinTemp 955.0
    move rMaxTemp 995.0
    move rTgtPress 27500.0
    move rMinPress 25500.0
    move rMaxPress 29500.0
    j control_loop

rec_astroloy:   # 1000K+ (1800K+ for Stellite), 30-40 MPa
    move rTgtTemp 1900.0
    move rMinTemp 1820.0
    move rMaxTemp 5000.0
    move rTgtPress 35000.0
    move rMinPress 30500.0
    move rMaxPress 39500.0
    j control_loop

# --- Main Thermal & Pressure Regulation ---
control_loop:
    # 1. Combustion Boost (only when T < MinTemp AND TgtTemp > 1300K)
    sgt r15 rTgtTemp 1300.0
    slt r14 rCurTemp rMinTemp
    and r15 r15 r14
    move r14 0
    bnez r15 combustion_boost

    # 2. Flameless Thermal Control using N2_HOT & N2_COLD
    blt rCurTemp rMinTemp heat_with_n2
    bgt rCurTemp rMaxTemp cool_with_n2
    j check_pressure

combustion_boost:
    move rStatus 2
    # Verify BOTH 10L stubs (PA_STUB_CH4 & PA_STUB_O2) are full (>= 2,000 kPa)
    lb r15 HASH_PA NAME_STUB_CH4 Pressure Average
    blt r15 MIN_STUB_KPA boost_wait_stub
    lb r15 HASH_PA NAME_STUB_O2  Pressure Average
    blt r15 MIN_STUB_KPA boost_wait_stub

    l r15 af RatioMethane
    slt rFuelOpen r15 0.04
    l r15 af RatioOxygen
    slt rOxOpen   r15 0.02
boost_wait_stub:
    move rInFlow 20.0
    s af Activate 1
    j check_pressure

heat_with_n2:
    move rStatus 3
    # Verify 10L N2_HOT stub (PA_STUB_HOT) is full (>= 2,000 kPa) before opening
    lb r15 HASH_PA NAME_STUB_HOT Pressure Average
    sge rHotOpen r15 MIN_STUB_KPA
    move rInFlow 30.0
    slt r15 rCurPress rMaxPress
    bnez r15 apply_outputs
    move rOutFlow 25.0
    j apply_outputs

cool_with_n2:
    move rStatus 4
    # Verify 10L N2_COLD stub (PA_STUB_COLD) is full (>= 2,000 kPa) before opening
    lb r15 HASH_PA NAME_STUB_COLD Pressure Average
    sge rColdOpen r15 MIN_STUB_KPA
    move rInFlow 30.0
    slt r15 rCurPress rMaxPress
    bnez r15 apply_outputs
    move rOutFlow 25.0
    j apply_outputs

check_pressure:
    blt rCurPress rMinPress pressurize_n2
    bgt rCurPress rMaxPress depressurize_af
    # Both Temperature and Pressure are inside target band: Smelt!
    move rStatus 6
    s af Activate 1
    j apply_outputs

pressurize_n2:
    move rStatus 5
    blt rCurTemp rTgtTemp press_hot
    # Verify 10L N2_COLD stub (PA_STUB_COLD) is full (>= 2,000 kPa)
    lb r15 HASH_PA NAME_STUB_COLD Pressure Average
    sge rColdOpen r15 MIN_STUB_KPA
    move rInFlow 25.0
    j apply_outputs

press_hot:
    # Verify 10L N2_HOT stub (PA_STUB_HOT) is full (>= 2,000 kPa)
    lb r15 HASH_PA NAME_STUB_HOT Pressure Average
    sge rHotOpen r15 MIN_STUB_KPA
    move rInFlow 25.0
    j apply_outputs

depressurize_af:
    move rStatus 1
    sub r15 rCurPress rTgtPress
    sgt r14 r15 1500.0
    select rOutFlow r14 25.0 3.0
    move r14 0
    j apply_outputs

mode_purge:
    sgt r15 rCurPress 1.0
    select rOutFlow r15 50.0 0.0
    select rStatus  r15 1 0
    j apply_outputs

emergency_bleed:
    move rOutFlow 100.0
    move rStatus  99

# --- Apply Valve/Pump Outputs & Update 4 LED Consoles ---
apply_outputs:
    s vCH4    On rFuelOpen
    s vO2     On rOxOpen
    s vN2Hot  On rHotOpen
    s vN2Cold On rColdOpen

    s af SettingInput  rInFlow
    s af SettingOutput rOutFlow

    # Run F_PUMP (Turbo Volume Pump) whenever furnace output pump is bleeding gas
    sgt r15 rOutFlow 0.0
    sbn HASH_PUMP NAME_FPUMP On r15

    # 1. Update LED_RECIPE (Value = Dial 0-9; Color = Blue if 0, White if 1-9)
    sbn HASH_LED NAME_LED_REC Setting rRecipe
    sgt r15 rRecipe 0
    select r15 r15 COL_WHITE COL_BLUE
    sbn HASH_LED NAME_LED_REC Color r15

    # 2. Update LED_STATUS (Value = Status Code; Color mapped by state)
    sbn HASH_LED NAME_LED_STAT Setting rStatus
    move r14 COL_BLUE
    beq rStatus 1  stat_yellow
    beq rStatus 2  stat_red
    beq rStatus 3  stat_orange
    beq rStatus 5  stat_yellow
    beq rStatus 6  stat_green
    beq rStatus 99 stat_red
    j write_stat_col
stat_yellow:
    move r14 COL_YELLOW
    j write_stat_col
stat_red:
    move r14 COL_RED
    j write_stat_col
stat_orange:
    move r14 COL_ORANGE
    j write_stat_col
stat_green:
    move r14 COL_GREEN
write_stat_col:
    sbn HASH_LED NAME_LED_STAT Color r14

    # 3. Update LED_TEMP (Value = Kelvin; Red < MinTemp, Orange > MaxTemp, Green in-band)
    round r15 rCurTemp
    sbn HASH_LED NAME_LED_TEMP Setting r15
    move r14 COL_GREEN
    beqz rRecipe write_temp_col
    blt rCurTemp rMinTemp temp_low
    bgt rCurTemp rMaxTemp temp_high
    j write_temp_col
temp_low:
    move r14 COL_RED
    j write_temp_col
temp_high:
    move r14 COL_ORANGE
write_temp_col:
    sbn HASH_LED NAME_LED_TEMP Color r14

    # 4. Update LED_PRESS (Value = kPa; Yellow < MinPress, Orange > MaxPress, Green in-band)
    round r15 rCurPress
    sbn HASH_LED NAME_LED_PRES Setting r15
    move r14 COL_GREEN
    bgt rCurPress HARD_MAX_KPA press_crit
    beqz rRecipe write_press_col
    blt rCurPress rMinPress press_low
    bgt rCurPress rMaxPress press_high
    j write_press_col
press_low:
    move r14 COL_YELLOW
    j write_press_col
press_high:
    move r14 COL_ORANGE
    j write_press_col
press_crit:
    move r14 COL_RED
write_press_col:
    sbn HASH_LED NAME_LED_PRES Color r14

    j main
```
