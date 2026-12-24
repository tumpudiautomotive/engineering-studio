# IPMSM torque / field weakening

> Real parts, controlled by a program on an STM32F4 Discovery. Tested on 2026-12-24.

## What it is
Torque control of a motor with interior magnets near its top speed: it already turns at 42 rad/s. Full torque first, then more current against the magnets, so that the speed can go beyond what 24 V allows.

## How to use it
1. In the Studio choose **File > Examples > Motor control > IPMSM torque / field weakening**. An AI assistant uses `get_example` with the key `control_pmsm_ip_torque`.
2. Press **Run** and confirm that you trust the program. It simulates 16 ms and can take up to about 150 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Speed of Motor: 44.3 rad/s (43.6 to 45)
- Current sensor signal (AmpU, pin OUT): 1.61 V (1.54 to 1.69)
- Current sensor signal (AmpV, pin OUT): 1.43 V (1.39 to 1.48)

## Parts
71 parts: IRLZ44N MOSFET × 6; 1N5819 × 6; LM5109B gate driver × 3; STPS1H100 × 3; INA240A1 current-sense amplifier × 2; DC supply; LM7812; TLV1117-33; TLV1117-50; Magnetic BLQ-40 interior-magnet motor; Nanotec DB42S03 brushless motor; maxon DCT 22 DC tachometer (118909); TLE5501 angle sensor; 24 resistors, 18 capacitors; STM32F4 Discovery.

## The program
Written in C. From its first lines:

```
Torque control with field weakening of a motor with interior magnets: brushless motor with sine-wave currents (field-oriented control), on an STM32F4DISCOVERY (16 MHz HSI clock after reset).
TIM1: PA8/PA7 leg U, PA9/PB0 leg V, PA10/PB1 leg W, 20 kHz, 250 ns dead time.
PA1, PA4: currents of phase U and V (INA240A1 on 5 mohm: 0.1 V per ampere around 1.65 V).
PA2, PA3: sine and cosine of the shaft angle (TLE5501).
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
