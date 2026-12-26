# Single-phase motor with run capacitor

> Real parts. Nothing in this circuit needs a controller. Tested on 2026-12-26.

## What it is
Single-phase induction motor on 115 V, 60 Hz. The capacitor stays in the circuit: it makes the current of the auxiliary winding lead, so the field turns and the motor starts by itself.

## How to use it
1. In the Studio choose **File > Examples > Motors and drives > Single-phase motor with run capacitor**. An AI assistant uses `get_example` with the key `machine_capacitor_run`.
2. Press **Run**. It simulates 700 ms and can take up to about 5 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Select a part, change a value in **Properties**, and run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Speed of Motor: 188 rad/s
- Voltage at Crun, pin P: -5.62 V (-259 to 259)
- Voltage at Tacho, pin P: 0.929 V (0.896 to 0.964)

## Why it is built this way
These figures describe this design: its parts, values and filter. A noise or load figure over a limit is something to tune in the circuit, not an error of the calculation. How exactly the Studio calculates is measured separately in the [accuracy benchmark](../benchmark.html).

- **Heat:** The hottest part for its limit is Rload: about 63 °C, allowed are 155 °C, without a heat sink. Some values behind this are assumed. Type the datasheet values to make it reliable.
- **Ratings:** The most heavily used rating is the voltage of Crun: 262 V of 450 V, 58 %. All other parts have more reserve, which they need for peaks, heat and age.
- **Run time and time step:** It simulates 700 ms, in steps of at most 100 µs. A longer run shows slower changes and takes longer to calculate.

## Why these parts, values and ratings
"Used" is the highest load in the tested run. Parts with the same task share a row; the text then names the neighbours of the first one.

| Part | Value or type | Why it is there and why this value | How hard it works |
|---|---|---|---|
| Mains | - | The input: 115 V, 60 Hz. This is mains voltage: dangerous to touch in a real build. | - |
| Crun | 20 µF | Shifts the current of the second winding all the time, so that the single-phase motor turns evenly. | Rating: 450 V voltage, 58 % used (262 V); 3 A ripple current, 46 % used (1.39 A) in the tested run. |
| Motor | Century C236 single-phase motor | The motor that is driven. Single-phase capacitor-start induction motor, 115 V, 60 Hz, 1/3 hp (250 W), 1725 rpm, 5.2 A. | - |
| Tacho | maxon DCT 22 DC tachometer (118909) | Measures the speed: 0.52 V for every 1000 rpm. | - |
| Rtacho | 10 kΩ | A light load for the output of the sensor or meter, so that its voltage is well defined. 10 kΩ takes almost no current, so the reading stays right. | Rating: 250 mW power, under 1 % used (86.5 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Generator | maxon RE 40 DC motor (148867) | A second machine on the same shaft. It works as a generator and loads the motor, like the brake on a test bench. Brushed DC motor, 24 V, 150 W. | - |
| Rload | 1 Ω | Loads the generator on the shaft. The electrical power it takes is the torque the motor has to deliver. A smaller value would load the motor more. | Rating: 50 W power, 38 % used (19.1 W) in the tested run. Heat: 19.1 W, about 63 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |

## Parts
7 parts: AC power source; Century C236 single-phase motor; maxon DCT 22 DC tachometer (118909); maxon RE 40 DC motor (148867); 2 resistors, 1 capacitor.

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
