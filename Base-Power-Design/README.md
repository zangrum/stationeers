# Base Power Design — 6-Bank Survivability Grid

A tiered, fault-isolated power distribution and charging architecture for **Stationeers**, built to protect life-support systems while preventing cable overloads on a 500 kW Super Heavy Cable solar bus.

---

## Directory Contents

- [README.md](README.md) — Architecture overview, priority tiers, safety thresholds, and commissioning checklist.
- [BillOfMaterials.md](BillOfMaterials.md) — Complete kit counts, cable quantities, and printer requirements.
- [PreparationGuide.md](PreparationGuide.md) — Step-by-step pre-build preparation, ingot/ore smelter totals, and exact Labeller naming rules.
- [Power-Wiring-Diagrams.md](Power-Wiring-Diagrams.md) — Sub-diagrams covering the main charging bus, bank discharge & emergency cross-feed loop, and transformer-isolated IC10 data networks.
- [IC10-Controllers-Guide.md](IC10-Controllers-Guide.md) — Detailed operational breakdown, pinouts, hysteresis logic, and tuning parameters for all three scripts.
- [ChargePriorityController.ic10](ChargePriorityController.ic10) — Controls cascading charging gates (`TX-Charge-*`) and dynamic secondary wattage throttling.
- [EmergencyCrossFeed.ic10](EmergencyCrossFeed.ic10) — Monitors Atmospherics reserves and automatically back-feeds emergency power from lower-priority banks if Atmospherics drops below 20%.
- [PowerStatusDisplay.ic10](PowerStatusDisplay.ic10) — Drives 6 color-coded LED Displays showing live charge percentage and active charging/emergency status per bank.

---

## Survivability Priority Tiers

| Priority Tier | Bank Name | Charging Gate | Discharge / Cross-Feed Role | Charging Wattage Cap |
| :--- | :--- | :--- | :--- | :--- |
| **Tier 1 (Critical)** | `Bat-Atmos` | `TX-Charge-Atmos` | Always charges first; receives emergency cross-feed below 20% | `49,950 W` |
| **Tier 2 (Critical)** | `Bat-Doors` | `TX-Charge-Doors` | Unlocks when Tier 1 > 95% (locks below 92%) | `49,950 W` |
| **Tier 3 (Critical)** | `Bat-Greenhouse` | `TX-Charge-Greenhouse` | Unlocks when Tiers 1 & 2 > 95% (locks below 92%) | `49,950 W` |
| **Tier 4 (Secondary)** | `Bat-Tooling` | `TX-Charge-Tooling` | Unlocks when Tiers 1–3 > 95%; donates to cross-feed if > 30% | `25,000 W` (throttled) |
| **Tier 5 (Secondary)** | `Bat-Furnaces` | `TX-Charge-Furnaces` | Unlocks when Tiers 1–3 > 95%; donates to cross-feed if > 30% | `25,000 W` (throttled) |
| **Tier 6 (Secondary)** | `Bat-Trading` | `TX-Charge-Trading` | Unlocks when Tiers 1–3 > 95%; donates to cross-feed if > 30% | `25,000 W` (throttled) |

---

## Key Engineering Safeguards

1. **500 kW Bus / 100 kW Branch Protection:**
   - Your Solar Array feeds a **Super Heavy Cable** main bus (500 kW limit) [1.5.1].
   - Each charging transformer (`Transformer (Large)`) caps throughput at **49,950 W** rather than 50,000 W to account for the 10 W internal transformer draw [1.3.1] and stay well under the 100 kW ceiling of downstream **Heavy Cables** [1.5.1].
2. **Secondary Bank Wattage Throttling:**
   - When Tiers 1–3 reach 95% and unlock Tiers 4–6 simultaneously, the secondary charging gates (`TX-Charge-Tooling`, `TX-Charge-Furnaces`, `TX-Charge-Trading`) are capped at **25,000 W** each (75 kW combined) instead of 150 kW combined, ensuring your solar array does not starve active base loads or trip upstream breakers.
3. **20% Atmospherics Emergency Cross-Feed:**
   - If `Bat-Atmos` drops below **20%** charge (e.g., during prolonged storms or solar damage), `EmergencyCrossFeed.ic10` opens dedicated **Small Transformer** (`TX-XFeed-*`, capped at `4,950 W` each) bridges from `Bat-Tooling`, `Bat-Furnaces`, and `Bat-Trading` (provided donor banks are above **30%**) into the `Bat-Atmos` input bus until `Bat-Atmos` recovers to **40%**.
4. **Network & Power Isolation:**
   - All IC10 Housings and LED consoles sit on a dedicated **Regular Cable** data network powered by a dedicated **APC** fed from the `Bat-Atmos` output side, keeping control logic alive even during a total grid brownout.

---

## Quick Commissioning Checklist

- [ ] Smelt required ingots and print all kits listed in [BillOfMaterials.md](BillOfMaterials.md).
- [ ] Build the 6 battery banks in a pressurized, temperature-controlled room (`> 0 °C`, `> 6.3 kPa`) to minimize passive battery power leakage to 10 W per battery [1.2.4].
- [ ] Run **Super Heavy Cable** from Solar Array to the input side of all 6 `TX-Charge-*` Large Transformers.
- [ ] Run **Heavy Cable** from each `TX-Charge-*` output to its respective bank's Station Battery inputs.
- [ ] Wire the **Small Transformers** (`TX-XFeed-*`) from the outputs of Banks 4–6 back into the `Bat-Atmos` input bus.
- [ ] Run isolated **Regular Cable** (colored **Orange** or **Yellow** for data clarity) connecting all 3 IC10 Housings, 6 LED Displays, and the **Data Ports** of all batteries and transformers.
- [ ] Label every battery and transformer using the exact case-sensitive names in [PreparationGuide.md](PreparationGuide.md).
- [ ] Flash the three `.ic10` scripts into their respective IC10 Housings, power on the logic APC, and verify LED readout colors.
