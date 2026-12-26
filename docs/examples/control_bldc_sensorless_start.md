# BLDC sensorless start

> Real parts, controlled by a program on an STM32F4 Discovery. Tested on 2026-12-26.

## What it is
Starts a brushless motor without any sensor: the rotor is lined up first, then turned blindly faster and faster until the back-EMF is large enough to follow.

## How to use it
1. In the Studio choose **File > Examples > Motor control > BLDC sensorless start**. An AI assistant uses `get_example` with the key `control_bldc_sensorless_start`.
2. Press **Run** and confirm that you trust the program. It simulates 12 ms and can take up to about 155 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Speed of Motor: 176 rad/s (159 to 183)
- Current sensor signal (Amp, pin OUT): 1.71 V (1.56 to 1.95)
- Voltage at Motor, pin U: 8.46 V (-0.687 to 24.4)
- Voltage at CvU, pin P: 1.08 V (0.234 to 2.52)

## Parts
71 parts: IRLZ44N MOSFET × 6; 1N5819 × 6; LM5109B gate driver × 3; STPS1H100 × 3; Nanotec DB42S03 brushless motor × 2; DC supply; LM7812; TLV1117-33; TLV1117-50; INA240A1 current-sense amplifier; maxon DCT 22 DC tachometer (118909); 29 resistors, 15 capacitors; STM32F4 Discovery.

## The program
Written in C. From its first lines:

```
Brushless motor, six-step without sensors, on an STM32F4DISCOVERY (16 MHz HSI clock after reset).
TIM1 PA8, PA9, PA10: PWM of the upper transistors U, V, W, 20 kHz.  PB13, PB14, PB15: lower transistors U, V, W.
No Hall sensors.  PA2, PA3, PA4: phase voltages U, V, W through 68k/10k and 10 nF.
PA1: current in the common ground wire (INA240A1 on 5 mohm: 0.1 V per ampere around 1.65 V).
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
