# Linear PM position

> Real parts, controlled by a program on an STM32F4 Discovery. Tested on 2026-12-26.

## What it is
Linear motor with magnets that moves its slide 5 mm and holds it there. The wanted speed falls with the root of the way that is left, so the motor brakes just hard enough.

## How to use it
1. In the Studio choose **File > Examples > Motor control > Linear PM position**. An AI assistant uses `get_example` with the key `control_linear_pm_position`.
2. Press **Run** and confirm that you trust the program. It simulates 20 ms and can take up to about 175 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Speed of Motor: -0.012 m/s (-0.0253 to 0)
- Current sensor signal (AmpU, pin OUT): 1.64 V
- Current sensor signal (AmpV, pin OUT): 1.66 V

## Parts
65 parts: IRLZ44N MOSFET × 6; 1N5819 × 6; LM5109B gate driver × 3; STPS1H100 × 3; INA240A1 current-sense amplifier × 2; DC supply; LM7812; TLV1117-33; TLV1117-50; Schaeffler UPLplus-3P-30-60 linear motor; TLE5501 angle sensor; 20 resistors, 18 capacitors; STM32F4 Discovery.

## The program
Written in C. From its first lines:

```
Position control: linear motor with sine-wave currents (field-oriented control), on an STM32F4DISCOVERY (16 MHz HSI clock after reset).
TIM1: PA8/PA7 leg U, PA9/PB0 leg V, PA10/PB1 leg W, 20 kHz, 250 ns dead time.
PA1, PA4: currents of phase U and V (INA240A1 on 5 mohm: 0.1 V per ampere around 1.65 V).
PA2, PA3: sine and cosine of the field of the magnet track (TLE5501), one turn per 30 mm.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
