# Synchronous buck converter

> Real parts, controlled by a program on a NUCLEO-F401RE. Tested on 2026-12-26.

## What it is
24 V to 12 V, 1 A synchronous buck: NUCLEO-F401RE + LM5109B + two IRLZ44N, closed loop on the output voltage. Why synchronous: the lower MOSFET takes the place of the diode in the asynchronous buck converter and drops far less voltage (22 mohm, about 0.02 V at 1 A, where a Schottky diode drops about 0.4 V). The program keeps a short dead time so that both MOSFETs are never on together. At 1 A this saves only about 0.2 W; at higher currents and low output voltages it is the normal choice.

## How to use it
1. In the Studio choose **File > Examples > DC converters > Synchronous buck converter**. An AI assistant uses `get_example` with the key `converter_sync_buck`.
2. Press **Run** and confirm that you trust the program. It simulates 12 ms and can take up to about 130 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Output voltage (Cout, pin P): 12 V
- Voltage at Q2, pin D: 11.6 V (-0.673 to 24.1)
- Voltage at Driver, pin HI: 1.59 V (-0.0933 to 3.39)
- Voltage at Driver, pin LI: 1.64 V (-0.0451 to 3.35)
- Voltage at C12, pin P: 12 V
- Voltage at C33, pin P: 3.3 V

## Parts
25 parts: IRLZ44N MOSFET × 2; DC supply; LM7812; TLV1117-33; LM5109B gate driver; STPS1H100; 8 resistors, 8 capacitors, 1 inductor; NUCLEO-F401RE.

## The program
Written in C. From its first lines:

```
Synchronous buck 24 V -> 12 V, 1 A, on a NUCLEO-F401RE (STM32F401RE, 16 MHz HSI clock after reset).
TIM1 CH1 on PA8 (D7) -> LM5109B HI, CH1N on PA7 (D11) -> LI: 50 kHz complementary PWM with 250 ns dead time, so both MOSFETs are never on together.
TIM2 interrupts every 100 us: read the output through its divider on PA0 (A0), integral control with
feed-forward, active damping of the output filter (KD), and a 5 ms soft start.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
