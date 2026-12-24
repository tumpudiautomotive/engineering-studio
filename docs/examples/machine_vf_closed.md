# Induction motor, closed-loop V/f

> Real parts, controlled by a program on an STM32F4 Discovery. Tested on 2026-12-24.

## What it is
Induction motor on an inverter with a fixed ratio of voltage to frequency. A tachometer closes the loop: the program raises the frequency until the shaft itself turns at 450 rpm, whatever the slip.

## How to use it
1. In the Studio choose **File > Examples > Motors and drives > Induction motor, closed-loop V/f**. An AI assistant uses `get_example` with the key `machine_vf_closed`.
2. Press **Run** and confirm that you trust the program. It simulates 65 ms and can take up to about 160 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Speed of Motor: 48.5 rad/s (43.3 to 52.4)
- Voltage at Motor, pin U: 114 V (-2.14 to 326)
- Voltage at Rs, pin P: 0.0216 V (-0.0814 to 0.169)

## Parts
28 parts: DC supply; MEAN WELL IRM-10-15 supply module; LM7812; TLV1117-33; STGIPN3H60-E inverter module; Marathon 056H17T2011 induction motor; maxon DCT 22 DC tachometer (118909); maxon RE 40 DC motor (148867); 8 resistors, 11 capacitors; STM32F4 Discovery.

## The program
Written in C. From its first lines:

```
Induction motor with constant V/f and speed feedback (PA2: tachometer, 0.52 V per 1000 rpm) on an STM32F4DISCOVERY (16 MHz HSI clock after reset).
TIM1: PA8/PA7 phase U, PA9/PB0 phase V, PA10/PB1 phase W, 2 kHz, 2 us dead time. The lower inputs of the module are active low.
PB12: shutdown input of the module.  PA1: bus voltage through a divider of 1:151.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
