# Cycloconverter

> Real parts, controlled by a program on an Arduino Uno. Tested on 2026-12-26.

## What it is
Single-phase SCR cycloconverter: 18-0-18 V centre-tapped winding, four BT151-800R (two groups of two), 10 ohm load from the joined cathodes / anodes to the centre tap. Gates through UCC5390SC isolated drivers (470 ohm on and off, 1 kohm gate to cathode) on the +15 V side of UCC14141-Q1 supplies, one per cathode node (the gate is off at 0 V: a thyristor needs no negative bias); logic and 12 V from the winding itself. The LM7812 turns about 2 W into heat, so it has a small heat sink (Boyd (Aavid) 577202B00000G).

## How to use it
1. In the Studio choose **File > Examples > Mains, rectifiers and inverters > Cycloconverter**. An AI assistant uses `get_example` with the key `ac_cyclo_resistive`.
2. Press **Run** and confirm that you trust the program. It simulates 130 ms and can take up to about 110 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Voltage at Load, pin P: -3.92 V (-23.8 to 23.8)
- Voltage at P1, pin A: 4.26 V (-25 to 25.4)

## Parts
78 parts: BT151-800R × 4; UCC5390SC × 4; UCC14141-Q1 × 3; 1N4007 × 2; 1N4148 × 2; Centre-tapped AC source; LM7812; TLV1117-50; 39 resistors, 20 capacitors; Arduino Uno.

## The program
Written in C++ (Arduino). From its first lines:

```
SCR cycloconverter on an Arduino Uno: 50 Hz in, 16.7 Hz out (a third), into a 10 ohm load from an 18-0-18 V winding.
Positive group: SCR P1 (end A -> load, gate D9) and P2 (end B -> load, D10). Negative group: N1 (load -> end B, D11) and
N2 (load -> end A, D12). Each gate goes through a UCC5390SC isolated driver: three of the four cathodes are on line nodes.
Dividers on A0 (end A) and A1 (end B) show which half wave runs. Three half waves come from the positive group, the next
three from the negative group; in each one the SCR is fired 60 degrees after the zero crossing with a 500 us pulse.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
