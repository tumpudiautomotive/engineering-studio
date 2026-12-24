# Induction field weakening torque feedback

> Real parts, controlled by a program on an STM32F4 Discovery. Tested on 2026-12-24.

## What it is
Induction motor above its rated speed: a control loop watches the motor voltage and lowers the flux just as far as needed, instead of a fixed 1 / speed rule.

## How to use it
1. In the Studio choose **File > Examples > Motor control > Induction field weakening torque feedback**. An AI assistant uses `get_example` with the key `control_im_field_weakening_feedback`.
2. Press **Run** and confirm that you trust the program. It simulates 60 ms and can take up to about 285 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Speed of Motor: 54.2 rad/s (44.1 to 59)
- Current sensor signal (SenseU, pin VIOUT): 2.45 V (2.25 to 2.62)
- Current sensor signal (SenseV, pin VIOUT): 2.41 V (2.25 to 2.6)

## Parts
35 parts: ACS724-20AB isolated current sensor × 2; DC supply; MEAN WELL IRM-10-15 supply module; LM7812; TLV1117-33; STGIPN3H60-E inverter module; Marathon 056H17T2011 induction motor; maxon DCT 22 DC tachometer (118909); maxon RE 40 DC motor (148867); TLV1117-50; TLE5501 angle sensor; 7 resistors, 15 capacitors; STM32F4 Discovery.

## The program
Written in C. From its first lines:

```
High speed: a loop on the motor voltage sets the flux: induction motor, field-oriented control, on an STM32F4DISCOVERY (16 MHz HSI clock after reset).
TIM1: PA8/PA7 phase U, PA9/PB0 phase V, PA10/PB1 phase W, 4 kHz, 2 us dead time. The lower inputs of the module are active low.
PB12: shutdown input of the module.  PA1: bus voltage through a divider of 1:151.
PA2, PA3: sine and cosine of the shaft angle (TLE5501).  PA4, PA5: currents of phase U and V (ACS724, 0.1 V per ampere around 2.5 V).
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
