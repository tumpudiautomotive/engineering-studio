# Field discharge

> Real parts, controlled by a program on an STM32F4 Discovery. Tested on 2026-12-26.

## What it is
Switching off a field winding that holds 13 J at 3 A. The current goes on through a diode and an 8.2 ohm resistor and dies out in 0.2 s instead of 0.43 s with the diode alone. The transistor sees 49 V; a larger resistor would be faster, but would go beyond its 55 V.

## How to use it
1. In the Studio choose **File > Examples > Motor control > Field discharge**. An AI assistant uses `get_example` with the key `control_field_discharge`.
2. Press **Run** and confirm that you trust the program. It simulates 500 ms and can take up to about 65 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Voltage at Alternator, pin U: 2.41 V (-59.2 to 62.9)
- Speed of Alternator: 141 rad/s
- Voltage at Alternator, pin FN: 28.9 V (27.6 to 30.5)

## Parts
21 parts: EM Brno SVY 132M-4 wound-field synchronous machine; maxon DCT 22 DC tachometer (118909); DC supply; LM7812; TLV1117-33; MBR10100; IRLZ44N MOSFET; 8 resistors, 5 capacitors; STM32F4 Discovery.

## The program
Written in C. From its first lines:

```
Field switch of a synchronous machine, on an STM32F4DISCOVERY: field on, and after 100 ms off again.  PB13: IRLZ44N.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
