# SCR full-wave rectifier

> Real parts, controlled by a program on an Arduino Uno. Tested on 2026-12-26.

## What it is
Full-wave controlled rectifier from an 18-0-18 V centre-tapped secondary: two BT151-800R SCRs with their cathodes on the common ground (so the Arduino drives the gates directly), 10 ohm load from ground to the centre tap, firing angle 60 degrees.

## How to use it
1. In the Studio choose **File > Examples > Mains, rectifiers and inverters > SCR full-wave rectifier**. An AI assistant uses `get_example` with the key `rectifier_scr_center`.
2. Press **Run** and confirm that you trust the program. It simulates 100 ms and can take up to about 25 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Voltage at Load, pin N: -11.7 V (-23.8 to 0)
- Voltage at SCR1, pin A: -15 V (-49.3 to 19.1)

## Parts
26 parts: BT151-800R × 2; 1N4007 × 2; 1N4148 × 2; Centre-tapped AC source; LM7812; TLV1117-50; 13 resistors, 3 capacitors; Arduino Uno.

## The program
Written in C++ (Arduino). From its first lines:

```
Centre-tap SCR rectifier: SCR1 on D9 (winding end A on A0), SCR2 on D10 (end B on A1)
Phase control at a fixed firing angle. The sketch keeps reading the zero-cross dividers; when a half wave starts it waits
for the firing angle and gives the gate a 200 us pulse.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
