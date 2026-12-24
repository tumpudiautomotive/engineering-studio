# Buck converter

> Real parts, controlled by a program on a NUCLEO-F401RE. Tested on 2026-12-24.

## What it is
24 V to 12 V, 1 A buck: one IRLZ44N high-side switch through the LM5109B high side, Schottky freewheel diode.

## How to use it
1. In the Studio choose **File > Examples > DC converters > Buck converter**. An AI assistant uses `get_example` with the key `converter_buck`.
2. Press **Run** and confirm that you trust the program. It simulates 12 ms and can take up to about 45 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Output voltage (Cout, pin P): 12 V
- Voltage at Q1, pin S: 11.5 V (-0.437 to 24)

## Parts
24 parts: DC supply; LM7812; TLV1117-33; LM5109B gate driver; STPS1H100; IRLZ44N MOSFET; 1N5822; 7 resistors, 8 capacitors, 1 inductor; NUCLEO-F401RE.

## The program
Written in C. From its first lines:

```
Buck 24 V -> 12 V, 1 A, on a NUCLEO-F401RE (STM32F401RE, 16 MHz HSI clock after reset).
TIM1 CH1 on PA8 (D7) -> LM5109B HI, 50 kHz. The low-side input LI is tied to ground: a Schottky diode freewheels.
TIM2 interrupts every 100 us: read the output through its divider on PA0 (A0), integral control with
feed-forward, active damping of the output filter (KD), and a 5 ms soft start.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
