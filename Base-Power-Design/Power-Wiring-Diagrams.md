# Power & Logic Wiring Diagrams — Base Power Design (7-Bank Grid)

The complete grid is divided into three clean, physically isolated networks so that high-wattage solar charging, emergency cross-feeding, and IC10 logic telemetry never interfere with or burn out one another.

---

## Sub-Diagram 1: Main Solar Charging Bus & Priority Gates

Your **Super Heavy Cable** main trunk (500 kW rating) feeds the input side of seven **Large Transformers** (`TX-Charge-*`). Each transformer steps down and gates power onto an isolated **Heavy Cable** branch (100 kW rating) feeding its respective battery bank.

```mermaid
flowchart TD
    Solar["Solar Array<br/>(Super Heavy Cable)"] --> MainBus["Main Solar Trunk<br/>(Super Heavy Cable - 500 kW Max)"]

    subgraph PriorityGates["Tier 1–3 Critical Charging Gates (Capped @ 49,950 W)"]
        T1["TX-Charge-Atmos<br/>Large Transformer"]
        T2["TX-Charge-Doors<br/>Large Transformer"]
        T3["TX-Charge-Greenhouse<br/>Large Transformer"]
    end

    subgraph SecondaryGates["Tier 4–6 Secondary Charging Gates (Throttled @ 25,000 W)"]
        T4["TX-Charge-Tooling<br/>Large Transformer"]
        T5["TX-Charge-Lights<br/>Large Transformer"]
        T6["TX-Charge-Furnaces<br/>Large Transformer"]
        T7["TX-Charge-Trading<br/>Large Transformer"]
    end

    MainBus --> T1 & T2 & T3 & T4 & T5 & T6 & T7

    T1 -->|Heavy Cable| B1["Bank 1: Bat-Atmos<br/>(Always Charges First)"]
    T2 -->|Heavy Cable| B2["Bank 2: Bat-Doors<br/>(Unlocks > 95% Atmos)"]
    T3 -->|Heavy Cable| B3["Bank 3: Bat-Greenhouse<br/>(Unlocks > 95% Atmos & Doors)"]
    T4 -->|Heavy Cable| B4["Bank 4: Bat-Tooling<br/>(Unlocks > 95% Tiers 1–3)"]
    T5 -->|Heavy Cable| B5["Bank 5: Bat-Lights<br/>(Unlocks > 95% Tiers 1–3)"]
    T6 -->|Heavy Cable| B6["Bank 6: Bat-Furnaces<br/>(Unlocks > 95% Tiers 1–3)"]
    T7 -->|Heavy Cable| B7["Bank 7: Bat-Trading<br/>(Unlocks > 95% Tiers 1–3)"]
```

### Wiring Rules for Sub-Diagram 1
- **Never connect Super Heavy Cable directly to Station Batteries** without a gate if you want priority control—Station Batteries pull maximum available current simultaneously, which would starve your Atmospherics bank during low solar output.
- **Parallel batteries within a bank:** If a bank has multiple Station Batteries (e.g., 2 or 3 batteries labeled `Bat-Atmos`), wire all their **Input** ports together on that bank's Heavy Cable charging branch, and all their **Output** ports together on that bank's Heavy Cable discharge branch.

---

## Sub-Diagram 2: Bank Discharge Loads & Emergency Cross-Feed Loop

Each battery bank's output feeds its dedicated base subsystem. Three **Small Transformers** (`TX-XFeed-*`, capped at `4,950 W` each = `14,850 W` combined) bridge power from the outputs of `Bat-Tooling`, `Bat-Furnaces`, and `Bat-Trading` back into the **input bus** of `Bat-Atmos` if Atmospherics ever drops below **20%**. **`Bat-Lights` is intentionally excluded from cross-feed donation** so your base remains illuminated during an Atmospherics emergency.

```mermaid
flowchart LR
    subgraph BankOutputs["Battery Bank Outputs (Heavy Cable)"]
        O1["Bat-Atmos Output"]
        O2["Bat-Doors Output"]
        O3["Bat-Greenhouse Output"]
        O4["Bat-Tooling Output"]
        O5["Bat-Lights Output"]
        O6["Bat-Furnaces Output"]
        O7["Bat-Trading Output"]
    end

    subgraph BaseLoads["Base Subsystem Circuits"]
        L1["Atmos Filtration, AC & Scrubbers"]
        APC["APC-PowerLogic<br/>(Powers IC10s & LEDs)"]
        L2["Airlocks, Blast Doors & Sensors"]
        L3["Hydroponics, Grow Lights & Water"]
        L4["Printers, Centrifuges & Chargers"]
        L5["Base Interior & Exterior Lighting<br/>(Protected from Cross-Feed Drain)"]
        L6["Arc & Advanced Furnaces"]
        L7["Vending, Landing Pad & Comms"]
    end

    O1 --> L1 & APC
    O2 --> L2
    O3 --> L3
    O4 --> L4
    O5 --> L5
    O6 --> L6
    O7 --> L7

    subgraph XFeedBridges["Emergency Cross-Feed Bridges (Small Transformers @ 4,950 W)"]
        XF4["TX-XFeed-Tooling"]
        XF6["TX-XFeed-Furnaces"]
        XF7["TX-XFeed-Trading"]
    end

    O4 -->|Heavy Cable| XF4
    O6 -->|Heavy Cable| XF6
    O7 -->|Heavy Cable| XF7

    XF4 & XF6 & XF7 -->|Heavy Cable| AtmosIn["Bat-Atmos Input Bus<br/>(Emergency Recharge)"]
```

### Wiring Rules for Sub-Diagram 2
- **Direction of Cross-Feed Transformers:** The **Input (Power In)** port of `TX-XFeed-Tooling`, `TX-XFeed-Furnaces`, and `TX-XFeed-Trading` connects to the **Output** side of `Bat-Tooling`, `Bat-Furnaces`, and `Bat-Trading`. Their **Output (Power Out)** ports tie into the **Input** side of `Bat-Atmos` (downstream of `TX-Charge-Atmos`).
- **No Feedback Loop Possible:** Because transformers are strictly one-way diodes for power, `TX-Charge-Atmos` prevents cross-feed power from leaking backward onto the solar bus, and `TX-XFeed-*` prevents `Bat-Atmos` from ever discharging back into the secondary banks.

---

## Sub-Diagram 3: Transformer-Isolated IC10 Data Network

Because Stationeers transformers block data signals between their Input and Output power ports, all logic devices must sit on an isolated **Regular Cable** (Orange) network wired strictly to the side **Data Ports** of every battery and transformer.

```mermaid
flowchart TD
    AtmosOut["Bat-Atmos Output<br/>(Heavy Cable)"] --> APC["APC-PowerLogic<br/>(With Large Battery Cell)"]

    subgraph DataBus["Isolated Data Network (Orange Regular Cable — 5 kW Max)"]
        IC1["IC-ChargePriority<br/>(IC10 Housing 1)"]
        IC2["IC-CrossFeed<br/>(IC10 Housing 2)"]
        IC3["IC-DisplayDriver<br/>(IC10 Housing 3)"]

        LEDS["7× Medium LED Displays<br/>(LED-Atmos through LED-Trading)"]

        BatData["All Station Battery<br/>SIDE DATA PORTS<br/>(Bat-Atmos .. Bat-Trading)"]

        ChargeData["All 7 Large Transformer<br/>SIDE DATA PORTS<br/>(TX-Charge-Atmos .. TX-Charge-Trading)"]

        XFeedData["All 3 Small Transformer<br/>SIDE DATA PORTS<br/>(TX-XFeed-Tooling, Furnaces, Trading)"]
    end

    APC -->|Orange Regular Cable| IC1 & IC2 & IC3 & LEDS
    IC1 & IC2 & IC3 -.->|Data Signal Only| BatData & ChargeData & XFeedData
```

### Wiring Rules for Sub-Diagram 3
- **Use the Side Data Port Only:** Every Station Battery and every Large/Small Transformer has three connection ports: **Power In**, **Power Out**, and a dedicated **Data Port** (marked with a data/logic icon on the side). Connect your Orange Regular Cable **only** to the **Data Port**.
- **Power Isolation Check:** Never connect the Orange Regular Cable to any Heavy Cable or Super Heavy Cable—doing so bridges your 5 kW data line into a 100 kW+ power grid and will immediately burn out the Orange cable when batteries charge.
