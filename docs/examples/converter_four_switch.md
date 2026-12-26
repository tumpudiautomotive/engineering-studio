# Four-switch buck-boost converter

> Real parts, controlled by a program on a NUCLEO-F401RE. Tested on 2026-12-26.

## What it is
24 V to 30 V, 1 A four-switch buck-boost: two LM5109B half bridges around one 100 uH inductor. Both legs switch together: Q1 and Q4 on charge the inductor, Q2 and Q3 on pass its energy to the output.

## How to use it
1. In the Studio choose **File > Examples > DC converters > Four-switch buck-boost converter**. An AI assistant uses `get_example` with the key `converter_four_switch`.
2. Press **Run** and confirm that you trust the program. It simulates 12 ms and can take up to about 110 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Output voltage (Cout, pin P): 30 V (29.2 to 30.6)
- Voltage at L1, pin P: 12.7 V (-0.794 to 24.2)

## Parts
35 parts: IRLZ44N MOSFET × 4; LM5109B gate driver × 2; STPS1H100 × 2; DC supply; LM7812; TLV1117-33; 12 resistors, 10 capacitors, 1 inductor; NUCLEO-F401RE.

## The program
Written in C. From its first lines:

```
Four-switch buck-boost 24 V -> 30 V, 1 A, on a NUCLEO-F401RE (STM32F401RE, 16 MHz HSI clock after reset).
TIM1 CH1 on PA8 (D7) -> input leg HI and output leg LI; CH1N on PA7 (D11) -> input leg LI and output leg HI. 50 kHz, 250 ns dead time.
TIM2 interrupts every 100 us: read the output through its divider on PA0 (A0), integral control with
feed-forward, active damping of the output filter (KD), and a 5 ms soft start.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
