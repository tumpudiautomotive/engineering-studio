# Induction motor, open-loop V/f

> Real parts, controlled by a program on an STM32F4 Discovery. Tested on 2026-12-26.

## What it is
Induction motor on an inverter with a fixed ratio of voltage to frequency and no speed feedback. With a load it settles below the 450 rpm of its field, because it needs slip to make torque.

## How to use it
1. In the Studio choose **File > Examples > Motors and drives > Induction motor, open-loop V/f**. An AI assistant uses `get_example` with the key `machine_vf`.
2. Press **Run** and confirm that you trust the program. It simulates 65 ms and can take up to about 135 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Speed of Motor: 41.6 rad/s (36.8 to 44.8)
- Voltage at Motor, pin U: 139 V (-2.5 to 323)
- Voltage at Rs, pin P: 0.0242 V (-0.14 to 0.163)

## Parts
26 parts: DC supply; MEAN WELL IRM-10-15 supply module; LM7812; TLV1117-33; STGIPN3H60-E inverter module; Marathon 056H17T2011 induction motor; maxon DCT 22 DC tachometer (118909); maxon RE 40 DC motor (148867); 7 resistors, 10 capacitors; STM32F4 Discovery.

## The program
Written in C. From its first lines:

```
Induction motor with constant V/f, open loop on an STM32F4DISCOVERY (16 MHz HSI clock after reset).
TIM1: PA8/PA7 phase U, PA9/PB0 phase V, PA10/PB1 phase W, 2 kHz, 2 us dead time. The lower inputs of the module are active low.
PB12: shutdown input of the module.  PA1: bus voltage through a divider of 1:151.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
