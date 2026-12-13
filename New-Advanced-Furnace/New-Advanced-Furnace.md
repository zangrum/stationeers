# Stationeers Advanced Furnace & Gas Conditioning System

## Overview & Purpose
This system provides closed-loop smelting, thermal conditioning, and seven-gas separation for the **Advanced Furnace** following the **Gases Update (Methane + Hydrogen)** and the **Stationeers Pipe Color Coding Standard**.

* **Zero-Loss Vacuum Smelting:** Houses the Advanced Furnace inside an evacuated steel frame room (`0 kPa`) to eliminate convective heat loss while transferring ore and ingots via airtight chutes.
* **Dual-Tank Nitrogen Thermal Battery:** Uses a managed **Counterflow Heat Exchanger** (`HeatExhangerSubDiagram.md`) to capture exhaust heat up to `≥ 2,160 K` in `N2_HOT` (**Black / Red**), paired with a **Medium Air Conditioner** (`COOLER`) chilling `N2_COLD` (`15–20 °C`, **Black / Blue**) for precise furnace temperature control.
* **Freeze-Protected Bus & Overfill-Capped Storage:** Uses an insulated `MIX_BUS` (**Brown**) with a **Pipe Heater** (`HEATER_BUS ≥ 280 K`) and **Back-Pressure Regulator** (`500 kPa`) upstream, and pairs **Back-Pressure Regulators** + **Pipe Analyzers** on every pure gas tank with `Filtration_7Unit.ic10` to passively enforce safe storage caps (`1.5 MPa` for `N2O`/`X`, `5.0 MPa` for `CO2`, `40 MPa` for `N2`/`O2`/`H2`/`CH4`) without requiring tank heaters.
* **Manifold Auto-Ignition Protection:** Continuously monitors `AF_IN` (**Orange**) via `AF_Manifold_Guard.ic10` and shuts all fuel/oxidizer valves immediately if `CH4`/`H2` and `O2`/`N2O` coexist above `300 K`.

---

## Master System Diagram (Color-Coded to Pipe Standard)

```mermaid
flowchart TD
    %% Enclosures
    subgraph VACUUM_ROOM["Vacuum-Sealed Insulated Furnace Room (Steel Walls/Frames)"]
        AF["<b>Advanced Furnace</b><br/>(In Vacuum = Zero Heat Loss)"]
        F_PUMP["Volume Pump<br/>(Exhaust Recovery)"]
    end

    subgraph COOLING_LOOP["Nitrogen Thermal Conditioning"]
        N2_RAW[("N2 Buffer Tank<br/>[Black] Max 40 MPa")]
        HX["<b>Counterflow Heat Exchanger Sub-Assembly</b><br/>(See HeatExhangerSubDiagram.md)"]
        PR_COOLER["Pressure Regulator<br/>(Regulated N2 Feed)"]
        COOLER["<b>Medium Air Conditioner / Cooler</b><br/>(Waste Heat -> Vacuum Radiators)"]
        N2_COLD[("<b>COLD N2 Tank</b><br/>[Black/Blue] ~15-20°C | 40 MPa")]
        N2_HOT[("<b>HOT N2 Tank</b><br/>[Black/Red] ≥ 2,160 K | 44 MPa")]
    end

    subgraph FILTRATION_SPINE["Main Gas Filtration Spine (7x Filtration Units)"]
        ICE["<b>Ice Crusher</b><br/>(Melts Oxite, Volatiles [CH4+H2], N2 Ice)"]
        HEATER_BUS["Pipe Heater (HEATER_BUS)<br/>(Holds MIX_BUS ≥ 280 K / 7°C)"]
        BPR_BUS["Back-Pressure Regulator<br/>(Holds MIX_BUS @ 500 kPa)"]
        MIX_BUS["Unfiltered Gas Bus (MIX_BUS)<br/>[Brown] Insulated + PA_MIX_BUS"]
        
        F_N2["Filtration 1: N2"]
        F_O2["Filtration 2: O2"]
        F_H2["Filtration 3: Hydrogen (H2)"]
        F_CH4["Filtration 4: Methane (CH4)"]
        F_N2O["Filtration 5: N2O"]
        F_CO2["Filtration 6: CO2"]
        F_POL["Filtration 7: Pollutants (X)"]
    end

    subgraph STORAGE_TANKS["Pure Gas Storage (Passive Pressure Caps Against Liquefaction)"]
        T_O2[("Oxygen (O2)<br/>[White] Cap 40 MPa")]
        T_H2[("Hydrogen (H2)<br/>[Red/Silver] Cap 40 MPa")]
        T_CH4[("Methane (CH4)<br/>[Red] Cap 40 MPa")]
        T_N2O[("Nitrous Oxide (N2O)<br/>[Green] Cap 1.5 MPa")]
        T_CO2[("Carbon Dioxide (CO2)<br/>[Grey] Cap 5.0 MPa")]
        T_POL[("Pollutants (X)<br/>[Yellow] Cap 1.5 MPa")]
    end

    %% 1. Ice Crusher & Exhaust into Anti-Freeze Filtration Spine
    ICE -- "Cold Mixed Gas [Brown]" --> HEATER_BUS
    HEATER_BUS -- "[Brown]" --> MIX_BUS
    MIX_BUS -- "[Brown]" --> BPR_BUS
    AF -- "Hot Exhaust [Purple]" --> F_PUMP
    F_PUMP -- "Hot Exhaust [Purple]" --> HX
    HX -- "Cooled Exhaust ≤ 350 K [Brown]" --> MIX_BUS

    %% 2. Filtration Spine Routing
    BPR_BUS -- "[Brown]" --> F_N2
    F_N2 -- "Filtered N2 [Black]" --> N2_RAW
    F_N2 -- "Pass-Through [Brown]" --> F_O2

    F_O2 -- "Filtered O2 [White]" --> T_O2
    F_O2 -- "Pass-Through [Brown]" --> F_H2

    F_H2 -- "Filtered H2 [Red/Silver]" --> T_H2
    F_H2 -- "Pass-Through [Brown]" --> F_CH4

    F_CH4 -- "Filtered CH4 [Red]" --> T_CH4
    F_CH4 -- "Pass-Through [Brown]" --> F_N2O

    F_N2O -- "Filtered N2O [Green]" --> T_N2O
    F_N2O -- "Pass-Through [Brown]" --> F_CO2

    F_CO2 -- "Filtered CO2 [Grey]" --> T_CO2
    F_CO2 -- "Pass-Through [Brown]" --> F_POL

    F_POL -- "Filtered Pol [Yellow]" --> T_POL
    F_POL -- "Residual Waste [Yellow]" --> MIX_BUS

    %% 3. Hot & Cold Nitrogen Generation
    N2_RAW -- "Ambient N2 [Black]" --> HX
    HX -- "Hot N2 [Black/Red]" --> N2_HOT
    N2_RAW -- "Ambient N2 [Black]" --> PR_COOLER
    PR_COOLER -- "Regulated N2 [Black]" --> COOLER
    COOLER -- "Cold N2 [Black/Blue]" --> N2_COLD

    %% 4. Furnace Fuel & Thermal Injection Manifold
    T_O2 -- "Digital Valve [White]" --> AF_IN["AF Input Manifold (AF_IN)<br/>[Orange] Insulated + PA_AF_IN + Cond. Valve"]
    T_CH4 -- "Digital Valve [Red]" --> AF_IN
    T_H2 -- "Digital Valve [Red/Silver]" --> AF_IN
    T_N2O -- "Digital Valve [Green]" --> AF_IN
    N2_HOT -- "Digital Valve [Black/Red]" --> AF_IN
    N2_COLD -- "Digital Valve [Black/Blue]" --> AF_IN
    AF_IN -- "Injected Charge [Orange]" --> AF

    %% Subgraph Styling
    style VACUUM_ROOM fill:#1e242b,stroke:#6c7a89,stroke-width:2px,color:#fff
    style COOLING_LOOP fill:#1b2838,stroke:#3498db,stroke-width:2px,color:#fff
    style FILTRATION_SPINE fill:#25221e,stroke:#e67e22,stroke-width:2px,color:#fff
    style STORAGE_TANKS fill:#1e2b22,stroke:#2ecc71,stroke-width:2px,color:#fff

    %% Tank Node Colors Matching Pipe Standard
    style N2_RAW fill:#1c1c1c,stroke:#7f8c8d,stroke-width:3px,color:#fff
    style N2_HOT fill:#2b1616,stroke:#e74c3c,stroke-width:3px,stroke-dasharray:6 4,color:#fff
    style N2_COLD fill:#16222f,stroke:#3498db,stroke-width:3px,stroke-dasharray:6 4,color:#fff
    style T_O2 fill:#3a3f44,stroke:#ecf0f1,stroke-width:3px,color:#fff
    style T_H2 fill:#382628,stroke:#bdc3c7,stroke-width:3px,stroke-dasharray:6 4,color:#fff
    style T_CH4 fill:#3d1c1c,stroke:#e74c3c,stroke-width:3px,color:#fff
    style T_N2O fill:#1b3826,stroke:#2ecc71,stroke-width:3px,color:#fff
    style T_CO2 fill:#2c3034,stroke:#95a5a6,stroke-width:3px,color:#fff
    style T_POL fill:#3d3518,stroke:#f1c40f,stroke-width:3px,color:#fff
    style AF_IN fill:#3d2817,stroke:#e67e22,stroke-width:3px,color:#fff

    %% Pipe Link Colors Matching Stationeers Pipe Color Standard
    %% 0-2: MIX_BUS (Brown)
    linkStyle 0,1,2 stroke:#a0522d,stroke-width:3px
    %% 3-4: High-Temp Exhaust (Purple)
    linkStyle 3,4 stroke:#9b59b6,stroke-width:3px
    %% 5: Cooled Exhaust -> MIX_BUS (Brown)
    linkStyle 5 stroke:#a0522d,stroke-width:3px
    %% 6: BPR_BUS -> F_N2 (Brown)
    linkStyle 6 stroke:#a0522d,stroke-width:3px
    %% 7: Filtered N2 -> N2_RAW (Black/Charcoal)
    linkStyle 7 stroke:#7f8c8d,stroke-width:3px
    %% 8: Pass-Through (Brown)
    linkStyle 8 stroke:#a0522d,stroke-width:3px
    %% 9: Filtered O2 -> T_O2 (White)
    linkStyle 9 stroke:#ecf0f1,stroke-width:3px
    %% 10: Pass-Through (Brown)
    linkStyle 10 stroke:#a0522d,stroke-width:3px
    %% 11: Filtered H2 -> T_H2 (Red/Silver Alternating)
    linkStyle 11 stroke:#bdc3c7,stroke-width:3px,stroke-dasharray:6 4
    %% 12: Pass-Through (Brown)
    linkStyle 12 stroke:#a0522d,stroke-width:3px
    %% 13: Filtered CH4 -> T_CH4 (Red)
    linkStyle 13 stroke:#e74c3c,stroke-width:3px
    %% 14: Pass-Through (Brown)
    linkStyle 14 stroke:#a0522d,stroke-width:3px
    %% 15: Filtered N2O -> T_N2O (Green)
    linkStyle 15 stroke:#2ecc71,stroke-width:3px
    %% 16: Pass-Through (Brown)
    linkStyle 16 stroke:#a0522d,stroke-width:3px
    %% 17: Filtered CO2 -> T_CO2 (Grey)
    linkStyle 17 stroke:#95a5a6,stroke-width:3px
    %% 18: Pass-Through (Brown)
    linkStyle 18 stroke:#a0522d,stroke-width:3px
    %% 19-20: Filtered Pol & Residual Waste Loop (Yellow)
    linkStyle 19,20 stroke:#f1c40f,stroke-width:3px
    %% 21: N2_RAW -> HX (Black)
    linkStyle 21 stroke:#7f8c8d,stroke-width:3px
    %% 22: HX -> N2_HOT (Black/Red Alternating)
    linkStyle 22 stroke:#e74c3c,stroke-width:3px,stroke-dasharray:6 4
    %% 23-24: N2_RAW -> PR_COOLER -> COOLER (Black)
    linkStyle 23,24 stroke:#7f8c8d,stroke-width:3px
    %% 25: COOLER -> N2_COLD (Black/Blue Dashed)
    linkStyle 25 stroke:#3498db,stroke-width:3px,stroke-dasharray:6 4
    %% 26-31: Tank Feed Valves -> AF_IN
    linkStyle 26 stroke:#ecf0f1,stroke-width:3px
    linkStyle 27 stroke:#e74c3c,stroke-width:3px
    linkStyle 28 stroke:#bdc3c7,stroke-width:3px,stroke-dasharray:6 4
    linkStyle 29 stroke:#2ecc71,stroke-width:3px
    linkStyle 30 stroke:#e74c3c,stroke-width:3px,stroke-dasharray:6 4
    linkStyle 31 stroke:#3498db,stroke-width:3px,stroke-dasharray:6 4
    %% 32: AF_IN -> AF (Orange Fuel/Charge Mix)
    linkStyle 32 stroke:#e67e22,stroke-width:3px
```

---

## Pipe Color Coding Reference (Applied to This Build)

| Pipe Paint Color / Pattern | System Line / Tank | Purpose in This Build |
| :--- | :--- | :--- |
| **Purple** | `AF` → `F_PUMP` → `HX` | High-temperature furnace exhaust prior to heat recovery. |
| **Brown** | `ICE` → `HEATER_BUS` → `MIX_BUS` → Spine | Unfiltered mixed gases from Ice Crusher and cooled exhaust (`≤ 350 K`). |
| **Black** | `N2_RAW` → `HX` & `PR_COOLER` → `COOLER` | Room-temperature ambient Nitrogen buffer and supply lines. |
| **Black / Red** *(Alternating)* | `HX` → `N2_HOT` → `AF_IN` | High-temperature Nitrogen thermal battery (`≥ 2,160 K`). |
| **Black / Blue** *(Alternating)* | `COOLER` → `N2_COLD` → `AF_IN` | Chilled Nitrogen thermal battery (`15–20 °C`). |
| **White** | `F_O2` → `T_O2` → `AF_IN` | Pure Oxygen (`O2`) storage and oxidizer feed. |
| **Red / Silver** *(Alternating)* | `F_H2` → `T_H2` → `AF_IN` | Pure Hydrogen (`H2`) storage and secondary fuel feed. |
| **Red** | `F_CH4` → `T_CH4` → `AF_IN` | Pure Methane (`CH4`) storage and primary fuel feed. |
| **Green** | `F_N2O` → `T_N2O` → `AF_IN` | Pure Nitrous Oxide (`N2O`) storage and oxidizer feed. |
| **Grey** | `F_CO2` → `T_CO2` | Pure Carbon Dioxide (`CO2`) storage. |
| **Yellow** | `F_POL` → `T_POL` & Waste Return | Pure Pollutants (`X`) storage and residual spine return loop. |
| **Orange** | `AF_IN` → `AF` | Combined fuel/oxidizer/thermal injection manifold entering the furnace. |

---

## Special Setup & Pinout Instructions

### 1. Freeze, Overfill & Liquefaction Protection Architecture
* **Upstream Freeze Protection (`MIX_BUS` — Brown):** Crushed ices enter `MIX_BUS` (built with **Insulated Pipes**) where `HEATER_BUS` (`Pipe Heater`) warms the stream to `≥ 280 K` (`7 °C`) before it reaches `BPR_BUS` (`500 kPa`), preventing cold $\text{CO}_2$ or $\text{N}_2\text{O}$ from condensing in the manifold.
* **Passive Tank Overfill & Condensation Caps (BPR + `Pipe Analyzer` + IC10):** Each filtered output line passes through a **Back-Pressure Regulator** (set to `500 kPa` to hold upstream spine pressure) and a dedicated **Pipe Analyzer** wired to `d0` of its Filtration Unit. `Filtration_7Unit.ic10` automatically shuts off filtration before tank pressure exceeds safe room-temperature (`~20 °C`) limits:
  * **N2, O2, H2, CH4:** `40,000 kPa` (`40 MPa` — safely below the `45 MPa` tank limit)
  * **CO2:** `5,000 kPa` (`5 MPa` — below its `5.7 MPa` room-temperature condensation point)
  * **N2O & Pollutants (X):** `1,500 kPa` (`1.5 MPa` — prevents liquefaction at room temperature without requiring tank heaters)
* **Manifold Failsafe (`AF_IN` — Orange):** A **Condensation Valve** at the lowest point of `AF_IN` drains any transient liquid droplets if `N2_COLD` temporarily chills `N2O` during mixing.

### 2. Filtration Unit Pinout (`Filtration_7Unit.ic10`)
Install one IC10 chip directly inside **each** of the 7 Filtration Units (`db`). Wire the single external screw pin on each Filtration Unit as follows:

| Pin | Device | Role |
| :--- | :--- | :--- |
| **`db`** | *(Self)* | Reads installed filter hashes (`Slot 0` & `Slot 1`), remaining filter quantity, and input gas ratio. |
| **`d0`** | Tank `Pipe Analyzer` | Reads downstream storage tank pressure to enforce gas-specific condensation/overfill caps (`1.5 MPa` / `5 MPa` / `40 MPa`). |

### 3. Cold N₂ & `MIX_BUS` Heater Pinout (`Cooler_BusHeater.ic10`)
Wire the **IC Housing** for thermal conditioning to the following devices:

| Pin | Diagram Tag | Device Type | Role |
| :--- | :--- | :--- | :--- |
| **`d0`** | `PA_N2_COLD` | Pipe Analyzer | Reads `N2_COLD` tank line temperature and pressure (`≤ 40 MPa` cap). |
| **`d1`** | `COOLER` | Medium Air Conditioner | Chills regulated `N2_RAW` feed into `N2_COLD` (`289–293 K` / `16–20 °C`). |
| **`d2`** | `PA_N2_RAW` | Pipe Analyzer | Verifies `N2_RAW` buffer has `≥ 200 kPa` supply pressure before running `COOLER`. |
| **`d3`** | `PA_MIX_BUS` | Pipe Analyzer | Monitors `MIX_BUS` temperature and pressure downstream of the Ice Crusher. |
| **`d4`** | `HEATER_BUS` | Pipe Heater | Warms `MIX_BUS` whenever gas is present (`> 5 kPa`) and temperature drops below `280 K`. |
| **`d5`** | `VALVE_COLD` | Digital Valve *(Optional)* | Optional supply isolation valve feeding `COOLER` (automatically skipped if unwired). |

### 4. Furnace Manifold Guard Pinout (`AF_Manifold_Guard.ic10`)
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
# Smart 7-Gas Filtration Unit Controller with Condensation & Overfill Pressure Caps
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

# Safe Room-Temperature Storage Caps (kPa) to Prevent Liquefaction & Overfill
define CAP_HIGH_KPA  40000.0   # N2, O2, H2, CH4 (< 45 MPa burst limit)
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

### 2. Cold N₂ & `MIX_BUS` Anti-Freeze Controller (`Cooler_BusHeater.ic10`)

```ic10
# Cold Nitrogen (N2_COLD) & MIX_BUS Anti-Condensation Controller
#
# Device Pins:
# d0: PA_N2_COLD  (Pipe Analyzer on N2_COLD tank line)
# d1: COOLER      (Medium Air Conditioner chilling N2_COLD)
# d2: PA_N2_RAW   (Pipe Analyzer on N2_RAW buffer line - skips if unwired)
# d3: PA_MIX_BUS  (Pipe Analyzer on MIX_BUS unfiltered spine)
# d4: HEATER_BUS  (Pipe Heater on MIX_BUS)
# d5: VALVE_COLD  (Optional Digital Valve feeding COOLER - skips if unwired)

alias paCold     d0
alias cooler     d1
alias paRaw      d2
alias paBus      d3
alias heaterBus  d4
alias vColdFeed  d5

define COLD_OFF_K      289.0    # Turn COOLER off at ~16°C
define COLD_ON_K       293.0    # Turn COOLER on above ~20°C
define MAX_COLD_KPA    40000.0  # Max safe N2_COLD pressure (< 45 MPa)
define MIN_RAW_KPA     200.0    # Minimum N2_RAW supply pressure to run COOLER

define BUS_HEAT_ON_K   280.0    # Turn Pipe Heater on below ~7°C
define BUS_HEAT_OFF_K  285.0    # Turn Pipe Heater off above ~12°C
define MIN_BUS_KPA     5.0      # Do not heat an empty pipe

alias rColdTemp  r0
alias rColdPress r1
alias rRawPress  r2
alias rBusTemp   r3
alias rBusPress  r4
alias rCoolState r5
alias rHeatState r6
alias rTmp       r7

move rCoolState 0
move rHeatState 0

main:
    yield

    # --- 1. N2_COLD Chiller Control (Hysteresis 289 K - 293 K) ---
    l rColdTemp  paCold Temperature
    l rColdPress paCold Pressure

    sgt rTmp rColdTemp COLD_ON_K
    or  rCoolState rCoolState rTmp
    sle rTmp rColdTemp COLD_OFF_K
    beqz rTmp check_cold_limits
    move rCoolState 0

check_cold_limits:
    slt rTmp rColdPress MAX_COLD_KPA
    and rCoolState rCoolState rTmp

    bdns paRaw apply_cooler
    l rRawPress paRaw Pressure
    sge rTmp rRawPress MIN_RAW_KPA
    and rCoolState rCoolState rTmp

apply_cooler:
    s cooler On rCoolState
    bdns vColdFeed check_bus_heater
    s vColdFeed On rCoolState

    # --- 2. MIX_BUS Pipe Heater Control (Hysteresis 280 K - 285 K) ---
check_bus_heater:
    l rBusTemp  paBus Temperature
    l rBusPress paBus Pressure

    slt rTmp rBusTemp BUS_HEAT_ON_K
    or  rHeatState rHeatState rTmp
    sge rTmp rBusTemp BUS_HEAT_OFF_K
    beqz rTmp check_bus_press
    move rHeatState 0

check_bus_press:
    sgt rTmp rBusPress MIN_BUS_KPA
    and rHeatState rHeatState rTmp
    s heaterBus On rHeatState

    j main
```

### 3. Advanced Furnace Manifold Auto-Ignition Guard (`AF_Manifold_Guard.ic10`)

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
