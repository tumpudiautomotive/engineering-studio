# SEPIC converter

> Real parts, controlled by a program on a NUCLEO-F401RE. Tested on 2026-12-26.

## What it is
24 V to 12 V, 1 A SEPIC: low-side IRLZ44N, two 100 uH inductors, 10 uF coupling capacitor, Schottky diode. It is asynchronous: the Schottky diode D1 does the work of a second switch. Why: one low-side gate signal is enough and no dead time is needed. The price is about 0.6 W in the diode, near 5 % of the 12 W output. A MOSFET in place of D1 would save most of that, but it sits at the output side, so it needs a high-side gate drive.

## How to use it
1. In the Studio choose **File > Examples > DC converters > SEPIC converter**. An AI assistant uses `get_example` with the key `converter_sepic`.
2. Press **Run** and confirm that you trust the program. It simulates 12 ms and can take up to about 60 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Output voltage (Cout, pin P): 11.7 V (11.5 to 12.1)
- Voltage at Q2, pin D: 22.2 V (-0.482 to 37.9)

## Parts
23 parts: DC supply; LM7812; TLV1117-33; LM5109B gate driver; IRLZ44N MOSFET; SB360; 6 resistors, 8 capacitors, 2 inductors; NUCLEO-F401RE.

## The program
Written in C. From its first lines:

```
SEPIC 24 V -> 12 V, 1 A, on a NUCLEO-F401RE (STM32F401RE, 16 MHz HSI clock after reset).
TIM1 CH1 on PA8 (D7) -> LM5109B LI (low side), 50 kHz. The switch sees input + output = 36 V.
TIM2 interrupts every 100 us: read the output through its divider on PA0 (A0), integral control with
feed-forward, active damping of the output filter (KD), and a 5 ms soft start.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
