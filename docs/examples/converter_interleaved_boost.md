# Interleaved boost converter

> Real parts, controlled by a program on a NUCLEO-F401RE. Tested on 2026-12-26.

## What it is
12 V to 24 V, 1 A two-phase boost: two LM5109B low sides, two IRLZ44N, two Schottky diodes, two 100 uH inductors, half a period apart. It is asynchronous: each phase has a Schottky diode, not a second MOSFET. Why: each diode costs only about 0.2 W, under 2 % of the output in all, and two low-side gate signals are enough. A synchronous version would need four, two of them high-side, with dead times. Choose the synchronous form when the current is several amperes or the output voltage is low, because there the diode loss counts.

## How to use it
1. In the Studio choose **File > Examples > DC converters > Interleaved boost converter**. An AI assistant uses `get_example` with the key `converter_interleaved_boost`.
2. Press **Run** and confirm that you trust the program. It simulates 12 ms and can take up to about 110 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Output voltage (Cout, pin P): 23.9 V
- Voltage at Q2A, pin D: 11.8 V (-0.0168 to 24.4)
- Voltage at Q2B, pin D: 12.3 V (-0.0063 to 24.4)

## Parts
25 parts: LM5109B gate driver × 2; IRLZ44N MOSFET × 2; 1N5822 × 2; DC supply; TLV1117-33; 8 resistors, 6 capacitors, 2 inductors; NUCLEO-F401RE.

## The program
Written in C. From its first lines:

```
Interleaved boost 12 V -> 24 V, 1 A, on a NUCLEO-F401RE (STM32F401RE, 16 MHz HSI clock after reset).
TIM1 CH1 on PA8 (D7) -> phase A driver LI, TIM3 CH1 on PA6 (D12) -> phase B driver LI, both 50 kHz.
TIM2 interrupts every 100 us: read the output through its divider on PA0 (A0), integral control with
feed-forward, active damping of the output filter (KD), and a 5 ms soft start.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
