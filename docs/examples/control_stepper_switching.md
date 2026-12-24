# Stepper switching

> Real parts, controlled by a program on an STM32F4 Discovery. Tested on 2026-12-24.

## What it is
Stepper motor in full steps, with the current held by fast switching instead of series resistors: the 24 V supply makes the current rise quickly.

## How to use it
1. In the Studio choose **File > Examples > Motor control > Stepper switching**. An AI assistant uses `get_example` with the key `control_stepper_switching`.
2. Press **Run** and confirm that you trust the program. It simulates 14 ms and can take up to about 225 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Speed of Motor: 5.53 rad/s (-3.49 to 13.4)
- Current sensor signal (AmpA, pin OUT): 1.6 V (1.49 to 1.83)
- Current sensor signal (AmpB, pin OUT): 1.49 V

## Parts
79 parts: IRLZ44N MOSFET × 8; 1N5819 × 8; LM5109B gate driver × 4; STPS1H100 × 4; INA240A1 current-sense amplifier × 2; DC supply; LM7812; TLV1117-33; Nanotec ST4118L1804-A stepper motor; maxon DCT 22 DC tachometer (118909); maxon RE 40 DC motor (148867); 28 resistors, 18 capacitors; STM32F4 Discovery.

## The program
Written in C. From its first lines:

```
Full steps, both windings on: stepper motor with controlled winding currents, on an STM32F4DISCOVERY (16 MHz HSI clock after reset).
One H-bridge per winding. One side switches at 20 kHz, the other side only gives the direction:
winding A: PA8/PA7 (TIM1 channel 1, 250 ns dead time) and PD2/PD3;  winding B: PA9/PB0 (channel 2) and PD4/PD5.
PA1, PA4: winding currents (INA240A1 on 5 mohm: 0.1 V per ampere around 1.65 V).
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
