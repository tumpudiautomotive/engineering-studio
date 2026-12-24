# Linear PM measured force

> Real parts, controlled by a program on an STM32F4 Discovery. Tested on 2026-12-24.

## What it is
Linear motor that presses on a load cell, with a motor 10 % weaker than its datasheet says. The program reads the load cell and adds the current that is missing.

## How to use it
1. In the Studio choose **File > Examples > Motor control > Linear PM measured force**. An AI assistant uses `get_example` with the key `control_linear_pm_force_feedback`.
2. Press **Run** and confirm that you trust the program. It simulates 25 ms and can take up to about 275 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Voltage at Rforce, pin N: 2 V (1.96 to 2.03)
- Speed of Motor: -0.000618 m/s (-0.00333 to 0.0026)
- Current sensor signal (AmpU, pin OUT): 1.65 V
- Current sensor signal (AmpV, pin OUT): 1.94 V (1.92 to 1.97)

## Parts
70 parts: IRLZ44N MOSFET × 6; 1N5819 × 6; LM5109B gate driver × 3; STPS1H100 × 3; INA240A1 current-sense amplifier × 2; DC supply; LM7812; TLV1117-33; TLV1117-50; Schaeffler UPLplus-3P-30-60 linear motor; TLE5501 angle sensor; burster 8523-5100 load cell (100 N); INA240A4 current-sense amplifier; 21 resistors, 20 capacitors; STM32F4 Discovery.

## The program
Written in C. From its first lines:

```
Force control with feedback (PA5: load cell through an INA240A4, 15 mV per newton around 1.65 V): linear motor with sine-wave currents (field-oriented control), on an STM32F4DISCOVERY (16 MHz HSI clock after reset).
TIM1: PA8/PA7 leg U, PA9/PB0 leg V, PA10/PB1 leg W, 20 kHz, 250 ns dead time.
PA1, PA4: currents of phase U and V (INA240A1 on 5 mohm: 0.1 V per ampere around 1.65 V).
PA2, PA3: sine and cosine of the field of the magnet track (TLE5501), one turn per 30 mm.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
