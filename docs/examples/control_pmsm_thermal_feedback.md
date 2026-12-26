# PMSM thermal feedback

> Real parts, controlled by a program on an STM32F4 Discovery. Tested on 2026-12-26.

## What it is
Full current heats the winding of a brushless motor. From 80 degrees the program takes the current down step by step, and above 98 it switches the motor off. The winding settles near 87 degrees with half the current. The heating is set 1000 times faster than in the real motor: 8 ms show what takes 8 s.

## How to use it
1. In the Studio choose **File > Examples > Motor control > PMSM thermal feedback**. An AI assistant uses `get_example` with the key `control_pmsm_thermal_feedback`.
2. Press **Run** and confirm that you trust the program. It simulates 8 ms and can take up to about 200 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Speed of Motor: 40.2 rad/s (35.3 to 45)
- Current sensor signal (AmpU, pin OUT): 1.42 V (1.38 to 1.46)
- Current sensor signal (AmpV, pin OUT): 1.88 V (1.8 to 1.95)
- Temperature sensor signal (Winding, pin VOUT): 0.865 V

## Parts
72 parts: IRLZ44N MOSFET × 6; 1N5819 × 6; LM5109B gate driver × 3; STPS1H100 × 3; INA240A1 current-sense amplifier × 2; DC supply; LM7812; TLV1117-33; TLV1117-50; maxon EC 45 flat brushless motor, 24 V (251601); Nanotec DB42S03 brushless motor; maxon DCT 22 DC tachometer (118909); TLE5501 angle sensor; LM35DZ temperature sensor; 24 resistors, 18 capacitors; STM32F4 Discovery.

## The program
Written in C. From its first lines:

```
Torque control with temperature protection: brushless motor with sine-wave currents (field-oriented control), on an STM32F4DISCOVERY (16 MHz HSI clock after reset).
TIM1: PA8/PA7 leg U, PA9/PB0 leg V, PA10/PB1 leg W, 20 kHz, 250 ns dead time.
PA1, PA4: currents of phase U and V (INA240A1 on 5 mohm: 0.1 V per ampere around 1.65 V).
PA2, PA3: sine and cosine of the shaft angle (TLE5501).
PC0: temperature of the winding (LM35).
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
