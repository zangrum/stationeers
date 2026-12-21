# 7-Unit Filtration Spine Controller

* **Standalone Script:** [FiltrationSpineController.ic10](./FiltrationSpineController.ic10)
* **Network Block:** `Transformer 1` (`XFMR_1`)

## Overview & Pinout
Install one `Integrated Circuit (IC10)` chip flashed with [FiltrationSpineController.ic10](./FiltrationSpineController.ic10) directly inside **each** of the 7 Filtration Units (`db`). No separate `Kit (IC Housing)` or Labeller names are required in this block.

| Pin | Device | Role |
| :--- | :--- | :--- |
| **`db`** | Filtration Unit *(Self)* | Reads installed filter hashes (`Slot 0` & `Slot 1`), remaining filter quantity, and input gas ratio. |
| **`d0`** | Output `Volume Pump` (`VP_*`) | Powers the line's Volume Pump (`VP_N2`, `VP_O2`, `VP_H2`, `VP_CH4`, `VP_N2O`, `VP_CO2`, `VP_POL`) on/off in lockstep with the Filtration Unit whenever that gas is present (`> 0.1%`). |

## IC10 Code (`FiltrationSpineController.ic10`)
```ic10
# Non-Blocking 7-Gas Filtration Unit Controller with Output Volume Pump
# Install inside each Filtration Unit (db)
# Storage overfill & condensation caps are enforced mechanically on each tank line
# via BPR -> Passive Vent (40 MPa N2/O2/H2/CH4, 5 MPa CO2, 1.5 MPa N2O/Pol).
#
# Device Pins:
# db: Filtration Unit (Self)
# d0: Filtered Output Volume Pump (VP_N2, VP_O2, VP_H2, VP_CH4, VP_N2O, VP_CO2, VP_POL)

alias filt      db
alias vpOut     d0

alias rSlot     r0
alias rHash     r1
alias rQty      r2
alias rRatio    r3
alias rRun      r4

define MIN_RATIO 0.001

# Gas Filter Prefab Hashes (Small / Medium / Heavy)
define F_O2_S   HASH("ItemGasFilterOxygen")
define F_O2_M   HASH("ItemGasFilterOxygenMedium")
define F_O2_L   HASH("ItemGasFilterOxygenHeavy")

define F_N2_S   HASH("ItemGasFilterNitrogen")
define F_N2_M   HASH("ItemGasFilterNitrogenMedium")
define F_N2_L   HASH("ItemGasFilterNitrogenHeavy")

define F_CO2_S  HASH("ItemGasFilterCarbonDioxide")
define F_CO2_M  HASH("ItemGasFilterCarbonDioxideMedium")
define F_CO2_L  HASH("ItemGasFilterCarbonDioxideHeavy")

define F_POL_S  HASH("ItemGasFilterPollutants")
define F_POL_M  HASH("ItemGasFilterPollutantsMedium")
define F_POL_L  HASH("ItemGasFilterPollutantsHeavy")

define F_N2O_S  HASH("ItemGasFilterNitrousOxide")
define F_N2O_M  HASH("ItemGasFilterNitrousOxideMedium")
define F_N2O_L  HASH("ItemGasFilterNitrousOxideHeavy")

define F_CH4_S  HASH("ItemGasFilterMethane")
define F_CH4_M  HASH("ItemGasFilterMethaneMedium")
define F_CH4_L  HASH("ItemGasFilterMethaneHeavy")

define F_H2_S   HASH("ItemGasFilterHydrogen")
define F_H2_M   HASH("ItemGasFilterHydrogenMedium")
define F_H2_L   HASH("ItemGasFilterHydrogenHeavy")

main:
    yield
    move rRun 0

    move rSlot 0
    jal check_slot

    move rSlot 1
    jal check_slot

    s filt On rRun
    bdns vpOut main
    s vpOut On rRun
    j main

check_slot:
    ls r0 filt rSlot Occupied
    beqz r0 ra
    ls rQty filt rSlot Quantity
    blez rQty ra
    ls rHash filt rSlot OccupantHash
    move rRatio 0

    # Oxygen
    beq rHash F_O2_S read_o2
    beq rHash F_O2_M read_o2
    beq rHash F_O2_L read_o2

    # Nitrogen
    beq rHash F_N2_S read_n2
    beq rHash F_N2_M read_n2
    beq rHash F_N2_L read_n2

    # Methane
    beq rHash F_CH4_S read_ch4
    beq rHash F_CH4_M read_ch4
    beq rHash F_CH4_L read_ch4

    # Hydrogen
    beq rHash F_H2_S read_h2
    beq rHash F_H2_M read_h2
    beq rHash F_H2_L read_h2

    # Carbon Dioxide
    beq rHash F_CO2_S read_co2
    beq rHash F_CO2_M read_co2
    beq rHash F_CO2_L read_co2

    # Pollutants
    beq rHash F_POL_S read_pol
    beq rHash F_POL_M read_pol
    beq rHash F_POL_L read_pol

    # Nitrous Oxide
    beq rHash F_N2O_S read_n2o
    beq rHash F_N2O_M read_n2o
    beq rHash F_N2O_L read_n2o
    j ra

read_o2:
    l rRatio filt RatioOxygenInput
    j eval_ratio
read_n2:
    l rRatio filt RatioNitrogenInput
    j eval_ratio
read_ch4:
    l rRatio filt RatioMethaneInput
    j eval_ratio
read_h2:
    l rRatio filt RatioHydrogenInput
    j eval_ratio
read_co2:
    l rRatio filt RatioCarbonDioxideInput
    j eval_ratio
read_pol:
    l rRatio filt RatioPollutantInput
    j eval_ratio
read_n2o:
    l rRatio filt RatioNitrousOxideInput
    j eval_ratio

eval_ratio:
    blt rRatio MIN_RATIO ra
    move rRun 1
    j ra
```
