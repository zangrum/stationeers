# Stationeers Pipe Color Coding Standard

This reference standard aligns all **12 standard Spray Paint colors**, **4 Metallic Spray Paint colors** (Gold, Silver, Bronze, Obsidian), and **two-tone pipe patterns** with default **Gas Filter** colors, **Canister** colors, **Gases Update fluids** (including the Methane/Hydrogen split), and **thermal conditioning loops** to prevent cross-contamination and pipe ruptures.

### How to Use This Standard
1. **Solid Colors:** Apply a single paint color to an entire pipe stack before placement for pure gases, base atmospheres, and standard mixtures.
2. **Alternating / Dashed Patterns:** Paint alternating pipe segments (e.g., `Black` -> `Red` -> `Black` -> `Red`) to distinguish specialized thermal loops, secondary fuels, and high-energy oxidizers without sacrificing filter color matching.
3. **Metallic Paints:** Use **Silver**, **Gold**, **Bronze**, and **Obsidian** from the Supporters Metallic Spray Paint set to separate post-Gases Update specialty fluids from everyday atmospheric plumbing.

---

## Complete Paint Color & Gas Assignment Table

| Paint Color / Pattern | Assigned Gas / Line Type | Visual Reference & Rationale |
| :--- | :--- | :--- |
| **White** | **Oxygen ($O_2$)** | Matches default Oxygen filter and canister color. |
| **Red** | **Methane ($CH_4$)** *(formerly Volatiles)* | Retains classic Volatiles red and matches Methane filter/canister color. |
| **Red / Silver** *(Alternating)* | **Hydrogen ($H_2$)** | Pairs fuel Red with Metallic Silver to distinguish pure $H_2$ from Methane ($CH_4$). |
| **Grey** | **Carbon Dioxide ($CO_2$)** | Matches default Carbon Dioxide filter and canister color. |
| **Black** | **Nitrogen ($N_2$ — Ambient)** | Matches default Nitrogen filter color for room-temperature inert supply. |
| **Black / Red** *(Alternating)* | **Hot Nitrogen ($N_2\_HOT$)** | Black ($N_2$) striped with Red indicates high-temperature furnace and heat-exchanger heating loops. |
| **Black / Blue** *(Dashed / Alternating)* | **Cold Nitrogen ($N_2\_COLD$)** | Black ($N_2$) alternated with Blue indicates chilled heat-exchanger and radiator cooling loops. |
| **Green** | **Nitrous Oxide ($N_2O$)** | Matches default Nitrous Oxide filter color. |
| **Yellow** | **Pollutant ($X$) & Unfiltered Waste Gas** | Matches default Pollutant filter color, waste canisters, and unpainted default gas pipes. |
| **Blue** | **Water ($H_2O$) & Liquid Coolant** | Matches water bottles, liquid pipes, and standard water cooling loops. |
| **Khaki** | **Breathable Atmosphere (Air)** | Standard $75\%\ N_2 + 25\%\ O_2$ (or $80/20$) habitation supply; stands out from pure $O_2$ (White) and $N_2$ (Black). |
| **Orange** | **Fuel Mix ($CH_4/H_2 + O_2$) / Superfuel ($H_2 + N_2O$)** | Matches default Fuel canister color and indicates explosive combustion mixtures. |
| **Brown** | **Raw Planetary Atmosphere / Dirty Intake** | Used for external atmospheric intake or unseparated furnace/crusher mixed gas (`MIX_BUS`) prior to filtration. |
| **Pink** | **Hydroponic Atmosphere** | Breathable plant grow-room mix ($O_2$ + elevated $CO_2$ for crop growth). |
| **Purple** | **High-Temperature Exhaust** | Dedicated to hot furnace exhaust prior to cooling and filtration where extreme heat is the primary hazard. |
| **Silver** *(Metallic)* | **Helium ($He$)** | Non-condensable inert pressurant and cryogenics gas. |
| **White / Silver** *(Alternating)* | **Ozone ($O_3$)** | Pairs Oxygen White with Metallic Silver for high-energy reactive oxidizer lines. |
| **Red / Gold** *(Alternating)* | **Hydrazine ($N_2H_4$)** | Pairs fuel Red with Metallic Gold for self-combusting monopropellant rocket/thruster fuel. |
| **Bronze** *(Metallic)* | **Silanol ($SiH_3OH$)** | Specialized phase-change coolant and high-efficiency heat-transfer fluid. |
| **Gold** *(Metallic)* | **Liquid Alcohol ($C_2H_5OH$)** | Room-temperature liquid fuel (decomposes into Methane at high temperatures). |
| **Obsidian** *(Metallic)* | **Liquid Sodium Chloride ($NaCl$)** | Extreme-temperature ($>300^\circ\text{C}$) molten salt thermal energy storage loop. |
| **Yellow / Obsidian** *(Alternating)* | **Hydrochloric Acid ($HCl$)** | Pairs Pollutant Yellow with Metallic Obsidian for highly corrosive/toxic chemical lines. |

---

## Quick Reference by Category

### 1. Pure Gases (Filter-Matched & Metallic)
* **Oxygen ($O_2$):** White
* **Methane ($CH_4$):** Red
* **Hydrogen ($H_2$):** Red / Silver *(Alternating)*
* **Carbon Dioxide ($CO_2$):** Grey
* **Nitrogen ($N_2$):** Black
* **Nitrous Oxide ($N_2O$):** Green
* **Pollutant ($X$):** Yellow
* **Helium ($He$):** Silver *(Metallic)*
* **Ozone ($O_3$):** White / Silver *(Alternating)*

### 2. Liquids, Phase-Change & Specialty Chemicals
* **Water ($H_2O$):** Blue
* **Silanol ($SiH_3OH$):** Bronze *(Metallic)*
* **Liquid Alcohol ($C_2H_5OH$):** Gold *(Metallic)*
* **Liquid Sodium Chloride ($NaCl$):** Obsidian *(Metallic)*
* **Hydrazine ($N_2H_4$):** Red / Gold *(Alternating)*
* **Hydrochloric Acid ($HCl$):** Yellow / Obsidian *(Alternating)*

### 3. Mixtures, Thermal Loops & Atmospheres
* **Breathable Atmosphere (Habitation Air):** Khaki
* **Hydroponic Air ($O_2$ + $CO_2$):** Pink
* **Waste Gas (Suit Waste / Filtration Rejects):** Yellow *(or Brown for dirty/mixed intake before sorting)*
* **Fuel / Superfuel:** Orange
* **Hot Nitrogen Loop ($N_2\_HOT$):** Black / Red *(Alternating)*
* **Cold Nitrogen Loop ($N_2\_COLD$):** Black / Blue *(Dashed / Alternating)*
* **High-Temperature Exhaust:** Purple

---

## Operational Notes
* **Paint Efficiency:** Load Spray Paint cans into a **Spray Gun** (`~320` uses per can) rather than hand-painting (`20` uses per can).
* **Batch Painting:** Painting a stack of pipes in your hand colors the entire stack in a single action; split stacks into smaller counts when building alternating two-tone runs.
* **Atmospheric Safety:** Using Spray Paint releases `0.01 mol` of Pollutant ($X$) at `294.35 K` per spray—paint stacks outdoors or in a ventilated airlock to avoid contaminating your breathable atmosphere.
