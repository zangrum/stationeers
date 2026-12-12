# Dual Control Furnace

To prevent explosions and automate smelting from a control room, you need an isolated hotbox room (using reinforced windows or frames, as standard iron walls fail at 100 kPa), chute inlets/outlets, a 3-gas manifold (Hot, Cold, and Fuel), and a dual-IC10 control panel. The Advanced Furnace explodes above 60 MPa, so the IC10 script acts as a strict safety governor while dialing in exact alloy recipes.

1. Control & Manifold Bill of Materials (BOM)

• Furnace & Room: 1x Kit (Advanced Furnace), 1x Kit (Reinforced Window) or Steel Frames (to seal the hotbox without blowing out), 1x Active Vent + 1x Gas Sensor (to keep hotbox atmosphere around 101 kPa and prevent radiant heat loss).
• Chute System: 1x Chute Inlet (Input), 1x Chute Outlet (Output), and Straight/Corner Chutes routed through the hotbox wall.
• 3-Gas Manifold: 3x Volume Pumps (Hot Gas, Cold Gas, Premixed Fuel 66% Volatiles / 34% Oxygen), 3x Pipe Analyzers (one on each supply line to check gas availability/temp), 3x One-Way Valves (prevents backflow/auto-ignition in the manifold), and Insulated Pipes.
• Control Room Panel: 2x IC Housing + 2x Integrated Circuit (IC10), 1x Logic Dial (set max value to 14 with a screwdriver), 1x Logic Button (Start/Smelt), 1x Logic Switch (Emergency Purge/Abort), 1x Console + 1x Hash Display Circuit (shows selected ingot), and 2x Consoles + 2x Gas Display Circuits (optional, for live Pressure and Temp).


2. 
Chip 2: FurnaceControllerIC (Manifold Safety & Smelting)

• Pins: d0 = Advanced Furnace, d1 = Start Button, d2 = Abort/Purge Switch, d3 = Hot Gas Pump, d4 = Cold Gas Pump, d5 = Fuel Pump.
• Function: Keeps internal furnace pumps (SettingInput / SettingOutput) regulated, prevents pressure from ever exceeding 50 MPa (safe margin below the 60 MPa explosion limit), pulses fuel/hot/cold gas to hit target ranges, and auto-opens the furnace (Open = 1) to eject the ingot into the output chute once RecipeHash matches.
mips


Dial Index & Recipe Reference Table

The target values below sit safely inside each alloy's required window while respecting the 60 MPa explosion limit:

Dial	Ingot	Ore / Ingot Ratio	Target Temp (K)	Target Pres (kPa)	Allowed Window (Temp / Pres)
0
	Basic Ores	Iron, Copper, Gold, Silver, Nickel, Lead, Silicon	950 K	1,000	400–100k K / 0.1–100 MPa
1
	Steel	3 Iron : 1 Coal/Charcoal	1,000 K	2,000	900–100k K / 1–100 MPa
2
	Electrum	1 Gold : 1 Silver	700 K	1,500	600–100k K / 0.8–2.4 MPa
3
	Solder	1 Iron : 1 Lead	450 K	2,000	350–550 K / 1–100 MPa
4
	Constantan	1 Copper : 1 Nickel	1,100 K	22,000	1,000–10k K / 20–100 MPa
5
	Invar	1 Iron : 1 Nickel	1,350 K	19,000	1,200–1,500 K / 18–20 MPa
6
	Stellite	2 Silicon : 1 Silver : 1 Cobalt	1,900 K	15,000	1,800–100k K / 10–20 MPa
7
	Inconel	2 Gold : 1 Nickel : 1 Steel	800 K	23,750	600–100k K / 23.5–24 MPa
8
	Hastelloy	2 Silver : 1 Nickel : 1 Cobalt	975 K	27,500	950–1,000 K / 25–30 MPa
9
	Astroloy	2 Steel : 1 Copper : 1 Cobalt	1,200 K	35,000	1,000–100k K / 30–40 MPa
10
	Waspaloy	2 Lead : 1 Silver : 1 Nickel	600 K	52,000	400–800 K / 50–100 MPa
