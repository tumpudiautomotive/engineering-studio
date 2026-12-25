# Asynchronous buck converter

> Real parts, controlled by a program on a NUCLEO-F401RE. Tested on 2026-12-24.

## What it is
Asynchronous (non-synchronous) buck converter: it steps 24 V down to 12 V at 1 A. One MOSFET (IRLZ44N) switches the input. When it turns off, the Schottky diode D1 carries the inductor current by itself, so one PWM signal is enough. How it differs from a synchronous buck: there a second MOSFET takes the place of D1. That wastes less power as heat, because a MOSFET that is on drops less voltage than a diode, but it needs a second gate signal and a short dead time so that both MOSFETs are never on together. Why asynchronous here: at 1 A the diode costs only about 0.2 W, under 2 % of the 12 W output, and there is no second MOSFET that could short the supply when the timing is wrong. That makes it the simpler and safer circuit to start with. Choose the synchronous form when the current is several amperes or the output voltage is low, because there the diode loss counts. The example "Synchronous buck converter" does the same job that way.

## How to use it
1. In the Studio choose **File > Examples > DC converters > Asynchronous buck converter**. An AI assistant uses `get_example` with the key `converter_buck`.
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
