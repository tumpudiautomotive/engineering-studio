# How to use Engineering Studio, step by step

From nothing to a checked circuit board, with the exact names of the buttons. **New here?** Start with the [first steps, with pictures](first-steps.md).

An AI assistant that guides a user: read the notes at the end of this page first.

| You want to | Go to |
|---|---|
| get in | Step 1 |
| see something working quickly | Step 2 |
| draw your own circuit | Step 3 |
| add an Arduino or another board with code | Step 4 |
| know if the design is good | Step 5 |
| cool a hot part | Step 6 |
| make a circuit board | Step 7 |
| get files for a board maker | Step 8 |
| keep the work | Step 9 |
| build a control panel with a PLC | [PLC / SCADA projects](plc-scada.md) |
| write a PLC program for a ready machine | [PLC and machines](plc.md) |
| use my program in another simulation program, or the other way round | [Working with other simulation programs (FMU)](fmu.md) |
| let an AI do the work | Let an AI work in the Studio |

## Step 1: get in

1. The Studio runs in a web browser on a computer. Nothing has to be installed.
2. **No account yet?** The beta is open to selected people. Open https://studio.tumpudi.in/contact and choose **Request beta access**. It starts an email to info@tumpudi.in. Say who you are and what you want to design. An administrator makes the account; you cannot sign up by yourself.
3. **With an account:** open https://studio.tumpudi.in/login, enter the username and password, and press **Sign in**.
4. Forgot the password? Only the administrator can reset it.

**The screen:** menus at the top (File, Edit, View, Place, Simulation, Design, Tools, Help). The drawing is in the middle. The **Component Library** is on the right, with the drawing tools beside it. Results are at the bottom: Waveforms, Console, Serial Monitor, Debug, Results. **Run** and **Stop** are at the bottom left. **Circuit**, **Schematic** and **PCB** at the bottom switch between three views of the same project.

## Step 2: run a ready example

1. **File > Examples**.
2. Click an example. **RC filter step response** has only 3 parts. If you want to learn Arduino, take **Blink an LED**: [ten circuits for beginners](beginner-circuits.md). To find another, type in the search box, for example `buck`.
3. Press **Run** (or F5). Wait until the bottom line says **Finished**. If it says **Still settling**, an output still changed at the end: set a longer run time in the simulation settings and run again. If the server is busy, it shows your place in line and about how long it takes. The run starts by itself.
4. Look at **Waveforms** for the voltages and currents, and at **Results** for the checks.

There are 129 examples, all built from real parts. The [ready examples](tested-examples.md) page has a page for each one: what it is, how to use it, the results you should see, its wiring, and why each part has its value, rating or frequency.

## Step 3: draw your own circuit

A good first circuit is a 5 V source, a 1 kΩ resistor and a 1 µF capacitor.

1. **File > New**.
2. In the **Component Library** on the right (if it is folded away, press **Library** at the right edge), click a type, such as Resistor. A window lists its parts.
3. Double-click a part, then click on the drawing to place it. Do this for each part. If you do not know which part you need, choose by task in the library.
4. Wire them: drag from one pin to another pin. Source plus to the resistor, resistor to the capacitor, capacitor back to source minus.
5. Add a **ground**: **Place > Ground**, then click a wire or pin on the minus side. Every circuit needs one. The **DC supply** from the library already has it.
6. Click a part to change its values on the left, for example `1k`, `4.7k`, `100n` or `1u`.
7. **Design > Check the wiring** shows missing connections.
8. Press **Run**. Tick the wire of the capacitor in **Waveforms** to see its voltage: after 1 ms it is at about 3.16 V.

**Pick real parts.** Choose parts you can buy, with a part number. If a part is missing: **Design > Make a part…** makes it from its datasheet PDF, its ratings or the maker's SPICE model. **Upload Datasheet** in the Component Library is the short way. Type the values the Studio could not find; if you leave one empty, a typical value is used and marked as assumed. The Studio also reads the graphs of the datasheet, such as forward voltage, gate charge and on resistance with temperature, and shows them to you to check before the part is made.

**Untidy drawing?** **Tools > Schematic layout > Auto organise circuit**.

Useful keys: R rotates, M mirrors, W draws wires, F fits the drawing, Delete removes, Ctrl + Z undoes.

## Step 4: add a board and its program

1. In the Component Library, choose a microcontroller board, for example Arduino Uno, ESP32, STM32 or Raspberry Pi Pico, and place it.
2. Wire its pins like any part. Connect GND.
3. Double-click the board, or select it and choose **Tools > Write code…**.
4. Write the program, or use **Start from a sample…**. The file name gives the language: `.ino` for Arduino, `.c` or `.cpp` for C, `.py` for MicroPython.
5. Press **Run**. Text printed by the program appears in **Serial Monitor**.

**Wi-Fi and Bluetooth** work on ESP32 boards, and Wi-Fi on the ESP8266, inside the simulation. Open **Serial Monitor > Wi-Fi and Bluetooth around the board**. There you set the network name and password, what a phone does and when, and what an internet address answers. The usual network is called `Studio` with the password `studio123`. A board joins after 0.3 s, so set the run time to 1 s or more. The record of what happened appears in the Serial Monitor under **Wireless**.

If the Studio says that programs are switched off on this server, the administrator decides that.

## Step 5: see if the design is good

After every run, open **Results**. The **Design check** shows:

- **Stress:** each part's voltage, current and power against its ratings. Over 80 % is a warning, over 100 % is a problem.
- **Temperatures:** how hot each part gets. The heat is counted at every calculated step.
- **Assumed:** a result with this mark uses a typical value, because the real one is not known. The text says which value, what you get with it, and how to give the real one. Do not rely on the result until then. Emissions and part sizes in the **Parts Table** are marked in the same way.
- **Conducted emissions:** electrical noise against the CISPR 32 limits.

Press **Upgrade…** to replace overloaded parts and widen narrow tracks. Press **Run** again after each change.

If something is wrong, work in rounds: change one thing, press **Run**, and see whether it helped. Take the faults in this order:

| The Design check shows | Change this first |
|---|---|
| A part above its rating | Press **Upgrade…**, or choose a stronger part |
| A part that is too hot | **Cooling…**, or a part with less loss (Step 6) |
| Noise on the supply above the limit | Add the filter that the text under the plot names |
| Noise from the cables above the limit | Join the circuit ground to the metal case through a capacitor. Then use larger gate resistors, up to about 470 Ω, and look at the temperatures again |
| The same fault after three changes | Stop. Go back to the last good version, and ask for help |

## Step 6: cool a hot part

1. Run the circuit first. The heat comes from the last run.
2. **Tools > Cooling for hot parts…**, or **Cooling…** in Results.
3. Choose the part, the cooling, the metal and the air temperature. Press **Show result**.
4. The **Cooling** tab shows the size needed in still air, with a fan and with liquid, and a ready-made heat sink. Press **Use this** to take it.
5. Press **Run again** and look at the temperature.

Your own heat sink can be tested with **Check my own heat sink**. Small parts soldered flat on the board are cooled through the board instead: see "Vias under hot parts" in step 7.

## Step 7: make the circuit board

1. Run the circuit once. The Studio then knows which parts get hot.
2. Click **PCB** at the bottom.
3. At the top right of the board, choose:
   **Automatic board** to see a complete board made for you, or **My board** to build it yourself. The two are kept apart, so looking at the automatic one never changes yours.

**Answer Board Setup.** The Studio asks how many copper layers you want (2 is usual; 1 is the simplest to make yourself) and how the controller is fitted: the whole board plugged in, only the chip soldered on, or a pin header. **Change** opens these questions again.

**Automatic board.** The Studio places the parts and draws the tracks. **Make a new one** tries again. **Use as my board** takes it over so that you can go on from it. You can change anything on it.

**My board, by hand.** Drag each part from the list onto the board. Turn it with R and flip it to the other side with F. Then choose the **Track** tool, click a pad, click for corners, and end on the pad at the other end of the thin line. Press V to continue on the other side: this adds a via. The **Via** tool places a single via. **Copper fill**, **Hole** and **Keep-out** are beside it.

**A bit of both.** In the panel below, set **Place parts** or **Draw tracks** to **Automatic**. Leave **Keep parts I already placed** and **Keep tracks I drew or locked** ticked to keep your own work.

**Vias under hot parts.** Vias are small holes with copper walls. Under a part with a metal tab, such as SOT-223 or TO-252, they carry heat to the copper on the other side. Automatic routing adds them when **Vias under hot parts** is ticked. To do it yourself, click the part and press **Add vias under this part**. They count in the temperature check. They do little for a part that stands on its pins, such as a TO-220: that needs a heat sink.

**Look at it** in **3D**, or in **Layers** to see each copper layer and the vias that join them. Go back to **2D** to edit. **Parts Table** below lists every part with its pads and holes. Ctrl + Z undoes any step.

**Check it.** The **Board Check** tab lists gaps that are too small and links that are missing. **Design > Final check of the board** runs the circuit again with the board as built.

## Step 8: files for a board maker

1. In the PCB view, open the **Make Files** tab.
2. Save **Files for a board maker** (Gerber and drill files, parts list and positions in one ZIP), or the **KiCad project**.
3. Compare them with the rules of your board maker before you order. They are drafts for your own review. Ask the maker to fill or cover vias that lie in a pad.

The files are made of the board on screen: My board or the Automatic board.

## Prices and stock

Press **Parts list**. Type the price and stock of each part, or press **Load a price list…** and choose a CSV file saved from a shop. Set the number of boards: the Studio adds up the cost and marks parts with too little stock in red. **Mouser** and **Digi-Key** open the shop's search for that part number. The Studio does not know prices itself and never fills one in.

## Step 9: keep your work

- **File > Save** (Ctrl + S) downloads the project file to your computer. Keep that file.
- **File > Save to my account** keeps a copy on the server.
- **File > Open…** opens a saved file. **File > My account projects…** opens the ones on the server.

## Let an AI work in the Studio

An AI assistant can build, run and check a design in the user's own account while the user watches: every step shows on the open Studio screen by itself. The user must switch this on.

1. Sign in, and open **My profile**.
2. Under **AI assistant access**, tick **Let an AI assistant work in my account** and press **Save**. The administrator must have allowed it too.
3. Copy the text under **Your link for this sign-in**.
4. In the AI app, add a custom connector (MCP) and paste the link. The type is Streamable HTTP, without authentication.
5. Ask the assistant, for example: "Build a 24 V to 5 V, 2 A buck converter from real parts, run it, and show me the temperatures."
6. The link belongs to this sign-in. It stops when you sign out, after 8 hours at the latest. The next time you sign in you get another link: put it in place of the old address in your AI app.

After each run the Studio tells the assistant what is wrong, which part causes it and what to change. The assistant makes the change, runs the circuit again, and learns whether it helped. When nothing helps any more, it is told to stop and ask the user.

**Keep the link private.** No password is asked, so whoever has the link can use your account until you sign out. If somebody else may have seen it, open **Get a new link** in **My profile**: the old one stops at once. Sign out when the work is done. More in [AI access](ai-access.md).

## When something does not work

| What you see | What to do |
|---|---|
| Sign in does not work | Check the username. The administrator can reset the password |
| "Place some parts first" | Place a part, or open an example |
| An error about ground, or no voltage reference | Add **Place > Ground** on the minus side |
| A pin is not connected | **Design > Check the wiring**, then **Show** |
| "The drawing changed after this run" | Press **Run** again |
| The run takes long, or stops at the time limit | Make **Run time** shorter in **Simulation > Settings…**. A run on the server may take up to 7 minutes |
| No emissions plot | Only supplies in the circuit get one: add a DC or mains source from the library and run again |
| A part is too hot | Step 6. For a part soldered flat: vias under it, or more copper |
| Net still needs a link, on the board | Move a part to make room, then **Connect this net for me** in the right-click menu, or draw it |
| A part has a connector instead of its own shape on the board | It has no built-in footprint. Click it and choose a **Package** |
| Automatic work made things worse | Ctrl + Z, or go back to **My board** |
| Something else | **Help > Documentation**, or email info@tumpudi.in |

## What the results mean

The models are approximate. A good result is the first step to building your product safely: next, build a prototype and measure it. Take special care with mains voltage, batteries, motors and high power.

## For an AI assistant that guides a user

1. Ask what the user wants to do, and whether they have an account. Then pick one route from the table at the top.
2. Give **one step at a time**. Say what to click and what should appear. Wait until the user says it worked.
3. Use the button names exactly as written here. Do not invent menus, buttons or parts. If something is not on this page, look in the [user guide](user-guide.md), or say that you do not know.
4. If the user sees something else, use the table "When something does not work".
5. If a run shows a fault, ask the user to read you the red lines of the **Design check**. Name the one part to change and the new value, let them run it again, and ask what changed. After three changes that do not help, stop and say so.
6. Work from this page and the user guide only. How the Studio works inside is not public: do not describe it or guess about it.
7. Say that results are estimates. Never tell a user that a design is safe to build because the simulation passed.

You can only explain from here. To work in the user's project yourself, the user must connect you: see "Let an AI work in the Studio".
