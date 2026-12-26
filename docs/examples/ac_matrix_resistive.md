# Matrix switching, three-phase

> Real parts, controlled by a program on an Arduino Uno. Tested on 2026-12-26.

## What it is
Matrix converter as a switch matrix: each output moves to the next input after 10 ms, at the moment the two input voltages are equal. Arduino Uno, nine UCC5390SC with UCC14141-Q1 supplies, 18 IRF540N.

## How to use it
1. In the Studio choose **File > Examples > Mains, rectifiers and inverters > Matrix switching, three-phase**. An AI assistant uses `get_example` with the key `ac_matrix_resistive`.
2. Press **Run** and confirm that you trust the program. It simulates 30 ms and can take up to about 120 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Voltage at LoadX, pin P: 9.19 V (-0.875 to 22.1)
- Voltage at LoadX, pin N: 10.8 V (6.41 to 14.1)

## Parts
199 parts: IRF540N × 18; UCC14141-Q1 × 9; UCC5390SC × 9; 1N4007 × 6; Three-phase AC power source; LM7812; TLV1117-50; 96 resistors, 54 capacitors, 3 inductors; Arduino Uno.

## The program
Written in C++ (Arduino). From its first lines:

```
Matrix converter used as a three-phase switch matrix, on an Arduino Uno. Output x starts on input a, y on b, z on c; after
10 ms each output moves on by one input (x to b, y to c, z to a). An output only moves when its old and new input have the
same voltage (their difference changes sign), so the switch over takes no current spike; the old switch opens 20 us before
the new one closes. Gates: switch (input j, output k) on pin 2 + 3 j + k, through a UCC5390SC isolated driver.
The line voltages come on A0, A1, A2 (against the minus of the logic-supply bridge, 1/11 dividers).
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
