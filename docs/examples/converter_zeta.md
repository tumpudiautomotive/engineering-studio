# Zeta converter

> Real parts, controlled by a program on a NUCLEO-F401RE. Tested on 2026-12-26.

## What it is
24 V to 12 V, 1 A Zeta: high-side P-channel FQP27P06 with a transistor level shifter and a gate buffer, two 100 uH inductors. It is asynchronous: the Schottky diode D1 does the work of a second switch. Why: one gate signal is enough and no dead time is needed. The price is about 0.6 W in the diode, near 5 % of the 12 W output. A MOSFET in place of D1 would save most of that, but it needs a second gate signal and a dead time.

## How to use it
1. In the Studio choose **File > Examples > DC converters > Zeta converter**. An AI assistant uses `get_example` with the key `converter_zeta`.
2. Press **Run** and confirm that you trust the program. It simulates 12 ms and can take up to about 105 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Output voltage (Cout, pin P): 11.8 V
- Voltage at Q1, pin D: 1.21 V (-12.8 to 24)

## Parts
30 parts: DC supply; LM7812; TLV1117-33; PN2222A; 1N4742A; BC337; BC327; FQP27P06; SB360; 10 resistors, 8 capacitors, 2 inductors; NUCLEO-F401RE.

## The program
Written in C. From its first lines:

```
Zeta 24 V -> 12 V, 1 A, on a NUCLEO-F401RE (STM32F401RE, 16 MHz HSI clock after reset).
TIM1 CH1 on PA8 (D7) -> PN2222A level shifter -> BC337/BC327 gate buffer -> P-channel gate, 50 kHz. A bootstrap driver cannot be used: the switch node goes 12 V below ground.
TIM2 interrupts every 100 us: read the output through its divider on PA0 (A0), integral control with
feed-forward, active damping of the output filter (KD), and a 5 ms soft start.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
