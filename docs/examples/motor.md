# DC motor with a switched load

> Real parts, controlled by a program on an STM32F4 Discovery. Tested on 2026-12-24.

## What it is
A maxon RE 40 motor turns a second one that works as a generator. An STM32 board watches the tachometer and switches a second load resistor on once the motor is up to speed, so you see how a load step lowers the speed.

## How to use it
1. In the Studio choose **File > Examples > Motors and drives > DC motor with a switched load**. An AI assistant uses `get_example` with the key `motor`.
2. Press **Run** and confirm that you trust the program. It simulates 80 ms and can take up to about 20 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Speed of Motor: 356 rad/s
- Torque sensor signal (Torque, pin OUT): 1.24 V (0.708 to 1.78)
- Voltage at Q1, pin G: 3.3 V

## Parts
22 parts: maxon RE 40 DC motor (148867) × 2; DC supply; TLV1117-33; INA240A1 current-sense amplifier; burster 8661-5001 torque sensor (1 N m); maxon DCT 22 DC tachometer (118909); IRLZ44N MOSFET; 9 resistors, 4 capacitors; STM32F4 Discovery.

## The program
Written in C. From its first lines:

```
Load step on a running DC motor, on an STM32F4DISCOVERY.
PA1: tachometer, 0.52 V per 1000 rpm.  PB13: gate of the IRLZ44N that connects the second load resistor.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
