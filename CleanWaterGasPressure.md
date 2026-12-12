## Clean Water Gas Pressure

Build & Configuration Steps

1. Place the Pressurant Valve using a Kit (Pressure Regulator) with the gas input connected to your Nitrogen supply and the liquid output connected to your clean water pipe.
2. Set the Pressurant Valve to 100 kPa (or at least 20–50 kPa above water's boiling vapor pressure at your pipe's temperature) so Nitrogen automatically tops off empty pipe volume.
3. Place the Purge Valve using a Kit (Pressure Regulator) with the liquid input connected to your clean water pipe and the gas output connected to a Nitrogen recovery line.
4. Set the Purge Valve to 150 kPa (always higher than your Pressurant Valve setting) so it only vents gas when incoming water compresses the Nitrogen headspace.
5. Add a Condensation Valve (Optional) pointing from the Purge Valve's gas output back into the water line if your water runs hot enough (> 40°C) that trace steam escapes with the purged Nitrogen.

Key Mechanics & Specs

• Deadband Gap. Keep at least a 50 kPa gap between the Pressurant Valve (100 kPa) and Purge Valve (150 kPa) so both devices do not run simultaneously and waste 200W of power.
• Why Nitrogen Works. Nitrogen has an extremely low condensation temperature, meaning it stays a gas in your water pipes without liquefying and contaminating your water supply.
• Reference Guides. Review the official Pressurant Valve Wiki and Purge Valve Wiki for full IC10 logic parameters and power specs.
```
  [N2 Supply Tank / Line] (High Pressure, e.g., > 500 kPa)
             │
             ▼
    ┌─────────────────┐
    │ Pressurant Valve│ ◄── Set to ~100 kPa (Injects N2 if line drops below 100 kPa)
    └─────────────────┘
             │ (Gas Output -> Liquid Line)
             ▼
═══[ Clean Water Liquid Pipe Network ]═══ (Maintained between 100 kPa – 150 kPa)
             │ (Liquid Input -> Gas Output)
             ▼
    ┌─────────────────┐
    │   Purge Valve   │ ◄── Set to ~150 kPa (Vents excess N2 if pressure rises above 150 kPa)
    └─────────────────┘
             │
             ▼
  [N2 Recovery / Overflow Tank] (Or Back-Pressure Regulator to Waste/Base)

```


AI Mode Conversation

       
You said: give me a diagram or picture of a stationeers pressurant purge valve nitrogen gas overflow clean water system to manage from boiling off in low pressure water pipesgive me a diagram or picture of a stationeers pressurant purge valve nitrogen gas overflow clean water system to manage from boiling off in low pressure water pipes

To stop clean water from boiling in low-pressure pipes, pair a Pressurant Valve (injecting Nitrogen to maintain minimum background pressure) with a Purge Valve (bleeding off excess gas when water fills the line or warms up).

Pipe & Valve Layout Diagram

Hide Code
Download diagram SVG
ASCII
  [N2 Supply Tank / Line] (High Pressure, e.g., > 500 kPa)
             │
             ▼
    ┌─────────────────┐
    │ Pressurant Valve│ ◄── Set to ~100 kPa (Injects N2 if line drops below 100 kPa)
    └─────────────────┘
             │ (Gas Output -> Liquid Line)
             ▼
═══[ Clean Water Liquid Pipe Network ]═══ (Maintained between 100 kPa – 150 kPa)
             │ (Liquid Input -> Gas Output)
             ▼
    ┌─────────────────┐
    │   Purge Valve   │ ◄── Set to ~150 kPa (Vents excess N2 if pressure rises above 150 kPa)
    └─────────────────┘
             │
             ▼
  [N2 Recovery / Overflow Tank] (Or Back-Pressure Regulator to Waste/Base)
Use code with caution.

Build & Configuration Steps

1. Place the Pressurant Valve using a Kit (Pressure Regulator) with the gas input connected to your Nitrogen supply and the liquid output connected to your clean water pipe.
2. Set the Pressurant Valve to 100 kPa (or at least 20–50 kPa above water's boiling vapor pressure at your pipe's temperature) so Nitrogen automatically tops off empty pipe volume.
3. Place the Purge Valve using a Kit (Pressure Regulator) with the liquid input connected to your clean water pipe and the gas output connected to a Nitrogen recovery line.
4. Set the Purge Valve to 150 kPa (always higher than your Pressurant Valve setting) so it only vents gas when incoming water compresses the Nitrogen headspace.
5. Add a Condensation Valve (Optional) pointing from the Purge Valve's gas output back into the water line if your water runs hot enough (> 40°C) that trace steam escapes with the purged Nitrogen.

Key Mechanics & Specs

• Deadband Gap. Keep at least a 50 kPa gap between the Pressurant Valve (100 kPa) and Purge Valve (150 kPa) so both devices do not run simultaneously and waste 200W of power.
• Why Nitrogen Works. Nitrogen has an extremely low condensation temperature, meaning it stays a gas in your water pipes without liquefying and contaminating your water supply.
• Reference Guides. Review the official Pressurant Valve Wiki and Purge Valve Wiki for full IC10 logic parameters and power specs.
If you'd like, share:
• Your water pipe operating temperature
• Whether you want an IC10 script to automate power-saving shutoffs for both valves
I can calculate exact pressure setpoints or write the controller code.
Try without personalization
+3
• 
Stationeers Wiki
Purge Valve - Stationeers Community Wiki
March 8, 2026 — # Purge Valve | | | | Operation | Operation | | Power Usage | 100W | | Prefab Hash | -737232128 | | Prefab Name | StructurePurgeVa...
• 
Stationeers Wiki
Pressurant Valve - Stationeers Community Wiki
Mar 8, 2026 — The Pressurant Valve is an active powered device for controlled transfer of substances between the two pipe networks. When active,
• 
Stationeers Wiki
Phase Change guide - Stationeers Community Wiki
January 22, 2026 — Oxygen, Nitrogen and Volatiles are all good pressurants because they have low values for "Max liquid temperature" which makes them...
Show all
        
       
do I need any other entities to handle if water escapes to my overflow and I need to recondense it into a waste water line

Yes — add a Condensation Valve on your Nitrogen overflow line (along with cooling on that gas pipe if the steam is still hot) to drain recondensed water directly into your waste water line before it damages your gas pipes.

Updated Pipe & Valve Layout

Hide Code
Download diagram SVG
ASCII
═══[ Clean Water Liquid Pipe Network ]═══
             │ (Liquid Input)
             ▼
    ┌─────────────────┐
    │   Purge Valve   │ ◄── Vents N2 + trace Steam at > 150 kPa
    └─────────────────┘
             │ (Gas Output)
             ▼
═══[ N2 Overflow Gas Line ]═══ ◄── Optional: Add Radiator / Heat Exchanger to cool steam
        │          │
        │          └─► [ Condensation Valve ] ──► ═══[ Waste Water Liquid Line ]═══
        ▼
  [N2 Recovery / Overflow Tank]
Use code with caution.

Entities You Need

• Condensation Valve (Kit (Pipe Valve)): Place this with its gas input on your N2 overflow gas line and its liquid output connected to your waste water liquid pipe. It passively and continuously moves any liquid water that condenses in the gas pipe into the waste line using zero power.
• Pipe Radiator or Small Heat Exchanger (Conditional): Steam will not condense in the overflow gas pipe until the gas temperature drops below water's boiling point for that line's pressure.
	• If your overflow line sits inside a cool base (~20°C) or is pressurized: Standard uninsulated gas pipes will passively shed heat to the room and condense the steam on their own.
	• If your overflow line is in a vacuum or runs hot: Attach a Pipe Radiator (in an atmosphere) or a Small Heat Exchanger (tied to a cold line) before the Condensation Valve so the steam cools enough to turn back into liquid.
• Passive Liquid Drain (Kit (Liquid Drain)) (Alternative): Only use this if you don't care about saving the water—it mounts on the gas pipe and dumps condensed liquid straight onto the floor/atmosphere instead of into a pipe.

Important Caveats

• Prevent Gas Pipe Damage: Liquid accumulating inside a gas pipe causes pipe stress and will eventually burst the pipe. Having the Condensation Valve mounted directly on the overflow line prevents liquid buildup.
• Check Waste Line Pressure: Make sure your waste water line is pressurized above water's boiling point at its current temperature. If the waste line is near a vacuum, the condensed water entering from the Condensation Valve will immediately flash-boil back into steam and rapidly chill the waste pipe toward freezing.
• Steam Condenses Clean: Even though you are routing it to your waste water line, steam condenses into pure water (not polluted water), so it won't consume extra charcoal when processed by your Water Purifier.

```
  [N2 Supply Tank / Line] (High Pressure, e.g., > 500 kPa)
             │
             ▼
    ┌─────────────────┐
    │ Pressurant Valve│ ◄── Set to ~100 kPa (Injects N2 if line drops below 100 kPa)
    └─────────────────┘
             │ (Gas Output -> Liquid Line)
             ▼
═══[ Clean Water Liquid Pipe Network ]═══ (Maintained between 100 kPa – 150 kPa)
             │ (Liquid Input -> Gas Output)
             ▼
    ┌─────────────────┐
    │   Purge Valve   │ ◄── Set to ~150 kPa (Vents excess N2 if pressure rises above 150 kPa)
    └─────────────────┘
             │
             ▼
  [N2 Recovery / Overflow Tank] (Or Back-Pressure Regulator to Waste/Base)

```