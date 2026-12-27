# Release notes

## Working with other simulation programs (FMU)

- **Export.** The program of a board, a PLC or your own C or C++ code becomes an FMU, a file that other simulation programs can run on Windows and Linux. Select the part and press **Export as FMU…**.
- **Made for control programs.** Sensors get their own unit and scale, and each output gives the exact time it switched on and off, also inside a step.
- **Import.** **Design > Make a part… > From an FMU** puts a module from another program into your circuit.
- **For AI assistants.** The tool `fmu` does both, and you see each step on your screen.
- **Limits.** An exported module holds the program, not the circuit around it. Python programs and wireless programs cannot be exported yet.

The guide: [Working with other simulation programs](fmu.html).

## Sketches on one line

A sketch was refused when a variable and `void setup()` stood on the same line. It now runs.

## PLC / SCADA projects

- **A new kind of project.** **File > New PLC / SCADA Project** is for control panels. You place real panel parts, wire them, write the program and make the operator screen. Electronics projects work as before.
- **One project, three views.** **Plant** looks like the real panel, **Wiring** is the drawing for the electrician with the ladder beside it, and **SCADA** is the operator screen, also on the whole screen.
- **Tidy wires.** The wires in the plant run in straight lines, side by side around the devices, and follow when you move one.
- **Checks for the wiring.** Missing earth wires, loads without a breaker, short circuits, an overloaded supply and many more.
- **Faults to try.** Cut a wire, weld a contact or block a motor while it runs.
- **Connections.** A view-only page for your phone, Modbus TCP and MQTT. All are off until you switch them on.
- **Lists and prints.** Wiring sheets, wire, terminal and parts lists as PDF or CSV.
- **For AI assistants.** An assistant can build, check and test a whole panel while you watch.

The guide: [PLC / SCADA projects](plc-scada.html).

## PLC and machines

- **PLC programs.** **Tools > PLC and machines** opens a page where you write a PLC program as a ladder or as Structured Text, and operate a simulated machine with it. There are eight machines, from a motor starter to a pump with a drive over Modbus. Their contactors, breakers and relays behave like real parts from their datasheets.
- **Operator screen.** Every machine has a screen with lamps, buttons, values, a trend and alarms. You can change it or make your own.
- **A PLC in your circuit.** The library has the **Arduino Opta PLC**, built from its datasheet. Its program runs together with your circuit.
- **For AI assistants.** An assistant can read a machine, write a program, test it step by step and correct it. You see every test on your screen.
- **Limits.** Programs are not loaded into real PLCs, and project files of other makers are not opened. A simulation does not prove that a machine is safe.

## 27 December 2026

These changes follow an outside test of the Studio by an AI assistant.

### After a second outside test

- **Still settling.** If an output still changes when the run ends, the Studio no longer says **Finished**. It says **Still settling** and names the signals, because averages, temperatures and noise are not final yet. Set a longer run time. An AI assistant gets the same answer and is told not to report the run as complete.
- **The package you give is the package on the board.** A diode imported as SOD-123 got a larger DO-41 footprint. The board now uses exactly the package that came with the part. If the Studio has no footprint for it, it says so and puts a connector there, never another size.
- **New footprints.** SOD-123, SOD-323 and SMC, from the pad drawings of the maker.
- **Route right after place.** An AI assistant that asked for routing before it had collected the placement was refused. The placement is now saved first, then the routing starts.
- **The screen keeps up with a fast assistant.** The blue bar could go on although the assistant had finished. An assistant often does several things at once, and the screen played them one after another. Now the bar follows each action by itself, older work is shown at once without playing it, and a long calculation ends on the screen by itself. A lost connection no longer stops the screen, and the Studio no longer asks its **Board Setup** question while it shows the assistant's work.
- **Field of a track on several layers.** The board field calculation follows a track through vias and plated holes. The return current changes layers at the nearest ground via. Tracks with branches are still refused.
- **Corrected explanation.** Thirteen converter examples said that the resistor Rbot belongs to a circuit with a negative output. That was wrong. The circuits themselves did not change.

### How the Studio calculates and reports

- **False overload errors are gone.** One of the checks after a run averaged the power of a resistor over the calculated points, not over time. A circuit that switches has many points at each edge, so small gate resistors were reported as overloaded when they were not. In the Vienna rectifier the message said 1.88 W; the real figure is 0.009 W for a 0.25 W resistor. The waveforms and the **Design check** were right before and have not changed.
- **One verdict.** If a run reports an error, the Design check now shows it as a problem too. An AI assistant is never told that a circuit is finished while an error is open.

### Watching an AI assistant

- **Every step shows on your screen.** Keep the Studio open while your assistant works. A blue bar says what it is doing now, and circuits, runs, boards, cooling, calculations and program files appear by themselves. Before, only some of the steps were shown.
- **You see the assistant's own board.** The parts and tracks on the screen are the ones the assistant made. Before, the Studio drew a board of its own at that point.
- **The screen keeps up.** Large circuits are drawn faster, and a Studio tab in the background is up to date when you come back.
- **What fails is shown too.** The Console keeps the list of all steps.

### Wi-Fi and Bluetooth for the ESP32

- **Programs can go online inside the simulation.** Wi-Fi, web servers, web requests, MQTT, ESP-NOW and Bluetooth work in Arduino sketches. ESP-IDF and MicroPython programs have the most used parts of it. The ESP8266 has Wi-Fi.
- **A phone and the internet, as you set them.** In **Serial Monitor** you choose the network, what a phone does and when, and what an internet address answers. Nothing reaches your real network. The [User guide](user-guide.html) lists what is simplified.
- **Boards talk to each other.** Two ESP boards in one circuit also no longer share variables. Before, that could happen with some libraries.

### Programs on boards

- **Variable names.** A sketch with a variable called `link` could stop the simulation, because the server has a system function with that name. Our own test with SoftwareSerial between two boards showed it. A sketch now always uses its own names.

### Parts list with prices and stock

- **Your prices.** Type the price and stock of each part or load a price list from a shop. The Studio adds up the cost for the number of boards you want and marks parts with too little stock. It never fills in a price itself.

### Boards

- **Crowded boards.** If a connection is still open after routing, the Studio now repairs the best try: it moves the tracks that are in the way. On our hardest two-layer test board the open nets went from 14 to 2. A one-layer board with a fixed, small size can still stay incomplete; the Studio then says what to do.
- **The best layout decides the board size.** Automatic no longer starts from a size. It draws several complete layouts, measures each one and keeps the best. It compares switching loops, gate paths, loops to ground, the heat path of hot parts, the resistance of power tracks, track length, vias and area. The board is then as large as that layout needs.
- **You see the comparison.** After Auto, open **Layouts compared** in the Routing tab. It lists every layout with its numbers.
- **Smallest board.** If only the size matters, choose **The smallest board**. The parts are pushed together as long as every net still connects. The Studio also says what that costs, for example longer switching loops.
- **No fixed sizes.** A new board opens with a size calculated from its parts, and the size is no longer rounded to steps of 5 mm.

### Programs for real boards

- **STM32 and ESP32 files.** The Studio now builds the program file for a real STM32 or ESP32 board, as it did for the Arduino Uno. Open **Tools > MCU / firmware / HIL workbench**, choose the board, press **Build file**, then **Download file**. It takes about a minute. The simulation runs the program as before and does not need the file.
- **Ready for ST's HAL.** Programs with `main()` and HAL functions, as in the STM32 examples, get the clocks, pins and interrupts they need. The files are not tested on hardware: try yours first with the power stage off.

### For AI assistants

- **One step to a finished board.** The new `best` operation of `pcb_project` places, routes and compares.
- **Your cooling target counts.** Ask for 80 °C, and the cooling is chosen for 80 °C. Each choice says whether it meets the target.
- **Noise from a run.** The test receiver now takes the uneven time steps of a run, estimates its own error, and says which step to use when there are too few points.
- **Parts from datasheets go straight into the circuit,** with their name, pins and package.
- **Pins left open on purpose.** Give a pin the net "NC" and it is no longer reported.
- **Clearer answers.** The board noise study lists what it needs. Names of subsystems may hold spaces.

## 26 December 2026

### For beginners

- **Ten small Arduino circuits.** Blink an LED, say Hi, traffic light, button, thermometer, night light, seven-segment counter, keypad with display, doorbell, and an LED switched by text commands. Each has a short program with comments and one thing to try. They are at the top of **File > Examples**, and in [ten circuits for beginners](beginner-circuits.md).
- **Lights on the drawing.** LEDs, the LED on a board and the segments of a display now light up after a run on the server too. A finished run of up to 15 seconds plays once at its real speed.
- **Eight new parts from datasheets:** red, yellow and green LED (Vishay TLHR5400, TLHY5400, TLHG5400), seven-segment display (Kingbright SC56-11EWA), push button (Omron B3F-1000), 4 x 4 keypad (Parallax 27899), light sensor (NSL-19M51) and buzzer (Murata PKM22EPPH4001-B0). The button and the keypad have settings for when a finger presses them.

### The software

- **A link for every sign-in.** The link for your AI assistant now belongs to your sign-in. No password is asked any more. The link stops when you sign out, after 8 hours at the latest, and the next sign-in gives another one. Links from before no longer work: copy the new one from **My profile** and put it in your AI app.
- **Examples explain themselves.** The [page of every ready example](tested-examples.md) now gives the reason for each part, its value and its rating, for the switching frequency and for the noise filter, and shows how hard each part worked in our tested run. AI assistants have the same reasons.
- **More room for the drawing.** The Component Library folds away when you finish placing parts, open a circuit or press Run. **Library** at the right edge, or Ctrl+K, opens it again.
- **The Studio shares out its own work.** Runs start side by side only while the computer has room for them, otherwise one after the other. Short runs do not wait behind long ones, and a calculation that hangs is ended and never blocks the others. A waiting run shows about how long it will take.
- **AI assistants get the next step.** After each test an assistant hears which part is wrong, what to change and by how much, and can apply the change, until the goals are met or it is clear that they cannot be.
- **Noise from the cables.** The EMI/EMC check now also calculates the noise that fast wires push over to earth (common mode): in the supply wires, and as the field of the longest cable. It names the strongest way to earth and the filter that helps. The capacitances behind it are often assumed, and the check says so.
- **Better gate charge.** MOSFETs that come with their main ratings only now need the gate charge of their datasheet, within about 7 % (before, most needed about 35 % too much or more). Their switching times and losses change with it.
- **More real values to type:** the thickness of the board, the lead inductance of a capacitor, the cable length and the capacitance of a motor winding to its frame.
- **A page for every library part.** 273 more parts have a page of their own in the documentation.
- **Results repeated on the current engine.** All 119 ready examples were run again: every one finished, and before the input filters were added no measured value moved by more than 0.1 %. See [ready examples](tested-examples.md) and the [accuracy benchmark](benchmark.md).
- **Guides checked against the screens.** Menu names, part counts and the steps for AI access are corrected.
- **Benchmark repeated.** The [accuracy benchmark](benchmark.html) was run again on the current version, with the same results.
- **Better parts pages.** Each part now has a plain explanation, the job of every pin, and the tested examples that use it. Parts built from datasheets have a page of their own, with the values they are built from.
- **Curves from datasheets.** Upload Datasheet now also reads the graphs: forward voltage and capacitance of diodes, current gain of transistors, and on resistance with temperature, gate charge, capacitance and body diode of MOSFETs. It shows each curve beside what the simulation will do, so you can check it and leave it out. See the [user guide](user-guide.html).
- **Temperatures of more parts.** Diodes, and MOSFETs and transistors that come with a model of their own, now appear in the temperature check. Before, they were missing there. Their heat is voltage times current, added up at every calculated step. A design that showed no heat problem may now show one.
- **Hot MOSFETs lose more.** When the datasheet has the on resistance curve, the temperature check uses it. The thermal values read from the datasheet are used too.
- **Cooler examples.** In the zeta and the inverting buck-boost converter, two small transistors now push the gate of the MOSFET harder. It switches faster and loses about 0.2 W instead of more than 1 W. Parts that need a heat sink in an example now have one.
- **Real or assumed.** Temperatures, emissions and part sizes on the board now say which values they depend on. A result that uses a typical value is marked **Assumed**, with the value, what you get with it, and how to give the real one. You can type a part's thermal values in **Properties**.
- **Real diode sizes.** Known diodes now get the package of their datasheet on the board: SMA, SMB and DO-35 are new, and the 1N5408 has its larger DO-201AD. Where a part is sold in several packages, the Studio asks you to confirm the one you buy.
- **Longer calculations are allowed.** Large control and converter circuits have more calculation time before they are stopped.

### The design of the ready examples

These points are about parts and values in our example circuits. They do not change how the Studio calculates.

- **Input filters in the converter examples.** All 24 converter examples now have a small filter at the input. The isolated ones also have a capacitor from the circuit ground to the earthed case, which gives the noise over earth a short way back. All 24 now stay inside the conducted limits (CISPR 32) in our own check. The filters moved some measured voltages by up to 3 %.
- **Input filters in the drives and power factor circuits.** Almost all motor drives, mains inverters and power factor examples now have an input filter too, those on the mains also a choke against noise over earth. In our own check 113 of the 119 examples stay inside the conducted limits. Six still need tuning: the interleaved power factor circuit, both field weakening drives, the synchronous reluctance drive, the DC motor speed control and the DC motor on an H-bridge.
- **Motor cables.** In 36 drives and motor test circuits the calculated field of the unshielded motor cable above 30 MHz is over the limit, by up to 6 dB at 24 V and by 25 dB or more at high voltage. Real drives use a shielded motor cable for this. The Studio cannot calculate a shield yet, so this step cannot be tried in it.

## 25 December 2026

- **Drawings like in a textbook.** Organise has three ways: Traditional Wiring, Control Signals as Labels, and By Block (for PCB). Drivers stand in the power stage, parts stand in the middle, and Circuit and Schematic show each part in the same place.
- **Better automatic boards.** The Studio asks how many copper layers you want (1, 2, 4 or 6) and whether the controller is a plug-in board or only the chip. Parts stand in rows, switching loops are short, and there are fewer vias. Motor shafts no longer get a terminal.
- **Faster automatic routing.** Several tries now run side by side on up to three processor cores, and the path search is compiled. On 43 example boards the total routing time fell by more than a third. A small board such as the flyback converter takes about 15 seconds.
- **Layers view** shows every copper layer and what joins them. **Parts Table** lists each part with its pads and holes.
- **New example:** the asynchronous buck converter with a bare STM32 chip. The converter examples now say why they are synchronous or asynchronous.
- **Better EMI/EMC check.** It now uses every calculated step, so noise up to 30 MHz and the real switching edges are seen. Mains supplies are checked too, input capacitors count, class A and class B have their own radiated limits, and the check shows where a track cuts the ground on the board and how far the current must go around it.
- **Parts from datasheets:** Upload Datasheet is now in the Component Library, takes PDFs up to 25 MB, and marks every value that was assumed.
- **True peaks and averages.** The lowest, highest, average and RMS value of every signal now come from every calculated point of the run, not only from the points of the drawn curve. Short voltage spikes and fast ripple show in full. Waveforms has a [shaded area](user-guide.md) for how far a signal went between the points of the line. The design check, Compare, Measure and the answers to your AI assistant use these values too. A part that is close to its limit may now get a warning it did not get before.
- **Small ripple is readable:** the two numbers beside a curve now have enough digits to tell them apart.

## 24 December 2026

- **All 118 examples are built from real parts.** Where something is controlled, a program on a real microcontroller board does it. No ideal blocks are left in them. Every diode now has a part number too. Each example was run again, and has [its own page](tested-examples.md) with the steps, the results to expect, the parts and the wiring.
- **Motors from datasheets and published measurements:** brushed, brushless, stepper, induction, reluctance, universal, slip-ring, wound-field and linear, with a gearbox. Custom motors and a custom gearbox take your own values.
- **Instruments:** tachometer, torque sensor, load cell, power meter, isolated current and voltage sensors, encoder.
- **New example: Cooling controller.** An Arduino Uno reads a temperature sensor and sets the speed of a real fan.
- **More accurate runs.** The solver no longer damps ringing in circuits with coils and capacitors, or with motors and loads. See [how accurate it is](benchmark.md).
- **Clearer examples.** Plain names, a description each, and large ones open with labels and ground symbols instead of many crossing wires. A part in the library shows the datasheet values it is built from before you place it.
- **Boards miss no pulses.** A program that waits with `delay()` still counts every pulse on an interrupt pin.
- **Move the drawing** by dragging an empty place in Circuit or Schematic. Hold Shift to select several parts with a frame.
- **Longer runs.** A run may take up to 7 minutes instead of 4, and very large circuits give their result with shorter curves instead of stopping.
- **Better heat check.** The heat of transistors and resistors is now added up at every calculation step, and voltage regulators are counted in full: before, a hot regulator could show as fine and a cool transistor as too hot. If the heat of a part cannot be worked out, the Studio says nothing instead of showing a wrong number.
- **Safer examples.** The examples were checked for overloaded parts. Resistors, chokes, capacitors, diodes and transistors that were rated too low got higher ratings; the bridge converters and three-phase inverters now have a real pause between their two switches; the three-phase matrix converter has a mains filter with a path to neutral.
- **Fewer stopped runs.** If the calculation gets stuck at a fast switching edge, the Studio repeats the run once with a smaller time step and says so in the results.

## 23 December 2026

- **12 mains and inverter examples from real parts:** the four diode rectifiers, an SCR rectifier and a triac dimmer fired by an Arduino Uno, an AC heater controller, four PFC stages (boost with and without a current loop, interleaved, totem pole) and a three-phase inverter in overmodulation, each controlled by a NUCLEO-F401RE or Arduino Uno and powered from its own supply.
- **AC power sources** in the library: single-phase, three-phase and centre-tapped.
- **BT151-800R SCR and BT136-600E triac**, built from their datasheets, with Circuit pictures and Schematic symbols.
- **UCC5390SC isolated gate driver**, built from its datasheet, for switches whose source is not on ground.
- **Vias under hot parts.** Automatic routing puts them under parts with a metal tab, with copper on both sides. You can add or remove them for any such part. The temperature check counts them.
- **Automatic board and My board.** See a complete board made for you while your own one stays as it is, and switch between them.
- **1117 regulators** stand on the board in their real SOT-223 shape instead of a connector.
- **A step-by-step guide** that any AI assistant can follow to help you: [how to use the Studio](how-to-use.md).
- **Real switching parts in 49 more examples.** 342 generic MOSFETs, diodes, gate drivers, thyristors and triacs became real parts (for example BSC340N08NS3G, UCC27211, MBR1045, TYN612, ISO5452), each chosen for the voltage and current its example puts on it. The results stay within a few percent of before. The CC/CV charger and two PFC examples run again.
- **46 ideal blocks removed from the library**, because a real part does the same job: the 555 timer, 74HC logic, op-amp filters, voltage references, NTC, photodiode and others. Circuits that use one still open.
- **Upgrade** also offers a real part for any generic switching part.
- **A much bigger parts library on your own computer:** about 51,000 SPICE models from open collections and makers, each one loaded and run before it was added. PSpice and LTspice models now run as they are. On studio.tumpudi.in: 275 more models in the Studio library (see [third-party licences](third-party-licences.md)); the makers' own models stay on your computer, because their terms do not allow passing them on.

## 22 December 2026

- **Cooling is simpler.** One short window, and the answer in a Cooling tab beside Console: the size needed in still air, with a fan and with liquid, in aluminium or copper.
- **Test your own heat sink** from an STL file, its sizes or its °C/W figure, in a view of its own.
- **2D / 3D switch** at the top right of the PCB screen, instead of a separate window.
- **Tidier drawings.** Tools > Schematic layout places parts, draws wires, locks what you like and gives the result a score.
- **19 converter examples from real parts**, each controlled by a program on a NUCLEO-F401RE board.
- **Documentation** is open to everyone at studio.tumpudi.in/docs, with a current user guide.

## Earlier: Phase 1 test documentation

State of 19 December 2026, kept as history. The parts pages and learning guides were written then; the parts pages were brought up to date on 26 December 2026. User-facing workflows, component descriptions, pins and configurable defaults are public; implementation and licensing analysis are restricted to developer documentation.

Still open at that time: hosted beta, all-vendor native MCU execution, complete model/pin extraction, production PCB closure, full thermal/EMI/multiphysics acceptance and public distribution.

Engineering Studio is a tested system, open for candidate trials. See [testing examples](tested-examples.html).

## Server package update (20 December 2026)

Studio can now be installed as a single server package on Windows or Linux. The interface is a separate, replaceable part, so menus and layout may change; component names, pins, units and simulation behaviour do not. Hosted simulations may run for up to 240 seconds by default, and access is by invitation.

## Windows trial update

For the compiled host examples, use the bundled controller and select the matching protocol and board. Run the 400-step bench example and check for successful completion and stop acknowledgements. The Windows controller now preserves message checksums. This test uses a simulated board.

For a live RC circuit, start continuous mode, pause, resume and stop. Confirm that simulated time advances after resuming. Signal pins and component defaults are unchanged. For an independent finite test, connect a 3 V step through a 2 kΩ resistor to a 1 µF capacitor. Connect the capacitor return and source negative to ground. Set initial voltage to zero, duration to 6 ms and maximum step to 4 µs. The final capacitor voltage should be about 2.85 V.

The example PCB starts unrouted. Disconnected VIN, GND and OUT are expected before routing. Resolve all findings and inspect fabrication exports before considering manufacturing.
