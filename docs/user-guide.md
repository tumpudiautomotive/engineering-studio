# User guide

Engineering Studio ver. β: draw a circuit, run it, make its board, and check its heat and noise, all in the browser.

## Sign in

Open the address you were given and sign in with the username and temporary password from your administrator. At the first sign-in the Studio asks you to set your own password: at least 10 characters, using three of small letters, capital letters, digits and symbols.

**My profile** (top right) shows your account, changes your password, and has **AI assistant access**. It is off until you switch it on. Only then does your link appear, and only if the administrator allows AI access on the server. An AI chat with the link works in your account without a password. The link belongs to **this sign-in**: it stops when you sign out, and the next sign-in gives another one. **Get a new link** replaces it at any time, and **AI Link in Use · End** at the bottom of the window stops it. Your own sign-in ends after 8 hours.

Administrators also have **Users & access**: create accounts (the temporary password is shown once), set how long an account lasts, block, reset a password, and read the **Activity log** of sign-ins, failed attempts, password changes, AI assistant use and administrator actions.

## The screen

| Where | What |
|---|---|
| Bottom bar | Switch between **Circuit** (real-looking parts), **Schematic** (symbols) and **PCB** (the board) |
| Right side | **Component Library**. It folds away by itself when you finish placing parts, open a circuit or press Run. **Library** or Ctrl+K opens it again. Next to it are the drawing tools, sorted by kind |
| Left side | A small overview, **Parts in Use**, and the values of the selected part. In PCB: the layers and the parts still to place |
| Bottom panel | Waveforms, Console, Cooling, Results and the text printed by boards |
| Small **i** buttons | What a part is, what each pin does, how to use it |

Circuit, Schematic and PCB show the same project. A change in one appears in the others.

## Your first circuit

1. Click a type in the Component Library. A window shows all parts of that type, with ratings you can filter. Not sure which part? Choose a task instead.
2. Double-click a part, then click on the sheet.
3. Drag from one pin to another to wire them. Every circuit needs one **ground**.
4. Click a part to change its values. You can write `4.7k`, `100n` or `10m`.
5. Press **Run** (F5). Use the Voltage and Current tools to read values on the drawing.

Try it: a 5 V source, a 1 kΩ resistor and a 1 µF capacitor. After 1 ms the capacitor is at about 3.16 V, and after 5 ms at 4.97 V.

**File > Examples** has 129 ready circuits. The first ones, under **Start here**, are small Arduino circuits for beginners: a blinking LED, a button, a thermometer, a keypad with a display ([ten circuits for beginners](https://studio.tumpudi.in/docs/beginner-circuits.html)). The others are converters, rectifiers, AC controllers, motors and control loops. All are built from real parts. Where something is controlled, a program on a real microcontroller board does it (Arduino Uno, NUCLEO-F401RE or STM32F4 Discovery); plain rectifiers and motors straight on a supply need none. [See what each one should show](https://studio.tumpudi.in/docs/tested-examples.html).

Every example has its own page in the documentation, under **Ready examples**. It says what the circuit is, why this switching frequency, noise filter, run time and time step were chosen, and which part runs hottest. A table gives the reason for every part, its value and its rating, and how hard the part worked in our tested run.

Large examples (over 40 parts) open with labels for the control signals, and with ground and supply symbols at each pin, so fewer wires cross. A label shows the name of its connection; click it to see every pin it joins. To see every connection as a wire, use **Organise** and choose **Traditional Wiring**.

## Real parts first

The library shows parts you can buy. If a part is missing, make it from its datasheet (**Design > Make a part…**). Ideal blocks are hidden; show them with the switch at the end of the list, and use one only when no real part exists. Blocks that a real part now replaces (the 555 timer, 74HC logic, op-amp filters, voltage references, NTC, photodiode and others) are no longer in the list; circuits that use one still open.

The switching parts in the examples (MOSFETs, diodes, gate drivers, thyristors and triacs) are real parts with their part numbers and datasheet values, chosen for the voltage and current each example puts on them.

**Motors and other machines.** The library has motors built from the makers' datasheets or from published measurements: brushed DC, brushless, stepper, induction, switched and synchronous reluctance, universal, slip-ring, wound-field and linear motors, with a gearbox. **About this part** shows each value and where it comes from: datasheet, calculated, or assumed. The shaft is a pin: connect it to a load, a gearbox, a second machine or an instrument. On a shaft pin 1 V stands for 1 rad/s and 1 A for 1 N m.

**Your own motor.** *Custom brushed DC motor*, *Custom brushless motor (BLDC, PMSM)* and *Custom gearbox* take your values under **Properties**: resistance, inductance, torque constant, inertia, no-load current and speed, and more. They start with the values of a real motor.

**Instruments.** To see what a machine or circuit does, place a real instrument from **Measurements**:

| Instrument | Shows |
|---|---|
| maxon DCT 22 tachometer | Shaft speed |
| burster 8661 torque sensor | Torque in the shaft |
| burster 8523 load cell | Force of a linear motor |
| Hioki PW3335-02 power meter | Voltage, current, power, apparent power, power factor, charge and energy |
| ACS724 and AMC1311 | Current and voltage, isolated, as a signal for a board |
| HEDS-5540 encoder | Shaft angle, as pulses for a board |
| LM35DZ | Temperature, as a voltage for a board |

**Fan.** The Noctua NF-A4x20 5V PWM fan takes a 25 kHz speed signal from a board and reports its speed back. The **Cooling controller** example uses it.

**Schottky and fast diodes.** 1N5819, 1N5822, SB360, STPS1H100, SB3H100, MBR1060, MBR10100 and MUR120 are built from their datasheets. **Upgrade** picks the smallest one that carries your voltage and current.

**AC supplies** are basic library parts: the AC power source (mains or any AC voltage, with its RMS voltage, frequency and phase), the three-phase AC power source (star connected, 120° apart) and the centre-tapped AC source (the two halves of a transformer secondary). They have no internal resistance: add the line or winding resistance as a resistor.

**Thyristors.** The BT151-800R SCR and the BT136-600E triac are built from their WeEn datasheets: on-state voltage and resistance, gate trigger current and voltage (all four quadrants for the triac), holding current, off-state rating and leakage, and turn-on time. They do not model latching current, dV/dt or dI/dt turn-on, turn-off time or temperature.

**Isolated gate driver.** The UCC5390SC is built from its TI datasheet: it drives a MOSFET or IGBT gate whose source is not on the circuit ground, such as an AC switch or the upper switch of a bridge. Give its output side its own isolated 13.2 to 33 V supply (VCC2 to VEE2, with VEE2 on the source), and use separate gate resistors on OUTH (turn-on) and OUTL (turn-off). It models the under-voltage lockouts, input thresholds, 17 A peak current, 65 ns delay and 10 ns edges, but not the barrier capacitance or common-mode transients.

On a Studio installed on your own computer, the library also holds about 51,000 SPICE models from open collections and makers (KiCad Spice Library, Infineon, TI, Vishay, the LTspice library, onsemi and others). Each one was loaded and run in the simulator before it was added; its source and file are shown with it. Check it against its datasheet like any maker model. On studio.tumpudi.in the library has 275 of these models, shown as "Studio library" (see [third-party licences](../docs/third-party-licences.html)); the makers' own models are only on a Studio installed on your computer, because their terms do not allow passing them on.

## Tidy the drawing

**Tools > Schematic layout** arranges the parts and wires for you. The circuit itself never changes.

| Choice | Does |
|---|---|
| Auto organise circuit (also the **Organise** button) | Places the parts again and draws the wires. It asks first how to draw connections (see below). Only the view on screen changes |
| Optimise wiring only | Draws the wires again. No part moves |
| Compact circuit | Moves the parts closer together |
| Organise selection | Tidies only the selected parts |
| Lock position and turn, Lock wire route | Keeps a part or wire where you put it |
| Show connection as net labels | Replaces a long wire by the same name at each end |
| Use distributed power and ground symbols | A ground symbol at each ground pin instead of one long line |
| Check layout quality… | A score out of 100, with what to improve |
| Restore previous layout | Takes the last tidy-up back |

**Three ways to draw connections:**

| Way | What you see |
|---|---|
| Traditional Wiring | Every connection is a wire you can follow from pin to pin. The usual choice for up to 25 parts |
| Control Signals as Labels | Ground, input and supplies stay connected by wires. Only control signals become labels |
| By Block (for PCB) | Each block (power stage, driver, controller, feedback, supply) stands on its own with a title, joined to the others by labels. The usual choice for larger circuits. Parts in one block belong close together on the board |

When a drawing is already in blocks, changing the way moves no part, unless you tick **Place the Parts Again**. Circuit and Schematic use the same arrangement, so you find each part in the same place in both.

## Keys

| Key | Does |
|---|---|
| Wheel | Zoom |
| Drag an empty place | Move the view (Space + drag works anywhere) |
| Shift + drag | Select several parts with a box |
| R / M | Rotate / mirror |
| W | Wire tool |
| I | How to use the selected part |
| F | Fit the sheet |
| Ctrl + K | Find a part |
| Ctrl + Z / Y | Undo / redo |
| Ctrl + S / O | Save / open |
| F5 | Run |
| Esc | Stop what you are doing |

## Run settings

**Simulation > Settings** has the run time and the longest step. For switching circuits use a step of at most 1/50 of the switching period. A 100 kHz converter therefore needs 0.2 µs or less. Keep the run short: 2 to 3 ms is often enough.

If many people press Run at once, your run waits in line and starts by itself. The status bar shows your place and about how long it will take.

The Studio shares out the work of its computer by itself:

- It starts runs side by side only while there is processor time and memory left for them. Otherwise they go one after the other.
- One place is kept for short runs, so a small circuit does not have to wait behind a long motor drive.
- You can start a second run while your first one is going, as long as nobody else is waiting.
- A run that has waited for 5 minutes goes first.
- A calculation that hangs is ended at its time limit, with a message that says what to change. It never blocks the runs of others.

**Simulation > Settings** also has the surrounding air temperature and the emission limits (CISPR 32 class B for homes, class A for business use) used by the design check.

If a run fails, read the message in the results panel first. Common causes: no ground, an open pin, two voltage sources in parallel, or a step that is too long.

## Boards and their programs

Place an Arduino or another board, select it and choose **Write code…**. The file name tells the language:

| File | Language | Boards |
|---|---|---|
| `.ino` | Arduino sketch | All |
| `.c` or `.cpp` | C or C++ with the chip maker's functions: AVR registers, Pico SDK, ESP-IDF with FreeRTOS tasks, STM32 HAL or registers | All |
| `.py` | MicroPython or CircuitPython | Pico, ESP32, ESP8266, STM32 (not the small AVR boards) |

**Start from a sample…** has a blink and more in each language. Wire, SPI, EEPROM, SoftwareSerial, LiquidCrystal, Stepper and Servo work, and their signals appear on the pins. Text from `Serial`, `printf` or `print` appears in the Serial Monitor.

The program runs on the Studio computer, not on a copy of the chip, so the timing is close but not exact to the clock cycle. The Pico's PIO is not simulated. An Uno, Nano or Pro Mini can also run a compiled HEX file.

### Wi-Fi and Bluetooth

ESP32 programs can use Wi-Fi and Bluetooth inside the simulation, and ESP8266 programs can use Wi-Fi. Nothing reaches your real network or the internet.

Open **Serial Monitor > Wi-Fi and Bluetooth around the board** to set:

- **Network name, Password, Signal.** The usual network is `Studio` with the password `studio123` at -55 dBm. A wrong name or password fails as on a real board. Below -90 dBm no board can join.
- **Phone.** What a phone does and at which time: open a web page of the board, send Bluetooth text, or send an MQTT message.
- **Answers from the internet.** What a web address answers when the program asks for it. Every other address fails.

After the run, the Serial Monitor shows the record under **Wireless**: who joined, what the phone sent and what the board answered. Several boards in one circuit can talk to each other.

| Language | What works |
|---|---|
| Arduino sketch | WiFi, own network (access point), WebServer, ESPAsyncWebServer, HTTPClient, WiFiClient and WiFiServer, PubSubClient (MQTT), ESP-NOW, BluetoothSerial (original ESP32 only), BLE as a server |
| ESP-IDF | Wi-Fi station and access point, events, HTTP server and HTTP client |
| MicroPython | network, socket, requests, umqtt, espnow, bluetooth (BLE) |

What is simplified:

- A board joins after 0.3 s and a message takes 3 ms. A real board usually needs 1 to 3 s to join.
- `https` addresses work, but nothing is encrypted and no certificate is checked.
- The extra supply current of the radio and its interference are not simulated. Plan the supply from the datasheet: an ESP32 takes short peaks of several hundred mA when it sends.
- UDP, WebSocket and a BLE client are not simulated.
- On the original ESP32 the ADC2 pins (GPIO 0, 2, 4, 12 to 15, 25 to 27) cannot measure while Wi-Fi is on. The simulation does the same; use GPIO32 to GPIO39.

**Program file for the real board.** Open **Tools > MCU / firmware / HIL workbench**, choose the board, press **Build file** and then **Download file**. This works for the Arduino Uno, Nano and Pro Mini, for the STM32 boards (Blue Pill, Black Pill, F401RE, NUCLEO-F401RE and F446RE, F407VG and F4DISCOVERY) and for the ESP32, S3, C3 and C6. The makers' own compilers build the file, which takes about a minute.

- **STM32:** a program with `main()` and ST's HAL functions gets the start-up code it needs: clocks, pins and interrupts, on the same pins as in the simulation. Write the file to address 0x08000000 with STM32CubeProgrammer.
- **ESP32:** write the file to address 0x0, for example with esptool.
- **Mistakes** in the program are shown with their line number.

The file is built for the real chip but is not tested on hardware. The simulation runs the program itself, not this file. Test the board first with the power stage off, or on a supply with a current limit.

On a server with accounts, the owner may have switched programs off. The Studio then says so when you press Run.

**Follow your program step by step.** Put `STUDIO_WATCH(speed);` in a C or Arduino program, or `from studio import watch` and `watch(speed)` in MicroPython. After a run, the **Debug** tab lists every time the program passed that line: the time, the value, the code around it and the state of every pin. `STUDIO_CHECKPOINT();` or `checkpoint()` only records that the line was reached. Choose one watched value to draw it against time.

**Test with a real board** (Tools menu): your own board runs its control program while the Studio plays the circuit around it, step by step over USB. Download the test firmware from that window and flash it first. Connect only the board: no motors or power stages.

## PLC / SCADA projects

**File > New PLC / SCADA Project** starts a project for a control panel instead of a circuit board. You place real panel parts, wire them, write the PLC program as a ladder or as text, make the operator screen, and run everything together with the plant. Five examples are ready. More: [PLC / SCADA projects](https://studio.tumpudi.in/docs/plc-scada.html).

## PLC and machines

**Tools > PLC and machines** opens a page of its own. There you write a PLC program as a ladder drawing or as text (Structured Text) and operate a simulated machine with it: motor starters, a conveyor, a tank, a pump with a drive, and Modbus. Each machine comes with a ready program and an operator screen.

**A PLC in your circuit.** Place the **Arduino Opta PLC** from the library, wire real parts to its inputs and relays, and choose **Write code…**. Its program runs together with the circuit when you press Run.

The simulation tests the logic of a program. It does not prove that a machine is safe: emergency stops and guards need certified safety parts. More: [PLC and machines](https://studio.tumpudi.in/docs/plc.html).

## Live inputs

Place a **live slider** (Component Library, Signals & test inputs) and press Run. A box with a slider appears over the drawing; move it while the run goes. Short runs are slowed to at least 10 seconds so you have time.

## Your own parts and blocks

**Design > Make a part…** has six ways in. When a search in the Component Library finds nothing, **New component? Upload Datasheet** there opens the first one directly:

| Way | For |
|---|---|
| From the datasheet PDF | Choose the maker's PDF, up to 25 MB. The Studio reads the type (MOSFET, transistor, IGBT, diode or Zener), the name, the package and the main values, and shows the page and line of each one. Correct anything that looks wrong, then **Make and place it**. It needs a PDF with text, not a scan, and one that opens without a password |
| From Python or C code | A part whose behaviour you write yourself, such as a regulator, a sensor or a fuse. Name its pins and choose which pins it drives (as a voltage or a current). Your `step` code runs at every time step. **Check** finds mistakes by line number. Samples show the pattern |
| From the datasheet ratings | A MOSFET or transistor not in the library: its voltage, current, on resistance and gate charge. It stays in your Component Library, in this browser |
| From a SPICE model | A maker's model file (.lib, .mod, .cir, .txt). Check the pin order |
| From datasheet values | A diode, an NTC thermistor or a simple op-amp |
| From an FMU | A module from another simulation program, such as an engine or a pump. Each signal becomes a pin, 1 V for 1 unit |

**Curves from the datasheet.** After the table, the Studio looks for these graphs and shows each one it could read, with its page:

| Part | Graphs it can read | What they improve |
|---|---|---|
| MOSFET | On resistance with temperature, gate charge, capacitance, body diode | Loss when hot, switching speed, the voltage of the body diode |
| Transistor | Current gain | The gain at small and large currents |
| Diode or rectifier | Forward voltage, capacitance | The voltage drop at every current |

The coloured lines are the datasheet, the dashed line is what the simulation will do, and the text below says how far apart they are. Compare them with the PDF, and take the tick away from a curve you do not want. A graph that is a picture, that is meant for another part, or that is not clear is left out, and the Studio says why. The part is then made from the table. Curves of IGBTs and Zener diodes are not read yet.

**When the datasheet does not give a value.** The main ratings (voltage and current) must be typed in: the Studio never guesses what a part can take. For any other value, type it, or leave the box empty: the typical value shown in the box is used, and the part says which values were assumed. Never type a random number.

**Design > Group into a block…** turns the selected parts into one block with a pin for each wire that leaves it, and for each named wire inside. Copy and paste the block to reuse it. **Design > Ungroup the block** puts the parts back.

**Your own code** blocks (Python, C or C++) open a code window with a double-click or **Write code…**: name the inputs and outputs, write the `step`, and press **Check**. Samples: gain, PI controller, low-pass filter, look-up table, signal over time. A part made from code opens the same window; its pins stay fixed.

Block diagrams (gains, sums, transfer functions, state space, PID and more than 500 other blocks) are drawn in the Schematic like any part. Files from the earlier System studio open with File > Open.

## Other simulation programs (FMU)

The program of a board, a PLC or your own C code can run inside another simulation program. Select the part and press **Export as FMU…** in Properties. Name the signals, press **Make the FMU**, then **Download file**. The file holds the program, not the circuit around it.

The other way round, **Design > Make a part… > From an FMU** puts a module from another program into your circuit.

More: [Working with other simulation programs](https://studio.tumpudi.in/docs/fmu.html).

## Analysis and calculators

**Simulation > Circuit analysis…** works on the drawn circuit without changing it:

| Choice | Shows |
|---|---|
| Voltages and currents at rest (DC) | Every node voltage and part current |
| Frequency response | Gain and phase from a source to an output, swept in frequency |
| Noise of the resistors | Thermal noise at a node |
| Change one value step by step, How much one value matters | The DC output against one part value |
| Find part values for a goal | Values inside your ranges that bring an output to a number, or as high or low as possible |
| Tolerances: worst corners, share of good boards | What part tolerances do to an output |
| Measure a signal, Spectrum of a signal | Average, RMS, frequency, power, FFT and distortion of a signal from the last run |

**Simulation > Compare two versions…** runs the circuit as drawn and a copy with up to four part values changed, then lists every signal side by side, with both curves in one plot. **Keep version B** puts the new values in the project (Undo takes them back).

**Tools > Engineering calculators…** has quick sums with example values: converter output and switch stress, switch losses, soft switching, snubber, control loop margins, heatsink, transformer and inductor design, sharing losses between heat points, and **Compare with a measurement** (a number, or a signal of the last run against a measured CSV file).

## Reading the waveforms

Tick a signal on the left to draw it. Drag across the curves to zoom in; double-click to see the whole run again. Move the pointer over the curves to read the values at that moment.

**The line and the shaded area.** A run calculates far more points than a screen can show, often hundreds of thousands. The **line** joins about 5,000 of them. The **shaded area** shows the lowest and highest value the signal really reached between them, so a short voltage spike or a fast ripple is not lost. If the shaded area goes higher than the line, the true peak is up there.

- The numbers beside each curve are its lowest and highest value in the range you see, the shaded area included.
- The average beside a signal's name, **Compare two versions**, **Measure a signal** and the **Design check** use every calculated point. If you zoom in to less than about 1 % of the run, the average uses the points of the line.
- No shaded area usually means that the line already holds every calculated point.
- While a run is still going, and in **Measure a signal** with a current added for power, only the points of the line are used.

## Design check after each run

After every run, **Results** has a **Design check** of the whole circuit. It judges your **design**, not the calculation. A warning about noise, heat or load means: choose another part or value, such as a filter, a gate resistor, a larger capacitor or a heat sink, and run again. How exactly the Studio calculates is a separate question, answered by the [accuracy benchmark](https://studio.tumpudi.in/docs/benchmark.html).

| Part | Shows |
|---|---|
| Stress | Each part against its ratings: voltage, current, power, gate voltage. Over 80 % is a warning, over 100 % a problem, with advice. **Show** selects the part |
| Temperatures | An estimate of each part's temperature at the surrounding air temperature, and the heatsink needed if it is too hot. The heat is added up at every calculated step. A MOSFET made from a datasheet with an on resistance curve loses more as it warms up, and the check counts that |
| Conducted emissions | The noise each supply sees, against the CISPR 32 limits, from 150 kHz to 30 MHz as a plot, with the filter needed. It is worked out from every calculated step of the run, and has two parts: the pulsed current in the supply wires (differential) and the noise that fast wires push over to earth (common mode, the dotted line). The check says which of the two is larger. Capacitors placed right across the supply count, with their lead inductance: 15 nH, or the value you type |
| Noise from the cables | The field of the longest cable at 3 m, from 30 MHz to 1 GHz, caused by the noise over earth. The check names the strongest way to earth, such as the metal tab of a MOSFET on its heat sink or the winding of a motor to its frame, and the size of a common mode choke or of capacitors to earth that would help |
| Fast switching wires | The wires that switch fastest: keep them short on the board |

After the board is routed (PCB view), the next run checks the board as well: each switching loop's area gives an estimate of the radiated field at 3 m, against the class A or class B limit you chose. The Studio follows the current back through the ground copper: where another track or a row of pins cuts the ground, the current must go around it and the loop grows. The table names the place and the track that makes the cut, and an orange dashed circle marks it on the board. The copper around each part, with the vias under it, lowers its temperature. The heading then says **with the routed board**.

**Real or assumed.** Temperatures, emissions and the sizes of parts on the board depend on values that are not always known. The Studio marks each result that uses a typical value with **Assumed**. It says which value was assumed, what result you get with it, and that the result is not reliable until the real value is used. Open **What this depends on** under a result to see every value behind it:

| Mark | Meaning |
|---|---|
| Real | From the datasheet, known for this part, or given by you |
| Assumed | A usual value, because the real one was not given |
| Calculated | Worked out from your circuit, the run or your board |
| Setting | Chosen in Simulation settings or Cooling |

To replace an assumed value:

- **Temperature:** select the part. In **Properties**, under **Real values for the temperature**, type the thermal resistance and the highest temperature from its datasheet. Then run again.
- **Switching speed and noise:** make the part from its datasheet with its curves (**Design > Make a part…**), or type the ESR and the **Inductance with leads (ESL)** of an input capacitor in **Properties**.
- **Board:** select nothing in the PCB view and type the **Thickness** of the board in **Properties**. 1.6 mm is used when it is empty.
- **Cables:** in **Simulation settings**, type the cable length, and the capacitance between motor winding and frame when there is a motor. Say there too if the heat sinks are not connected to earth.
- **Size on the board:** compare the size with the datasheet of the part you buy. In the PCB view, select the part. Press **I checked it** in **Properties** if the size is right, or choose another **Package**. Some parts are sold in several packages under one name, such as the STPS1H100 (SMA, SMB or SMA Flat): the Studio uses one and asks you to confirm it. **Parts Table** marks every assumed size.

These are screening estimates to find problems early, not a test lab result. The noise over earth depends on small capacitances that nobody can read from a circuit: the copper to its surroundings, tabs to heat sinks, windings to a frame. The Studio works them out or uses usual values, and marks those as assumed, so the real noise over earth can easily be 10 dB higher or lower. It is often what fails a real test: keep switching copper small and the ground under it whole. The radiated estimate treats each track as a small loop over the reflecting floor of a test site, with the switching edges of the run. Temperatures use typical package values.

After a run with ideal switches, **Results** also lists how often each switch turned on and off, and how many turn-ons were at almost zero voltage.

## When a part is too hot, or over its rating

**Upgrade…** in the yellow bar of Results lists parts used above 80 % of a rating and tracks too narrow for their current. It offers the next standard rating or a real MOSFET from the library, and wider tracks. It also offers a real part (with its part number and datasheet values) for every generic switching part, sized for what the last run put on it.

**Cooling…** in the same place, or **Tools > Cooling for hot parts…**, helps with heat. Choose the part, the cooling, the metal and the air temperature, then press **Show result**. The **Cooling** tab beside Console shows:

- how hot the part will be, and a ready-made heat sink you can use at once
- the size needed in still air, with a fan and with liquid
- a plain "not possible" when no heat sink can do it

**Check my own heat sink** opens a view of its own. Give a 3D file (STL), the sizes, or the maker's °C/W figure. The file is read on your computer and is not uploaded.

## PCB

1. Switch to **PCB**. Parts arrive from the schematic with their footprints.
2. Answer the **Board Setup** questions (see below), and choose **Automatic board** or **My board** at the top right.
3. **Place**: by hand, or let the Studio do it.
4. **Route**: by hand, or let the Studio do it.
5. **Check**, then export the manufacturing files (Gerber).

**Board Setup.** The first automatic board asks two things. **Change** beside the board's summary opens them again.

| Question | Choices |
|---|---|
| How many copper layers? | **1**: copper only at the bottom, the simplest to make yourself; where tracks cross you solder a short wire on top. **2** (usual): tracks on top and ground at the bottom. **4**: a full ground layer inside, and one more for tracks. **6**: for very dense boards |
| How is the controller fitted? | **An external module**: the whole board plugs in. **Built in: only the chip**: the bare chip is soldered on your PCB, with the parts it needs added for you. **Off the board**: only a pin header |

The example **Asynchronous buck converter with the STM32 chip** shows the same converter drawn with the bare chip.

**How the automatic board places parts.** Each switching loop stays short, each driver sits close to its transistor, small parts stand beside the chip they belong to, and supply and load connectors go to the edges. Parts stand in rows. A motor shaft is not a wire, so it gets no terminal.

**How it draws tracks.** Tracks run on top where they can, so that the ground at the bottom stays in one piece. That keeps the board quiet. A via (a plated hole to the other side) is used only where going around would be much longer, and least of all in power tracks. In a crowded board some connections can stay open: they are listed under **Check**, and you can draw them by hand.

**Automatic board or My board.** The switch at the top right of the board shows one or the other. The automatic board is made for you from the circuit. Your own board is kept apart, so looking at the automatic one never changes it. **Use as my board** takes the automatic one over, so that you can go on from it. **Make a new one** tries again. Both are saved with the project. Checks, runs and files always use the board on screen.

**Change anything by hand.** Drag, turn (R) and flip (F) parts. Draw tracks with **Track**; V continues on the other side with a via. **Via**, **Copper fill**, **Pad**, **Hole** and **Keep-out** are beside it. Automatic routing keeps the tracks you drew when **Keep tracks I drew or locked** is ticked. Undo takes back any automatic step.

**Goal of the automatic routing.** A via costs money and space; a track on the ground side cuts the ground copper and adds noise. The goal decides between the two. **Balanced** weighs both. **Low cost** saves vias where it can, with wide gaps. **Fast signals** keeps the ground whole, for the least noise, and uses more vias. **Compact** makes a small board, **Cooler** wide tracks.

**Vias under hot parts.** Vias are small holes with copper walls. Under a part with a metal tab soldered to the board (SOT-223, TO-252), they carry heat to copper on the other side. Automatic routing adds them, with copper on both sides, for the parts that got hot in the last run, or for every such part before the first run. For your own board, click the part and press **Add vias under this part**; they move with the part. The temperature check counts them only when they reach copper of the same net on the other side, and says how much copper counts. They do little for a part that stands on its pins (TO-220): use a heat sink. Ask your board maker to fill or cover holes that lie in a pad.

**2D, 3D and Layers.** The switch above the board has three views. **2D** is for editing. **3D** shows the finished board; turn it with the mouse and zoom with the wheel. **Layers** shows every copper layer above the next, with the vias that join them. Choose a layer there to draw on it alone.

**Draw layer by layer.** Every copper layer has its own colour. In the **Layers** list on the left, click a layer to work on it, and choose **Only the active one** to see only its tracks.

**Parts Table** (bottom panel) lists every part with its name, package, pad sizes and hole sizes. Filter it by layer or by holes, and save it as a spreadsheet.

Always compare the files with the rules of your board maker before you order.

**Design > Make the board for me (Auto)** does placing and routing in one go. **Design > Final check of the board** then runs the circuit with the board as built: part stress, temperatures with the copper around each part, and EMI/EMC.

### Parts list, prices and stock

**Parts list** shows every part once, with its quantity. Type a unit price and the stock, or load a price list as a CSV file. Its first row names the columns: a part number, and a price or the stock. Only an exact part number counts, never a similar one. The total covers the number of boards you set, and says how many lines still have no price. **Save as spreadsheet** keeps all of it. The Studio does not know prices or stock itself.

If the router leaves a net open, it says so. Let the Studio choose the board size, or give the board more room. Boards with one layer need the most room.

## Saving

**File > Save** downloads the project to your computer. Keep that file. **File > Save to my account** keeps a copy on the server; find it again under **File > My account projects…**, together with the projects your AI assistant made.

## How far to trust the results

This is a beta. Models are approximate and some are simplified. Check important values against the datasheet and measure the real circuit. Take special care with mains voltage, batteries, motors and high power.
