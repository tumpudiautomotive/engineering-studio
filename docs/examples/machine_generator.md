# Alternator with a resistive load

> Real parts. Nothing in this circuit needs a controller. Tested on 2026-12-26.

## What it is
DB42S03 turned by a RE 40 and used as a three-phase alternator on three 10 ohm resistors, with a power meter on phase U.

## How to use it
1. In the Studio choose **File > Examples > Motors and drives > Alternator with a resistive load**. An AI assistant uses `get_example` with the key `machine_generator`.
2. Press **Run**. It simulates 100 ms and can take up to about 15 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Select a part, change a value in **Properties**, and run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Voltage at Alternator, pin U: -0.0544 V (-7.55 to 7.56)
- Speed of Motor: 388 rad/s

## Why it is built this way
These figures describe this design: its parts, values and filter. A noise or load figure over a limit is something to tune in the circuit, not an error of the calculation. How exactly the Studio calculates is measured separately in the [accuracy benchmark](../benchmark.html).

- **Heat:** The hottest part for its limit is U3: about 32 °C, allowed are 125 °C, without a heat sink.
- **Ratings:** The most heavily used rating is the voltage of Cin: 12 V of 35 V, 34 %. All other parts have more reserve, which they need for peaks, heat and age.
- **Run time and time step:** It simulates 100 ms, in steps of at most 10 µs. A longer run shows slower changes and takes longer to calculate.

## Why these parts, values and ratings
"Used" is the highest load in the tested run. Parts with the same task share a row; the text then names the neighbours of the first one.

| Part | Value or type | Why it is there and why this value | How hard it works |
|---|---|---|---|
| Supply | - | The input supply of the whole circuit: 12 V. Everything else, also the controller, gets its power from here. | - |
| Cin | 470 µF | Delivers the current pulses of the switches, so that the supply sees an almost steady current. | Rating: 35 V voltage, 34 % used (12 V) in the tested run. |
| U3 | TLV1117-33 | Makes the 3.3 V for the controller and the sensors. A linear regulator is simple and quiet, and the current is small enough for it. | Heat: 70.6 mW, about 32 °C (allowed: 125 °C). |
| C33, C5 | 10 µF | Smooths the output of the small supply and keeps its regulator stable. 10 µF covers short current needs until the regulator reacts. | Rating: 10 V voltage, 33 % used (3.3 V) in the tested run. |
| Rs | 1 mΩ | Measures the current: every ampere gives 1 mV. Amp makes that large enough for the controller. The value is small so that little is lost: 979 µW in the tested run. | Rating: 2 W power, under 1 % used (979 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Camp | 100 nF | Sits right at the supply pin of the amplifier and covers its short current needs. 100 nF is the usual value for a chip that takes little current. | Rating: 16 V voltage, 21 % used (3.3 V) in the tested run. |
| Amp | INA240A1 current-sense amplifier | Makes the small voltage of the current shunt 20 times larger, so that the controller can read it. This type also ignores the fast jumps of a switched wire. | - |
| Ria, Rtacho | 10 kΩ | A light load for the output of the sensor or meter, so that its voltage is well defined. 10 kΩ takes almost no current, so the reading stays right. | Rating: 250 mW power, under 1 % used (279 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Motor | maxon RE 40 DC motor (148867) | The motor that is driven. Brushed DC motor, 24 V, 150 W. | - |
| Torque | burster 8661-5001 torque sensor (1 N m) | Sits in the shaft and measures the torque, so that you can see what the motor really delivers. | - |
| Rtorque | 1 MΩ | A light load for the output of the sensor or meter, so that its voltage is well defined. 1 MΩ takes almost no current, so the reading stays right. | Rating: 250 mW power, under 1 % used (79.6 nW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Tacho | maxon DCT 22 DC tachometer (118909) | Measures the speed: 0.52 V for every 1000 rpm. | - |
| Alternator | Nanotec DB42S03 brushless motor | The generator that is controlled. Three-phase brushless motor with Hall sensors, 24 V, 26 W, 8 poles. | - |
| U4 | TLV1117-50 | Makes the 5 V for the parts that need 5 V. A linear regulator is simple and quiet, and the current is small enough for it. | Heat: 60 mW, about 31 °C (allowed: 125 °C). |
| Meter | Hioki PW3335-02 power meter | Measures volts, amperes, watts and power factor like the instrument on a test bench. | - |
| LoadU, LoadV, LoadW | 10 Ω | The load that uses the output: 10 Ω. | Rating: 25 W power, 11 % used (2.81 W) in the tested run. Heat: 2.81 W, about 36 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| RmU, RmS | 10 MΩ | Upper part of the voltage measurement: it brings a high voltage down to the range of the controller. | Rating: 250 mW power, under 1 % used (50.6 nW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| RmI, RmP, RmPF, RmAH, RmWH | 10 MΩ | A light load for the output of the sensor or meter, so that its voltage is well defined. 10 MΩ takes almost no current, so the reading stays right. | Rating: 250 mW power, under 1 % used (28.4 nW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |

## Parts
27 parts: DC supply; TLV1117-33; INA240A1 current-sense amplifier; maxon RE 40 DC motor (148867); burster 8661-5001 torque sensor (1 N m); maxon DCT 22 DC tachometer (118909); Nanotec DB42S03 brushless motor; TLV1117-50; Hioki PW3335-02 power meter; 14 resistors, 4 capacitors.

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
