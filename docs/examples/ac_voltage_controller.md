# AC heater controller

> Real parts, controlled by a program on an Arduino Uno. Tested on 2026-12-26.

## What it is
24 V AC heater controller: two IRLZ44N back to back (sources on the common ground) through the LM5109B low side, burst firing from an Arduino Uno (one cycle on, one off), 10 ohm 50 W heater.

## How to use it
1. In the Studio choose **File > Examples > Mains, rectifiers and inverters > AC heater controller**. An AI assistant uses `get_example` with the key `ac_voltage_controller`.
2. Press **Run** and confirm that you trust the program. It simulates 100 ms and can take up to about 25 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Voltage at Heater, pin P: -0.116 V (-33.2 to 33.2)
- Voltage at Heater, pin N: 0.00879 V (-0.586 to 2.45)

## Parts
20 parts: IRLZ44N MOSFET × 2; 1N4007 × 2; AC power source; LM5109B gate driver; LM7812; TLV1117-50; 1N4148; 7 resistors, 3 capacitors; Arduino Uno.

## The program
Written in C++ (Arduino). From its first lines:

```
AC voltage controller by whole cycles (burst firing): ON for one mains cycle, OFF for the next, so the 10 ohm heater
gets half the power. The two MOSFETs are back to back with their sources on the common ground, driven together by the
LM5109B low side (LI from D9). The line divider on A0 finds each positive-going zero crossing; switching there keeps the
current free of steps.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
