# Bill of Materials — Base Power Design (7-Bank Grid)

Complete list of kits, cables, spray paints, and tools required to build the 7-bank priority charging grid, isolated emergency cross-feed bridges, and LED telemetry wall.

> **Note on Station Batteries:** Station Battery counts are listed as **`N` (your chosen total)** alongside a recommended baseline of **14 Station Batteries** (2 per bank across 7 banks). Cable counts include a **3× routing multiplier** for clean wall/floor manifolds and cross-feed bridges.

---

## 1. Power Distribution & Storage Hardware

| Item / Kit Name | Printer | Qty | Role & Label Assignment |
| :--- | :--- | :---: | :--- |
| **Kit (Transformer) — Large** | Electronics Printer | **7** | Primary charging gates (`TX-Charge-Atmos`, `TX-Charge-Doors`, `TX-Charge-Greenhouse`, `TX-Charge-Tooling`, `TX-Charge-Lights`, `TX-Charge-Furnaces`, `TX-Charge-Trading`) |
| **Kit (Transformer) — Small** | Electronics Printer | **3** | Emergency cross-feed bridges dialed to `4,950 W` (`TX-XFeed-Tooling`, `TX-XFeed-Furnaces`, `TX-XFeed-Trading` — `Bat-Lights` excluded) |
| **Kit (Power Controller) — APC** | Electronics Printer | **1** | Dedicated logic power supply (`APC-PowerLogic`) fed from `Bat-Atmos` output |
| **Kit (Battery) — Station Battery** | Electronics Printer | **N** *(14 rec.)* | Grouped into 7 banks (`Bat-Atmos`, `Bat-Doors`, `Bat-Greenhouse`, `Bat-Tooling`, `Bat-Lights`, `Bat-Furnaces`, `Bat-Trading`) |
| **Battery Cell (Large)** | Electronics Printer | **1** | Installed inside `APC-PowerLogic` for uninterrupted controller backup |

*(Note: Downstream APCs and Small Transformers feeding individual rooms or device groups on the output side of each battery bank are sized to your base layout.)*

---

## 2. Automation, Logic & Telemetry

| Item / Kit Name | Printer | Qty | Role & Label Assignment |
| :--- | :--- | :---: | :--- |
| **Kit (IC Housing)** | Electronics Printer | **3** | Hosts the 3 automation chips (`IC-ChargePriority`, `IC-CrossFeed`, `IC-DisplayDriver`) |
| **Integrated Circuit (IC10)** | Electronics Printer | **3** | One chip per housing running the `.ic10` scripts |
| **Kit (Logic I/O) — Logic Writer** | Electronics Printer | **3** | One-way isolation bridges (`LW-XFeed-Tooling`, `LW-XFeed-Furnaces`, `LW-XFeed-Trading`) from Orange backbone to Heavy Silver Small TX inputs |
| **Kit (Logic Memory)** | Electronics Printer | **3** | Holds individual cross-feed states on Orange backbone (`Mem-XFeed-Tooling`, `Mem-XFeed-Furnaces`, `Mem-XFeed-Trading`) |
| **Kit (Console) — LED Display (Medium)** | Electronics Printer | **7** | Live % charge & status color readout (`LED-Atmos`, `LED-Doors`, `LED-Greenhouse`, `LED-Tooling`, `LED-Lights`, `LED-Furnaces`, `LED-Trading`) |

---

## 3. Cabling, Spray Paint & Tools

| Item / Kit Name | Printer | Qty | Color & Routing Purpose |
| :--- | :--- | :---: | :--- |
| **Cable Coil (Super Heavy)** | Electronics Printer (T2) | **60** *(3 stacks)* | **Orange:** Solar Array trunk to all 7 `TX-Charge-*` Power In ports |
| **Cable Coil (Heavy)** | Autolathe / Electronics | **220** *(11 stacks)* | **Orange** (`TX-Charge-*` → batteries), **Silver** (cross-feed & LW outs), **Khaki** (Atmos), **Purple** (Doors), **Green** (Greenhouse), **Grey** (Tooling), **Red** (Lights), **Yellow** (Furnaces), **Blue** (Trading) |
| **Cable Coil (Regular)** | Autolathe / Electronics | **200** *(10 stacks)* | **Orange** (single monitoring backbone) + subsystem colors (**Khaki**, **Purple**, **Green**, **Grey**, **Red**, **Yellow**, **Blue**) from downstream APCs/Small TXs to room loads |
| **Spray Paint Cans** | Autolathe | **9** *(1 each)* | **Orange**, **Silver**, **Khaki**, **Purple**, **Green**, **Grey**, **Red**, **Yellow**, **Blue** |
| **Labeller** | Electronics Printer | **1** | Mandatory for naming every battery, transformer, housing, logic chip, and LED display |
| **Cable Analysers** *(Optional)* | Electronics Printer | **2** | Useful on the Super Heavy Orange trunk and `Bat-Atmos` input bus during commissioning |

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
  - `3×` Kit (Logic I/O) [Logic Writer]
  - `3×` Kit (Logic Memory)
  - `7×` Kit (Console) [LED Display (Medium)]
  - `1×` Labeller
- **Autolathe / Tier 2 Electronics Printer:**
  - `60×` Cable Coil (Super Heavy) *(Tier 2 Electronics Printer)*
  - `220×` Cable Coil (Heavy)
  - `200×` Cable Coil (Regular)
  - `9×` Spray Paint (`Orange`, `Silver`, `Khaki`, `Purple`, `Green`, `Grey`, `Red`, `Yellow`, `Blue`)
