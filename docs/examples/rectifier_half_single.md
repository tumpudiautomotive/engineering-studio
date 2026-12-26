# Half-wave rectifier, single-phase

> Real parts. Nothing in this circuit needs a controller. Tested on 2026-12-26.

## What it is
Half-wave rectifier: 18 V RMS secondary, one 1N5408, 2200 uF, 20 ohm load. The mains comes in through a noise filter: a 47 µH coil in the live wire between two film capacitors of 4.7 µF (class X2 for mains).

## How to use it
1. In the Studio choose **File > Examples > Mains, rectifiers and inverters > Half-wave rectifier, single-phase**. An AI assistant uses `get_example` with the key `rectifier_half_single`.
2. Press **Run**. It simulates 100 ms and can take up to about 5 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Select a part, change a value in **Properties**, and run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Voltage at Cfilter, pin P: 20.1 V (16.7 to 24.5)
- Voltage at Rline, pin P: -3.25 V (-25.5 to 25.6)

## Why it is built this way
These figures describe this design: its parts, values and filter. A noise or load figure over a limit is something to tune in the circuit, not an error of the calculation. How exactly the Studio calculates is measured separately in the [accuracy benchmark](../benchmark.html).

- **Noise filter:** Cx1, Lfilt, Cx2, Cfilter keep the switching noise off the supply cable. Calculated result: 47 dB below the limit for homes (CISPR 32 class B). The wires of your real layout change this, so it is only a first idea.
- **Heat:** The hottest part for its limit is Load: about 67 °C, allowed are 155 °C, without a heat sink. Some values behind this are assumed. Type the datasheet values to make it reliable.
- **Ratings:** The most heavily used rating is the ripple current of Cfilter: 2.36 A of 3 A, 79 %. All other parts have more reserve, which they need for peaks, heat and age.
- **Run time and time step:** It simulates 100 ms, in steps of at most 20 µs. A longer run shows slower changes and takes longer to calculate.

## Why these parts, values and ratings
"Used" is the highest load in the tested run. Parts with the same task share a row; the text then names the neighbours of the first one.

| Part | Value or type | Why it is there and why this value | How hard it works |
|---|---|---|---|
| Mains | - | The input: 18 V, 50 Hz. This low voltage comes from a safety transformer, so the circuit can be tried without touching mains voltage. | - |
| Cx1, Cx2 | 4.7 µF | Part of the noise filter at the input: it short-circuits the noise between the wires. | Rating: 100 V voltage, 26 % used (25.6 V); 3 A ripple current, under 1 % used (29.1 mA) in the tested run. |
| Lfilt | 47 µH | Coil of the noise filter at the input. It holds the switching noise back and lets the supply current through. With Cx1 (4.7 µF) it works above about 11 kHz. | Rating: 15 A peak current, 67 % used (10.1 A) in the tested run. |
| Rline | 200 mΩ | Stands for the resistance of the wires and the source (200 mΩ). Without it the simulation would show currents that are too good to be true. | Rating: 5 W power, 25 % used (1.25 W) in the tested run. Heat: 1.25 W, about 50 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| D1 | 1N5408 | Part of the mains rectifier: it lets the current through in one direction only. A slow, robust type is right here, because the mains changes slowly. | Heat: 572 mW, about 59 °C (allowed: 150 °C). Some values behind this are assumed, so it is only a first idea. |
| Cfilter | 2.2 mF | Holds the output voltage between two mains peaks. A larger value gives less ripple but higher current peaks in the diodes. | Rating: 3 A ripple current, 79 % used (2.36 A); 35 V voltage, 70 % used (24.5 V) in the tested run. |
| Load | 20 Ω | The load that uses the output: 20 Ω. | Rating: 50 W power, 42 % used (20.9 W) in the tested run. Heat: 20.9 W, about 67 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |

## Parts
8 parts: AC power source; 1N5408; 2 resistors, 3 capacitors, 1 inductor.

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
