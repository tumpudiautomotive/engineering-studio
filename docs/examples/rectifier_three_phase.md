# Bridge rectifier, three-phase

> Real parts. Nothing in this circuit needs a controller. Tested on 2026-12-26.

## What it is
Three-phase six-diode bridge: six 1N5408, 1000 uF, 20 ohm load. The secondary's star point is left unconnected and the DC minus is the ground, as in a real supply. The mains comes in through a noise filter: a 47 µH coil in each wire between two film capacitors of 4.7 µF (class X2 for mains).

## How to use it
1. In the Studio choose **File > Examples > Mains, rectifiers and inverters > Bridge rectifier, three-phase**. An AI assistant uses `get_example` with the key `rectifier_three_phase`.
2. Press **Run**. It simulates 100 ms and can take up to about 10 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Select a part, change a value in **Properties**, and run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Voltage at Cfilter, pin P: 40.5 V (39 to 41.8)

## Why it is built this way
These figures describe this design: its parts, values and filter. A noise or load figure over a limit is something to tune in the circuit, not an error of the calculation. How exactly the Studio calculates is measured separately in the [accuracy benchmark](../benchmark.html).

- **Noise filter:** Cx1A, LfiltA, Cx2A, Cx1B, LfiltB, Cx2B, Cx1C and more keep the switching noise off the supply cable. Calculated result: 48 dB below the limit for homes (CISPR 32 class B). The wires of your real layout change this, so it is only a first idea.
- **Heat:** The hottest part for its limit is Load: about 80 °C, allowed are 155 °C, without a heat sink. Some values behind this are assumed. Type the datasheet values to make it reliable.
- **Ratings:** The most heavily used rating is the voltage of Cfilter: 41.8 V of 63 V, 66 %. All other parts have more reserve, which they need for peaks, heat and age.
- **Run time and time step:** It simulates 100 ms, in steps of at most 20 µs. A longer run shows slower changes and takes longer to calculate.

## Why these parts, values and ratings
"Used" is the highest load in the tested run. Parts with the same task share a row; the text then names the neighbours of the first one.

| Part | Value or type | Why it is there and why this value | How hard it works |
|---|---|---|---|
| Mains | - | The input: 18 V, 50 Hz, three phases. This low voltage comes from a safety transformer, so the circuit can be tried without touching mains voltage. | - |
| Cx1A, Cx2A, Cx1B, Cx2B, Cx1C, Cx2C | 4.7 µF | Part of the noise filter at the input: it short-circuits the noise between the wires. | Rating: 100 V voltage, 26 % used (25.6 V); 3 A ripple current, 1 % used (31.1 mA) in the tested run. |
| LfiltA, LfiltB, LfiltC | 47 µH | Coil of the noise filter at the input. It holds the switching noise back and lets the supply current through. With Cx1A (4.7 µF) it works above about 11 kHz. | Rating: 15 A peak current, 33 % used (4.91 A) in the tested run. |
| RlineA, RlineB, RlineC | 200 mΩ | Stands for the resistance of the wires and the source (200 mΩ). Without it the simulation would show currents that are too good to be true. | Rating: 5 W power, 20 % used (1.01 W) in the tested run. Heat: 1.01 W, about 45 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| D1, D4, D2, D5, D3, D6 | 1N5408 | Part of the mains rectifier: it lets the current through in one direction only. A slow, robust type is right here, because the mains changes slowly. | Heat: 327 mW, about 45 °C (allowed: 150 °C). Some values behind this are assumed, so it is only a first idea. |
| Cfilter | 1 mF | Holds the output voltage between two mains peaks. A larger value gives less ripple but higher current peaks in the diodes. | Rating: 63 V voltage, 66 % used (41.8 V); 3 A ripple current, 62 % used (1.85 A) in the tested run. |
| Load | 20 Ω | The load that uses the output: 20 Ω. | Rating: 150 W power, 55 % used (82.2 W) in the tested run. Heat: 82.2 W, about 80 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |

## Parts
21 parts: 1N5408 × 6; Three-phase AC power source; 4 resistors, 7 capacitors, 3 inductors.

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
