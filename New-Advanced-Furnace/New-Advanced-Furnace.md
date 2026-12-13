# Stationeers Advanced Furnace & Gas Conditioning System

## Overview & Purpose
This system provides closed-loop smelting, thermal conditioning, and seven-gas separation for the **Advanced Furnace** following the **Gases Update (Methane + Hydrogen)**.

* **Zero-Loss Vacuum Smelting:** Houses the Advanced Furnace inside an evacuated steel frame room (`0 kPa`) to eliminate convective heat loss while transferring ore and ingots via airtight chutes.
* **Dual-Tank Nitrogen Thermal Battery:** Uses a managed **Counterflow Heat Exchanger** (`HeatExhangerSubDiagram.md`) to capture exhaust heat up to `≥ 2,160 K` in `N2_HOT`, paired with a **Medium Air Conditioner** chilling `N2_COLD` (`15–20 °C`) for precise furnace temperature control.
* **7-Unit Condensation-Safe Filtration Spine:** Separates Nitrogen (`N2`), Oxygen (`O2`), Hydrogen (`H2`), Methane (`CH4`), Nitrous Oxide (`N2O`), Carbon Dioxide (`CO2`), and Pollutants (`X`), automatically halting filtration before high-boiling-point gases (`N2O`, `CO2`, `X`) reach condensation pressure.
* **Manifold Auto-Ignition Protection:** Continuously monitors `AF_IN` and shuts all fuel/oxidizer valves immediately if `CH4`/`H2` and `O2`/`N2O` coexist above `300 K`.

---

## Master System Diagram

```mermaid
flowchart TD
    %% Enclosures
    subgraph VACUUM_ROOM["Vacuum-Sealed Insulated Furnace Room (Steel Walls/Frames)"]
        AF["<b>Advanced Furnace</b><br/>(In Vacuum = Zero Heat Loss)"]
        F_PUMP["Volume Pump<br/>(Exhaust Recovery)"]
    end

    subgraph COOLING_LOOP["Nitrogen Thermal Conditioning"]
        N2_RAW[("N2 Buffer Tank<br/>(From Filtration)")]
        HX["<b>Counterflow Heat Exchanger Sub-Assembly</b><br/>(See HeatExhangerSubDiagram.md)"]
        COOLER["<b>Medium Air Conditioner / Cooler</b><br/>(Waste Heat -> Vacuum Radiators)"]
        N2_COLD[("<b>COLD N2 Tank</b><br/>(~15°C - 20°C)")]
        N2_HOT[("<b>HOT N2 Tank</b><br/>(Target ≥ 2,160 K)")]
    end

    subgraph FILTRATION_SPINE["Main Gas Filtration Spine (7x Filtration Units)"]
        ICE["<b>Ice Crusher</b><br/>(Melts Oxite, Volatiles [CH4+H2], N2 Ice)"]
        MIX_BUS["Unfiltered Gas Bus<br/>(Insulated Pipe + Pipe Heater ≥ 280 K + BPR @ 500 kPa)"]
        
        F_N2["Filtration 1: N2"]
        F_O2["Filtration 2: O2"]
        F_H2["Filtration 3: Hydrogen (H2)"]
        F_CH4["Filtration 4: Methane (CH4)"]
        F_N2O["Filtration 5: N2O"]
        F_CO2["Filtration 6: CO2"]
        F_POL["Filtration 7: Pollutants (X)"]
    end

    subgraph STORAGE_TANKS["Pure Gas Storage (Pressure-Capped Against Liquefaction)"]
        T_O2[("Oxygen (O2)<br/>Max 40 MPa")]
        T_H2[("Hydrogen (H2)<br/>Max 40 MPa")]
        T_CH4[("Methane (CH4)<br/>Max 40 MPa")]
        T_N2O[("Nitrous Oxide (N2O)<br/>Max 1.5 MPa")]
        T_CO2[("Carbon Dioxide (CO2)<br/>Max 5.0 MPa")]
        T_POL[("Pollutants (X)<br/>Max 1.5 MPa")]
    end

    %% 1. Ice Crusher & Exhaust into Filtration Spine
    ICE -- "Cold Gas Output" --> MIX_BUS
    AF -- "Hot Exhaust Gas" --> F_PUMP
    F_PUMP -- "Hot Exhaust" --> HX
    HX -- "Cooled Exhaust (≤ 350 K)" --> MIX_BUS

    %% 2. Filtration Spine Routing
    MIX_BUS --> F_N2
    F_N2 -- "Filtered N2" --> N2_RAW
    F_N2 -- "Unfiltered Pass-Through" --> F_O2

    F_O2 -- "Filtered O2" --> T_O2
    F_O2 -- "Unfiltered Pass-Through" --> F_H2

    F_H2 -- "Filtered H2" --> T_H2
    F_H2 -- "Unfiltered Pass-Through" --> F_CH4

    F_CH4 -- "Filtered CH4" --> T_CH4
    F_CH4 -- "Unfiltered Pass-Through" --> F_N2O

    F_N2O -- "Filtered N2O" --> T_N2O
    F_N2O -- "Unfiltered Pass-Through" --> F_CO2

    F_CO2 -- "Filtered CO2" --> T_CO2
    F_CO2 -- "Unfiltered Pass-Through" --> F_POL

    F_POL -- "Filtered Pol" --> T_POL
    F_POL -- "Residual Waste Loop" --> MIX_BUS

    %% 3. Hot & Cold Nitrogen Generation
    N2_RAW -- "Managed Feed" --> HX
    HX -- "Heated N2" --> N2_HOT
    N2_RAW -- "Regulated Feed" --> COOLER
    COOLER -- "Chilled Gas" --> N2_COLD

    %% 4. Furnace Fuel & Thermal Injection Manifold
    T_O2 -- "Digital Valve" --> AF_IN["AF Input Manifold<br/>(Insulated Pipe + Condensation Valve)"]
    T_CH4 -- "Digital Valve (Primary Fuel)" --> AF_IN
    T_H2 -- "Digital Valve (Secondary Fuel)" --> AF_IN
    T_N2O -- "Digital Valve (Oxidizer)" --> AF_IN
    N2_HOT -- "Digital Valve (Raise Temp)" --> AF_IN
    N2_COLD -- "Digital Valve (Lower Temp)" --> AF_IN
    AF_IN --> AF

    %% Styling
    style VACUUM_ROOM fill:#1e242b,stroke:#6c7a89,stroke-width:2px,color:#fff
    style COOLING_LOOP fill:#1b2838,stroke:#3498db,stroke-width:2px,color:#fff
    style FILTRATION_SPINE fill:#25221e,stroke:#e67e22,stroke-width:2px,color:#fff
    style STORAGE_TANKS fill:#1e2b22,stroke:#2ecc71,stroke-width:2px,color:#fff
```

---

## Special Setup & Pinout Instructions

### 1. Liquefaction & Phase-Change Prevention
To prevent liquid droplets from damaging gas pipes at room temperature (`~20 °C`):
* **Automated Tank Pressure Caps:** Each Filtration Unit's internal IC10 chip reads its destination tank's **Pipe Analyzer (`d0`)** and automatically enforces a safe pressure ceiling based on the installed filter type:
  * **N2, O2, H2, CH4:** `40,000 kPa` (`40 MPa`)
  * **CO2:** `5,000 kPa` (`5 MPa`, below its `5.7 MPa` room-temp condensation point)
  * **N2O & Pollutants (X):** `1,500 kPa` (`1.5 MPa`, preventing condensation even during chilly ambient swings)
* **Ice Crusher Bus Warming:** Install a **Pipe Heater** on `MIX_BUS` (in Insulated Pipes) controlled via a simple logic reader/compare or thermal switch to hold `MIX_BUS ≥ 280 K` (`7 °C`) when crushing cold ices.
* **Manifold Failsafe:** Place one **Condensation Valve** at the lowest point of `AF_IN` piped to a passive liquid drain/vent in case `N2_COLD` temporarily chills `N2O` during mixing.

### 2. Filtration Unit Pinout (`Filtration_7Unit.ic10`)
Install one IC10 chip directly inside **each** of the 7 Filtration Units (`db`). Configure the single external screw pin on each Filtration Unit as follows:

| Pin | Device | Role |
| :--- | :--- | :--- |
| **`db`** | *(Self)* | Reads installed filter hashes (`Slot 0` & `Slot 1`), remaining filter quantity, and input gas ratio. |
| **`d0`** | Tank `Pipe Analyzer` | Reads downstream storage tank pressure to enforce gas-specific condensation caps (`1.5 MPa` / `5 MPa` / `40 MPa`). |

### 3. Furnace Manifold Guard Pinout (`AF_Manifold_Guard.ic10`)
Wire the **IC Housing** for the Advanced Furnace safety controller to the following devices:

| Pin | Diagram Tag | Device Type | Role |
| :--- | :--- | :--- | :--- |
| **`d0`** | `PA_AF_IN` | Pipe Analyzer | Monitors `AF_IN` temperature and gas ratios (`CH4`, `H2`, `O2`, `N2O`). |
| **`d1`** | `VALVE_O2` | Digital Valve | Controls Oxygen feed into `AF_IN`. |
| **`d2`** | `VALVE_CH4` | Digital Valve | Controls Methane feed into `AF_IN`. |
| **`d3`** | `VALVE_H2` | Digital Valve | Controls Hydrogen feed into `AF_IN`. |
| **`d4`** | `VALVE_N2O` | Digital Valve | Controls Nitrous Oxide feed into `AF_IN`. |
| **`d5`** | `AF` | Advanced Furnace | Reference connection to the Advanced Furnace. |

---

## Automation Scripts

### 1. Condensation-Safe 7-Unit Filtration Controller (`Filtration_7Unit.ic10`)

```ic10
# Smart 7-Gas Filtration Unit Controller with Condensation Pressure Caps
# Install inside each Filtration Unit (db)
#
# Device Pins:
# db: Filtration Unit (Self)
# d0: Destination Tank Pipe Analyzer (Monitors tank pressure)

alias filt      db
alias paTank    d0

alias rSlot     r0
alias rHash     r1
alias rQty      r2
alias rRatio    r3
alias rMaxPress r4
alias rCurPress r5
alias rRun      r6

define MIN_RATIO     0.001

# Safe Room-Temperature Storage Caps (kPa) to Prevent Liquefaction
define CAP_HIGH_KPA  40000.0   # N2, O2, H2, CH4
define CAP_CO2_KPA   5000.0    # CO2 (Condenses ~5.7 MPa @ 20 C)
define CAP_LOW_KPA   1500.0    # N2O & Pollutants (Condense ~2.2-5.0 MPa @ 20 C)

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
    move rMaxPress CAP_HIGH_KPA

    move rSlot 0
    jal check_slot

    move rSlot 1
    jal check_slot

    # Enforce downstream tank pressure cap if d0 Pipe Analyzer is connected
    bdns paTank apply_state
    l rCurPress paTank Pressure
    blt rCurPress rMaxPress apply_state
    move rRun 0

apply_state:
    s filt On rRun
    j main

check_slot:
    ls r0 filt rSlot Occupied
    beqz r0 ra
    ls rQty filt rSlot Quantity
    blez rQty ra
    ls rHash filt rSlot OccupantHash
    move rRatio 0

    # Oxygen (40 MPa cap)
    beq rHash F_O2_S read_o2
    beq rHash F_O2_M read_o2
    beq rHash F_O2_L read_o2

    # Nitrogen (40 MPa cap)
    beq rHash F_N2_S read_n2
    beq rHash F_N2_M read_n2
    beq rHash F_N2_L read_n2

    # Methane (40 MPa cap)
    beq rHash F_CH4_S read_ch4
    beq rHash F_CH4_M read_ch4
    beq rHash F_CH4_L read_ch4

    # Hydrogen (40 MPa cap)
    beq rHash F_H2_S read_h2
    beq rHash F_H2_M read_h2
    beq rHash F_H2_L read_h2

    # Carbon Dioxide (5 MPa cap)
    beq rHash F_CO2_S read_co2
    beq rHash F_CO2_M read_co2
    beq rHash F_CO2_L read_co2

    # Pollutants (1.5 MPa cap)
    beq rHash F_POL_S read_pol
    beq rHash F_POL_M read_pol
    beq rHash F_POL_L read_pol

    # Nitrous Oxide (1.5 MPa cap)
    beq rHash F_N2O_S read_n2o
    beq rHash F_N2O_M read_n2o
    beq rHash F_N2O_L read_n2o
    j ra

read_o2:
    l rRatio filt RatioOxygenInput
    min rMaxPress rMaxPress CAP_HIGH_KPA
    j eval_ratio
read_n2:
    l rRatio filt RatioNitrogenInput
    min rMaxPress rMaxPress CAP_HIGH_KPA
    j eval_ratio
read_ch4:
    l rRatio filt RatioMethaneInput
    min rMaxPress rMaxPress CAP_HIGH_KPA
    j eval_ratio
read_h2:
    l rRatio filt RatioHydrogenInput
    min rMaxPress rMaxPress CAP_HIGH_KPA
    j eval_ratio
read_co2:
    l rRatio filt RatioCarbonDioxideInput
    min rMaxPress rMaxPress CAP_CO2_KPA
    j eval_ratio
read_pol:
    l rRatio filt RatioPollutantInput
    min rMaxPress rMaxPress CAP_LOW_KPA
    j eval_ratio
read_n2o:
    l rRatio filt RatioNitrousOxideInput
    min rMaxPress rMaxPress CAP_LOW_KPA
    j eval_ratio

eval_ratio:
    blt rRatio MIN_RATIO ra
    move rRun 1
    j ra
```

### 2. Advanced Furnace Manifold Auto-Ignition Guard (`AF_Manifold_Guard.ic10`)

```ic10
# Advanced Furnace Input Manifold Auto-Ignition Safety Guard
# Prevents Methane/Hydrogen + O2/N2O auto-ignition inside AF_IN pipe
#
# Device Pins:
# d0: PA_AF_IN  (Pipe Analyzer on AF_IN manifold)
# d1: VALVE_O2  (Digital Valve from Oxygen tank)
# d2: VALVE_CH4 (Digital Valve from Methane tank)
# d3: VALVE_H2  (Digital Valve from Hydrogen tank)
# d4: VALVE_N2O (Digital Valve from Nitrous Oxide tank)
# d5: AF        (Advanced Furnace)

alias paIn     d0
alias vO2      d1
alias vCH4     d2
alias vH2      d3
alias vN2O     d4
alias af       d5

alias rTemp    r0
alias rFuel    r1
alias rOx      r2
alias rTmp     r3
alias rDanger  r4

define SAFE_TEMP_K 300.0
define MIN_GAS     0.002

main:
    yield
    l rTemp paIn Temperature

    # Sum total fuel ratio (Methane + Hydrogen)
    l rFuel paIn RatioMethane
    l rTmp  paIn RatioHydrogen
    add rFuel rFuel rTmp

    # Sum total oxidizer ratio (Oxygen + Nitrous Oxide)
    l rOx   paIn RatioOxygen
    l rTmp  paIn RatioNitrousOxide
    add rOx rOx rTmp

    # Check if Fuel + Oxidizer coexist above safe temperature
    sgt r0 rTemp SAFE_TEMP_K
    sgt r1 rFuel MIN_GAS
    sgt r2 rOx   MIN_GAS
    and rDanger r0 r1
    and rDanger rDanger r2

    bnez rDanger emergency_lockout
    j main

emergency_lockout:
    # Immediately slam shut all fuel and oxidizer valves
    s vO2  On 0
    s vCH4 On 0
    s vH2  On 0
    s vN2O On 0
    j main
```
