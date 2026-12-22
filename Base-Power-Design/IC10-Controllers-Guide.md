# IC10 Controllers Guide — Logic, Pinouts & Tuning (7-Bank Grid)

This document explains how the three IC10 automation scripts coordinate charging priority, isolated emergency cross-feeding, and telemetry display across your 7 battery banks without requiring screw pins (`d0`–`d5`).

---

## 1. Architecture Overview (Batch-by-Name & Dual-Battery Support)

All three scripts use native Stationeers IC10 **Batch-by-Name** instructions (`lbn` and `sbn`) paired with a shared `getRatio` subroutine:

- **Zero Screw Pin Limits:** You never run out of `d0`–`d5` device pins on your IC10 Housings.
- **Dual-Battery Capacity Weighting (`Station Battery` + `Large Station Battery`):**
  - Instead of reading an unweighted average `Ratio` across one prefab type, every script runs a `getRatio` subroutine that sums total stored `Charge` (in Joules) and total `Maximum` capacity (in Joules) across both `StructureBattery` (3.6 MJ) and `StructureBatteryLarge` (18 MJ) using `lbn` mode `1` (`Sum`), then divides `Total Charge / Total Maximum`.
  - You can use standard **Station Batteries**, **Large Station Batteries**, or mix both sizes inside the same bank and still get an exact, capacity-weighted percentage readout.
- **Hot-Expandable Battery Banks:** Add extra batteries to any bank at any time; simply rename the new battery with your **Labeller** (e.g., `Bat-Atmos`), and all three scripts automatically include its capacity on the next tick.
- **Compact Byte & Line Budgets:** All three scripts stay well below Stationeers' **128-line** and **4,096-byte** IC10 chip limits.

---

## 2. Script 1: `ChargePriorityController.ic10`

### Housing Assignment
- **Housing Label:** `IC-ChargePriority`
- **Network:** Single **Regular Orange** low-voltage backbone (`APC-PowerLogic`).
- **Screw Pins (`d0`–`d5`):** None required (leave unset).

### Control Logic & State Machine
1. **Cascading Priority Unlocks (Tiers 1–3):**
   - **Tier 1 (`Bat-Atmos`):** `TX-Charge-Atmos` is locked **ON (`1`)** permanently so Atmospherics always receives first priority whenever solar power is available.
   - **Tier 2 (`Bat-Doors`):** `TX-Charge-Doors` turns **ON** only when `Bat-Atmos` capacity-weighted ratio exceeds **95%** (`0.95`).
   - **Tier 3 (`Bat-Greenhouse`):** `TX-Charge-Greenhouse` turns **ON** only when **both** `Bat-Atmos` and `Bat-Doors` exceed **95%**.
2. **Simultaneous Secondary Charging (Tiers 4–6, incl. `Bat-Lights`):**
   - `TX-Charge-Tooling`, `TX-Charge-Lights`, `TX-Charge-Furnaces`, and `TX-Charge-Trading` remain **OFF (`0`)** until **all three** survival banks (Tiers 1–3) exceed **95%**. Once all three survival banks are above 95%, all four secondary charging gates turn **ON** together.
3. **Anti-Flicker Hysteresis (`95%` On / `92%` Off):**
   - Once a survival bank crosses **95%** (`0.95`) and unlocks the next tier, normal passive drain or brief cloud cover won't rapidly toggle downstream transformers. The downstream tier stays unlocked until that upstream survival bank drops below **92%** (`0.92`).
4. **Wattage Throttling:**
   - **Tiers 1–3 (`MAX_HIGH = 49950`):** Caps Large Transformers at `49,950 W` (just under 50 kW, accounting for the 10 W internal transformer draw).
   - **Tiers 4–6 (`MAX_LOW = 25000`):** Caps each of the four secondary transformers (`Tooling`, `Lights`, `Furnaces`, `Trading`) at `25,000 W` (`100 kW` total if all four charge at once) so secondary charging does not overwhelm moderate solar production or starve active base loads.

### Tuning Constants (Top of Script)
| Constant | Default | Purpose |
| :--- | :---: | :--- |
| `HIGH_THRESH` | `0.95` | Charge ratio required to unlock the next priority tier (`95%`). |
| `LOW_THRESH` | `0.92` | Charge ratio below which downstream tiers lock back out (`92%`). |
| `MAX_HIGH` | `49950` | Wattage cap for `TX-Charge-Atmos`, `Doors`, and `Greenhouse`. |
| `MAX_LOW` | `25000` | Throttled wattage cap for `TX-Charge-Tooling`, `Lights`, `Furnaces`, and `Trading`. |

---

## 3. Script 2: `EmergencyCrossFeed.ic10`

### Housing Assignment
- **Housing Label:** `IC-CrossFeed`
- **Network:** Single **Regular Orange** low-voltage backbone (`APC-PowerLogic`).
- **Screw Pins (`d0`–`d5`):** None required (leave unset).

### Why `3× Logic Memories` + `3× Logic Writers` Are Used
Small Transformers (`TX-XFeed-*`) share their data connection on their **Power In** port, which sits on the **Heavy Silver** donor output branches. Connecting the **Regular Orange** control backbone directly to those ports would bridge a 5 kW data line into a 100 kW power network and burn out the Orange wire.

- **Logic Memories (`Mem-XFeed-Tooling`, `Mem-XFeed-Furnaces`, `Mem-XFeed-Trading`) act as mailboxes:** `IC-CrossFeed` writes `1` or `0` to each Logic Memory's `Setting` on the **Regular Orange** backbone. Because an IC10 Housing only exposes one shared `Setting` value, three separate Logic Memories allow independent per-channel switching (and let `PowerStatusDisplay.ic10` read which channels are active).
- **Logic Writers (`LW-XFeed-Tooling`, `LW-XFeed-Furnaces`, `LW-XFeed-Trading`) act as one-way data diodes:** Each Logic Writer reads its assigned Logic Memory (`In`) on the **Regular Orange** backbone and pushes that `1` or `0` across the isolation boundary via **Heavy Silver** to toggle its paired Small Transformer (`Out` → `On`). *(A Logic Reader cannot write commands across an isolated cable.)*

### Control Logic & Fail-Safe Rules
1. **Emergency Trigger & Recovery Hysteresis:**
   - Monitors `Bat-Atmos` capacity-weighted charge ratio.
   - **Triggers Emergency Mode** when `Bat-Atmos` drops below **20%** (`0.20`).
   - **Exits Emergency Mode** once `Bat-Atmos` recovers to or above **40%** (`0.40`).
2. **Donor Bank Protection (`> 30%` Minimum Reserve) & Lighting Exclusion:**
   - Evaluates `Bat-Tooling`, `Bat-Furnaces`, and `Bat-Trading` independently while leaving **`Bat-Lights` untouched** so base lighting remains operational.
   - A donor bank's Logic Memory (`Mem-XFeed-*`) only switches to `1` if that donor bank's own charge ratio exceeds **30%** (`0.30`). If a donor bank drops below **25%** (`0.25`), its bridge shuts off independently while the other healthy donor banks keep running.
3. **Sunrise Overload Safety (`64,800 W` Max Combined):**
   - Each Small Transformer (`TX-XFeed-*`) is manually dialed to **`4,950 W`** (`14,850 W` max across all 3 bridges).
   - Even at sunrise when `TX-Charge-Atmos` (`49,950 W`) and all three cross-feed bridges (`14,850 W`) feed `Bat-Atmos` Power In simultaneously before `Bat-Atmos` crosses 40%, the combined load is **`64,800 W`**—safely below Heavy Cable's **100,000 W** burn limit.

### Tuning Constants (Top of Script)
| Constant | Default | Purpose |
| :--- | :---: | :--- |
| `EMERG_ON` | `0.20` | `Bat-Atmos` charge ratio that activates cross-feed (`20%`). |
| `EMERG_OFF` | `0.40` | `Bat-Atmos` charge ratio that deactivates cross-feed (`40%`). |
| `DONOR_MIN` | `0.30` | Minimum charge a secondary bank must have to donate (`30%`). |
| `DONOR_CUT` | `0.25` | Charge level at which a donor bank stops donating (`25%`). |

---

## 4. Script 3: `PowerStatusDisplay.ic10`

### Housing Assignment
- **Housing Label:** `IC-DisplayDriver`
- **Network:** Single **Regular Orange** low-voltage backbone (`APC-PowerLogic`).
- **Screw Pins (`d0`–`d5`):** None required (leave unset).

### Telemetry Readout & Color Coding
Drives all seven Medium LED Displays (`StructureConsoleLED1x2`, labeled `LED-Atmos` through `LED-Trading`) in **Percentage Mode (`Mode = 1`)**, displaying true capacity-weighted `0%` to `100%` charge while dynamically updating text colors:

| LED Color (`Color` ID) | Meaning & Condition |
| :--- | :--- |
| **Green (`2`)** | **Healthy / Charged:** Bank capacity-weighted ratio is at or above `95%` (`>= 0.95`). |
| **Blue (`0`)** | **Actively Charging:** Bank is below `95%`, and its `TX-Charge-*` gate is currently `ON`. |
| **Yellow (`5`)** | **Standby / Waiting in Queue:** Bank is between `25%` and `94%`, waiting for higher-priority banks to finish charging. |
| **Orange (`3`)** | **Low Reserve Warning:** Bank has dropped below `25%` (`< 0.25`). |
| **Red (`4`)** | **Critical / Emergency Cross-Feed Active:** `Bat-Atmos` is below `20%` (`LED-Atmos` turns Red), or a donor bank's `Mem-XFeed-*` is `1` (that donor's LED turns Red while donating; `LED-Lights` never turns Red). |

---

## 5. Commissioning & Troubleshooting Checks

- **Verify Manual Small Transformer Dials:** Use a Screwdriver on `TX-XFeed-Tooling`, `TX-XFeed-Furnaces`, and `TX-XFeed-Trading` to set each dial to **`4,950 W`**.
- **Verify Logic Writer Dials:**
  - `LW-XFeed-Tooling`: **In** = `Mem-XFeed-Tooling` | **Out** = `TX-XFeed-Tooling` | **Out Var** = `On`
  - `LW-XFeed-Furnaces`: **In** = `Mem-XFeed-Furnaces` | **Out** = `TX-XFeed-Furnaces` | **Out Var** = `On`
  - `LW-XFeed-Trading`: **In** = `Mem-XFeed-Trading` | **Out** = `TX-XFeed-Trading` | **Out Var** = `On`
- **Check LED Display Prefab Variant:** `PowerStatusDisplay.ic10` targets `StructureConsoleLED1x2` (standard wall-mounted Medium LED Display). If you placed **Medium Back** or **Medium Side** LEDs, copy the exact prefab string from your `F1` Stationpedia and replace `StructureConsoleLED1x2` on line 8.
