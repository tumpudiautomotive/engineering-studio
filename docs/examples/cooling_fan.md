# Cooling controller

> Real parts, controlled by a program on an Arduino Uno. Tested on 2026-12-26.

## What it is
Cooling controller: an Arduino Uno reads an LM35DZ temperature sensor and sets the speed of a 5 V fan with a 25 kHz signal. The fan reports its speed back. The sensor warms from 25 to 55 degrees in 0.08 s; the fan follows in 0.02 s here instead of about 0.5 s, so the run stays short.

## How to use it
1. In the Studio choose **File > Examples > Start here > Cooling controller**. An AI assistant uses `get_example` with the key `cooling_fan`.
2. Press **Run** and confirm that you trust the program. It simulates 150 ms and can take up to about 45 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Speed of Fan: 4910 rpm (4801 to 4969)
- Temperature sensor signal (Sensor, pin VOUT): 0.55 V
- Voltage at U1, pin D9: 5 V

## Why it is built this way
These figures describe this design: its parts, values and filter. A noise or load figure over a limit is something to tune in the circuit, not an error of the calculation. How exactly the Studio calculates is measured separately in the [accuracy benchmark](../benchmark.html).

- **Ratings:** The most heavily used rating is the voltage of Cin: 5 V of 16 V, 31 %. All other parts have more reserve, which they need for peaks, heat and age.
- **Run time and time step:** It simulates 150 ms, in steps of at most 4 µs. A longer run shows slower changes and takes longer to calculate.

## Why these parts, values and ratings
"Used" is the highest load in the tested run. Parts with the same task share a row; the text then names the neighbours of the first one.

| Part | Value or type | Why it is there and why this value | How hard it works |
|---|---|---|---|
| Supply | - | The input supply of the whole circuit: 5 V. Everything else, also the controller, gets its power from here. | - |
| Cin | 100 µF | Delivers the current pulses of the switches, so that the supply sees an almost steady current. | Rating: 16 V voltage, 31 % used (5 V) in the tested run. |
| Heat | Piecewise-linear voltage ramp | A test signal that stands for a slowly changing temperature. | - |
| Sensor | LM35DZ temperature sensor | Measures the temperature: 10 mV for every degree. | - |
| U1 | Arduino Uno / ATmega328P | Runs the control program. A ready board is used, because it can be bought and programmed as it is. | - |
| Fan | Noctua NF-A4x20 5V PWM fan | The fan whose speed is controlled. | - |

## Parts
6 parts: DC supply; Piecewise-linear voltage ramp; LM35DZ temperature sensor; Noctua NF-A4x20 5V PWM fan; 1 capacitor; Arduino Uno.

## The program
Written in C++ (Arduino). From its first lines:

```
Cooling controller: the warmer the LM35 sensor, the faster the fan.
30 C and below: fan off.  50 C and above: full speed.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
