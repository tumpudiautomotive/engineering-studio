# Induction motor terminal voltage observer

> Real parts, controlled by a program on an STM32F4 Discovery. Tested on 2026-12-26.

## What it is
Induction motor control that finds the angle of the flux from the voltages and currents of the stator, not from the slip. It does not depend on the rotor resistance, which changes with heat.

## How to use it
1. In the Studio choose **File > Examples > Motor control > Induction motor terminal voltage observer**. An AI assistant uses `get_example` with the key `control_im_voltage_observer`.
2. Press **Run** and confirm that you trust the program. It simulates 45 ms and can take up to about 205 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Speed of Motor: 27 rad/s (19.5 to 29.9)
- Current sensor signal (SenseU, pin VIOUT): 2.47 V (2.41 to 2.51)
- Current sensor signal (SenseV, pin VIOUT): 2.66 V (2.58 to 2.82)

## Parts
35 parts: ACS724-20AB isolated current sensor × 2; DC supply; MEAN WELL IRM-10-15 supply module; LM7812; TLV1117-33; STGIPN3H60-E inverter module; Marathon 056H17T2011 induction motor; maxon DCT 22 DC tachometer (118909); maxon RE 40 DC motor (148867); TLV1117-50; TLE5501 angle sensor; 7 resistors, 15 capacitors; STM32F4 Discovery.

## The program
Written in C. From its first lines:

```
Speed control with a voltage-model flux observer: induction motor, field-oriented control, on an STM32F4DISCOVERY (16 MHz HSI clock after reset).
TIM1: PA8/PA7 phase U, PA9/PB0 phase V, PA10/PB1 phase W, 4 kHz, 2 us dead time. The lower inputs of the module are active low.
PB12: shutdown input of the module.  PA1: bus voltage through a divider of 1:151.
PA2, PA3: sine and cosine of the shaft angle (TLE5501).  PA4, PA5: currents of phase U and V (ACS724, 0.1 V per ampere around 2.5 V).
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
