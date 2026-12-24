# DFIG power

> Real parts, controlled by a program on an STM32F4 Discovery. Tested on 2026-12-24.

## What it is
Doubly-fed generator: a loop measures the power of the stator and moves the rotor current until 120 W flow to the mains.

## How to use it
1. In the Studio choose **File > Examples > Motor control > DFIG power**. An AI assistant uses `get_example` with the key `control_dfig_power`.
2. Press **Run** and confirm that you trust the program. It simulates 40 ms and can take up to about 235 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Speed of Motor: 108 rad/s
- Current sensor signal (AmpU, pin OUT): 1.57 V (1.52 to 1.59)
- Current sensor signal (AmpV, pin OUT): 1.44 V
- Current sensor signal (SenseU, pin VIOUT): 2.5 V (2.16 to 2.83)

## Parts
77 parts: IRLZ44N MOSFET × 6; 1N5819 × 6; LM5109B gate driver × 3; STPS1H100 × 3; INA240A1 current-sense amplifier × 2; ACS724-20AB isolated current sensor × 2; Three-phase AC power source; TLV1117-50; SZUDe36a slip-ring motor (1.5 kW); maxon DCT 22 DC tachometer (118909); TLE5501 angle sensor; MEAN WELL IRM-10-15 supply module; LM7812; TLV1117-33; 27 resistors, 19 capacitors; STM32F4 Discovery.

## The program
Written in C. From its first lines:

```
Stator power control: doubly fed machine, stator on the mains, rotor on this inverter, on an STM32F4DISCOVERY (16 MHz HSI clock after reset).
TIM1: PA8/PA7 leg U, PA9/PB0 leg V, PA10/PB1 leg W, 4 kHz, 250 ns dead time: the three slip rings.
PA1, PA4: currents of slip ring U and V (INA240A1 on 5 mohm: 0.1 V per ampere around 1.65 V).
PA2, PA3: sine and cosine of the shaft angle (TLE5501).
PA5, PA6: mains phases U and V, through 1 Mohm and 3.3 kohm around 1.65 V.  PC1, PC2: stator currents (ACS724, 0.1 V per ampere around 2.5 V).
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
