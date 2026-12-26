# BLDC loaded sensorless startup

> Real parts, controlled by a program on an STM32F4 Discovery. Tested on 2026-12-26.

## What it is
Starts a brushless motor without any sensor while it carries three times the usual load: align, turn blindly faster and faster, then follow the back-EMF. Shows whether the start still succeeds.

## How to use it
1. In the Studio choose **File > Examples > Motor control > BLDC loaded sensorless startup**. An AI assistant uses `get_example` with the key `control_bldc_sensorless_loaded`.
2. Press **Run** and confirm that you trust the program. It simulates 12 ms and can take up to about 155 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Speed of Motor: 156 rad/s (143 to 164)
- Current sensor signal (Amp, pin OUT): 1.72 V (1.55 to 1.97)
- Voltage at Motor, pin U: 7.81 V (-0.691 to 24.4)
- Voltage at CvU, pin P: 0.992 V (0.192 to 2.54)

## Parts
71 parts: IRLZ44N MOSFET × 6; 1N5819 × 6; LM5109B gate driver × 3; STPS1H100 × 3; Nanotec DB42S03 brushless motor × 2; DC supply; LM7812; TLV1117-33; TLV1117-50; INA240A1 current-sense amplifier; maxon DCT 22 DC tachometer (118909); 29 resistors, 15 capacitors; STM32F4 Discovery.

## The program
Written in C. From its first lines:

```
Brushless motor, six-step without sensors, with three times the load, on an STM32F4DISCOVERY (16 MHz HSI clock after reset).
TIM1 PA8, PA9, PA10: PWM of the upper transistors U, V, W, 20 kHz.  PB13, PB14, PB15: lower transistors U, V, W.
No Hall sensors.  PA2, PA3, PA4: phase voltages U, V, W through 68k/10k and 10 nF.
PA1: current in the common ground wire (INA240A1 on 5 mohm: 0.1 V per ampere around 1.65 V).
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
