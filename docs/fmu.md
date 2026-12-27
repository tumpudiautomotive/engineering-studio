# Working with other simulation programs (FMU)

An FMU is a file that holds one module of a simulation, such as an engine, a pump or a controller. Many simulation programs can read and write it. The rules for the file are an open standard called FMI.

The Studio works in both directions:

- **Export:** the program of your board, your PLC or your own code becomes an FMU. Another program runs it together with its model of the machine.
- **Import:** an FMU from another program becomes a part in your circuit.

Example: you write the control program of a fuel injection here. The other program simulates the engine. The FMU gets the crank signal and the pressure from the engine, and gives back when each injector opens and closes.

## Export a program

1. Select the part in the circuit. It can be a board with an Arduino, C or C++ program, a PLC, or a part or block made from C or C++ code.
2. In **Properties**, press **Export as FMU…**.
3. Tick the pins the other program needs, and give each signal a clear name.
4. For a sensor, enter its unit, its **volts per unit** and its **volts at 0**. The other program then sends kPa or °C, and your program sees the voltage of the sensor.
5. For an output that drives something slow, enter an **on delay** and an **off delay**, for example for an injector that opens 1 ms late.
6. Press **Make the FMU**. The Studio builds it for Windows and Linux and tries it for up to 200 steps.
7. Press **Download file** and open the file in the other program.

Your choices stay in the project for the next time.

### What the other program gets

Each on/off output has four signals:

| Signal | Meaning |
|---|---|
| `injector` | 1 when the output is on at the end of the step, 0 when it is off |
| `injector_share` | The part of the step it was on, from 0 to 1. Use this for PWM |
| `injector_on_at` | The time of the last switch-on, in seconds |
| `injector_off_at` | The time of the last switch-off, in seconds |

**Use the two times for short pulses.** An injection can start and end within one step. The times are exact inside the step; the value at the end of the step alone would miss it.

The sensor values and the delays are settings of the FMU. You can change them in the other program without exporting again.

### Choose the step

The inputs are read once per step. Your program notices a change at an input up to one step late, so choose a step that is short enough for your signals. For a crank signal, 0.1 ms or less is a good start. Inside a step the program itself runs with its own timing.

## Import a module

1. Choose **Design > Make a part… > From an FMU**, and choose the file.
2. Tick the inputs and outputs you need: up to 15 inputs and 16 outputs. Each becomes a pin.
3. Press **Place it**, then click in the drawing.
4. Connect **GND** and the pins, and press **Run**.
5. Change its settings with **Settings of the FMU…** in Properties.

**1 V stands for 1 unit**, measured from the pin GND. An output of 300 K is 300 V in the circuit. Do not connect such a pin to a real part: scale it first with a **Your own code** block. The pins draw no current, and the outputs are ideal voltage sources.

The project keeps the file inside, so it also works on another computer.

## Let an AI assistant do it

An assistant connected with your AI link uses the tool `fmu`:

| Operation | What it does |
|---|---|
| `signals` | Lists the inputs and outputs that the program of a part can offer |
| `export` | Builds the FMU, tries it, and keeps your signals in the project. You download the file in the Studio |
| `inspect` | Shows what an FMU holds |
| `import` | Puts an FMU into the circuit as a part |
| `set` | Changes the settings or the step of an imported FMU |

Ask it, for example: "Export the program of U1 as an FMU. The crank signal is on D2, the pressure sensor on A0 gives 0.2 V at 0 kPa and 0.04 V per kPa, the injector is on D9."

## How exactly it calculates

| Checked | Result |
|---|---|
| Imported reference modules of the FMI project, FMI 2.0 and 3.0: BouncingBall, Dahlquist, Feedthrough, Resource, VanDerPol | the same numbers as the official results |
| Imported reference module Roberts | within 0.00014 (this result depends on the step) |
| The same fuel injection program in an exported FMU and in the full circuit: length of the pulse | 3.132 ms against 3.117 to 3.134 ms |
| The same program: start of the pulse, at a step of 0.1 ms | up to 0.12 ms apart, about one step |
| Exported files, checked with the independent program FMPy | no problems found |

## Limits

- **An exported FMU holds the program, not the circuit.** There are no currents, no heat and no noise in it. Test those here, with the full circuit.
- Programs in Python (MicroPython, CircuitPython) and programs that use Wi-Fi or Bluetooth cannot be exported.
- Exported files follow FMI 2.0 for co-simulation. They run on 64-bit Windows and on a recent 64-bit Linux.
- Use one copy of an exported module at a time in a simulation. For two boards, export each one.
- A PLC program that divides by zero or never ends stops with a clear message. An Arduino or C program that crashes can end the other program too, so test it here first.
- An imported FMU needs FMI 2.0 or 3.0 for co-simulation and a program for 64-bit Linux inside, because the simulation runs on the server. Ask the other program to include Linux. Files for model exchange only do not work.
- An imported file can be up to 1.4 MB. Text signals and lists cannot be used.
- Imported modules run in a closed area without a network, only when you press Run.
- **A simulation does not prove that a machine or an engine is safe.** Test the real one step by step.
