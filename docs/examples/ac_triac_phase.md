# TRIAC lamp dimmer

> Real parts, controlled by a program on an Arduino Uno. Tested on 2026-12-26.

## What it is
24 V AC lamp dimmer: BT136-600E triac (made for direct microcontroller drive) with T1 on the common ground, 12 ohm 50 W load (a 24 V 50 W lamp), firing angle 60 degrees in both half waves. One divider sees the positive half; the end of the positive half starts the negative one.

## How to use it
1. In the Studio choose **File > Examples > Mains, rectifiers and inverters > TRIAC lamp dimmer**. An AI assistant uses `get_example` with the key `ac_triac_phase`.
2. Press **Run** and confirm that you trust the program. It simulates 100 ms and can take up to about 45 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Voltage at Load, pin P: -4.24 V (-33.4 to 33.4)
- Voltage at Load, pin N: -0.149 V (-30.5 to 31)

## Parts
17 parts: AC power source; BT136-600E; 1N4007; LM7812; TLV1117-50; 1N4148; 7 resistors, 3 capacitors; Arduino Uno.

## The program
Written in C++ (Arduino). From its first lines:

```
Triac dimmer: gate on D9, line divider on A0
Phase control at a fixed firing angle. The sketch keeps reading the zero-cross dividers; when a half wave starts it waits
for the firing angle and gives the gate a 200 us pulse.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
