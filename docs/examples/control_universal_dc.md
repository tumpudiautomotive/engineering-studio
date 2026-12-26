# Universal motor DC (PWM)

> Real parts, controlled by a program on an STM32F4 Discovery. Tested on 2026-12-26.

## What it is
Speed setting of a universal (series) motor on 24 V DC with one transistor that switches fast, and a freewheel diode that keeps the current flowing in the pauses.

## How to use it
1. In the Studio choose **File > Examples > Motor control > Universal motor DC (PWM)**. An AI assistant uses `get_example` with the key `control_universal_dc`.
2. Press **Run** and confirm that you trust the program. It simulates 150 ms and can take up to about 50 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Speed of Motor: 148 rad/s
- Current sensor signal (Amp, pin OUT): 1.89 V (1.87 to 1.91)
- Voltage at Q1, pin D: 10.8 V (0.133 to 24.7)

## Parts
22 parts: DC supply; LM7812; TLV1117-33; SX9525 universal motor (120 V, 1.5 kW); maxon RE 40 DC motor (148867); maxon DCT 22 DC tachometer (118909); INA240A1 current-sense amplifier; MBR1060; IRLZ44N MOSFET; 6 resistors, 6 capacitors; STM32F4 Discovery.

## The program
Written in C. From its first lines:

```
Speed control of a universal motor on DC, on an STM32F4DISCOVERY (16 MHz HSI clock after reset).
TIM1 PA8: IRLZ44N, 5 kHz.  PA1: tachometer, 0.52 V per 1000 rpm.  PA4: motor current (INA240A1 on 5 mohm: 0.1 V per ampere around 1.65 V).
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
