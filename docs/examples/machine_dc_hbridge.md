# DC motor on an H-bridge

> Real parts, controlled by a program on an STM32F4 Discovery. Tested on 2026-12-26.

## What it is
Torque control of a DC motor: an H-bridge drives the motor for 8 ms and then brakes it, both at 6 A.

## How to use it
1. In the Studio choose **File > Examples > Motors and drives > DC motor on an H-bridge**. An AI assistant uses `get_example` with the key `machine_dc_hbridge`.
2. Press **Run** and confirm that you trust the program. It simulates 12 ms and can take up to about 140 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Speed of Motor: 31 rad/s (20 to 39.3)
- Current sensor signal (Amp, pin OUT): 1.06 V (0.986 to 1.2)
- Voltage at Motor, pin P: 11.6 V (0.159 to 24.8)

## Parts
49 parts: IRLZ44N MOSFET × 4; 1N5819 × 4; LM5109B gate driver × 2; STPS1H100 × 2; maxon RE 40 DC motor (148867) × 2; DC supply; LM7812; TLV1117-33; INA240A1 current-sense amplifier; maxon DCT 22 DC tachometer (118909); TLE5501 angle sensor; burster 8661-5001 torque sensor (1 N m); 16 resistors, 11 capacitors; STM32F4 Discovery.

## The program
Written in C. From its first lines:

```
DC motor torque control, drive and then brake on an STM32F4DISCOVERY (16 MHz HSI clock after reset).
TIM1: PA8/PA7 drive bridge leg A, PA9/PB0 leg B, 20 kHz, 250 ns dead time.
PA1: motor current (INA240A1 on 5 mohm: 0.1 V per ampere around 1.65 V).
PA2, PA3: sine and cosine of the shaft angle (TLE5501).
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
