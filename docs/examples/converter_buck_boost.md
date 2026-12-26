# Inverting buck-boost converter

> Real parts, controlled by a program on a NUCLEO-F401RE. Tested on 2026-12-26.

## What it is
24 V to -12 V, 1 A inverting buck-boost: high-side P-channel FQP27P06 with a transistor level shifter and a gate buffer, 100 uH inductor to ground, Schottky diode. It is asynchronous: the Schottky diode D1 does the work of a second switch. Why: one gate signal is enough and no dead time is needed. The price is about 0.6 W in the diode, near 5 % of the 12 W output. A MOSFET in place of D1 would save most of that, but its source sits at the negative output, so it needs a gate drive that follows that voltage.

## How to use it
1. In the Studio choose **File > Examples > DC converters > Inverting buck-boost converter**. An AI assistant uses `get_example` with the key `converter_buck_boost`.
2. Press **Run** and confirm that you trust the program. It simulates 12 ms and can take up to about 90 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Voltage at Cout, pin N: -12 V (-12.3 to -11.8)
- Voltage at Q1, pin D: 0.488 V (-12.9 to 24)

## Parts
28 parts: DC supply; LM7812; TLV1117-33; PN2222A; 1N4742A; BC337; BC327; FQP27P06; SB360; 10 resistors, 7 capacitors, 1 inductor; NUCLEO-F401RE.

## The program
Written in C. From its first lines:

```
Inverting buck-boost 24 V -> -12 V, 1 A, on a NUCLEO-F401RE (STM32F401RE, 16 MHz HSI clock after reset).
TIM1 CH1 on PA8 (D7) -> PN2222A level shifter -> BC337/BC327 gate buffer -> P-channel gate, 50 kHz. The output is negative: its divider is referred to 3.3 V.
TIM2 interrupts every 100 us: read the output through its divider on PA0 (A0), integral control with
feed-forward, active damping of the output filter (KD), and a 5 ms soft start.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
