
```mermaid
flowchart LR
    subgraph EXHAUST_IN["1. Hot Exhaust Buffer"]
        F_PUMP["F_PUMP<br/>(Furnace Exhaust)"] --> EXH_HOT[("EXH_HOT Tank<br/>(Insulated)")]
        EXH_HOT --> PA_EXH_IN["PA_EXH_IN<br/>(Pipe Analyzer)"]
    end

    subgraph N2_SOURCE["2. Nitrogen Feed & Reheat"]
        N2_RAW[("N2_RAW<br/>(Buffer Tank)")] --> VALVE_N2_RAW["VALVE_N2_RAW<br/>(Digital Valve)"]
        N2_HOT[("N2_HOT Tank<br/>(Target ≥ 2,160 K<br/>Max 45 MPa)")] -. "Reheat Loop<br/>(When T < 2,160 K)" .-> VALVE_REHEAT["VALVE_REHEAT<br/>(Digital Valve)"]
        VALVE_N2_RAW --> PA_N2_IN["PA_N2_IN<br/>(Pipe Analyzer)"]
        VALVE_REHEAT --> PA_N2_IN
    end

    subgraph HX_CORE["3. Managed Counterflow HX"]
        PA_EXH_IN -- "Hot Inlet (Top 1)" --> HX["<b>Counterflow Heat Exchanger</b><br/>(No Logic Port)"]
        PA_N2_IN -- "Cold Inlet (Bottom 1)" --> HX
        HX -- "Cooled Outlet (Top 2)" --> PA_EXH_OUT["PA_EXH_OUT<br/>(Pipe Analyzer)"]
        HX -- "Heated Outlet (Bottom 2)" --> PUMP_N2_OUT["PUMP_N2_OUT<br/>(Volume Pump)"]
    end

    subgraph OUTPUTS["4. Regulated Outputs"]
        PA_EXH_OUT --> PUMP_EXH_OUT["PUMP_EXH_OUT<br/>(Volume Pump)"]
        PUMP_EXH_OUT --> VALVE_BUS["VALVE_BUS<br/>(Safety Cutoff > 350 K)"]
        VALVE_BUS --> MIX_BUS["MIX_BUS<br/>(500 kPa Filtration Spine)"]
        PUMP_N2_OUT --> N2_HOT
    end
```