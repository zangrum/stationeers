# Base Power Design — 7-Bank Survivability Grid

A tiered, fault-isolated power distribution and charging architecture for **Stationeers**, built to protect life-support systems while preventing cable overloads on a 500 kW Super Heavy Cable solar bus.

---

## Directory Contents

- [README.md](README.md) — Architecture overview, priority tiers, safety thresholds, and commissioning checklist.
- [BillOfMaterials.md](BillOfMaterials.md) — Complete kit counts, cable quantities, and printer requirements.
- [PreparationGuide.md](PreparationGuide.md) — Step-by-step pre-build preparation, ingot/ore smelter totals, and exact Labeller naming rules.
- [Power-Wiring-Diagrams.md](Power-Wiring-Diagrams.md) — Sub-diagrams covering the main charging bus, bank discharge & emergency cross-feed loop, and transformer-isolated IC10 data networks.
- [IC10-Controllers-Guide.md](IC10-Controllers-Guide.md) — Detailed operational breakdown, pinouts, hysteresis logic, and tuning parameters for all three scripts.
- [ChargePriorityController.ic10](ChargePriorityController.ic10) — Controls cascading charging gates (`TX-Charge-*`) and dynamic secondary wattage throttling.
- [EmergencyCrossFeed.ic10](EmergencyCrossFeed.ic10) — Monitors Atmospherics reserves and automatically back-feeds emergency power from eligible secondary banks if Atmospherics drops below 20%.
- [PowerStatusDisplay.ic10](PowerStatusDisplay.ic10) — Drives 7 color-coded LED Displays showing live charge percentage and active charging/emergency status per bank.

---

## Survivability Priority Tiers

| Priority Tier | Bank Name | Charging Gate | Discharge / Cross-Feed Role | Charging Wattage Cap |
| :--- | :--- | :--- | :--- | :--- |
| **Tier 1 (Critical)** | `Bat-Atmos` | `TX-Charge-Atmos` | Always charges first; receives emergency cross-feed below 20% | `49,950 W` |
| **Tier 2 (Critical)** | `Bat-Doors` | `TX-Charge-Doors` | Unlocks when Tier 1 > 95% (locks below 92%) | `49,950 W` |
| **Tier 3 (Critical)** | `Bat-Greenhouse` | `TX-Charge-Greenhouse` | Unlocks when Tiers 1 & 2 > 95% (locks below 92%) | `49,950 W` |
| **Tier 4 (Secondary)** | `Bat-Tooling` | `TX-Charge-Tooling` | Unlocks when Tiers 1–3 > 95%; donates to cross-feed if > 30% | `25,000 W` (throttled) |
| **Tier 4 (Secondary)** | `Bat-Lights` | `TX-Charge-Lights` | Unlocks when Tiers 1–3 > 95%; **excluded from cross-feed donation** | `25,000 W` (throttled) |
| **Tier 5 (Secondary)** | `Bat-Furnaces` | `TX-Charge-Furnaces` | Unlocks when Tiers 1–3 > 95%; donates to cross-feed if > 30% | `25,000 W` (throttled) |
| **Tier 6 (Secondary)** | `Bat-Trading` | `TX-Charge-Trading` | Unlocks when Tiers 1–3 > 95%; donates to cross-feed if > 30% | `25,000 W` (throttled) |

---

## Key Engineering Safeguards

1. **500 kW Bus / 100 kW Branch Protection:**
   - Your Solar Array feeds a **Super Heavy Cable** main bus (500 kW limit).
   - Each charging transformer (`Transformer (Large)`) caps throughput at **49,950 W** rather than 50,000 W to account for the 10 W internal transformer draw and stay well under the 100 kW ceiling of downstream **Heavy Cables**.
2. **Secondary Bank Wattage Throttling:**
   - When Tiers 1–3 reach 95% and unlock the four secondary banks (`Bat-Tooling`, `Bat-Lights`, `Bat-Furnaces`, `Bat-Trading`) simultaneously, each secondary charging gate is capped at **25,000 W** (`100 kW` combined), ensuring your solar array does not starve active base loads or trip upstream breakers.
3. **20% Atmospherics Emergency Cross-Feed (Lighting Protected):**
   - If `Bat-Atmos` drops below **20%** charge (e.g., during prolonged storms or solar damage), `EmergencyCrossFeed.ic10` opens 3 dedicated **Small Transformer** (`TX-XFeed-*`, capped at `4,950 W` each = **`14,850 W` combined**) bridges from `Bat-Tooling`, `Bat-Furnaces`, and `Bat-Trading` (provided donor banks are above **30%**) into the `Bat-Atmos` input bus until `Bat-Atmos` recovers to **40%**.
   - `Bat-Lights` has no cross-feed bridge so your base remains illuminated during an Atmospherics emergency.
4. **Network & Power Isolation:**
   - All IC10 Housings and LED consoles sit on a dedicated **Regular Cable** data network powered by a dedicated **APC** fed from the `Bat-Atmos` output side, keeping control logic alive even during a total grid brownout.

---

## Quick Commissioning Checklist

- [ ] Smelt required ingots and print all kits listed in [BillOfMaterials.md](BillOfMaterials.md).
- [ ] Build the 7 battery banks in a pressurized, temperature-controlled room (`> 0 °C`, `> 6.3 kPa`) to minimize passive battery power leakage to 10 W per battery.
- [ ] Run **Super Heavy Cable** from Solar Array to the input side of all 7 `TX-Charge-*` Large Transformers.
- [ ] Run **Heavy Cable** from each `TX-Charge-*` output to its respective bank's Station Battery inputs.
- [ ] Wire the 3 **Small Transformers** (`TX-XFeed-Tooling`, `TX-XFeed-Furnaces`, `TX-XFeed-Trading`) from the outputs of those secondary banks back into the `Bat-Atmos` input bus.
- [ ] Run isolated **Regular Cable** (colored **Orange** for data clarity) connecting all 3 IC10 Housings, 7 LED Displays, and the **Data Ports** of all batteries and transformers.
- [ ] Label every battery and transformer using the exact case-sensitive names in [PreparationGuide.md](PreparationGuide.md).
- [ ] Flash the three `.ic10` scripts into their respective IC10 Housings, power on the logic APC, and verify LED readout colors.
