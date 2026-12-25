# Real parts first

> This rule comes before everything else in the Studio. The Studio is a prototyping help: a circuit you draw here should be one you can buy the parts for and build.

## The order of choice
1. **A real part from the Component Library.** A part number (IRFZ44N, LM5109B, 1N5819), a maker's model, a rated part, or a board such as an Arduino.
2. **If the library has no such part: make it from its datasheet.** Design > Make a part… reads the datasheet PDF (MOSFET, transistor, IGBT, diode, zener) and makes the part from its ratings. A maker's SPICE model can be imported too.
3. **Only if neither is possible: an ideal block.** Write on it why no real part fits.

## What an ideal block is
A mathematical stand-in, not a part: function generators (PWM source, sine, step, ramp), voltage or current sources set by a signal, averaged converters, control maths (PI, gain, filters), and sensor or actuator models with no part number.
They are hidden in the Component Library. The switch "Show ideal blocks" at the bottom of the library shows them. The design check lists every ideal block in a circuit.

## Common cases
- **PWM:** a microcontroller board running your program (Arduino, ESP32, STM32, Raspberry Pi Pico) or a PWM controller IC. Not a PWM signal block.
- **MOSFET gates:** a gate driver IC (for example the half-bridge gate driver or LM5109B) with its 12 V bias supply, and a bootstrap diode and capacitor for a high-side MOSFET. Not a signal-driven voltage source.
- **Measuring:** voltage and current sensors used as meters are instruments, not hardware: use them freely.
- **Your own model:** code blocks and custom parts are your model of a part: allowed, and shown as such.

## The AI assistant follows the same rule
Its part search leaves ideal blocks out. It may place one only with a reason (ideal_because), and it can make parts from a datasheet (part_from_datasheet).
The [ready examples](tested-examples.md) follow the rule too: all 119 are built from real parts, and wherever something is controlled, a program on a real microcontroller board does it.

## Microcontroller as a chip on your board
An Arduino Uno or Nano in the schematic can go on the PCB as the bare ATmega328P chip instead of the whole board: select it in the PCB view, then Properties > Fit as > Only the chip. The 16 MHz crystal, its two 22 pF capacitors, the decoupling capacitors, the reset resistor, an ISP programming header and a 5 V input are added for you. An ATtiny85 is always fitted as the chip.
