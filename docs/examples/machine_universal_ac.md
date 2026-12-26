# Universal motor on AC

> Real parts. Nothing in this circuit needs a controller. Tested on 2026-12-26.

## What it is
Universal (series) motor on 60 V AC, a low voltage so that the small generator and the tachometer stay below their speed limits. Field and armature current reverse together, so the torque always points the same way.

## How to use it
1. In the Studio choose **File > Examples > Motors and drives > Universal motor on AC**. An AI assistant uses `get_example` with the key `machine_universal_ac`.
2. Press **Run**. It simulates 600 ms and can take up to about 5 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Select a part, change a value in **Properties**, and run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Speed of Motor: 259 rad/s (249 to 270)
- Voltage at Motor, pin A1: 0.0119 V (-65.9 to 65.9)

## Why it is built this way
These figures describe this design: its parts, values and filter. A noise or load figure over a limit is something to tune in the circuit, not an error of the calculation. How exactly the Studio calculates is measured separately in the [accuracy benchmark](../benchmark.html).

- **Heat:** The hottest part for its limit is Rload: about 74 °C, allowed are 155 °C, without a heat sink. Some values behind this are assumed. Type the datasheet values to make it reliable.
- **Ratings:** The most heavily used rating is the power of Rload: 49.3 W of 100 W, 49 %. All other parts have more reserve, which they need for peaks, heat and age.
- **Run time and time step:** It simulates 600 ms, in steps of at most 50 µs. A longer run shows slower changes and takes longer to calculate.

## Why these parts, values and ratings
"Used" is the highest load in the tested run. Parts with the same task share a row; the text then names the neighbours of the first one.

| Part | Value or type | Why it is there and why this value | How hard it works |
|---|---|---|---|
| Mains | - | The input: 60 V, 60 Hz. This is mains voltage: dangerous to touch in a real build. | - |
| Motor | SX9525 universal motor (120 V, 1.5 kW) | The motor that is driven. Universal motor, 120 V, 1.5 kW, 20,000 rpm: field and armature in series, so it runs on AC and on DC, as in vacuum cleaners and power tools. | - |
| Generator | maxon RE 40 DC motor (148867) | A second machine on the same shaft. It works as a generator and loads the motor, like the brake on a test bench. Brushed DC motor, 24 V, 150 W. | - |
| Rload | 200 mΩ | Loads the generator on the shaft. The electrical power it takes is the torque the motor has to deliver. A smaller value would load the motor more. | Rating: 100 W power, 49 % used (49.3 W) in the tested run. Heat: 49.3 W, about 74 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| Tacho | maxon DCT 22 DC tachometer (118909) | Measures the speed: 0.52 V for every 1000 rpm. | - |
| Rtacho | 10 kΩ | A light load for the output of the sensor or meter, so that its voltage is well defined. 10 kΩ takes almost no current, so the reading stays right. | Rating: 250 mW power, under 1 % used (165 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |

## Parts
6 parts: AC power source; SX9525 universal motor (120 V, 1.5 kW); maxon RE 40 DC motor (148867); maxon DCT 22 DC tachometer (118909); 2 resistors.

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
