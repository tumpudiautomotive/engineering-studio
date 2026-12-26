# Traffic light

> Real parts, controlled by a program on an Arduino Uno. Tested on 2026-12-26.

## What it is
Three LEDs change like a traffic light: red, green, yellow. Try it: make green last longer.

## How to use it
1. In the Studio choose **File > Examples > Start here > Traffic light**. An AI assistant uses `get_example` with the key `beginner_traffic`.
2. Press **Run** and confirm that you trust the program. It simulates 7 s and can take up to about 15 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Voltage at U1, pin D8: 0 V
- Voltage at U1, pin D9: 1.37 V (0 to 4.81)
- Voltage at U1, pin D10: 3.43 V (0 to 4.81)

## Why it is built this way
These figures describe this design: its parts, values and filter. A noise or load figure over a limit is something to tune in the circuit, not an error of the calculation. How exactly the Studio calculates is measured separately in the [accuracy benchmark](../benchmark.html).

- **Ratings:** The most heavily used rating is the power of R1: 10.8 mW of 250 mW, 4 %. All other parts have more reserve, which they need for peaks, heat and age.
- **Run time and time step:** It simulates 7 s, in steps of at most 1 ms. A longer run shows slower changes and takes longer to calculate.

## Why these parts, values and ratings
"Used" is the highest load in the tested run. Parts with the same task share a row; the text then names the neighbours of the first one.

| Part | Value or type | Why it is there and why this value | How hard it works |
|---|---|---|---|
| Supply | - | The input supply of the whole circuit: 5 V. Everything else, also the controller, gets its power from here. | - |
| U1 | Arduino Uno / ATmega328P | Runs the control program. A ready board is used, because it can be bought and programmed as it is. | - |
| R1 | 330 Ω | Limits the current of the LED: (5 V − 2 V) / 330 Ω is about 9 mA. Without a resistor the LED and the board pin would be damaged. | Rating: 250 mW power, 4 % used (10.8 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Red | Vishay TLHR5400 red LED | Shows whether its pin is on. An LED needs only a few milliamperes, so a board pin can feed it directly. | - |
| R2, R3 | 330 Ω | Limits the current of the LED: (5 V − 2.4 V) / 330 Ω is about 8 mA. Without a resistor the LED and the board pin would be damaged. | Rating: 250 mW power, 3 % used (8.24 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Yellow | Vishay TLHY5400 yellow LED | Shows whether its pin is on. An LED needs only a few milliamperes, so a board pin can feed it directly. | - |
| Green | Vishay TLHG5400 green LED | Shows whether its pin is on. An LED needs only a few milliamperes, so a board pin can feed it directly. | - |

## Parts
8 parts: DC supply; Vishay TLHR5400 red LED; Vishay TLHY5400 yellow LED; Vishay TLHG5400 green LED; 3 resistors; Arduino Uno.

## The program
Written in C++ (Arduino). From its first lines:

```
Traffic light
Wiring: pin 8 - 330 ohm - red LED - ground, pin 9 yellow, pin 10 green
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
