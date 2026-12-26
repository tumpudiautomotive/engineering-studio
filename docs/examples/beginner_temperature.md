# Thermometer with alarm

> Real parts, controlled by a program on an Arduino Uno. Tested on 2026-12-26.

## What it is
An LM35DZ sensor measures the temperature, and an Arduino Uno writes it in Serial Monitor. Above 30 °C the red LED lights. The part "Room" sets the temperature: it rises from 20 to 40 °C in 5 seconds. Try it: click Room, change its start and stop, and press Run again.

## How to use it
1. In the Studio choose **File > Examples > Start here > Thermometer with alarm**. An AI assistant uses `get_example` with the key `beginner_temperature`.
2. Press **Run** and confirm that you trust the program. It simulates 6 s and can take up to about 15 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Temperature at Sensor: 39.7 °C (38 to 40)
- Temperature sensor signal (Sensor, pin VOUT): 0.397 V (0.38 to 0.4)
- Voltage at U1, pin D8: 4.78 V

## Why it is built this way
These figures describe this design: its parts, values and filter. A noise or load figure over a limit is something to tune in the circuit, not an error of the calculation. How exactly the Studio calculates is measured separately in the [accuracy benchmark](../benchmark.html).

- **Ratings:** The most heavily used rating is the power of R1: 25.1 mW of 250 mW, 10 %. All other parts have more reserve, which they need for peaks, heat and age.
- **Run time and time step:** It simulates 6 s, in steps of at most 1 ms. A longer run shows slower changes and takes longer to calculate.

## Why these parts, values and ratings
"Used" is the highest load in the tested run. Parts with the same task share a row; the text then names the neighbours of the first one.

| Part | Value or type | Why it is there and why this value | How hard it works |
|---|---|---|---|
| Supply | - | The input supply of the whole circuit: 5 V. Everything else, also the controller, gets its power from here. | - |
| Room | Piecewise-linear voltage ramp | A test signal that stands for slowly changing temperature. Change its start, rise and stop values to try your own. | - |
| Sensor | LM35DZ temperature sensor | Measures the temperature: 10 mV for every degree. | - |
| U1 | Arduino Uno / ATmega328P | Runs the control program. A ready board is used, because it can be bought and programmed as it is. | - |
| R1 | 330 Ω | Limits the current of the LED: (5 V − 2 V) / 330 Ω is about 9 mA. Without a resistor the LED and the board pin would be damaged. | Rating: 250 mW power, 10 % used (25.1 mW) in the tested run. |
| LED1 | Vishay TLHR5400 red LED | Shows whether its pin is on. An LED needs only a few milliamperes, so a board pin can feed it directly. | - |

## Parts
6 parts: DC supply; Piecewise-linear voltage ramp; LM35DZ temperature sensor; Vishay TLHR5400 red LED; 1 resistor; Arduino Uno.

## The program
Written in C++ (Arduino). From its first lines:

```
Thermometer with alarm
Wiring: LM35 output - A0, pin 8 - 330 ohm resistor - LED - ground
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
