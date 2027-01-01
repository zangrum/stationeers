# Advanced Furnace Control Room Rebuild Guide

Complete standalone build sheet for rebuilding the **furnace control room**: every Medium LED Display, operator control, sign label, **4x Dial Choice signs (3 choices per sign)**, and **4x paired Required Ore signs**.

* **Green Bus (`XFMR_4`):** Furnace Controls, Memory, and **7 Furnace Status LEDs** — see [09-Injection-Manifold-Furnace/AF_Recipe_Controller.md](../09-Injection-Manifold-Furnace/AF_Recipe_Controller.md)
* **Pink Bus (`XFMR_6`):** **18 Gas Storage LEDs** + **2 Furnace Chamber LEDs** — see [10-Gas-Telemetry/Gas_Telemetry_Displays.md](../10-Gas-Telemetry/Gas_Telemetry_Displays.md)
* **Recipe Source (`F1`-Verified):** [09-Injection-Manifold-Furnace/AlloyRecipes.md](../09-Injection-Manifold-Furnace/AlloyRecipes.md)
* **Full Wiring Overview:** [Advanced-Furnace.md](../Advanced-Furnace.md)

> [!CAUTION]
> **Two Separate Wire Colors Enter This Room — Never Join Them!**
> * **Green (`XFMR_4`):** `DIAL_RECIPE`, `BTN_CONFIRM`, `SW_EJECT`, the **3x `MEM_*`** chips, the **5x Furnace IC Housings** (if mounted here), and the **9 Furnace LEDs** (`LED_PREVIEW`, `LED_PREP`, `LED_TGT_TEMP`, `LED_TGT_PRESS`, `LED_TEMP`, `LED_PRESS`, `LED_FURN_STATE`, `LED_REAGENTS`, `LED_CHUTE`).
> * **Pink (`XFMR_6`):** `IC_TELEM` & `IC_TELEM_2` (if mounted here), the **18 Control-Room Gas LEDs** (`9x LED_GAS_*` + `9x LED_PRESS_*`), the **12 Extra Tank/Bus LEDs** (`LED_PRESS_EXH`, `LED_PRESS_BUS`, `LED_PRESS_WARM`, `LED_GAS_WARM`, `LED_PRESS_BUFF`, `LED_GAS_BUFF`, `LED_TEMP_EXH`, `LED_TEMP_BUS`, `LED_TEMP_HOT`, `LED_TEMP_COLD`, `LED_TEMP_WARM`, `LED_TEMP_BUFF`), and the **2 Room Atmosphere LEDs** (`LED_ROOM_PRESS`, `LED_ROOM_TEMP`).

---

## Control Room Shopping List (Rebuild Totals)

| Item / Kit | Control Room Qty | Notes |
| :--- | :---: | :--- |
| **`Medium LED Display`** *(2x `Kit (Console)` each)* | **`41`** *(`82x Kit`)* | **9** on **Green** (`XFMR_4`) + **32** on **Pink** (`XFMR_6`). *(Another **18** duplicate LEDs live outside at the tank farm: `9x LED_GAS_*` + `9x LED_PRESS_*`.)* |
| **`Kit (Logic I/O)`** | **`2`** | `1x` **Logic Dial** (`DIAL_RECIPE`, **`Mode = 11`**) + `1x` **Logic Button** (`BTN_CONFIRM`, `StructureLogicButton` `491845673`). |
| **`Kit (Logic Switch)`** | **`1`** | `1x` **Lever** (`SW_EJECT`, wired to `IC_FURN` `d5`). |
| **`Kit (Logic Memory)`** | **`3`** | `MEM_TGT_TEMP`, `MEM_TGT_PRESS`, `MEM_SEL_RECIPE` (**Green** `XFMR_4`). |
| **`Kit (Sign)`** *(Wall Signs)* | **`49`** *(or `52`)* | **41** LED signs (1 per control-room LED) + **4** Dial Choice signs + **4** Required Ore signs *(+3 optional signs for the dial/button/lever)*. |
| **`Kit (IC Housing)`** *(if mounted in room)* | **`7`** | **5** Green (`IC_UI`, `IC_FURN`, `IC_AF_LED`, `IC_AF_STATUS`, `IC_GRD`) + **2** Pink (`IC_TELEM`, `IC_TELEM_2`). |
| **Cable Coils** | **Green + Pink** | Keep separate runs; label devices immediately upon placing. |

---

## Physical Wall Layout

```mermaid
flowchart TB
    subgraph PANEL_A["Panel A — Operator Controls & Recipe Signs [GREEN XFMR_4]"]
        direction TB
        CTRL["<b>DIAL_RECIPE</b> (Mode 11) &nbsp;|&nbsp; <b>BTN_CONFIRM</b> (Button) &nbsp;|&nbsp; <b>SW_EJECT</b> (Lever)"]
        PREV["<b>LED_PREVIEW</b> (Mode 10) + Sign"]
        SIGNS["<b>4x Dial Choice Signs (3/sign)</b> &nbsp; side-by-side with &nbsp; <b>4x Required Ore Signs</b>"]
    end

    subgraph PANEL_B["Panel B — Furnace Status Wall [GREEN XFMR_4]"]
        direction LR
        B1["<b>LED_PREP</b><br/>+ Sign"]
        B2["<b>LED_TEMP</b><br/>+ Sign"]
        B3["<b>LED_PRESS</b><br/>+ Sign"]
        B4["<b>LED_FURN_STATE</b><br/>+ Sign"]
        B5["<b>LED_REAGENTS</b><br/>+ Sign"]
        B6["<b>LED_CHUTE</b><br/>+ Sign"]
    end

    subgraph PANEL_C["Panel C — Chamber Atmosphere [PINK XFMR_6]"]
        direction LR
        C1["<b>LED_ROOM_PRESS</b><br/>(Mode 14 Pa) + Sign"]
        C2["<b>LED_ROOM_TEMP</b><br/>(Mode 4 C) + Sign"]
    end

    subgraph PANEL_D["Panel D — Gas Storage Inventory (9 Gases x 2) [PINK XFMR_6]"]
        direction TB
        D1["Row 1 (Moles, Mode 13): <b>LED_GAS_*</b> (N2, HOT, COLD, O2, H2, CH4, N2O, CO2, POL) + 9 Signs"]
        D2["Row 2 (Press, Mode 14): <b>LED_PRESS_*</b> (N2, HOT, COLD, O2, H2, CH4, N2O, CO2, POL) + 9 Signs"]
    end

    PANEL_A ~~~ PANEL_B
    PANEL_B ~~~ PANEL_C
    PANEL_C ~~~ PANEL_D

    style PANEL_A fill:#1b3826,stroke:#2ecc71,stroke-width:2px,color:#fff
    style PANEL_B fill:#1b3826,stroke:#2ecc71,stroke-width:2px,color:#fff
    style PANEL_C fill:#3d1e32,stroke:#ff69b4,stroke-width:2px,color:#fff
    style PANEL_D fill:#3d1e32,stroke:#ff69b4,stroke-width:2px,color:#fff
```

---

## Operator Controls & Optional Control Signs (`XFMR_4` — Green)

| Device | Exact Labeller Name | Wiring / Pin | Setup / Setting | Optional Sign Text |
| :--- | :--- | :--- | :--- | :--- |
| **Logic Dial** | `DIAL_RECIPE` | `IC_UI` **`d0`** (Green) | **`Mode = 11`**, park at **`1` (`PURGE`)** on boot | `RECIPE DIAL (0-11)` |
| **Logic Button** | `BTN_CONFIRM` | Green bus (`lbn`, `StructureLogicButton` `491845673`) | Default (momentary press) | `CONFIRM RECIPE` |
| **Lever** | `SW_EJECT` | `IC_FURN` **`d5`** (Green) | Start **`Off`** *(flips `Open = 1` without purging gas)* | `EJECT INGOT (KEEP GAS)` |

*(Logic Memory chips on Green — no signs required: **`MEM_TGT_TEMP`**, **`MEM_TGT_PRESS`**, **`MEM_SEL_RECIPE`**.)*

---

## Every Control Room LED & Its Sign (27 LEDs = 27 Signs)

### A. Furnace Status LEDs (`XFMR_4` — Green, 7 LEDs + 7 Signs)

| # | Exact Labeller Name | Sign Text *(above/below LED)* | Mode | Script | Color / Reading Guide |
| :-: | :--- | :--- | :---: | :--- | :--- |
| 1 | `LED_PREVIEW` | `DIAL PREVIEW` | `10` (Text) | `IC_UI` | **Green** = matches active recipe; **Yellow** = unconfirmed selection |
| 2 | `LED_PREP` | `ACTIVE RECIPE` | `10` (Text) | `IC_UI` (text) + `IC_AF_LED` (color) | **Red** `EXPEL`; **White** `PURGE`; **Green** ready (`≤ ±21.25 K` & `≤ ±212.5 kPa`); **Yellow** conditioning |
| 3 | `LED_TEMP` | `FURNACE TEMP` | `3` (`K`) | `IC_AF_LED` | **White** Expel/Purge; **Green** `≤ ±12.5 K`; **Yellow** `12.5–21.25 K`; **Red** `> ±21.25 K` |
| 4 | `LED_PRESS` | `FURNACE PRESS` | `14` (`Pa`, `×1000`) | `IC_AF_LED` | **White** Expel/Purge; **Green** `≤ ±125 kPa`; **Yellow** `125–212.5 kPa`; **Red** `> ±212.5 kPa` |
| 4a | `LED_TGT_TEMP` | `TARGET TEMP` | `3` (`K`) | `IC_UI` | Active confirmed target temperature (`0 K` on `EXPEL`/`PURGE`) |
| 4b | `LED_TGT_PRESS` | `TARGET PRESS` | `14` (`Pa`, `×1000`) | `IC_UI` | Active confirmed target pressure (`0 Pa` on `EXPEL`/`PURGE`) |
| 5 | `LED_FURN_STATE` | `FURNACE STATE` | `10` (Text) | `IC_AF_STATUS` | **Red** `EXPEL`; **Green** `READY`; **Yellow** `MELT`; **White** `EMPTY` |
| 6 | `LED_REAGENTS` | `ORE REAGENTS` | `0` (Count) | `IC_AF_STATUS` | **White** `0`; **Yellow** melting; **Green** `READY` |
| 7 | `LED_CHUTE` | `ORE CHUTE` | `10` (Text) | `IC_AF_STATUS` | **Red** `DIVERT`; **Yellow** `ORE` (`3 s` hold); **Green** `CLEAR` |

### B. Furnace Chamber Atmosphere LEDs (`XFMR_6` — Pink, 2 LEDs + 2 Signs)

| # | Exact Labeller Name | Sign Text *(above/below LED)* | Mode | Script | Color / Reading Guide |
| :-: | :--- | :--- | :---: | :--- | :--- |
| 8 | `LED_ROOM_PRESS` | `ROOM PRESS` | `14` (`Pa`, `×1000`) | `IC_TELEM` | **Green** `95–110 kPa`; **Yellow** `80–95` / `110–120 kPa`; **Red** outside |
| 9 | `LED_ROOM_TEMP` | `ROOM TEMP` | `4` (`°C`) | `IC_TELEM` | **Green** `≤ 40 °C`; **Yellow** `40–60 °C`; **Red** `> 60 °C` |

### C. Gas Storage Inventory LEDs (`XFMR_6` — Pink, 18 LEDs + 18 Signs)

Place each gas as a **vertical column** (or paired horizontal cells): **`LED_GAS_*` (`mol`)** next to/above **`LED_PRESS_*` (`Pa`)**, each with its own sign!

| Gas | # | Exact Label (`mol`, `Mode = 13`) | Moles Sign Text | # | Exact Label (`Pa`, `Mode = 14`, `×1000`) | Pressure Sign Text |
| :--- | :-: | :--- | :--- | :-: | :--- | :--- |
| **Ambient `N2`** | 10 | `LED_GAS_N2` | `N2 MOL` | 19 | `LED_PRESS_N2` | `N2 PRESS` |
| **Hot `N2`** | 11 | `LED_GAS_HOT` | `N2 HOT MOL` | 20 | `LED_PRESS_HOT` *(on `IC_TELEM_2`)* | `N2 HOT PRESS` |
| **Cold `N2`** | 12 | `LED_GAS_COLD` | `N2 COLD MOL` | 21 | `LED_PRESS_COLD` *(on `IC_TELEM_2`)* | `N2 COLD PRESS` |
| **Oxygen (`O2`)** | 13 | `LED_GAS_O2` | `O2 MOL` | 22 | `LED_PRESS_O2` | `O2 PRESS` |
| **Hydrogen (`H2`)** | 14 | `LED_GAS_H2` | `H2 MOL` | 23 | `LED_PRESS_H2` | `H2 PRESS` |
| **Methane (`CH4`)** | 15 | `LED_GAS_CH4` | `CH4 MOL` | 24 | `LED_PRESS_CH4` | `CH4 PRESS` |
| **Nitrous Oxide (`N2O`)** | 16 | `LED_GAS_N2O` | `N2O MOL` | 25 | `LED_PRESS_N2O` | `N2O PRESS` |
| **Carbon Dioxide (`CO2`)** | 17 | `LED_GAS_CO2` | `CO2 MOL` | 26 | `LED_PRESS_CO2` | `CO2 PRESS` |
| **Pollutant (`POL`)** | 18 | `LED_GAS_POL` | `POL MOL` | 27 | `LED_PRESS_POL` | `POL PRESS` |

### D. Extra Tank & Bus LEDs (`XFMR_6` — Pink, `IC_TELEM_2`, 12 LEDs + 12 Signs)

| Exact Labeller Name | Sign Text | Mode | Source (`Pink` Analyzer) |
| :--- | :--- | :---: | :--- |
| `LED_PRESS_EXH` | `EXH HOT PRESS` | `14` (`Pa`, `×1000`) | `PA_DISP_EXH` (`08-Exhaust-Waste`) |
| `LED_TEMP_EXH` | `EXH HOT TEMP` | `3` (`K`) | `PA_DISP_EXH` (`08-Exhaust-Waste`) |
| `LED_PRESS_BUS` | `MIX BUS PRESS` | `14` (`Pa`, `×1000`) | `PA_DISP_BUS` (`03-Filtration-Spine`) |
| `LED_TEMP_BUS` | `MIX BUS TEMP` | `3` (`K`) | `PA_DISP_BUS` (`03-Filtration-Spine`) |
| `LED_TEMP_HOT` | `N2 HOT TEMP` | `3` (`K`) | `PA_DISP_HOT` (`12-Heat-Exchanger`) |
| `LED_TEMP_COLD` | `N2 COLD TEMP` | `3` (`K`) | `PA_DISP_COLD` (`06-Cold-Chiller`) |
| `LED_GAS_WARM` | `N2 WARM MOL` | `13` (`mol`) | `PA_DISP_WARM` (`12-Heat-Exchanger`) |
| `LED_PRESS_WARM` | `N2 WARM PRESS` | `14` (`Pa`, `×1000`) | `PA_DISP_WARM` (`12-Heat-Exchanger`) |
| `LED_TEMP_WARM` | `N2 WARM TEMP` | `3` (`K`) | `PA_DISP_WARM` (`12-Heat-Exchanger`) |
| `LED_GAS_BUFF` | `N2 BUFF MOL` | `13` (`mol`) | `PA_DISP_BUFF` (`12-Heat-Exchanger`) |
| `LED_PRESS_BUFF` | `N2 BUFF PRESS` | `14` (`Pa`, `×1000`) | `PA_DISP_BUFF` (`12-Heat-Exchanger`) |
| `LED_TEMP_BUFF` | `N2 BUFF TEMP` | `3` (`K`) | `PA_DISP_BUFF` (`12-Heat-Exchanger`) |

*(Note: `LED_PRESS_HOT` and `LED_PRESS_COLD` are also driven by `IC_TELEM_2` and listed with their signs in table **C** above.)*

---

## Dial Choice Signs & Paired Required Ore Signs (3 Choices per Sign)

Mount **4 pairs of signs** right next to **`DIAL_RECIPE`**: put each **Dial Sign** on the left and its matching **Required Ore Sign** directly to its right.

### Pair 1 — Dial `0–2`
| Dial Choice Sign (Left) | Required Ore Sign (Right) |
| :--- | :--- |
| `0: EXPEL (GAS+ORE)`<br/>`1: PURGE (GAS ONLY)`<br/>`2: STEEL` | `0: NONE`<br/>`1: NONE`<br/>`2: 3 Fe + 1 Coal` |

### Pair 2 — Dial `3–5`
| Dial Choice Sign (Left) | Required Ore Sign (Right) |
| :--- | :--- |
| `3: ELECTRUM`<br/>`4: SOLDER`<br/>`5: INVAR` | `3: 1 Au + 1 Ag`<br/>`4: 1 Fe + 1 Pb`<br/>`5: 1 Fe + 1 Ni` |

### Pair 3 — Dial `6–8`
| Dial Choice Sign (Left) | Required Ore Sign (Right) |
| :--- | :--- |
| `6: CONSTANTAN`<br/>`7: INCONEL`<br/>`8: WASPALOY` | `6: 1 Cu + 1 Ni`<br/>`7: 2 Ni + 1 Au + 1 Stl`<br/>`8: 2 Ni + 1 Ag + 1 Pb` |

### Pair 4 — Dial `9–11`
| Dial Choice Sign (Left) | Required Ore Sign (Right) |
| :--- | :--- |
| `9: HASTELLOY`<br/>`10: ASTROLOY`<br/>`11: STELLITE` | `9: 2 Ni + 1 Ag + 1 Co`<br/>`10: 2 Stl + 1 Co + 1 Cu`<br/>`11: 1 Ag + 1 Si + 2 Co` |

> **Symbol Key:** `Fe` = Iron · `Cu` = Copper · `Au` = Gold · `Ag` = Silver · `Pb` = Lead · `Ni` = Nickel · `Co` = Cobalt · `Si` = Silicon · `Stl` = Steel · `Coal` = Coal

---

## Rebuild Verification Checklist
1. Confirm **Green (`XFMR_4`)** and **Pink (`XFMR_6`)** cables do **not** touch anywhere in the walls or behind the sign panels.
2. Verify every one of the **27 LEDs**, **3 `MEM_*` chips**, **`DIAL_RECIPE`**, **`BTN_CONFIRM`**, and **`SW_EJECT`** has its exact case-sensitive Labeller name.
3. Set **`DIAL_RECIPE`** to **`Mode = 11`**, park at **`1` (`PURGE`)**, and keep **`SW_EJECT` `Off`** before powering **`IC_UI`** / **`IC_FURN`**.
4. Power **`IC_UI`**, **`IC_AF_LED`**, **`IC_AF_STATUS`**, and **`IC_TELEM`** `On` and confirm all 27 LEDs illuminate automatically with expected modes (`3` `K`, `4` `°C`, `10` text, `13` `mol`, `14` `Pa`).
5. Test **`DIAL_RECIPE` → `BTN_CONFIRM`**: confirm `LED_PREVIEW` turns **Yellow** while unconfirmed, turns **Green** on match, and `LED_PREP` updates text immediately.
