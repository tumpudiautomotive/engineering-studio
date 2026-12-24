# Stepper motor, full steps

> Real parts, controlled by a program on an STM32F4 Discovery. Tested on 2026-12-24.

## What it is
Moves a stepper motor ten full steps of 1.8 degrees and then holds it. Two H-bridges switch both windings from an STM32 board.

## How to use it
1. In the Studio choose **File > Examples > Motors and drives > Stepper motor, full steps**. An AI assistant uses `get_example` with the key `machine_stepper`.
2. Press **Run** and confirm that you trust the program. It simulates 160 ms and can take up to about 35 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Speed of Motor: 0.0364 rad/s (-2.49 to 2.36)
- Voltage at Motor, pin AP: 8.9 V (8.62 to 9.09)
- Voltage at Motor, pin BP: 8.9 V (8.6 to 9.21)

## Parts
68 parts: IRLZ44N MOSFET × 8; 1N5819 × 8; LM5109B gate driver × 4; STPS1H100 × 4; DC supply; TLV1117-33; Nanotec ST4118L1804-A stepper motor; maxon DCT 22 DC tachometer (118909); maxon RE 40 DC motor (148867); 28 resistors, 10 capacitors; STM32F4 Discovery.

## The program
Written in C. From its first lines:

```
Stepper motor, full steps with both phases on, on an STM32F4DISCOVERY.
One H-bridge per phase.  PD0/PD1: upper and lower transistor of A+, PD2/PD3: A-, PD4/PD5: B+, PD6/PD7: B-.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
