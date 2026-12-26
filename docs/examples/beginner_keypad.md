# Keypad and display

> Real parts, controlled by a program on an Arduino Uno. Tested on 2026-12-26.

## What it is
Press a number on the keypad and it appears on the seven-segment display. The settings k1 to k6 of the keypad say which keys a finger presses: 1, 2, 3, 7, 8, 9. Try it: enter the digits of your birthday.

## How to use it
1. In the Studio choose **File > Examples > Start here > Keypad and display**. An AI assistant uses `get_example` with the key `beginner_keypad`.
2. Press **Run** and confirm that you trust the program. It simulates 5.4 s and can take up to about 50 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Voltage at Display, pin A: 1.9 V
- Voltage at Display, pin B: 1.9 V
- Voltage at Display, pin G: 1.9 V

## Why it is built this way
These figures describe this design: its parts, values and filter. A noise or load figure over a limit is something to tune in the circuit, not an error of the calculation. How exactly the Studio calculates is measured separately in the [accuracy benchmark](../benchmark.html).

- **Heat:** The hottest part for its limit is Display: about 30 °C, allowed are 150 °C, without a heat sink. Some values behind this are assumed. Type the datasheet values to make it reliable.
- **Ratings:** The most heavily used rating is the power of R2: 25.1 mW of 250 mW, 10 %. All other parts have more reserve, which they need for peaks, heat and age.
- **Run time and time step:** It simulates 5.4 s, in steps of at most 1 ms. A longer run shows slower changes and takes longer to calculate.

## Why these parts, values and ratings
"Used" is the highest load in the tested run. Parts with the same task share a row; the text then names the neighbours of the first one.

| Part | Value or type | Why it is there and why this value | How hard it works |
|---|---|---|---|
| Supply | - | The input supply of the whole circuit: 5 V. Everything else, also the controller, gets its power from here. | - |
| Keypad | Parallax 27899 keypad, 4 x 4 | Sixteen keys with only eight wires: every key joins one row to one column, and the program asks the rows one after another. | - |
| U1 | Arduino Uno / ATmega328P | Runs the control program. A ready board is used, because it can be bought and programmed as it is. | - |
| Display | Kingbright SC56-11EWA seven-segment display | Shows one digit. It has a common cathode, so a high signal from the board lights a segment. | Heat: 88.4 mW, about 30 °C (allowed: 150 °C). Some values behind this are assumed, so it is only a first idea. |
| R1, R2, R3, R4, R5, R6 and more | 330 Ω | Limits the current of the segment: (5 V − 2 V) / 330 Ω is about 9 mA. Without a resistor the LED and the board pin would be damaged. | Rating: 250 mW power, 10 % used (25.1 mW) in the tested run. |

## Parts
11 parts: DC supply; Parallax 27899 keypad, 4 x 4; Kingbright SC56-11EWA seven-segment display; 7 resistors; Arduino Uno.

## The program
Written in C++ (Arduino). From its first lines:

```
Keypad and display
Wiring: keypad rows - pins 9 to 12, columns - A0 to A3
pins 2 to 8 - 330 ohm resistors - segments a to g, common cathode - ground
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
