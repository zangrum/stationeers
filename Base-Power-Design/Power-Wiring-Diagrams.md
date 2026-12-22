# Power & Logic Wiring Diagrams — Base Power Design (7-Bank Grid)

The complete grid is divided into physically isolated networks with strict wire color coding so that high-wattage solar charging, emergency cross-feeding, and IC10 logic telemetry never interfere with or burn out one another.

---

## Wire Color & Gauge Standard

| Circuit / Subsystem | Wire Color | Wire Gauge(s) | Purpose |
| :--- | :--- | :--- | :--- |
| **Solar Charging Trunk** | **Orange** | Super Heavy | Solar Array output to all 7 `TX-Charge-*` Power In ports |
| **Battery Charging Feeds** | **Orange** | Heavy | Each `TX-Charge-*` Power Out port to its battery bank's Power In |
| **Power Monitoring & Logic** | **Orange** | Regular (Normal) | Single shared low-voltage data/logic backbone from `APC-PowerLogic` |
| **Emergency Cross-Feed** | **Silver** | Heavy | Secondary bank outputs → `TX-XFeed-*` → `Bat-Atmos` Power In + Logic Writer Data Outs |
| **Atmospherics (Tier 1)** | **Khaki** | Heavy & Regular | `Bat-Atmos` Power Out → Atmos APCs / Small TXs → Atmos equipment |
| **Doors & Airlocks (Tier 2)** | **Purple** | Heavy & Regular | `Bat-Doors` Power Out → Door APCs / Small TXs → Airlocks & doors |
| **Greenhouse (Tier 3)** | **Green** | Heavy & Regular | `Bat-Greenhouse` Power Out → Greenhouse APCs / Small TXs → Hydroponics |
| **Tooling (Tier 4)** | **Grey** | Heavy & Regular | `Bat-Tooling` Power Out → Tooling APCs / Small TXs → Printers & chargers |
| **Lights (Tier 4)** | **Red** | Heavy & Regular | `Bat-Lights` Power Out → Lighting APCs / Small TXs → Base lighting |
| **Furnaces (Tier 5)** | **Yellow** | Heavy & Regular | `Bat-Furnaces` Power Out → Furnace APCs / Small TXs → Smelting |
| **Trading (Tier 6)** | **Blue** *(suggested)* | Heavy & Regular | `Bat-Trading` Power Out → Trading APCs / Small TXs → Vending & comms |

---

## Sub-Diagram 1: Main Solar Charging Bus & Priority Gates

Your **Super Heavy Orange** solar trunk (500 kW rating) feeds the Power In port of seven individual **Large Transformers** (`TX-Charge-*`). Each transformer steps down and gates power onto an isolated **Heavy Orange** branch (100 kW rating) feeding its respective battery bank.

```mermaid
flowchart TD
    Solar["Solar Array"] -->|"Super Heavy Orange"| Bus["Main Solar Trunk"]

    Bus -->|"Super Heavy Orange"| TX1["TX-Charge-Atmos<br/>(Large TX @ 49,950 W)"]
    Bus -->|"Super Heavy Orange"| TX2["TX-Charge-Doors<br/>(Large TX @ 49,950 W)"]
    Bus -->|"Super Heavy Orange"| TX3["TX-Charge-Greenhouse<br/>(Large TX @ 49,950 W)"]
    Bus -->|"Super Heavy Orange"| TX4["TX-Charge-Tooling<br/>(Large TX @ 25,000 W)"]
    Bus -->|"Super Heavy Orange"| TX5["TX-Charge-Lights<br/>(Large TX @ 25,000 W)"]
    Bus -->|"Super Heavy Orange"| TX6["TX-Charge-Furnaces<br/>(Large TX @ 25,000 W)"]
    Bus -->|"Super Heavy Orange"| TX7["TX-Charge-Trading<br/>(Large TX @ 25,000 W)"]

    TX1 -->|"Heavy Orange"| B1["Bat-Atmos"]
    TX2 -->|"Heavy Orange"| B2["Bat-Doors"]
    TX3 -->|"Heavy Orange"| B3["Bat-Greenhouse"]
    TX4 -->|"Heavy Orange"| B4["Bat-Tooling"]
    TX5 -->|"Heavy Orange"| B5["Bat-Lights"]
    TX6 -->|"Heavy Orange"| B6["Bat-Furnaces"]
    TX7 -->|"Heavy Orange"| B7["Bat-Trading"]
```

### Wiring Rules for Sub-Diagram 1
- **Never connect Super Heavy Orange directly to Station Batteries** without a transformer gate—Station Batteries pull maximum current simultaneously, which would starve `Bat-Atmos` during low solar output.
- **Parallel batteries within a bank:** If a bank contains multiple Station Batteries (e.g., 2 batteries labeled `Bat-Atmos`), tie all their **Power In** ports together on that bank's **Heavy Orange** charging branch, and tie all their **Power Out** ports together on that bank's subsystem-colored **Heavy** discharge branch.

---

## Sub-Diagram 2: Bank Outputs, Area Power / Small TXs & Emergency Cross-Feed

Each battery bank's **Power Out** uses its subsystem-colored **Heavy** cable to feed downstream **APCs** or **Small Transformers** (which step down onto matching subsystem-colored **Regular** cables for room/group circuits). Three **Small Transformers** (`TX-XFeed-*`, dialed to `4,950 W` each) bridge power via **Heavy Silver** from `Bat-Tooling`, `Bat-Furnaces`, and `Bat-Trading` into `Bat-Atmos` Power In if Atmospherics drops below **20%**. **`Bat-Lights` is excluded from cross-feed donation.**

```mermaid
flowchart LR
    B1["Bat-Atmos"] -->|"Heavy Khaki"| APC1["Atmos APCs / Small TXs"]
    B1 -->|"Heavy Khaki"| APCLogic["APC-PowerLogic<br/>(With Large Battery Cell)"]
    APC1 -->|"Regular Khaki"| L1["Atmos Filtration & AC"]

    B2["Bat-Doors"] -->|"Heavy Purple"| APC2["Doors APCs / Small TXs"]
    APC2 -->|"Regular Purple"| L2["Airlocks & Blast Doors"]

    B3["Bat-Greenhouse"] -->|"Heavy Green"| APC3["Greenhouse APCs / Small TXs"]
    APC3 -->|"Regular Green"| L3["Hydroponics & Grow Lights"]

    B4["Bat-Tooling"] -->|"Heavy Grey"| APC4["Tooling APCs / Small TXs"]
    APC4 -->|"Regular Grey"| L4["Printers & Centrifuges"]

    B5["Bat-Lights"] -->|"Heavy Red"| APC5["Lights APCs / Small TXs"]
    APC5 -->|"Regular Red"| L5["Base Interior & Exterior Lights"]

    B6["Bat-Furnaces"] -->|"Heavy Yellow"| APC6["Furnace APCs / Small TXs"]
    APC6 -->|"Regular Yellow"| L6["Arc & Advanced Furnaces"]

    B7["Bat-Trading"] -->|"Heavy Blue"| APC7["Trading APCs / Small TXs"]
    APC7 -->|"Regular Blue"| L7["Vending & Landing Pad"]

    B4 -->|"Heavy Silver"| XF4["TX-XFeed-Tooling<br/>(Small TX @ 4,950 W)"]
    B6 -->|"Heavy Silver"| XF6["TX-XFeed-Furnaces<br/>(Small TX @ 4,950 W)"]
    B7 -->|"Heavy Silver"| XF7["TX-XFeed-Trading<br/>(Small TX @ 4,950 W)"]

    XF4 -->|"Heavy Silver"| AtmosIn["Bat-Atmos Power In Bus"]
    XF6 -->|"Heavy Silver"| AtmosIn
    XF7 -->|"Heavy Silver"| AtmosIn
```

### Wiring Rules for Sub-Diagram 2
- **Downstream APCs & Small Transformers:** Every battery bank's output stays on **Heavy** cable (colored by subsystem) until it reaches local **APCs** or **Small Transformers**, which protect downstream **Regular** (5 kW max) room/device circuits.
- **Cross-Feed Input & Output:** Connect **Heavy Silver** from the output buses of `Bat-Tooling`, `Bat-Furnaces`, and `Bat-Trading` to the **Power In (Data)** ports of `TX-XFeed-Tooling`, `TX-XFeed-Furnaces`, and `TX-XFeed-Trading`. Run **Heavy Silver** from their **Power Out** ports into the **Heavy Orange** input bus feeding `Bat-Atmos` (downstream of `TX-Charge-Atmos`).
- **Manual Wattage Dial:** Use a Screwdriver on `TX-XFeed-Tooling`, `TX-XFeed-Furnaces`, and `TX-XFeed-Trading` to set each dial to **`4,950 W`**.

---

## Sub-Diagram 3: Single-Backbone Power Monitoring & Logic Writer Bridges

A single continuous **Regular Orange** backbone connects to every device group on the shared low-voltage network (shown in dashed boxes below). Each cross-feed channel (**Tooling**, **Furnaces**, and **Trading**) pairs its own **Logic Memory**, **Logic Writer**, and **Small Transformer** together, with **Heavy Silver** running from each Small Transformer's **Power Out** directly into **`Bat-Atmos` (Power In)**.

```mermaid
flowchart LR
    APCLogic["APC-PowerLogic"] -->|"Regular Orange"| Bus["Single Regular Orange Backbone"]

    subgraph LEDGroup["LED Displays (Shared Bus)"]
        direction TB
        LED1["LED-Atmos"]
        LED2["LED-Doors"]
        LED3["LED-Greenhouse"]
        LED4["LED-Tooling"]
        LED5["LED-Lights"]
        LED6["LED-Furnaces"]
        LED7["LED-Trading"]
    end

    subgraph ICGroup["IC10 Housings (Shared Bus)"]
        direction TB
        IC1["IC-ChargePriority"]
        IC2["IC-CrossFeed"]
        IC3["IC-DisplayDriver"]
    end

    subgraph BatGroup["Station Batteries (Side Data Ports)"]
        direction TB
        B1D["Bat-Atmos"]
        B2D["Bat-Doors"]
        B3D["Bat-Greenhouse"]
        B4D["Bat-Tooling"]
        B5D["Bat-Lights"]
        B6D["Bat-Furnaces"]
        B7D["Bat-Trading"]
    end

    subgraph TXGroup["Charging Large TXs (Side Data Ports)"]
        direction TB
        TX1D["TX-Charge-Atmos"]
        TX2D["TX-Charge-Doors"]
        TX3D["TX-Charge-Greenhouse"]
        TX4D["TX-Charge-Tooling"]
        TX5D["TX-Charge-Lights"]
        TX6D["TX-Charge-Furnaces"]
        TX7D["TX-Charge-Trading"]
    end

    subgraph XFeedGroup["Cross-Feed Channels (Per-Subsystem Logic & TX)"]
        direction TB
        subgraph XFTool["Tooling Cross-Feed"]
            direction LR
            M4["Mem-XFeed-Tooling"] ~~~ LW4["LW-XFeed-Tooling"] ==>|"Heavy Silver (Data Out)"| XF4In["TX-XFeed-Tooling"]
        end

        subgraph XFFurn["Furnaces Cross-Feed"]
            direction LR
            M6["Mem-XFeed-Furnaces"] ~~~ LW6["LW-XFeed-Furnaces"] ==>|"Heavy Silver (Data Out)"| XF6In["TX-XFeed-Furnaces"]
        end

        subgraph XFTrade["Trading Cross-Feed"]
            direction LR
            M7["Mem-XFeed-Trading"] ~~~ LW7["LW-XFeed-Trading"] ==>|"Heavy Silver (Data Out)"| XF7In["TX-XFeed-Trading"]
        end
    end

    AtmosBatIn["Bat-Atmos (Power In)"]

    XF4In ==>|"Heavy Silver (Power Out)"| AtmosBatIn
    XF6In ==>|"Heavy Silver (Power Out)"| AtmosBatIn
    XF7In ==>|"Heavy Silver (Power Out)"| AtmosBatIn

    Bus ---|"Regular Orange"| LEDGroup
    Bus ---|"Regular Orange"| ICGroup
    Bus ---|"Regular Orange"| BatGroup
    Bus ---|"Regular Orange"| TXGroup
    Bus ---|"Regular Orange"| XFeedGroup

    style LEDGroup stroke-dasharray: 5 5
    style ICGroup stroke-dasharray: 5 5
    style BatGroup stroke-dasharray: 5 5
    style TXGroup stroke-dasharray: 5 5
    style XFeedGroup stroke-dasharray: 5 5
    style XFTool stroke-dasharray: 3 3
    style XFFurn stroke-dasharray: 3 3
    style XFTrade stroke-dasharray: 3 3
```

### Wiring Rules for Sub-Diagram 3
- **Single Regular Orange Backbone:** Run one continuous **Regular Orange** cable from `APC-PowerLogic` past every dashed group—every low-voltage device taps directly onto that single shared network without isolation between them.
- **Why Logic Memories + Logic Writers (Not Logic Readers):**
  - **Logic Memories (`Mem-XFeed-*`) act as mailboxes:** `IC-CrossFeed` calculates when emergency power is needed and writes a `1` or `0` into each Logic Memory's `Setting`. Because an IC10 Housing only exposes a single shared `Setting` value on the network, these three Logic Memories hold the three independent on/off commands (`Tooling`, `Furnaces`, and `Trading`) on the **Regular Orange** bus (and also let `PowerStatusDisplay.ic10` read which cross-feed channels are active).
  - **Logic Writers (`LW-XFeed-*`) act as one-way data diodes:** Each Logic Writer reads its assigned Logic Memory (`In`) on the **Regular Orange** bus and pushes that `1` or `0` across the electrical isolation boundary to switch its Small Transformer (`Out` → `On`) on the **Heavy Silver** branch. A **Logic Reader** cannot be used here because it only reads values and outputs them on the same network—it cannot write an `On` command to a transformer across an isolated cable.
- **Side Data Ports Only:** On `Bat-*` and `TX-Charge-*`, connect **Regular Orange** strictly to the side **Data Port** (never to Power In or Power Out).
- **Cross-Feed Channel Wiring:**
  - Tap each channel's **Logic Memory** (`Mem-XFeed-*`) and **Logic Writer** (`LW-XFeed-*` Power & Data In ports) directly onto the **Regular Orange** backbone.
  - Connect each Logic Writer's **Data Out** port via **Heavy Silver** directly to its paired Small Transformer's **Power In (Data)** branch (`LW-XFeed-Tooling` → `TX-XFeed-Tooling`, `LW-XFeed-Furnaces` → `TX-XFeed-Furnaces`, and `LW-XFeed-Trading` → `TX-XFeed-Trading`).
  - Keep those three **Heavy Silver** input branches separate from one another so `Bat-Tooling`, `Bat-Furnaces`, and `Bat-Trading` outputs never tie together.
  - Run **Heavy Silver** from the **Power Out** ports of `TX-XFeed-Tooling`, `TX-XFeed-Furnaces`, and `TX-XFeed-Trading` directly to **`Bat-Atmos` (Power In)**.
- **Logic Writer Screw Settings:**
  - `LW-XFeed-Tooling`: **In** = `Mem-XFeed-Tooling` | **Out** = `TX-XFeed-Tooling` | **Out Var** = `On`
  - `LW-XFeed-Furnaces`: **In** = `Mem-XFeed-Furnaces` | **Out** = `TX-XFeed-Furnaces` | **Out Var** = `On`
  - `LW-XFeed-Trading`: **In** = `Mem-XFeed-Trading` | **Out** = `TX-XFeed-Trading` | **Out Var** = `On`
