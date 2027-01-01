# 10 — Gas Storage & Chamber Room Telemetry (`IC_TELEM`, `XFMR_6` — Pink)

* **Back to Master Architecture:** [Advanced-Furnace.md](../Advanced-Furnace.md)
* **IC10 Scripts:** [Gas_Telemetry_Displays.ic10](./Gas_Telemetry_Displays.ic10) (`IC_TELEM`) & [Gas_Telemetry_Extra.ic10](./Gas_Telemetry_Extra.ic10) (`IC_TELEM_2`, zero screw pins)
* **Control Room Layout & Signs:** [11-Control-Room/ControlRoom.md](../11-Control-Room/ControlRoom.md)
* **Related Furnace Controllers *(separate `XFMR_4` Green domain)*:** [09-Injection-Manifold-Furnace/AF_Recipe_Controller.md](../09-Injection-Manifold-Furnace/AF_Recipe_Controller.md)

---

## Overview
`Gas_Telemetry_Displays.ic10` (`IC_TELEM`) is **completely isolated from furnace control** on **`XFMR_6` (Pink)** so display/sensor load or faults cannot interfere with smelting, safety interlocks, or heat-exchanger logic.

* Targets all three **Medium LED Display** mounting variants (`StructureConsoleLED1x2Side`, `StructureConsoleLED1x2`, and `StructureConsoleLED1x2Back`) via `sbn`, so any mounting orientation works without screw pins.
* Broadcasts **`TotalMoles`** (`Mode = 13`, `mol`) for all **9** tank headers and **`Pressure`** (`Mode = 14`, `Pa`) for the **7 main storage tanks** (`N2`, `O2`, `H2`, `CH4`, `N2O`, `CO2`, `POL`) from Pink-network Pipe Analyzers (`PA_DISP_*`) to twin LED displays (1 set out at the tank farm, 1 set inside the furnace control room). **`LED_PRESS_HOT`** and **`LED_PRESS_COLD`** are driven by **`IC_TELEM_2`** below.
* Reads **`GAS_SENSOR_CHAMBER`** (`d0`) inside the welded Nitrogen furnace chamber and drives **`LED_ROOM_PRESS`** (`Mode = 14`, `Pa`) and **`LED_ROOM_TEMP`** (`Mode = 4`, `°C`).
* **Pressure unit conversion:** IC10 `l ... Pressure` returns **`kPa`**, while Medium LED Display `Mode = 14` (`Pa`) expects raw **`Pa`**. The script multiplies all `Mode = 14` outputs (`LED_ROOM_PRESS` and all 9 `LED_PRESS_*`) by **`1000.0`** inside `set_led:` so displays show accurate `Pa`/`kPa`/`MPa`.

> [!IMPORTANT]
> **Keep duplicate `PA_DISP_HOT` & `PA_DISP_COLD` on Green (`XFMR_4`)!**
> `AF_Furnace_Controller.ic10` (`IC_FURN`) reads `PA_DISP_HOT` and `PA_DISP_COLD` on the **Green** bus to gate `PR_HOT` and `PR_COLD`. The **Pink** `XFMR_6` bus has its own set of all 9 `PA_DISP_*` analyzers solely for `IC_TELEM`. Do **not** bridge Green and Pink cables together.

---

## Data Flow (`XFMR_6` — Pink Domain)

```mermaid
flowchart LR
    SENS["<b>GAS_SENSOR_CHAMBER</b><br/>(Telem d0)"]
    PA_9["<b>9x <u>PA_DISP_*</u> Analyzers</b><br/>N2, HOT, COLD, O2, H2,<br/>CH4, N2O, CO2, POL"]
    IC_TELEM["<b><u>IC_TELEM</u></b><br/>Gas_Telemetry_Displays.ic10<br/>[XFMR_6 Pink]"]
    ROOM["<b>2x Room LEDs</b><br/><u>LED_ROOM_PRESS</u> (Mode 14 Pa)<br/><u>LED_ROOM_TEMP</u> (Mode 4 C)"]
    MOL["<b>18x Twin <u>LED_GAS_*</u></b><br/>Mode 13 mol<br/>(9 Tank Farm + 9 Control Room)"]
    PRES["<b>18x Twin <u>LED_PRESS_*</u></b><br/>Mode 14 Pa (x1000)<br/>(9 Tank Farm + 9 Control Room)"]

    SENS -- "[Pink]" --> IC_TELEM
    PA_9 -- "lbn TotalMoles / Pressure [Pink]" --> IC_TELEM
    IC_TELEM -- "sbn + Color" --> ROOM
    IC_TELEM -- "sbn" --> MOL
    IC_TELEM -- "sbn (x1000.0)" --> PRES

    style IC_TELEM fill:#3d1e32,stroke:#ff69b4,stroke-width:3px,color:#fff
    style SENS fill:#3d1e32,stroke:#ff69b4,stroke-width:2px,color:#fff
    style PA_9 fill:#3d1e32,stroke:#ff69b4,stroke-width:2px,color:#fff
    style ROOM fill:#3d1e32,stroke:#ff69b4,stroke-width:2px,color:#fff
    style MOL fill:#3d1e32,stroke:#ff69b4,stroke-width:2px,color:#fff
    style PRES fill:#3d1e32,stroke:#ff69b4,stroke-width:2px,color:#fff
    linkStyle 0,1,2,3,4 stroke:#ff69b4,stroke-width:2px
```

---

## Pinout & Labeller Setup (`XFMR_6` — Pink Domain)

| Pin / Label | Device Type | Mode / Unit | Role & Color Thresholds |
| :--- | :--- | :---: | :--- |
| **`d0` = `GAS_SENSOR_CHAMBER`** | Gas Sensor *(inside welded furnace chamber)* | — | Reads live chamber `Pressure` (`kPa`) and `Temperature` (`K`, converted to `°C`). |
| **`PA_DISP_N2` .. `PA_DISP_POL` (9x)** | Pipe Analyzers *(on Pink; separate from Green `HOT`/`COLD`)* | — | Read via `lbn` for `TotalMoles` & `Pressure` on each of the 9 tank headers (`N2`, `HOT`, `COLD`, `O2`, `H2`, `CH4`, `N2O`, `CO2`, `POL`). |
| **`LED_GAS_N2` .. `LED_GAS_POL` (18x)** | Medium LED Display *(2x per gas)* | **`13` (`mol`)** | Twin `TotalMoles` displays (1 at tank bank, 1 in control room) updated together via `sbn`. |
| **`LED_PRESS_N2` .. `LED_PRESS_POL` (18x)** | Medium LED Display *(2x per gas)* | **`14` (`Pa`)** | Twin `Pressure` displays (`kPa × 1000.0` → `Pa`; 1 at tank bank, 1 in control room). |
| **`LED_ROOM_PRESS`** | Medium LED Display *(1x control room)* | **`14` (`Pa`)** | Chamber pressure (`kPa × 1000.0` → `Pa`). **Green** (`2`): `95–110 kPa`; **Yellow** (`5`): `80–95` / `110–120 kPa`; **Red** (`4`): `< 80` or `> 120 kPa`. |
| **`LED_ROOM_TEMP`** | Medium LED Display *(1x control room)* | **`4` (`°C`)** | Chamber temperature (`K - 273.15`). **Green** (`2`): `≤ 40 °C`; **Yellow** (`5`): `40–60 °C`; **Red** (`4`): `> 60 °C`. |

### Exact `PA_DISP_*` → `LED_*` Pairing
| Gas | Analyzer Label (`Pink`) | Moles Display Label (`Mode = 13`) | Pressure Display Label (`Mode = 14`) |
| :--- | :--- | :--- | :--- |
| Ambient Nitrogen | `PA_DISP_N2` | `LED_GAS_N2` | `LED_PRESS_N2` |
| Hot Nitrogen | `PA_DISP_HOT` *(Pink copy)* | `LED_GAS_HOT` | `LED_PRESS_HOT` *(on `IC_TELEM_2`)* |
| Cold Nitrogen | `PA_DISP_COLD` *(Pink copy)* | `LED_GAS_COLD` | `LED_PRESS_COLD` *(on `IC_TELEM_2`)* |
| Oxygen | `PA_DISP_O2` | `LED_GAS_O2` | `LED_PRESS_O2` |
| Hydrogen | `PA_DISP_H2` | `LED_GAS_H2` | `LED_PRESS_H2` |
| Methane | `PA_DISP_CH4` | `LED_GAS_CH4` | `LED_PRESS_CH4` |
| Nitrous Oxide | `PA_DISP_N2O` | `LED_GAS_N2O` | `LED_PRESS_N2O` |
| Carbon Dioxide | `PA_DISP_CO2` | `LED_GAS_CO2` | `LED_PRESS_CO2` |
| Pollutant | `PA_DISP_POL` | `LED_GAS_POL` | `LED_PRESS_POL` |

---

### Second Pink Chip: `IC_TELEM_2` ([Gas_Telemetry_Extra.ic10](./Gas_Telemetry_Extra.ic10), zero screw pins)
`IC_TELEM_2` drives all thermal/HX/bus telemetry — **`EXH_HOT`**, **`MIX_BUS`**, **`N2_HOT`**, **`N2_COLD`**, **`N2_WARM`**, and **`N2_BUFF`** pressures (`Mode = 14` `Pa`, `× 1000.0`) and Kelvin temperatures (`Mode = 3` `K`), plus **`N2_WARM` / `N2_BUFF` moles** (`Mode = 13` `mol`) — with `bnan`-safe `0` fallback while unbuilt subsystems are offline:

| Analyzer Label (`Pink`) | Pressure / Mole LEDs | Temp LED (`Mode = 3` `K`) | Source |
| :--- | :--- | :--- | :--- |
| **`PA_DISP_EXH`** | **`LED_PRESS_EXH`** (`Mode = 14` `Pa`, `× 1000.0`) | **`LED_TEMP_EXH`** | `EXH_HOT` tank (`08-Exhaust-Waste`) |
| **`PA_DISP_BUS`** | **`LED_PRESS_BUS`** (`Mode = 14` `Pa`, `× 1000.0`) | **`LED_TEMP_BUS`** | `MIX_BUS` header (`03-Filtration-Spine`) |
| **`PA_DISP_HOT`** | **`LED_PRESS_HOT`** (`14` `Pa`, twin; `mol` on `IC_TELEM`) | **`LED_TEMP_HOT`** | `N2_HOT` tank (`12-Heat-Exchanger`) |
| **`PA_DISP_COLD`** | **`LED_PRESS_COLD`** (`14` `Pa`, twin; `mol` on `IC_TELEM`) | **`LED_TEMP_COLD`** | `N2_COLD` tank (`06-Cold-Chiller`) |
| **`PA_DISP_WARM`** | **`LED_PRESS_WARM`** (`14` `Pa`) / **`LED_GAS_WARM`** (`13` `mol`) | **`LED_TEMP_WARM`** | `N2_WARM` tank (`12-Heat-Exchanger`) |
| **`PA_DISP_BUFF`** | **`LED_PRESS_BUFF`** (`14` `Pa`) / **`LED_GAS_BUFF`** (`13` `mol`) | **`LED_TEMP_BUFF`** | `N2_BUFF` tank (`12-Heat-Exchanger`) |

---

## Wiring Diagram (`XFMR_6` — All Pink)

```mermaid
flowchart LR
    XFMR_6["<b>Transformer 6 (XFMR_6)</b><br/>Yellow In -> Pink Out"]
    BUS_6["<b>Block 6 Shared Bus [Pink]</b><br/>Combined Power + IC10 Data"]
    IC_TELEM["<b><u>IC_TELEM</u></b><br/>Gas_Telemetry_Displays.ic10"]
    IC_TELEM_2["<b><u>IC_TELEM_2</u></b><br/>Gas_Telemetry_Extra.ic10 (0 pins)"]
    SENS_CH["<b>GAS_SENSOR_CHAMBER</b><br/>(Telem d0)"]
    PA_DISP_6["<b>9x <u>PA_DISP_*</u> + 4x Extra</b><br/>(EXH, BUS, WARM, BUFF)"]
    LEDS_MOL["<b>18x Twin <u>LED_GAS_*</u></b><br/>Mode=13 mol"]
    LEDS_PRES["<b>18x Twin <u>LED_PRESS_*</u></b><br/>Mode=14 Pa (x1000)"]
    LEDS_EXTRA["<b>12x Extra HX/Bus LEDs</b><br/>P/mol + 6x Temp (K)"]
    LEDS_ROOM["<b><u>LED_ROOM_PRESS</u> / <u>LED_ROOM_TEMP</u></b><br/>Mode=14 Pa / Mode=4 C"]

    XFMR_6 -- "Power + Data [Pink]" --> BUS_6
    BUS_6 -- "[Pink]" --> IC_TELEM
    BUS_6 -- "[Pink]" --> IC_TELEM_2
    BUS_6 -- "[Pink]" --> SENS_CH
    BUS_6 -- "[Pink]" --> PA_DISP_6
    BUS_6 -- "[Pink]" --> LEDS_MOL
    BUS_6 -- "[Pink]" --> LEDS_PRES
    BUS_6 -- "[Pink]" --> LEDS_EXTRA
    BUS_6 -- "[Pink]" --> LEDS_ROOM

    style XFMR_6 fill:#3d1e32,stroke:#ff69b4,stroke-width:3px,color:#fff
    style BUS_6 fill:#3d1e32,stroke:#ff69b4,stroke-width:3px,color:#fff
    linkStyle 0,1,2,3,4,5,6,7,8 stroke:#ff69b4,stroke-width:3px
```

---

## Must Start `On` Checklist (`XFMR_6` — Pink Domain)
* **IC Housings (2x):** `IC_TELEM` (screw `d0` set to `GAS_SENSOR_CHAMBER`) and **`IC_TELEM_2`** (zero screw pins).
* **Pipe Analyzers (9x + 4x extra):** All 9 Pink-network `PA_DISP_*` analyzers, plus `PA_DISP_EXH`, `PA_DISP_BUS`, `PA_DISP_WARM`, and `PA_DISP_BUFF` as built.
* **Sensor (1x):** `GAS_SENSOR_CHAMBER`.
* **Auto-enabled by script:** All **50** Medium LED Displays (`18x LED_GAS_*`, `18x LED_PRESS_*`, `LED_ROOM_PRESS`, `LED_ROOM_TEMP`, `LED_PRESS_EXH`, `LED_PRESS_BUS`, `LED_PRESS_WARM`, `LED_GAS_WARM`, `LED_PRESS_BUFF`, `LED_GAS_BUFF`, `LED_TEMP_EXH`, `LED_TEMP_BUS`, `LED_TEMP_HOT`, `LED_TEMP_COLD`, `LED_TEMP_WARM`, `LED_TEMP_BUFF`) are forced `On = 1` every tick.
