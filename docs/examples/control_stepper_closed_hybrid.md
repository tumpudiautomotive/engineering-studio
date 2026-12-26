# Closed-loop hybrid stepper

> Real parts, controlled by a program on an STM32F4 Discovery. Tested on 2026-12-26.

## What it is
A hybrid stepper motor turns to a target angle and holds it. An angle sensor closes the loop: the currents always stand across the rotor, so it cannot lose steps.

## How to use it
1. In the Studio choose **File > Examples > Motor control > Closed-loop hybrid stepper**. An AI assistant uses `get_example` with the key `control_stepper_closed_hybrid`.
2. Press **Run** and confirm that you trust the program. It simulates 14 ms and can take up to about 255 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Speed of Motor: 6.37 rad/s (3.56 to 10.8)
- Current sensor signal (AmpA, pin OUT): 1.66 V (1.65 to 1.69)
- Current sensor signal (AmpB, pin OUT): 1.66 V

## Parts
82 parts: IRLZ44N MOSFET × 8; 1N5819 × 8; LM5109B gate driver × 4; STPS1H100 × 4; INA240A1 current-sense amplifier × 2; DC supply; LM7812; TLV1117-33; Nanotec ST4118L1804-A stepper motor; maxon DCT 22 DC tachometer (118909); maxon RE 40 DC motor (148867); TLE5501 angle sensor; 28 resistors, 20 capacitors; STM32F4 Discovery.

## The program
Written in C. From its first lines:

```
Closed-loop position servo: stepper motor with controlled winding currents, on an STM32F4DISCOVERY (16 MHz HSI clock after reset).
One H-bridge per winding. One side switches at 20 kHz, the other side only gives the direction:
winding A: PA8/PA7 (TIM1 channel 1, 250 ns dead time) and PD2/PD3;  winding B: PA9/PB0 (channel 2) and PD4/PD5.
PA1, PA4: winding currents (INA240A1 on 5 mohm: 0.1 V per ampere around 1.65 V).
PA2, PA3: sine and cosine of the shaft angle (TLE5501).
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
