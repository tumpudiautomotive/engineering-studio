# Say Hi

> Real parts, controlled by a program on an Arduino Uno. Tested on 2026-12-26.

## What it is
An Arduino Uno writes "Hi!" and counts the seconds. Read it under Serial Monitor. Try it: put your own name in the text and press Run again.

## How to use it
1. In the Studio choose **File > Examples > Start here > Say Hi**. An AI assistant uses `get_example` with the key `beginner_hello`.
2. Press **Run** and confirm that you trust the program. It simulates 4.5 s and can take up to about 10 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Voltage at U1, pin D13: 2.22 V (0 to 5)

## Why it is built this way
These figures describe this design: its parts, values and filter. A noise or load figure over a limit is something to tune in the circuit, not an error of the calculation. How exactly the Studio calculates is measured separately in the [accuracy benchmark](../benchmark.html).

- **Run time and time step:** It simulates 4.5 s, in steps of at most 1 ms. A longer run shows slower changes and takes longer to calculate.

## Why these parts, values and ratings
"Used" is the highest load in the tested run. Parts with the same task share a row; the text then names the neighbours of the first one.

| Part | Value or type | Why it is there and why this value | How hard it works |
|---|---|---|---|
| Supply | - | The input supply of the whole circuit: 5 V. Everything else, also the controller, gets its power from here. | - |
| U1 | Arduino Uno / ATmega328P | Runs the control program. A ready board is used, because it can be bought and programmed as it is. | - |

## Parts
2 parts: DC supply; Arduino Uno.

## The program
Written in C++ (Arduino). From its first lines:

```
Say Hi
Wiring: only the supply. Read the text under Serial Monitor.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
