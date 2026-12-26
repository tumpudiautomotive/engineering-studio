# Reluctance motor, one phase

> Real parts. Nothing in this circuit needs a controller. Tested on 2026-12-26.

## What it is
One phase of a switched reluctance motor on 24 V: it pulls the nearest rotor teeth in line. The rotor swings past and comes to rest there.

## How to use it
1. In the Studio choose **File > Examples > Motors and drives > Reluctance motor, one phase**. An AI assistant uses `get_example` with the key `machine_srm_coils`.
2. Press **Run**. It simulates 600 ms and can take up to about 5 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Select a part, change a value in **Properties**, and run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Speed of Motor: -0.0346 rad/s (-2.08 to 2.3)
- Voltage at Motor, pin AP: 23.4 V

## Why it is built this way
These figures describe this design: its parts, values and filter. A noise or load figure over a limit is something to tune in the circuit, not an error of the calculation. How exactly the Studio calculates is measured separately in the [accuracy benchmark](../benchmark.html).

- **Heat:** The hottest part for its limit is Rwire: about 58 °C, allowed are 155 °C, without a heat sink. Some values behind this are assumed. Type the datasheet values to make it reliable.
- **Ratings:** The most heavily used rating is the power of Rwire: 1.67 W of 5 W, 33 %. All other parts have more reserve, which they need for peaks, heat and age.
- **Run time and time step:** It simulates 600 ms, in steps of at most 100 µs. A longer run shows slower changes and takes longer to calculate.

## Why these parts, values and ratings
"Used" is the highest load in the tested run. Parts with the same task share a row; the text then names the neighbours of the first one.

| Part | Value or type | Why it is there and why this value | How hard it works |
|---|---|---|---|
| Supply | - | The input supply of the whole circuit: 24 V. Everything else, also the controller, gets its power from here. | - |
| Rwire | 200 mΩ | Stands for the resistance of the wires and the source (200 mΩ). Without it the simulation would show currents that are too good to be true. | Rating: 5 W power, 33 % used (1.67 W) in the tested run. Heat: 1.67 W, about 58 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| Motor | 12/8 switched reluctance motor (TI SPRA420) | The motor that is driven. Three-phase switched reluctance motor, 12 stator and 8 rotor teeth, 170 V DC bus, 4 A per phase. | - |
| Tacho | maxon DCT 22 DC tachometer (118909) | Measures the speed: 0.52 V for every 1000 rpm. | - |
| Rtacho | 10 kΩ | A light load for the output of the sensor or meter, so that its voltage is well defined. 10 kΩ takes almost no current, so the reading stays right. | Rating: 250 mW power, under 1 % used (8.89 nW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |

## Parts
5 parts: DC supply; 12/8 switched reluctance motor (TI SPRA420); maxon DCT 22 DC tachometer (118909); 2 resistors.

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
