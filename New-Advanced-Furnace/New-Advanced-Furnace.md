
```mermaid
flowchart TD
    %% Enclosures
    subgraph VACUUM_ROOM["Vacuum-Sealed Insulated Furnace Room (Steel Walls/Frames)"]
        AF["<b>Advanced Furnace</b><br/>(In Vacuum = Zero Heat Loss)"]
        F_PUMP["Volume Pump<br/>(Exhaust Recovery)"]
    end

    subgraph COOLING_LOOP["Nitrogen Thermal Conditioning"]
        N2_RAW[("N2 Buffer Tank<br/>(From Filtration)")]
        HX["<b>Counterflow / Gas-to-Gas Heat Exchanger</b>"]
        COOLER["<b>Medium Air Conditioner / Cooler</b><br/>(Waste Heat -> Vacuum Radiators)"]
        N2_COLD[("<b>COLD N2 Tank</b><br/>(~15°C - 20°C)")]
        N2_HOT[("<b>HOT N2 Tank</b><br/>(Heated by AF Exhaust)")]
    end

    subgraph FILTRATION_SPINE["Main Gas Filtration Spine (6x Filtration Units)"]
        ICE["<b>Ice Crusher</b><br/>(Melts Oxite, Volatiles, N2 Ice)"]
        MIX_BUS["Unfiltered Gas Bus<br/>(Insulated Pipe + Back-Pressure Reg @ 500 kPa)"]
        
        F_N2["Filtration 1: N2"]
        F_O2["Filtration 2: O2"]
        F_VOL["Filtration 3: Volatiles"]
        F_N2O["Filtration 4: N2O"]
        F_CO2["Filtration 5: CO2"]
        F_POL["Filtration 6: Pollutants"]
    end

    subgraph STORAGE_TANKS["Pure Gas Storage (All Stored as Gas < 45 MPa)"]
        T_O2[("Oxygen (O2) Tank")]
        T_VOL[("Volatiles (H2) Tank")]
        T_N2O[("Nitrous Oxide (N2O) Tank")]
        T_CO2[("Carbon Dioxide (CO2) Tank")]
        T_POL[("Pollutants (X) Tank")]
    end

    %% 1. Ice Crusher & Exhaust into Filtration Spine
    ICE -- "Cold Gas Output" --> MIX_BUS
    AF -- "Hot Exhaust Gas" --> F_PUMP
    F_PUMP -- "Hot Exhaust" --> HX
    HX -- "Cooled Exhaust" --> MIX_BUS

    %% 2. Filtration Spine Routing
    MIX_BUS --> F_N2
    F_N2 -- "Filtered N2" --> N2_RAW
    F_N2 -- "Unfiltered Pass-Through" --> F_O2

    F_O2 -- "Filtered O2" --> T_O2
    F_O2 -- "Unfiltered Pass-Through" --> F_VOL

    F_VOL -- "Filtered Vol" --> T_VOL
    F_VOL -- "Unfiltered Pass-Through" --> F_N2O

    F_N2O -- "Filtered N2O" --> T_N2O
    F_N2O -- "Unfiltered Pass-Through" --> F_CO2

    F_CO2 -- "Filtered CO2" --> T_CO2
    F_CO2 -- "Unfiltered Pass-Through" --> F_POL

    F_POL -- "Filtered Pol" --> T_POL
    F_POL -- "Residual Waste Loop" --> MIX_BUS

    %% 3. Hot & Cold Nitrogen Generation
    N2_RAW -- "Regulated Feed" --> HX
    HX -- "Heat Absorbed from Exhaust" --> N2_HOT
    N2_RAW -- "Regulated Feed" --> COOLER
    COOLER -- "Chilled Gas" --> N2_COLD

    %% 4. Furnace Fuel & Thermal Injection Manifold
    T_O2 -- "Digital Valve / Injector" --> AF_IN["AF Input Manifold<br/>(Insulated Pipe)"]
    T_VOL -- "Digital Valve / Injector" --> AF_IN
    T_N2O -- "Digital Valve / Injector" --> AF_IN
    N2_HOT -- "Digital Valve (Raise Temp)" --> AF_IN
    N2_COLD -- "Digital Valve (Lower Temp)" --> AF_IN
    AF_IN --> AF

    %% Styling
    style VACUUM_ROOM fill:#1e242b,stroke:#6c7a89,stroke-width:2px,color:#fff
    style COOLING_LOOP fill:#1b2838,stroke:#3498db,stroke-width:2px,color:#fff
    style FILTRATION_SPINE fill:#25221e,stroke:#e67e22,stroke-width:2px,color:#fff
    style STORAGE_TANKS fill:#1e2b22,stroke:#2ecc71,stroke-width:2px,color:#fff

```