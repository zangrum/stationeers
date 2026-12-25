# 7-Gas Filtration Spine Controller (`Filtration_7Unit.ic10`)

* **Script File:** [Filtration_7Unit.ic10](./Filtration_7Unit.ic10) *(same script flashed into all 7 Filtration Units)*
* **Isolated Network:** Behind `XFMR_1` (`Transformer 1` — **Orange** domain) — see [New-Advanced-Furnace-Wiring.md](./New-Advanced-Furnace-Wiring.md)
* **Build Diagrams:** [Subsystem 2: Main Gas Filtration Spine](./Subsystem2-FiltrationSpine.md) & [Subsystem 3: Pure Gas Storage](./Subsystem3-PureGasStorage.md)

## Overview & Purpose
Every Filtration Unit on the parallel `MIX_BUS` runs an identical internal `IC10` chip that:
1. **Auto-Detects Installed Gas Filter (`Slot 0` / `Slot 1`):** Reads `PrefabHash` of the filter in `Slot 0` (falling back to `Slot 1` if `Slot 0` is empty) so one universal script handles all 7 units (`N2`, `O2`, `H2`, `CH4`, `N2O`, `CO2`, and `Pol`).
2. **Switches Between `Mode = 1` (Active) and `Mode = 0` (Idle) — Never Powering `Off`:** Keeps `On = 1` permanently enabled and toggles **`Mode = 1` (Filtering)** only when `MIX_BUS` (`Input` port) contains the matching gas (`Pressure > 0` and `Ratio > 0`), dropping cleanly to **`Mode = 0` (Idle)** when no relevant gas is present so filter durability is preserved without shutting the machine down.
3. **Drives Paired `100 L` Turbo Volume Pump (`d0` = `VP_*`):** Turns on the unit's dedicated output **Turbo Volume Pump** (`100 L`) whenever the Filtration Unit is actively filtering (`Mode == 1`) or residual gas remains in the output stub (`PressureOutput > 0.5 kPa`), holding the filter output stub near `~0 kPa` for maximum filtration speed.

---

## Pinout & Filter Setup (`XFMR_1` — Orange Domain)

| Unit # | Filtration Unit | Installed Filter (`2x` Medium/Heavy) | Screw `d0` Target (`100 L` Turbo Volume Pump) |
| :---: | :--- | :--- | :--- |
| **1** | `Filtration 1: N2` | `Gas Filter (Nitrogen)` | `VP_N2` |
| **2** | `Filtration 2: O2` | `Gas Filter (Oxygen)` | `VP_O2` |
| **3** | `Filtration 3: H2` | `Gas Filter (Hydrogen)` | `VP_H2` |
| **4** | `Filtration 4: CH4` | `Gas Filter (Methane)` | `VP_CH4` |
| **5** | `Filtration 5: N2O` | `Gas Filter (Nitrous Oxide)` | `VP_N2O` |
| **6** | `Filtration 6: CO2` | `Gas Filter (Carbon Dioxide)` | `VP_CO2` |
| **7** | `Filtration 7: Pol` | `Gas Filter (Pollutants)` | `VP_POL` |

---

## IC10 Code (`Filtration_7Unit.ic10`)

```ic10
# Universal 7-Gas Filtration Unit & Paired Turbo Volume Pump Controller
# Isolated Network: XFMR_1 (Orange Domain)
# Flashed into the internal IC10 slot of all 7 Filtration Units (db)
#
# Device Pins:
# db: Filtration Unit (self) -> On = 1 always; Mode = 1 (Active) / 0 (Idle)
# d0: Paired Turbo Volume Pump (VP_N2, VP_O2, VP_H2, VP_CH4, VP_N2O, VP_CO2, VP_POL @ 100 L)

alias outPump d0

# Medium & Heavy Filter Prefab Hashes (Stationeers Gases Update)
define FLT_N2_M   HASH("ItemGasFilterNitrogen")
define FLT_N2_H   HASH("ItemGasFilterNitrogenHeavy")
define FLT_O2_M   HASH("ItemGasFilterOxygen")
define FLT_O2_H   HASH("ItemGasFilterOxygenHeavy")
define FLT_H2_M   HASH("ItemGasFilterHydrogen")
define FLT_H2_H   HASH("ItemGasFilterHydrogenHeavy")
define FLT_CH4_M  HASH("ItemGasFilterMethane")
define FLT_CH4_H  HASH("ItemGasFilterMethaneHeavy")
define FLT_N2O_M  HASH("ItemGasFilterNitrousOxide")
define FLT_N2O_H  HASH("ItemGasFilterNitrousOxideHeavy")
define FLT_CO2_M  HASH("ItemGasFilterCarbonDioxide")
define FLT_CO2_H  HASH("ItemGasFilterCarbonDioxideHeavy")
define FLT_POL_M  HASH("ItemGasFilterPollutants")
define FLT_POL_H  HASH("ItemGasFilterPollutantsHeavy")

define MIN_OUT_KPA 0.5   # Keep VP_* running until filter output stub < 0.5 kPa

# Registers
alias rFilter   r0
alias rRatio    r1
alias rInPress  r2
alias rOutPress r3
alias rActive   r4
alias rPumpOn   r5
alias rTmp      r6

# Keep Filtration Unit powered On permanently; Mode toggles 1 (Active) vs 0 (Idle)
s db On 1

main:
    yield
    s db On 1

    # Read filter prefab from Slot 0 (fallback to Slot 1 if Slot 0 is empty)
    ls rFilter db 0 PrefabHash
    bnez rFilter check_in_press
    ls rFilter db 1 PrefabHash

check_in_press:
    l rInPress  db PressureInput
    l rOutPress db PressureOutput
    move rRatio 0
    blez rInPress set_state

    # Match installed filter hash -> read corresponding gas ratio on Input port
    beq rFilter FLT_N2_M  read_n2
    beq rFilter FLT_N2_H  read_n2
    beq rFilter FLT_O2_M  read_o2
    beq rFilter FLT_O2_H  read_o2
    beq rFilter FLT_H2_M  read_h2
    beq rFilter FLT_H2_H  read_h2
    beq rFilter FLT_CH4_M read_ch4
    beq rFilter FLT_CH4_H read_ch4
    beq rFilter FLT_N2O_M read_n2o
    beq rFilter FLT_N2O_H read_n2o
    beq rFilter FLT_CO2_M read_co2
    beq rFilter FLT_CO2_H read_co2
    beq rFilter FLT_POL_M read_pol
    beq rFilter FLT_POL_H read_pol
    j set_state

read_n2:
    l rRatio db RatioNitrogenInput
    j set_state
read_o2:
    l rRatio db RatioOxygenInput
    j set_state
read_h2:
    l rRatio db RatioHydrogenInput
    j set_state
read_ch4:
    l rRatio db RatioMethaneInput
    j set_state
read_n2o:
    l rRatio db RatioNitrousOxideInput
    j set_state
read_co2:
    l rRatio db RatioCarbonDioxideInput
    j set_state
read_pol:
    l rRatio db RatioPollutantInput

set_state:
    # Mode = 1 (Active) if target gas ratio > 0; Mode = 0 (Idle) when none present
    sgt rActive rRatio 0
    s db Mode rActive

    # Run paired VP_* Turbo Volume Pump if actively filtering OR output stub > 0.5 kPa
    sgt rTmp rOutPress MIN_OUT_KPA
    or  rPumpOn rActive rTmp
    bdns outPump main
    s outPump On rPumpOn
    j main
```
