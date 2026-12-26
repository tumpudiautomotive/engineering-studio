# V/f drive on three-phase mains

> Real parts, controlled by a program on an STM32F4 Discovery. Tested on 2026-12-26.

## What it is
Induction motor on an inverter fed from three-phase mains through a rectifier. Voltage and frequency rise together (constant V/f); the bus ripple is much smaller than with one phase.

## How to use it
1. In the Studio choose **File > Examples > Motors and drives > V/f drive on three-phase mains**. An AI assistant uses `get_example` with the key `vfd_three`.
2. Press **Run** and confirm that you trust the program. It simulates 50 ms and can take up to about 155 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Speed of Motor: 30.6 rad/s (20.3 to 38.1)
- Voltage at Motor, pin U: 207 V (-2.78 to 310)
- Voltage at Rs, pin P: 0.0728 V (-0.297 to 0.352)

## Parts
41 parts: MUR460 × 6; Three-phase AC power source; MEAN WELL IRM-10-15 supply module; LM7812; TLV1117-33; STGIPN3H60-E inverter module; Marathon 056H17T2011 induction motor; maxon DCT 22 DC tachometer (118909); maxon RE 40 DC motor (148867); 13 resistors, 13 capacitors; STM32F4 Discovery.

## The program
Written in C. From its first lines:

```
Induction motor with constant V/f on three-phase mains on an STM32F4DISCOVERY (16 MHz HSI clock after reset).
TIM1: PA8/PA7 phase U, PA9/PB0 phase V, PA10/PB1 phase W, 2 kHz, 2 us dead time. The lower inputs of the module are active low.
PB12: shutdown input of the module.  PA1: bus voltage through a divider of 1:151.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
