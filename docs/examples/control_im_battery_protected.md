# Induction protected battery regeneration

> Real parts, controlled by a program on an STM32F4 Discovery. Tested on 2026-12-26.

## What it is
Induction motor that brakes into a battery until the cells reach 60 degrees. Then a brake resistor takes the energy instead: the motor keeps braking, but the battery is no longer charged.

## How to use it
1. In the Studio choose **File > Examples > Motor control > Induction protected battery regeneration**. An AI assistant uses `get_example` with the key `control_im_battery_protected`.
2. Press **Run** and confirm that you trust the program. It simulates 40 ms and can take up to about 225 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Speed of Motor: 135 rad/s (127 to 143)
- Current sensor signal (SensePack, pin VIOUT): 2.52 V (2.47 to 2.56)
- Voltage at Cbus, pin P: 309 V
- Voltage at Rgb, pin P: 12 V

## Parts
40 parts: ACS724-20AB isolated current sensor × 3; Battery pack of Molicel INR-18650-P28A cells; MEAN WELL IRM-10-15 supply module; LM7812; TLV1117-33; STGIPN3H60-E inverter module; Marathon 056H17T2011 induction motor; TLV1117-50; TLE5501 angle sensor; LM5109B gate driver; IRF840; Piecewise-linear voltage ramp; LM35DZ temperature sensor; 7 resistors, 17 capacitors; STM32F4 Discovery.

## The program
Written in C. From its first lines:

```
Braking with a guarded battery: induction motor, field-oriented control, on an STM32F4DISCOVERY (16 MHz HSI clock after reset).
TIM1: PA8/PA7 phase U, PA9/PB0 phase V, PA10/PB1 phase W, 4 kHz, 2 us dead time. The lower inputs of the module are active low.
PB12: shutdown input of the module.  PA1: bus voltage through a divider of 1:151.
PA2, PA3: sine and cosine of the shaft angle (TLE5501).  PA4, PA5: currents of phase U and V (ACS724, 0.1 V per ampere around 2.5 V).
PC0: state of charge from the battery monitor, 1 V = full.  PC1: battery current (ACS724).
PC2: temperature of the cells (LM35).  PB13: brake resistor.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
