# PLC / SCADA projects

Build a control panel with real parts, wire it, write the PLC program, make the operator screen, and run it all together with the plant. Open it with **File > New PLC / SCADA Project**. Electronics projects stay as they are.

## First steps

1. Choose **File > Examples > Water tank**.
2. Press **Run**. Loading the program takes a few seconds.
3. Click the green button **S3** to reset the safety relay, then **S2** to start. The pump runs until the tank is 80 % full.
4. Open **Wiring** and switch to **Ladder** at the top right. Green lines carry power.
5. Press **Operator View** to see what the person at the machine sees. The Esc key closes it.

## The three views

- **Plant:** the devices as they look in a real panel, with their wires, pipes and shafts. Here you build the plant and operate it.
- **Wiring:** the drawing for the electrician, power and control on one sheet. The switch at the top right shows the **Ladder** instead.
- **SCADA:** the operator screen. You arrange it here, and **Operator View** shows it on the whole screen.

All three show the same project. A change in one is in the others at once.

## Build a panel

1. Pick a part in the **Component Library** and click in the plant to place it.
2. Drag from one terminal to another to connect them. The wires arrange themselves in straight lines around the devices. Point at a terminal to see its name, its purpose and its rating.
3. Click a device to give it a name and set its values. Each value shows where it comes from: a datasheet, or "assumed".
4. Connect a pump to its tank, a motor to its load and a sensor to its place in the same way.
5. Press **Check**. It finds open terminals, short circuits, missing earth wires, loads without a breaker, a wrong breaker setting, an overloaded 24 V supply, a sensor on the wrong kind of input, and more.

A click on a wire shows its number, its cross-section and both ends.

## Write the program

1. In **Ladder**, add a tag for each input and output. The list shows what is wired to each address.
2. Click an element from the **Ladder Library** to add it: contacts, comparing, timers, counters, outputs, copying and scaling a value.
3. Click an element in the ladder to change its tag or its time.
4. Tick **kept without power** for a value that must survive a power cut, such as a counter.

Choose **as text** to write Structured Text (IEC 61131-3) instead. The addresses are the same as in [PLC and machines](plc.md).

## Run and look for faults

- **Pause** and **One scan** show the program step by step. The speed can be 1, 5 or 20 times real time.
- **Force an input** holds an input on or off, whatever is wired to it. A forced input is clearly marked.
- Every device has faults to try: a contactor that does not close, welded contacts, a blocked motor, a broken sensor. **Cut this wire** breaks one wire.
- **What happened** lists tripped breakers, blown fuses and drive faults with their time.

## The operator screen

Add lamps, buttons, switches, values, gauges, tanks, trends and alarms in **SCADA**, and give each a tag. An alarm stays in the list until its cause is gone and somebody has acknowledged it.

A stop button on a screen is not a safety stop. The emergency stop needs its own wires and a safety relay, as in the water tank example. There the drive stops even when the PLC program does not.

## Print and export

- **Wiring and lists as PDF:** the sheets, wire list, terminal list and parts list. If a drawing takes more pages, each page names the wires that go on.
- **Ladder as PDF:** the tags and the program.
- **Lists as CSV:** wires, terminals, parts, tags, the history of a run and its alarms.
- **Save as a file** or **Save to my account.** An account keeps 50 PLC projects.

## Connect other programs

Everything here is off until you switch it on in the tab **Connections**, and it works only while the project runs and its page is open.

- **Phone:** a link to a view-only page with the operator screen. Anyone with the link can look, nobody can switch anything. The link ends when you switch it off or sign out.
- **Modbus TCP:** another program on your computer reads and writes the tags. Download the small bridge program, start it with Python, and connect to `127.0.0.1`, port 5020. **Register list** shows the number of each tag. The bridge contains the key to your running project, so do not pass it on.
- **MQTT:** your browser sends each tag to your own broker when it changes, at most once a second. The address starts with `wss://`, or with `ws://localhost` for a broker on this computer. The password is never stored.

These connections are for learning and testing. Do not control a real plant with them.

## Your own PLC

You can design the electronics of a PLC as an electronics project, with its circuit and board. The library has one made this way: **Compact PLC, designed in the Studio**, with 8 inputs, 4 relay outputs and RS485. Its input limits, relay times and own consumption come from the simulation of that board. The board has not been built and measured yet.

## Let an AI assistant do it

An assistant connected with your AI link uses the tool `plc_project`. It can read a project, make one, change the wiring and the program, check it, and test it step by step, also with faults. You see each step on this page while it works. **Undo** takes its change back.

## How exactly it calculates

This is about the calculation, not about how good a panel is.

| Checked against | Result |
|---|---|
| Timers TON, TOF and TP | right to the scan |
| Counters up, down and both | exact |
| Order of the rungs within a scan | exact |
| Level of a tank after 60 s of flow | within 1 % |
| Heating of water, 20 s and 420 s | within 3 % |

The plant is calculated every millisecond. An input must be steady for 3 ms before the PLC sees it.

## What it is not

- Motors, pumps, tanks and belts are simple models for testing a control. They do not size a motor, a cable or a fuse.
- Programs are not loaded into a real PLC, and project files of other makers are not opened.
- **It does not prove that a machine is safe.** A qualified person must check the wiring before anything is built.
