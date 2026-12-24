# DC position servo

> Real parts, controlled by a program on an STM32F4 Discovery. Tested on 2026-12-24.

## What it is
Position control of a DC motor: a position loop around a speed loop around a current loop. The shaft turns 20 degrees and holds.

## How to use it
1. In the Studio choose **File > Examples > Motor control > DC position servo**. An AI assistant uses `get_example` with the key `control_dc_position_servo`.
2. Press **Run** and confirm that you trust the program. It simulates 12 ms and can take up to about 150 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Speed of Motor: 3.38 rad/s (1.59 to 5.27)
- Current sensor signal (Amp, pin OUT): 1.59 V (1.51 to 1.63)
- Voltage at Motor, pin P: 12 V (0.00854 to 24.6)

## Parts
45 parts: IRLZ44N MOSFET × 4; 1N5819 × 4; LM5109B gate driver × 2; STPS1H100 × 2; DC supply; LM7812; TLV1117-33; INA240A1 current-sense amplifier; maxon RE 40 DC motor (148867); maxon DCT 22 DC tachometer (118909); TLE5501 angle sensor; 14 resistors, 11 capacitors; STM32F4 Discovery.

## The program
Written in C. From its first lines:

```
DC motor position servo on an STM32F4DISCOVERY (16 MHz HSI clock after reset).
TIM1: PA8/PA7 drive bridge leg A, PA9/PB0 leg B, 20 kHz, 250 ns dead time.
PA1: motor current (INA240A1 on 5 mohm: 0.1 V per ampere around 1.65 V).
PA2, PA3: sine and cosine of the shaft angle (TLE5501).
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
