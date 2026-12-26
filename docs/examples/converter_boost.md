# Boost converter

> Real parts, controlled by a program on a NUCLEO-F401RE. Tested on 2026-12-26.

## What it is
12 V to 24 V, 0.5 A boost: IRLZ44N low-side switch through the LM5109B low side, Schottky output diode. It is asynchronous: the Schottky diode D1 carries the current to the output, not a second MOSFET. Why: at 0.5 A output the diode costs only about 0.2 W of the 12 W output, and the one MOSFET has its source at ground, so its gate is easy to drive. A MOSFET in place of D1 would need a high-side drive with a bootstrap capacitor and a dead time. Choose the synchronous form when the current is several amperes or the output voltage is low, because there the diode loss counts. The example "Synchronous boost converter" shows it.

## How to use it
1. In the Studio choose **File > Examples > DC converters > Boost converter**. An AI assistant uses `get_example` with the key `converter_boost`.
2. Press **Run** and confirm that you trust the program. It simulates 12 ms and can take up to about 35 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Output voltage (Cout, pin P): 24 V
- Voltage at Q2, pin D: 12.3 V (-0.00667 to 24.6)

## Parts
18 parts: DC supply; TLV1117-33; LM5109B gate driver; IRLZ44N MOSFET; 1N5822; 6 resistors, 5 capacitors, 1 inductor; NUCLEO-F401RE.

## The program
Written in C. From its first lines:

```
Boost 12 V -> 24 V, 0.5 A, on a NUCLEO-F401RE (STM32F401RE, 16 MHz HSI clock after reset).
TIM1 CH1 on PA8 (D7) -> LM5109B LI (low side), 50 kHz. HI is tied to ground: a Schottky diode passes the energy.
TIM2 interrupts every 100 us: read the output through its divider on PA0 (A0), integral control with
feed-forward, active damping of the output filter (KD), and a 5 ms soft start.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
