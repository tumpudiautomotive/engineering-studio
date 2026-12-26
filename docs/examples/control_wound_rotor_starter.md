# Wound rotor starter

> Real parts, controlled by a program on an STM32F4 Discovery. Tested on 2026-12-26.

## What it is
Starts a slip-ring motor with resistors in the rotor circuit. The program measures the speed and takes out the two sets of resistors one after the other with relays.

## How to use it
1. In the Studio choose **File > Examples > Motor control > Wound rotor starter**. An AI assistant uses `get_example` with the key `control_wound_rotor_starter`.
2. Press **Run** and confirm that you trust the program. It simulates 500 ms and can take up to about 25 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Speed of Motor: 88.2 rad/s (74.9 to 97.2)
- Voltage at Motor, pin RU: -0.0475 V (-3.7 to 0.703)
- Voltage at K1, pin COILN: 0.0097 V
- Voltage at K2, pin COILN: 0.00949 V (0.00747 to 0.0097)

## Parts
29 parts: Omron G7L-2A-TUB relay (12 V DC) × 2; 1N4007 × 2; IRLZ44N MOSFET × 2; Three-phase AC power source; MEAN WELL IRM-10-15 supply module; LM7812; TLV1117-33; SZUDe36a slip-ring motor (1.5 kW); maxon DCT 22 DC tachometer (118909); 12 resistors, 4 capacitors; STM32F4 Discovery.

## The program
Written in C. From its first lines:

```
Rotor resistance starter for a slip-ring motor, on an STM32F4DISCOVERY.
PA1: tachometer, 0.52 V per 1000 rpm.  PB13, PB14: relays that take out the first and then the second set of resistors.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
