# IC10 Controllers Guide — Logic, Pinouts & Tuning (7-Bank Grid)

This document explains how the three IC10 automation scripts coordinate charging priority, emergency cross-feeding, and telemetry display across your 7 battery banks without requiring screw pins (`d0`–`d5`) or Logic I/O chips.

---

## 1. Architecture Overview (Batch-by-Name Design)

All three scripts use native Stationeers IC10 **Batch-by-Name** instructions (`lbn` to read averages/minimums and `sbn` to write settings/states):
- **Zero Screw Pin Limits:** You never run out of `d0`–`d5` device pins on your IC10 Housings.
- **Hot-Expandable Battery Banks:** You can add extra Station Batteries to any bank at any time; simply rename the new battery with your **Labeller** (e.g., `Bat-Lights`), and all three scripts automatically include it in their calculations on the next tick.
- **Shared Data Bus:** All three IC10 Housings sit on the same **Orange Regular Cable** data network (`APC-PowerLogic`) and read/write devices independently without colliding.

---

## 2. Script 1: `ChargePriorityController.ic10`

### Housing Assignment
- **Housing Label:** `IC-ChargePriority`
- **Screw Pins (`d0`–`d5`):** None required (leave unset).

### Control Logic & State Machine
1. **Cascading Priority Unlocks (Tiers 1–3):**
   - **Tier 1 (`Bat-Atmos`):** `TX-Charge-Atmos` is locked **ON (`1`)** permanently so Atmospherics always receives first priority whenever solar power is available.
   - **Tier 2 (`Bat-Doors`):** `TX-Charge-Doors` turns **ON** only when `Bat-Atmos` average `Ratio > 0.95` (**95%**).
   - **Tier 3 (`Bat-Greenhouse`):** `TX-Charge-Greenhouse` turns **ON** only when **both** `Bat-Atmos` and `Bat-Doors` are **> 95%**.
2. **Simultaneous Secondary Charging (Tiers 4–6, incl. `Bat-Lights`):**
   - `TX-Charge-Tooling`, `TX-Charge-Lights`, `TX-Charge-Furnaces`, and `TX-Charge-Trading` remain **OFF (`0`)** until **all three** survival banks (Tiers 1–3) exceed **95%**. Once all three survival banks are above 95%, all four secondary charging gates turn **ON** together.
3. **Anti-Flicker Hysteresis (`95%` On / `92%` Off):**
   - Once a survival bank crosses **95%** (`0.95`) and unlocks the next tier, normal passive drain or brief cloud cover won't rapidly toggle downstream transformers. The downstream tier stays unlocked until that upstream survival bank drops below **92%** (`0.92`).
4. **Wattage Throttling:**
   - **Tiers 1–3 (`MAX_WATTS_HIGH = 49950`):** Caps Large Transformers at `49,950 W` (just under 50 kW, accounting for the 10 W internal transformer draw).
   - **Tiers 4–6 (`MAX_WATTS_LOW = 25000`):** Caps each of the four secondary transformers (`Tooling`, `Lights`, `Furnaces`, `Trading`) at `25,000 W` (`100 kW` total if all four charge at once) so secondary charging does not overwhelm moderate solar production or starve active base loads.

### Tuning Constants (Top of Script)
| Constant | Default | Purpose |
| :--- | :---: | :--- |
| `HIGH_THRESH` | `0.95` | Charge ratio required to unlock the next priority tier (`95%`). |
| `LOW_THRESH` | `0.92` | Charge ratio below which downstream tiers lock back out (`92%`). |
| `MAX_WATTS_HIGH` | `49950` | Wattage cap for `TX-Charge-Atmos`, `Doors`, and `Greenhouse`. |
| `MAX_WATTS_LOW` | `25000` | Throttled wattage cap for `TX-Charge-Tooling`, `Lights`, `Furnaces`, and `Trading`. |

---

## 3. Script 2: `EmergencyCrossFeed.ic10`

*(Note: `EmergencyCrossFeed.ic10` requires no code changes from the 6-bank version because `Bat-Lights` is intentionally excluded from cross-feed donation.)*

### Housing Assignment
- **Housing Label:** `IC-CrossFeed`
- **Screw Pins (`d0`–`d5`):** None required (leave unset).

### Control Logic & Fail-Safe Rules
1. **Emergency Trigger & Recovery Hysteresis:**
   - Continuously monitors `Bat-Atmos` average charge `Ratio`.
   - **Triggers Emergency Mode** when `Bat-Atmos` drops below **20%** (`0.20`).
   - **Exits Emergency Mode** once `Bat-Atmos` recovers above **40%** (`0.40`).
2. **Donor Bank Protection (`> 30%` Minimum Reserve) & Lighting Exclusion:**
   - During Emergency Mode, the script evaluates `Bat-Tooling`, `Bat-Furnaces`, and `Bat-Trading` individually while leaving **`Bat-Lights` untouched** so base lighting remains operational.
   - A donor bank's Small Transformer (`TX-XFeed-*`, capped at `4,950 W`) only turns **ON** if that donor bank's own charge `Ratio > 0.30` (**30%**). If a donor bank drops below **25%** (`0.25`), its bridge shuts off so you don't completely drain a secondary bank unless needed.
3. **Combined Cross-Feed Power:**
   - With all three donor banks above 30%, `TX-XFeed-Tooling`, `TX-XFeed-Furnaces`, and `TX-XFeed-Trading` deliver up to **`14,850 W`** (`3 × 4,950 W`) directly into the `Bat-Atmos` input bus—enough to run essential life-support filtration and gradually recharge `Bat-Atmos` through extended storms.

### Tuning Constants (Top of Script)
| Constant | Default | Purpose |
| :--- | :---: | :--- |
| `EMERG_ON` | `0.20` | `Bat-Atmos` charge ratio that activates cross-feed (`20%`). |
| `EMERG_OFF` | `0.40` | `Bat-Atmos` charge ratio that deactivates cross-feed (`40%`). |
| `DONOR_MIN` | `0.30` | Minimum charge a secondary bank must have to donate (`30%`). |
| `DONOR_CUTOFF` | `0.25` | Charge level at which a donor bank stops donating (`25%`). |
| `XFEED_WATTS` | `4950` | Safe wattage cap for each `Small Transformer` (`5,000 W` max). |

---

## 4. Script 3: `PowerStatusDisplay.ic10`

### Housing Assignment
- **Housing Label:** `IC-DisplayDriver`
- **Screw Pins (`d0`–`d5`):** None required (leave unset).

### Telemetry Readout & Color Coding
Drives all seven Medium LED Displays (`LED-Atmos` through `LED-Trading`, including `LED-Lights`) in **Percentage Mode (`Mode = 1`)**, displaying `0%` to `100%` charge while dynamically changing the display text color to reflect each bank's real-time state:

| LED Color (`Color` ID) | Meaning & Condition |
| :--- | :--- |
| **Green (`2`)** | **Healthy / Charged:** Bank is at or above `95%` (`Ratio >= 0.95`). |
| **Blue (`0`)** | **Actively Charging:** Bank is below `95%`, and its `TX-Charge-*` gate is currently `ON`. |
| **Yellow (`5`)** | **Standby / Waiting in Queue:** Bank is between `25%` and `94%`, waiting for higher-priority banks to finish charging. |
| **Orange (`3`)** | **Low Reserve Warning:** Bank has dropped below `25%` (`Ratio < 0.25`). |
| **Red (`4`)** | **Critical / Emergency Cross-Feed Active:** `Bat-Atmos` is below `20%` (highlights `LED-Atmos` in Red, and highlights any active `TX-XFeed-*` donor LED in Red while donating; `LED-Lights` never turns Red since it does not donate). |

---

## 5. Commissioning & Troubleshooting Checks

- **Verify Prefab Hashes (`F1` Stationpedia):** If any device fails to respond, open the in-game Stationpedia (`F1`), search the exact structure name, and confirm its integer **Prefab Hash** matches the `define` lines at the top of each `.ic10` file:
  - `StructureBattery`: `-400115994`
  - `StructureTransformer` (Large): `757761522`
  - `StructureTransformerSmall`: `-1694473495`
  - `StructureConsoleLED5`: `-815193061`
- **Check `lbn` Mode Parameter:** All `lbn` calls use mode `0` (`Average`) so multi-battery banks report their true combined percentage even if you add a brand-new empty battery to an existing bank.
- **Confirm Transformer Orientation:** Ensure the **Green/In** side of every `TX-Charge-*` faces the Solar Array and the **Red/Out** side faces the batteries. For `TX-XFeed-*`, the **In** side must face the secondary bank outputs and the **Out** side must face the `Bat-Atmos` input bus.
