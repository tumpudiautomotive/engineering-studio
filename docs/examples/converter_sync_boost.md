# Synchronous boost converter

> Real parts, controlled by a program on a NUCLEO-F401RE. Tested on 2026-12-26.

## What it is
12 V to 24 V, 0.5 A synchronous boost: LM5109B + two IRLZ44N; the upper MOSFET replaces the diode. Why synchronous: the upper MOSFET drops far less voltage than the diode of the asynchronous boost converter. It needs the high-side output of the driver with its bootstrap capacitor, and a short dead time so that both MOSFETs are never on together. At this small current it saves only about 0.2 W; at higher currents it is the normal choice.

## How to use it
1. In the Studio choose **File > Examples > DC converters > Synchronous boost converter**. An AI assistant uses `get_example` with the key `converter_sync_boost`.
2. Press **Run** and confirm that you trust the program. It simulates 12 ms and can take up to about 105 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Output voltage (Cout, pin P): 24.1 V (23.7 to 24.3)
- Voltage at Q2, pin D: 12.3 V (-0.0736 to 24.9)

## Parts
22 parts: IRLZ44N MOSFET × 2; DC supply; TLV1117-33; LM5109B gate driver; STPS1H100; 8 resistors, 6 capacitors, 1 inductor; NUCLEO-F401RE.

## The program
Written in C. From its first lines:

```
Synchronous boost 12 V -> 24 V, 0.5 A, on a NUCLEO-F401RE (STM32F401RE, 16 MHz HSI clock after reset).
TIM1 CH1 on PA8 (D7) -> LM5109B LI (low switch), CH1N on PA7 (D11) -> HI (upper switch), 50 kHz, 250 ns dead time.
TIM2 interrupts every 100 us: read the output through its divider on PA0 (A0), integral control with
feed-forward, active damping of the output filter (KD), and a 5 ms soft start.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
