# Alternator with a field winding

> Real parts. Nothing in this circuit needs a controller. Tested on 2026-12-26.

## What it is
Three-phase alternator with a field winding fed from 24 V: 3.6 A through 6.7 ohm. The output voltage follows the field current and the speed.

## How to use it
1. In the Studio choose **File > Examples > Motors and drives > Alternator with a field winding**. An AI assistant uses `get_example` with the key `machine_sync_alternator`.
2. Press **Run**. It simulates 100 ms and can take up to about 5 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Select a part, change a value in **Properties**, and run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Voltage at Alternator, pin U: 48.2 V (-324 to 325)
- Speed of Alternator: 149 rad/s
- Voltage at Alternator, pin V: -21.9 V (-323 to 324)

## Why it is built this way
These figures describe this design: its parts, values and filter. A noise or load figure over a limit is something to tune in the circuit, not an error of the calculation. How exactly the Studio calculates is measured separately in the [accuracy benchmark](../benchmark.html).

- **Heat:** The hottest part for its limit is RlV: about 52 °C, allowed are 155 °C, without a heat sink. Some values behind this are assumed. Type the datasheet values to make it reliable.
- **Ratings:** The most heavily used rating is the power of RlV: 272 W of 1 kW, 27 %. All other parts have more reserve, which they need for peaks, heat and age.
- **Run time and time step:** It simulates 100 ms, in steps of at most 100 µs. A longer run shows slower changes and takes longer to calculate.

## Why these parts, values and ratings
"Used" is the highest load in the tested run. Parts with the same task share a row; the text then names the neighbours of the first one.

| Part | Value or type | Why it is there and why this value | How hard it works |
|---|---|---|---|
| Alternator | EM Brno SVY 132M-4 wound-field synchronous machine | The generator that is controlled. Synchronous machine with a field winding on slip rings, 400 V, 20 A, 11 kW, 1500 rpm, field up to 5 A. | - |
| Tacho | maxon DCT 22 DC tachometer (118909) | Measures the speed: 0.52 V for every 1000 rpm. | - |
| Rtacho | 10 kΩ | A light load for the output of the sensor or meter, so that its voltage is well defined. 10 kΩ takes almost no current, so the reading stays right. | Rating: 250 mW power, under 1 % used (55.5 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| RlU, RlV, RlW | 200 Ω | Loads the generator, one for each phase. The machine under test then has to work against a real torque. | Rating: 1 kW power, 27 % used (268 W) in the tested run. Heat: 268 W, about 52 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| Supply | - | The input supply of the whole circuit: 24 V. Everything else, also the controller, gets its power from here. | - |

## Parts
7 parts: EM Brno SVY 132M-4 wound-field synchronous machine; maxon DCT 22 DC tachometer (118909); DC supply; 4 resistors.

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
