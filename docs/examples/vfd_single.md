# V/f drive on single-phase mains

> Real parts, controlled by a program on an STM32F4 Discovery. Tested on 2026-12-26.

## What it is
Induction motor on an inverter fed from single-phase mains through a rectifier. Voltage and frequency rise together (constant V/f); the bus voltage shows the ripple of single-phase mains.

## How to use it
1. In the Studio choose **File > Examples > Motors and drives > V/f drive on single-phase mains**. An AI assistant uses `get_example` with the key `vfd_single`.
2. Press **Run** and confirm that you trust the program. It simulates 50 ms and can take up to about 155 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Speed of Motor: 30.7 rad/s (20.4 to 38.2)
- Voltage at Motor, pin U: 189 V (-2.68 to 301)
- Voltage at Rs, pin P: 0.0834 V (-0.276 to 0.347)

## Parts
35 parts: MUR460 × 4; AC power source; MEAN WELL IRM-10-15 supply module; LM7812; TLV1117-33; STGIPN3H60-E inverter module; Marathon 056H17T2011 induction motor; maxon DCT 22 DC tachometer (118909); maxon RE 40 DC motor (148867); 10 resistors, 12 capacitors; STM32F4 Discovery.

## The program
Written in C. From its first lines:

```
Induction motor with constant V/f on single-phase mains on an STM32F4DISCOVERY (16 MHz HSI clock after reset).
TIM1: PA8/PA7 phase U, PA9/PB0 phase V, PA10/PB1 phase W, 2 kHz, 2 us dead time. The lower inputs of the module are active low.
PB12: shutdown input of the module.  PA1: bus voltage through a divider of 1:151.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
