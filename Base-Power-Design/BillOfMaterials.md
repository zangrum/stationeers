# Bill of Materials — Base Power Design (7-Bank Grid)

Complete list of kits, cables, and tools required to build the 7-bank priority charging grid, emergency cross-feed bridges, and LED telemetry wall.

> **Note on Station Batteries:** Because your existing battery bank sizes may vary, Station Battery counts are listed as **`N` (your chosen total)** alongside a recommended baseline of **14 Station Batteries** (2 per bank across 7 banks). Cable counts include a **3× routing multiplier** for clean wall/floor manifolds and cross-feed bridges.

---

## 1. Power Distribution & Storage Hardware

| Item / Kit Name | Printer | Qty | Role & Label Assignment |
| :--- | :--- | :---: | :--- |
| **Kit (Transformer) — Large** | Electronics Printer | **7** | Primary charging gates (`TX-Charge-Atmos`, `TX-Charge-Doors`, `TX-Charge-Greenhouse`, `TX-Charge-Tooling`, `TX-Charge-Lights`, `TX-Charge-Furnaces`, `TX-Charge-Trading`) |
| **Kit (Transformer) — Small** | Electronics Printer | **3** | Emergency cross-feed bridges into `Bat-Atmos` (`TX-XFeed-Tooling`, `TX-XFeed-Furnaces`, `TX-XFeed-Trading` — `Bat-Lights` excluded so lighting stays online) |
| **Kit (Power Controller) — APC** | Electronics Printer | **1** | Dedicated logic power supply (`APC-PowerLogic`) fed from `Bat-Atmos` output |
| **Kit (Battery) — Station Battery** | Electronics Printer | **N** *(14 rec.)* | Grouped into 7 banks (`Bat-Atmos`, `Bat-Doors`, `Bat-Greenhouse`, `Bat-Tooling`, `Bat-Lights`, `Bat-Furnaces`, `Bat-Trading`) |
| **Battery Cell (Large)** | Electronics Printer | **1** | Installed inside `APC-PowerLogic` for uninterrupted controller backup |

*(Note: Your existing discharge transformers or APCs on the **output** side of each bank feeding your base circuits are not counted above, except for the 3 cross-feed taps.)*

---

## 2. Automation, Logic & Telemetry

| Item / Kit Name | Printer | Qty | Role & Label Assignment |
| :--- | :--- | :---: | :--- |
| **Kit (IC Housing)** | Electronics Printer | **3** | Hosts the 3 automation chips (`IC-ChargePriority`, `IC-CrossFeed`, `IC-DisplayDriver`) |
| **Integrated Circuit (IC10)** | Electronics Printer | **3** | One chip per housing running the `.ic10` scripts |
| **Kit (Console) — LED Display (Medium)** | Electronics Printer | **7** | Live % charge & status color readout (`LED-Atmos`, `LED-Doors`, `LED-Greenhouse`, `LED-Tooling`, `LED-Lights`, `LED-Furnaces`, `LED-Trading`) |
| **Kit (Logic I/O) — Batch Writer / Reader** | Electronics Printer | **0** | *Not required — all scripts use native IC10 `lbn` / `sbn` batch-by-name instructions* |

---

## 3. Cabling & Tools

| Item / Kit Name | Printer | Qty (Units) | Routing Purpose |
| :--- | :--- | :---: | :--- |
| **Cable Coil (Super Heavy)** | Electronics Printer (T2) | **60** *(3 stacks)* | Connects Solar Array main trunk to the input ports of all 7 `TX-Charge-*` Large Transformers |
| **Cable Coil (Heavy)** | Autolathe / Electronics | **200** *(10 stacks)* | Connects `TX-Charge-*` outputs to battery inputs, bank outputs to load buses, and `TX-XFeed-*` cross-feed power bridges |
| **Cable Coil (Regular)** | Autolathe / Electronics | **150** *(8 stacks)* | Isolated logic/data network connecting `APC-PowerLogic`, all 3 IC10 Housings, 7 LED Displays, and all device **Data Ports** |
| **Labeller** | Electronics Printer | **1** | Mandatory for naming every battery, transformer, housing, and LED display |
| **Cable Analysers** *(Optional)* | Electronics Printer | **2** | Useful on the Super Heavy solar trunk and `Bat-Atmos` input bus during initial commissioning |
| **Spray Paint (Orange & Blue)** *(Optional)* | Autolathe | **2** | Color-code `Regular Cable` data trunks (Orange) and cross-feed power lines (Blue) to prevent accidental bridging |

---

## Summary Checklist by Printer

- **Electronics Printer:**
  - `7×` Kit (Transformer) [Large]
  - `3×` Kit (Transformer) [Small]
  - `1×` Kit (Power Controller) [APC]
  - `N×` Kit (Battery) [Station Battery] *(14 recommended)*
  - `1×` Battery Cell (Large)
  - `3×` Kit (IC Housing)
  - `3×` Integrated Circuit (IC10)
  - `7×` Kit (Console) [LED Display]
  - `1×` Labeller
- **Autolathe (or Electronics Printer):**
  - `60×` Cable Coil (Super Heavy) *(requires Tier 2 Electronics Printer)*
  - `200×` Cable Coil (Heavy)
  - `150×` Cable Coil (Regular)
