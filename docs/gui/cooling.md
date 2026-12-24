# Cooling for hot parts

Some parts turn part of their power into heat: MOSFETs, diodes, voltage regulators such as the LM7812, gate drivers and resistors. If a part gets hotter than its datasheet allows, it fails. After each run, **Results > Design check > Temperatures** shows how hot every part gets. When a part runs too hot, the Studio helps you cool it.

## Open it
- In Results, press **Cooling…** in the yellow bar, or **Cool it…** next to a part.
- Or use **Tools > Cooling for hot parts…** (the selected part is shown first).

Run the circuit first: the heat of each part comes from the last run.

## Get an answer
A short window asks four things:
- **Part.** The hottest part is chosen for you.
- **Cooling.** *Choose for me*, a heat sink without a fan, a heat sink with a fan, or liquid.
- **Metal.** Aluminium or copper.
- **Air temperature.** Room air is about 25 °C. Inside a closed box it is often 40–50 °C.

Press **Show result**. The answer appears in the **Cooling** tab, next to Console:
- **On the left,** what the part needs, how hot it will be, and a ready-made choice with its part number. **Use this** saves it on the part. Then press **Run again** to check it with the whole circuit.
- **On the right,** the size needed for **still air**, a **fan** and **liquid**. **Best** is the simplest one that is practical. **Too large** means it would work, but is too big for one part. For still air and a fan, count both sides of every fin.

If nothing can work, it says so and what to do instead: share the load, or choose another part.

**More details** has the rest: the °C/W to look for, the heat path, the pad or paste, and the other ready-made choices. An *insulating pad* is safe when the part's metal tab carries a voltage (most MOSFETs). *Thermal paste* cools better, but then the tab touches the heat sink.

## Small parts soldered flat on the board
A regulator in SOT-223 or a MOSFET in TO-252 gives its heat to the board through its metal tab. Copper and vias (small holes with copper walls) under it do the cooling. In the PCB view, automatic routing adds them, or click the part and press **Add vias under this part**. The next run counts them. Example: a 3.3 V regulator that turns 1.5 W into heat was estimated at 167 °C on its own, and 103 °C with copper on both sides and six vias.

## Check your own heat sink
Press **Check my own heat sink**. It opens in a view of its own. Give one of these:
- **A 3D file (STL).** The Studio shows it in 3D and measures its surface and volume. The file is read on your computer and is not uploaded. For a STEP file, export an STL from your CAD program first.
- **Its sizes:** a flat plate or a finned one, with the number and size of the fins.
- **Its °C/W figure** from the maker. This is the most accurate.

The answer is **Yes, it is enough**, **Too close to be sure** or **No, it is not enough**. Below it you see the temperatures from the air to the chip, your heat sink next to what is needed, and an analysis: where the heat is held back and what would help. The Studio tests heat sinks; it does not design them.

**Back to the circuit** (or Esc) closes the view.

## In the parts list
A catalogue heat sink, the fan and the pad or paste appear in **Parts list**. A heat sink of your own appears as "Heat sink (your own)", or "Heat sink (custom, to be made)" with its sizes.

## Good to know
- Hotter parts lose heat through a chain: chip to case (datasheet), case to heat sink (pad or paste), heat sink to air. **More details** shows each step in °C per watt.
- Catalogue values are the makers' figures in still air. With a fan they are scaled by standard formulas.
- Your own heat sink is worked out from its surface, the gaps between its fins and its metal, with standard formulas. The true value can be about 30 % higher or lower (35 % for a 3D file), so the answer uses the whole range. Small heat sinks usually do better than the estimate.
- These are estimates for steady running, with no airflow simulation. Check the real board with a thermometer or thermal camera.

## For AI assistants
With MCP switched on by the user, the tool `cooling_design` gives the same choices for a part from the last run (or tests the user's own heat sink), and `set_cooling` saves the one the user approves.
