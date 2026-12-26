# 7-Gas Filtration Spine Controller (`Filtration_7Unit.ic10`)

* **Script File:** [Filtration_7Unit.ic10](./Filtration_7Unit.ic10) *(same script flashed into all 7 Filtration Units)*
* **Isolated Network:** Behind `XFMR_1` (`Transformer 1` — **Orange** domain) — see [New-Advanced-Furnace-Wiring.md](./New-Advanced-Furnace-Wiring.md)
* **Build Diagrams:** [Subsystem 2: Main Gas Filtration Spine](./Subsystem2-FiltrationSpine.md) & [Subsystem 3: Pure Gas Storage](./Subsystem3-PureGasStorage.md)

## Overview & Purpose
Every Filtration Unit on the parallel `MIX_BUS` runs an identical internal `IC10` chip that:
1. **Auto-Detects Installed Medium (`...M`) or Heavy (`...L`) Gas Filter (`Slot 1` / `Slot 2`):** Reads `PrefabHash` of the filter in `Slot 1` (falling back to `Slot 2` if `Slot 1` is empty—skipping `Slot 0`, which holds the `IC10` chip) so one universal script handles all 7 units (`N2`, `O2`, `H2`, `CH4`, `N2O`, `CO2`, and `Pol`).
2. **Switches Between `Mode = 1` (Active) and `Mode = 0` (Idle) — Never Powering `Off`:** Keeps `On = 1` permanently enabled and toggles **`Mode = 1` (Filtering)** only when `MIX_BUS` (`Input` port) contains the matching gas (`Pressure > 0` and `Ratio > 0`), dropping cleanly to **`Mode = 0` (Idle)** when no relevant gas is present so filter durability is preserved without shutting the machine down.
3. **Drives Paired `100 L` Turbo Volume Pump (`d0` = `VP_*`):** Turns on the unit's dedicated output **Turbo Volume Pump** (`100 L`) whenever the Filtration Unit is actively filtering (`Mode == 1`) or residual gas remains in the output stub (`PressureOutput > 0.5 kPa`), holding the filter output stub near `~0 kPa` for maximum filtration speed.

---

## Pinout & Filter Setup (`XFMR_1` — Orange Domain)

| Unit # | Filtration Unit | Installed Filter (`2x` Medium `...M` or Heavy `...L`) | Screw `d0` Target (`100 L` Turbo Volume Pump) |
| :---: | :--- | :--- | :--- |
| **1** | `Filtration 1: N2` | `Gas Filter (Nitrogen)` (`ItemGasFilterNitrogenM` / `...L`) | `VP_N2` |
| **2** | `Filtration 2: O2` | `Gas Filter (Oxygen)` (`ItemGasFilterOxygenM` / `...L`) | `VP_O2` |
| **3** | `Filtration 3: H2` | `Gas Filter (Hydrogen)` (`ItemGasFilterHydrogenM` / `...L`) | `VP_H2` |
| **4** | `Filtration 4: CH4` | `Gas Filter (Methane)` (`ItemGasFilterMethaneM` / `...L`) | `VP_CH4` |
| **5** | `Filtration 5: N2O` | `Gas Filter (Nitrous Oxide)` (`ItemGasFilterNitrousOxideM` / `...L`) | `VP_N2O` |
| **6** | `Filtration 6: CO2` | `Gas Filter (Carbon Dioxide)` (`ItemGasFilterCarbonDioxideM` / `...L`) | `VP_CO2` |
| **7** | `Filtration 7: Pol` | `Gas Filter (Pollutants)` (`ItemGasFilterPollutantsM` / `...L`) | `VP_POL` |

---

## IC10 Code (`Filtration_7Unit.ic10`)

```ic10
# Docs: FiltrationSpineController.md | Network: XFMR_1 (Orange)
alias outPump d0

define FLT_N2_M HASH("ItemGasFilterNitrogenM")
define FLT_N2_L HASH("ItemGasFilterNitrogenL")
define FLT_O2_M HASH("ItemGasFilterOxygenM")
define FLT_O2_L HASH("ItemGasFilterOxygenL")
define FLT_H2_M HASH("ItemGasFilterHydrogenM")
define FLT_H2_L HASH("ItemGasFilterHydrogenL")
define FLT_CH4_M HASH("ItemGasFilterMethaneM")
define FLT_CH4_L HASH("ItemGasFilterMethaneL")
define FLT_N2O_M HASH("ItemGasFilterNitrousOxideM")
define FLT_N2O_L HASH("ItemGasFilterNitrousOxideL")
define FLT_CO2_M HASH("ItemGasFilterCarbonDioxideM")
define FLT_CO2_L HASH("ItemGasFilterCarbonDioxideL")
define FLT_POL_M HASH("ItemGasFilterPollutantsM")
define FLT_POL_L HASH("ItemGasFilterPollutantsL")

define MIN_OUT_KPA 0.5

alias rFilter r0
alias rRatio r1
alias rInPress r2
alias rOutPress r3
alias rActive r4
alias rPumpOn r5
alias rTmp r6

s db On 1

main:
yield
s db On 1

ls rFilter db 1 PrefabHash
bnez rFilter check_in_press
ls rFilter db 2 PrefabHash

check_in_press:
l rInPress db PressureInput
l rOutPress db PressureOutput
move rRatio 0
blez rInPress set_state

beq rFilter FLT_N2_M read_n2
beq rFilter FLT_N2_L read_n2
beq rFilter FLT_O2_M read_o2
beq rFilter FLT_O2_L read_o2
beq rFilter FLT_H2_M read_h2
beq rFilter FLT_H2_L read_h2
beq rFilter FLT_CH4_M read_ch4
beq rFilter FLT_CH4_L read_ch4
beq rFilter FLT_N2O_M read_n2o
beq rFilter FLT_N2O_L read_n2o
beq rFilter FLT_CO2_M read_co2
beq rFilter FLT_CO2_L read_co2
beq rFilter FLT_POL_M read_pol
beq rFilter FLT_POL_L read_pol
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
sgt rActive rRatio 0
s db Mode rActive

sgt rTmp rOutPress MIN_OUT_KPA
or rPumpOn rActive rTmp
bdns outPump main
s outPump On rPumpOn
j main
```
