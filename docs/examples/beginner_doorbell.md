# Doorbell

> Real parts, controlled by a program on an Arduino Uno. Tested on 2026-12-26.

## What it is
Press the button and the buzzer plays "ding dong": 1000 Hz, then 800 Hz. The Studio shows the signal of the buzzer; it plays no sound. Try it: add a third tone.

## How to use it
1. In the Studio choose **File > Examples > Start here > Doorbell**. An AI assistant uses `get_example` with the key `beginner_doorbell`.
2. Press **Run** and confirm that you trust the program. It simulates 600 ms and can take up to about 20 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Voltage at U1, pin D2: 5 V
- Voltage at Buzzer, pin A: 0 V

## Why it is built this way
These figures describe this design: its parts, values and filter. A noise or load figure over a limit is something to tune in the circuit, not an error of the calculation. How exactly the Studio calculates is measured separately in the [accuracy benchmark](../benchmark.html).

- **Ratings:** The most heavily used rating is the power of R1: 55.2 µW of 250 mW, 0 %. All other parts have more reserve, which they need for peaks, heat and age.
- **Run time and time step:** It simulates 600 ms, in steps of at most 50 µs. A longer run shows slower changes and takes longer to calculate.

## Why these parts, values and ratings
"Used" is the highest load in the tested run. Parts with the same task share a row; the text then names the neighbours of the first one.

| Part | Value or type | Why it is there and why this value | How hard it works |
|---|---|---|---|
| Supply | - | The input supply of the whole circuit: 5 V. Everything else, also the controller, gets its power from here. | - |
| U1 | Arduino Uno / ATmega328P | Runs the control program. A ready board is used, because it can be bought and programmed as it is. | - |
| Button | Omron B3F-1000 push button | Switches the circuit with a contact. | - |
| R1 | 220 Ω | Limits the short current pulse each time the tone signal changes, because the buzzer behaves like a small capacitor. | Rating: 250 mW power, under 1 % used (55.2 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Buzzer | Murata PKM22EPPH4001-B0 buzzer | Makes the sound. It has no electronics of its own, so the program chooses the tone. | - |

## Parts
5 parts: DC supply; Omron B3F-1000 push button; Murata PKM22EPPH4001-B0 buzzer; 1 resistor; Arduino Uno.

## The program
Written in C++ (Arduino). From its first lines:

```
Doorbell
Wiring: pin 2 - push button - ground, pin 8 - 220 ohm resistor - buzzer - ground
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
