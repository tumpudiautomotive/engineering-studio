# PLC and machines

Write a PLC program, press Run, and operate a simulated machine with it. It is part of the Engineering Studio: open it with **Tools > PLC and machines**. To build a whole control panel with your own parts and wiring, use a [PLC / SCADA project](plc-scada.md).

## First steps

1. Choose a machine at the top. Each machine comes with a ready program.
2. Press **Run**. It takes a few seconds to load the program into the PLC.
3. Press the buttons under the machine picture, as an operator would.
4. Watch the ladder. Green wires carry power, and round outputs turn green when they are on.
5. Try a fault: block the motor, break the sensor wire, or press the emergency stop.

## The machines

- **Motor starter:** start, stop, overload relay and a check that the contactor really closed.
- **Star-delta starter:** starts with a third of the current, with a safe pause before delta.
- **Forward and reverse:** a carriage between two limit switches.
- **Conveyor with sensors:** stops at the end sensor and counts boxes.
- **Tank with a pump:** a 4–20 mA level sensor, on and off levels, and an alarm for a broken wire.
- **Pump with a V/f drive:** a PI controller gives the drive a speed from 0 to 10 V. This program is written as text.
- **Pump drive over Modbus:** the same pump, but the PLC and the drive talk over a two-wire line.
- **Arduino Opta by hand:** the real small PLC with eight inputs and four relays. You set each input yourself.

## The operator screen

**Operator screen** shows what the person at the machine sees: lamps, buttons, values, a trend and alarms. Every ready program has one, and you can change it.

1. Press **Edit the screen**. Pick an item to change its text, colour, width or variable, or add a new one.
2. A **lamp** or **value** shows a variable of the program. A **button**, **switch** or **number to set** writes one.
3. An alarm belongs to a BOOL variable. It stays in the list until the cause is gone and the operator has seen it.

A button on the screen writes to the program only. A real stop button also needs its own wire to the PLC.

## A PLC in your circuit

The library of the Studio has the **Arduino Opta PLC**. Place it like any part and wire real parts to it.

1. Give VIN and GND a supply of 12 to 24 V.
2. Wire buttons and sensors to I1 to I8. Wire each load through a relay contact, O1A and O1B to O4A and O4B.
3. Pick the part and press **Write code…**. This page opens with its program. Write it, then press **Put into** the part.
4. Press **Run** in the Studio. The program runs together with the circuit.

`%IX0.0` to `%IX0.7` are the inputs I1 to I8 as on or off, and `%IW0` to `%IW7` the same inputs as 0 to 10000 mV. `%QX0.0` to `%QX0.3` are the four relays.

## Let an AI assistant do it

An assistant connected with your AI link can read the machines, write a program, run it step by step and see what went wrong. Its tests show up in **Results** in the Studio, with a link to this page. Your own program stays as it is until you press the button that takes over the assistant's program.

## Real parts

**Parts in this panel** lists the part numbers of each machine, with the datasheet the values come from. The machine behaves like these parts:

- The contactor needs 63 ms to close and 20 ms to open. These are the middle of the datasheet's ranges.
- The breaker Q1 trips at once on a short circuit. Where it also protects the motor, it follows the curve in its datasheet, cold and warm.
- The overload relay trips above 1.14 × its setting and keeps the limits of class 10 A. Its datasheet has no curve, so the exact time between these limits is a typical value.
- The 24 V supply feeds the coils. If it is too small, its voltage falls and contactors stay open.
- A blocked pump: the drive holds 150 % of the motor current for 60 seconds and then trips.

In **Machine settings** each value shows its origin: a part number, "example", "assumed" or "your value". Red means the value does not fit the part.

## Modbus

Choose **Pump drive over Modbus**. The box **Modbus line** has a table that the PLC works through again and again, without a line of program:

1. Write PLC word `%QW8` to register 1 of the drive: 1 = run, 4 = clear the fault.
2. Write `%QW9` to register 2: the wanted frequency in 0.1 Hz.
3. Read registers 6 to 8 into `%IW8` to `%IW10`: status with fault code, frequency and current.

Below the table you see every telegram as it goes over the line, with its meaning. Press **Pause** to read them in peace. Things to try:

- **Break the Modbus cable:** the drive trips by itself after 300 ms, and the PLC gives an alarm after one second.
- **Disturb the line:** some telegrams arrive damaged. The checksum finds them and they are thrown away.
- Ask for the wrong address, or for a register that does not exist.
- Choose 9600 baud and see how much longer one round takes.

The registers are numbered as in the drive's manual. On the line the number is one lower, as the Modbus standard says. Registers 1 to 8 of the drive, reading (03) and writing one register (06) are included.

## Change a ladder program

1. Click an element. The line above the ladder shows what you can change.
2. **+ Contact, + Compare, + Timer** and **+ Counter** add an element after the one you picked.
3. **+ Branch** puts a second way beside the picked element.
4. Click the number or the empty part of a rung to move it, delete it or give it one more output.
5. Press **Run** again to load the change. **Undo** or Ctrl + Z takes back a step.

New variables come from the list under the program. A variable with an address belongs to a wire; one without an address stays inside the PLC.

## Write text

**Text** shows the same program in Structured Text, the language of the standard IEC 61131-3. Press **Edit as text** to go on in text. The ladder does not follow changes in the text.

## Addresses

- `%IX0.0` to `%IX1.7`: 24 V inputs
- `%QX0.0` to `%QX1.7`: 24 V outputs
- `%IW0` to `%IW3`: analog inputs. 0–10 V reads as 0 to 10000, and 4–20 mA as 4000 to 20000.
- `%QW0` to `%QW3`: analog outputs. 0 to 10000 gives 0–10 V.
- `%IW4` to `%IW15` and `%QW4` to `%QW15`: words for Modbus.

## How it calculates

- The PLC works like a real one: read the inputs, run the program, write the outputs, again and again. You choose the scan time.
- Its clock is the simulated time, so timers are right to the millisecond at every speed.
- The machine is calculated every millisecond. An input must be steady for 3 ms before the PLC sees it.
- Modbus telegrams take their real time: 1 start, 8 data and 1 stop bit for each byte, the pauses of the standard, and 8 ms for the drive to answer, the longest time in its manual.
- The program itself takes no time. On a real PLC it takes a part of the scan.
- If one scan never ends, the watchdog stops the PLC and says so.

## What it is not

- The parts are real, but the motors, loads and pumps are simple models with example values. They are for learning and for testing the logic of a program, not for sizing a motor or a fuse.
- Apart from the Arduino Opta, it is a general PLC. It does not open project files from Siemens, Allen-Bradley or others, and it does not load programs into a real PLC.
- **It does not prove that a machine is safe.** Emergency stops and guards need certified safety parts and a check by a qualified person.
- Modbus works between the PLC and the simulated drive. It is not connected to real devices. Modbus TCP and MQTT are part of [PLC / SCADA projects](plc-scada.md).

## Your programs

Your programs are kept in your account, one for each machine. Use **Save** to keep one as a file too.

The programs are compiled with STruC++ 1.0.1-rc4 by Autonomy Logic, part of the OpenPLC project. Its licence is on the page of third-party licences.
