# Linear induction measured force

> Real parts, controlled by a program on an STM32F4 Discovery. Tested on 2026-12-24.

## What it is
Linear induction motor that presses on a load cell, with a larger air gap than the program believes: the magnetising inductance and the force are 12 % lower. The program reads the load cell and adds what is missing.

## How to use it
1. In the Studio choose **File > Examples > Motor control > Linear induction measured force**. An AI assistant uses `get_example` with the key `control_linear_induction_force_feedback`.
2. Press **Run** and confirm that you trust the program. It simulates 42 ms and can take up to about 210 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Speed of Motor: 0 m/s (0 to 0.000823)
- Voltage at Rforce, pin N: 2.1 V
- Current sensor signal (SenseU, pin VIOUT): 2.42 V (2.26 to 2.62)
- Current sensor signal (SenseV, pin VIOUT): 2.37 V (2.25 to 2.57)

## Parts
36 parts: ACS724-20AB isolated current sensor × 2; DC supply; MEAN WELL IRM-10-15 supply module; LM7812; TLV1117-33; STGIPN3H60-E inverter module; Linear induction motor (Shiri and Shoulaie, 220 V); TLV1117-50; TLE5501 angle sensor; burster 8523-5100 load cell (100 N); INA240A4 current-sense amplifier; 6 resistors, 17 capacitors; STM32F4 Discovery.

## The program
Written in C. From its first lines:

```
Force control with feedback (PA6: load cell through an INA240A4, 15 mV per newton around 1.65 V): linear induction motor, field-oriented control, on an STM32F4DISCOVERY (16 MHz HSI clock after reset).
TIM1: PA8/PA7 phase U, PA9/PB0 phase V, PA10/PB1 phase W, 4 kHz, 2 us dead time. The lower inputs of the module are active low.
PB12: shutdown input of the module.  PA1: bus voltage through a divider of 1:151.
PA2, PA3: sine and cosine of the track (TLE5501), one turn per 99 mm, the length of one pole pair.  PA4, PA5: currents of phase U and V (ACS724, 0.1 V per ampere around 2.5 V).
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
