
1. Bill of Materials (BOM)


Quantity	Item	Kit / Crafting Source	Required Name (Use Labeller)
1
	Autolathe	Kit (Autolathe)	(Any / Default)
1
	Stacker	Kit (Stacker)	(Any / Default)
1
	IC Housing	Kit (IC Housing)	(Any / Default)
1
	Integrated Circuit (IC10)	Electronics Printer	(Any / Default)
1
	Logic Dial (or Memory)	Kit (Logic I/O)	(Any / Default)
2
	Logic Buttons	Kit (Logic Switch)	(Any / Default)
5
	Console LED Display (Small)	Kit (Console)	DispTarget, DispCrafted, MissQty1, MissQty2, MissQty3
3
	Logic Memory	Kit (Logic Memory)	MemMiss1, MemMiss2, MemMiss3
3
	Hash Display (Optional)	Kit (Console)	(Set each to read MemMiss1, MemMiss2, MemMiss3)
1
	Area Power Control (APC) or Transformer	Kit (Transformer / APC)	(Isolates power & data network)
~15–20
	Cable Coils	Autolathe / Printer	(Heavy or Normal; use Heavy on power trunk)
2–3
	Chutes	Kit (Chutes)	(Connects Autolathe export to Stacker import)

Tip on Missing Reagent Icons: Because the script writes the missing ingot's prefab hash into MemMiss1–MemMiss3, place a Hash Display next to each MissQty LED display and use a screwdriver to link each Hash Display to its corresponding Logic Memory (MemMiss1, MemMiss2, MemMiss3) so you see the exact ingot icon next to the missing grams.

2. IC Housing Pin Assignments

Use a screwdriver on the IC Housing to assign the d0–d4 pins (all other displays and memories are controlled automatically by name via sbn):
• d0: Autolathe
• d1: Stacker
• d2: Logic Dial (Target Quantity)
• d3: Logic Button (Start Print)
• d4: Logic Button (Cancel / Reset)

3. Wiring & Chute Diagram

Keep all devices on the same data network (on the output side of your Transformer or APC) so the IC10 chip can see all pins and named sbn devices.
Show Code
Download diagram SVG

Quick Setup Checklist

1. Chute Direction: Connect a chute from the Autolathe's Export port into the Stacker's Import port.
2. Labeller Names: Verify exact spelling and capitalization on the 5 Small LEDs (DispTarget, DispCrafted, MissQty1, MissQty2, MissQty3) and 3 Logic Memories (MemMiss1, MemMiss2, MemMiss3).
3. Power Limit: The Autolathe peaks around 500W while printing—make sure your Transformer is set to at least 1,000W to cover the Autolathe, Stacker, and displays simultaneously.
Would you like the updated version of this script from that session that automatically ejects remaining ingots when a batch finishes or is cancelled, or do you have everything you need to wire it up?

``` Mermaid
flowchart TD
    %% Power & Data Backbone
    MAIN["Main Power Grid (Heavy Cable)"] --> TRANS["Transformer / APC<br/>(Isolates Logic Data Network)"]
    TRANS --> BUS(("Data & Power Bus"))

    %% Machines & Chutes
    BUS --- LATHE["Autolathe (d0)"]
    BUS --- STACK["Stacker (d1)"]
    LATHE ==>|"Chute (Export -> Import)"| STACK

    %% IC10 & Controls
    BUS --- IC["IC10 Housing"]
    BUS --- DIAL["Logic Dial (d2)<br/>Target Quantity"]
    BUS --- START["Logic Button (d3)<br/>Start Print"]
    BUS --- RESET["Logic Button (d4)<br/>Cancel / Reset"]

    %% Named Displays (sbn)
    BUS --- D_TARG["Small LED: 'DispTarget'"]
    BUS --- D_CRAFT["Small LED: 'DispCrafted'"]

    %% Missing Reagent Slot 1
    BUS --- M1["Logic Memory: 'MemMiss1'"]
    BUS --- Q1["Small LED: 'MissQty1'"]
    M1 -.->|"Screwdriver Link"| H1["Hash Display 1 (Icon)"]

    %% Missing Reagent Slot 2
    BUS --- M2["Logic Memory: 'MemMiss2'"]
    BUS --- Q2["Small LED: 'MissQty2'"]
    M2 -.->|"Screwdriver Link"| H2["Hash Display 2 (Icon)"]

    %% Missing Reagent Slot 3
    BUS --- M3["Logic Memory: 'MemMiss3'"]
    BUS --- Q3["Small LED: 'MissQty3'"]
    M3 -.->|"Screwdriver Link"| H3["Hash Display 3 (Icon)"]

```


Quick Setup Checklist

1. Chute Direction: Connect a chute from the Autolathe's Export port into the Stacker's Import port.
2. Labeller Names: Verify exact spelling and capitalization on the 5 Small LEDs (DispTarget, DispCrafted, MissQty1, MissQty2, MissQty3) and 3 Logic Memories (MemMiss1, MemMiss2, MemMiss3).
3. Power Limit: The Autolathe peaks around 500W while printing—make sure your Transformer is set to at least 1,000W to cover the Autolathe, Stacker, and displays simultaneously.
