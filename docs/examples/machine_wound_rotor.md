# Slip-ring motor with rotor resistors

> Real parts. Nothing in this circuit needs a controller. Tested on 2026-12-26.

## What it is
Slip-ring motor on the mains with fixed resistors in the rotor circuit: more torque and less current at the start, but more slip when it runs.

## How to use it
1. In the Studio choose **File > Examples > Motors and drives > Slip-ring motor with rotor resistors**. An AI assistant uses `get_example` with the key `machine_wound_rotor`.
2. Press **Run**. It simulates 500 ms and can take up to about 10 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Select a part, change a value in **Properties**, and run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Speed of Motor: 86.7 rad/s (81.8 to 90.7)
- Voltage at Motor, pin RU: -0.272 V (-5.48 to 5.01)

## Why it is built this way
These figures describe this design: its parts, values and filter. A noise or load figure over a limit is something to tune in the circuit, not an error of the calculation. How exactly the Studio calculates is measured separately in the [accuracy benchmark](../benchmark.html).

- **Heat:** The hottest part for its limit is RrU: about 32 °C, allowed are 155 °C, without a heat sink. Some values behind this are assumed. Type the datasheet values to make it reliable.
- **Ratings:** The most heavily used rating is the power of RrU: 21.2 W of 300 W, 7 %. All other parts have more reserve, which they need for peaks, heat and age.
- **Run time and time step:** It simulates 500 ms, in steps of at most 100 µs. A longer run shows slower changes and takes longer to calculate.

## Why these parts, values and ratings
"Used" is the highest load in the tested run. Parts with the same task share a row; the text then names the neighbours of the first one.

| Part | Value or type | Why it is there and why this value | How hard it works |
|---|---|---|---|
| Mains | - | The input: 230 V, 50 Hz, three phases. This is mains voltage: dangerous to touch in a real build. | - |
| Motor | SZUDe36a slip-ring motor (1.5 kW) | The motor that is driven. Three-phase motor with a wound rotor on three slip rings: 230 V per phase, 50 Hz, 4.1 A, 1.5 kW, 920 rpm. | - |
| Tacho | maxon DCT 22 DC tachometer (118909) | Measures the speed: 0.52 V for every 1000 rpm. | - |
| Rtacho | 10 kΩ | A light load for the output of the sensor or meter, so that its voltage is well defined. 10 kΩ takes almost no current, so the reading stays right. | Rating: 250 mW power, under 1 % used (16.1 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| RrU, RrV, RrW | 1 Ω | Rotor resistor: it gives the motor more torque and less current at low speed. | Rating: 300 W power, 7 % used (21.2 W) in the tested run. Heat: 21.2 W, about 32 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |

## Parts
7 parts: Three-phase AC power source; SZUDe36a slip-ring motor (1.5 kW); maxon DCT 22 DC tachometer (118909); 4 resistors.

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
