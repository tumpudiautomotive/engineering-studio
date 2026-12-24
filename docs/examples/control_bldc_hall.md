# Hall six-step BLDC switching

> Real parts, controlled by a program on an STM32F4 Discovery. Tested on 2026-12-24.

## What it is
Nanotec DB42S03 on a three-phase bridge of six IRLZ44N: six-step commutation from the Hall sensors, speed and current control.

## How to use it
1. In the Studio choose **File > Examples > Motor control > Hall six-step BLDC switching**. An AI assistant uses `get_example` with the key `control_bldc_hall`.
2. Press **Run** and confirm that you trust the program. It simulates 12 ms and can take up to about 140 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Speed of Motor: 189 rad/s (181 to 194)
- Current sensor signal (Amp, pin OUT): 1.69 V (1.56 to 1.79)
- Voltage at Motor, pin U: 8.34 V (-0.645 to 24.5)
- Voltage at Motor, pin H1: 0.275 V (0 to 4.8)

## Parts
68 parts: IRLZ44N MOSFET × 6; 1N5819 × 6; LM5109B gate driver × 3; STPS1H100 × 3; Nanotec DB42S03 brushless motor × 2; DC supply; LM7812; TLV1117-33; TLV1117-50; INA240A1 current-sense amplifier; maxon DCT 22 DC tachometer (118909); 29 resistors, 12 capacitors; STM32F4 Discovery.

## The program
Written in C. From its first lines:

```
Brushless motor, six-step from the Hall sensors, on an STM32F4DISCOVERY (16 MHz HSI clock after reset).
TIM1 PA8, PA9, PA10: PWM of the upper transistors U, V, W, 20 kHz.  PB13, PB14, PB15: lower transistors U, V, W.
PC6, PC7, PC8: Hall H1, H2, H3.  PA1: current in the common ground wire (INA240A1 on 5 mohm: 0.1 V per ampere around 1.65 V).
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
