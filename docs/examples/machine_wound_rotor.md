# Slip-ring motor with rotor resistors

> Real parts. Nothing in this circuit needs a controller. Tested on 2026-12-24.

## What it is
Slip-ring motor on the mains with fixed resistors in the rotor circuit: more torque and less current at the start, but more slip when it runs.

## How to use it
1. In the Studio choose **File > Examples > Motors and drives > Slip-ring motor with rotor resistors**. An AI assistant uses `get_example` with the key `machine_wound_rotor`.
2. Press **Run**. It simulates 500 ms and can take up to about 10 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Select a part, change a value in **Properties**, and run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Speed of Motor: 86.7 rad/s (81.8 to 90.7)
- Voltage at Motor, pin RU: -0.272 V (-5.48 to 5.01)

## Parts
7 parts: Three-phase AC power source; SZUDe36a slip-ring motor (1.5 kW); maxon DCT 22 DC tachometer (118909); 4 resistors.

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
