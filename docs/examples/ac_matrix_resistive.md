# Matrix switching, three-phase

> Real parts, controlled by a program on an Arduino Uno. Tested on 2026-12-26.

## What it is
Matrix converter as a switch matrix: each output moves to the next input after 10 ms, at the moment the two input voltages are equal. Arduino Uno, nine UCC5390SC with UCC14141-Q1 supplies, 18 IRF540N.

## How to use it
1. In the Studio choose **File > Examples > Mains, rectifiers and inverters > Matrix switching, three-phase**. An AI assistant uses `get_example` with the key `ac_matrix_resistive`.
2. Press **Run** and confirm that you trust the program. It simulates 30 ms and can take up to about 130 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Voltage at LoadX, pin P: 9.19 V (-0.875 to 22.1)
- Voltage at LoadX, pin N: 10.8 V (6.41 to 14.1)

## Why it is built this way
These figures describe this design: its parts, values and filter. A noise or load figure over a limit is something to tune in the circuit, not an error of the calculation. How exactly the Studio calculates is measured separately in the [accuracy benchmark](../benchmark.html).

- **Heat:** The hottest part for its limit is U2: about 103 °C, allowed are 125 °C, with the heat sink chosen under Cooling. Some values behind this are assumed. Type the datasheet values to make it reliable.
- **Ratings:** The most heavily used rating is the ripple current of Craw: 372 mA of 500 mA, 74 %. All other parts have more reserve, which they need for peaks, heat and age.
- **Run time and time step:** It simulates 30 ms, in steps of at most 10 µs. A longer run shows slower changes and takes longer to calculate.

## Why these parts, values and ratings
"Used" is the highest load in the tested run. Parts with the same task share a row; the text then names the neighbours of the first one.

| Part | Value or type | Why it is there and why this value | How hard it works |
|---|---|---|---|
| Mains | - | The input: 10 V, 50 Hz, three phases. This low voltage comes from a safety transformer, so the circuit can be tried without touching mains voltage. | - |
| RlineA, RlineB, RlineC | 200 mΩ | Stands for the resistance of the wires and the source (200 mΩ). Without it the simulation would show currents that are too good to be true. | Rating: 5 W power, 4 % used (181 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. Heat: 181 mW, about 29 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| LfA, LfB, LfC | 500 µH | Coil of the mains side filter: it keeps the current pulses of the switches away from the mains. | Rating: 12 A peak current, 74 % used (8.87 A) in the tested run. |
| CfA, CfB, CfC | 10 µF | Mains side filter of the switches: it delivers their current pulses, so that the mains sees an almost smooth current. | Rating: 63 V voltage, 50 % used (31.6 V); 3 A ripple current, 4 % used (109 mA) in the tested run. |
| Drl0, Drl1, Drl2, Drail1, Drail2, Drail3 | 1N4007 | Rectifies a little mains power for the control electronics. | Heat: 90.2 mW, about 34 °C (allowed: 150 °C). Some values behind this are assumed, so it is only a first idea. |
| IsoAX, IsoAY, IsoAZ, IsoBX, IsoBY, IsoBZ and more | UCC14141-Q1 | Makes an isolated supply for one gate driver, because the switch it feeds sits on a wire that moves with the mains. | - |
| CviAX, CviAY, CviAZ, CviBX, CviBY, CviBZ and more | 10 µF | Feeds the isolated gate supply, which takes its current in pulses. | Rating: 25 V voltage, 48 % used (12 V) in the tested run. |
| RpgAX, RpgAY, RpgAZ, RpgBX, RpgBY, RpgBZ and more | 10 kΩ | Holds the "power good" wire high until the isolated supply pulls it down. | Rating: 250 mW power, under 1 % used (2.45 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| RfaAX, RfaAY, RfaAZ, RfaBX, RfaBY, RfaBZ and more | 69.8 kΩ | Sets the output voltage of the isolated gate supply together with its partner: the supply compares their middle with 2.5 V. | Rating: 250 mW power, 2 % used (4.42 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| RfbAX, RfbAY, RfbAZ, RfbBX, RfbBY, RfbBZ and more | 10 kΩ | Sets the output voltage of the isolated gate supply together with its partner: the supply compares their middle with 2.5 V. | Rating: 250 mW power, under 1 % used (634 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| RfcAX, RfdAX, RfcAY, RfdAY, RfcAZ, RfdAZ and more | 10 kΩ | Sets the negative side of the isolated gate supply (its middle is compared with 2.5 V). A small negative gate voltage keeps the switch safely off. | Rating: 250 mW power, under 1 % used (628 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| RlimAX, RlimAY, RlimAZ, RlimBX, RlimBY, RlimBZ and more | 1 kΩ | Lets the isolated supply balance its plus and minus side. | Rating: 250 mW power, under 1 % used (817 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| CposAX, CposAY, CposAZ, CposBX, CposBY, CposBZ and more | 10 µF | Holds the positive gate voltage. The gate is filled from this capacitor. | Rating: 25 V voltage, 60 % used (15.1 V) in the tested run. |
| CnegAX, CnegAY, CnegAZ, CnegBX, CnegBY, CnegBZ and more | 33 µF | Holds the negative gate voltage, which keeps the switch safely off. | Rating: 16 V voltage, 31 % used (5.03 V); 500 mA ripple current, under 1 % used (4.71 mA) in the tested run. |
| DrvAX, DrvAY, DrvAZ, DrvBX, DrvBY, DrvBZ and more | UCC5390SC | Drives a switch across an isolation gap. The controller stays on the safe side although the switch sits at mains or bus voltage. | - |
| Cd1AX, Cd1AY, Cd1AZ, Cd1BX, Cd1BY, Cd1BZ and more | 100 nF | Covers the short current needs of the driver on the controller side. | Rating: 16 V voltage, 31 % used (5 V) in the tested run. |
| Cd2AX, Cd2AY, Cd2AZ, Cd2BX, Cd2BY, Cd2BZ and more | 1 µF | Sits right at the gate driver and delivers the short gate current. | Rating: 50 V voltage, 40 % used (20.1 V) in the tested run. |
| RonAX0, RonAY0, RonAZ0, RonBX0, RonBY0, RonBZ0 and more | 10 Ω | Sets how fast the switch turns on. 10 Ω keeps the edge from ringing. | Rating: 250 mW power, under 1 % used (7.19 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| RoffAX0, RoffAY0, RoffAZ0, RoffBX0, RoffBY0, RoffBZ0 and more | 4.7 Ω | Sets how fast the switch turns off. It is smaller than the resistor for switching on, so the switch is off before the next one turns on. | Rating: 250 mW power, under 1 % used (129 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| RgsAX0, RgsAY0, RgsAZ0, RgsBX0, RgsBY0, RgsBZ0 and more | 10 kΩ | Keeps the switch off while nothing drives its gate, for example during the start. 10 kΩ is small enough to hold the gate and large enough not to load the driver. | Rating: 250 mW power, 9 % used (22.6 mW) in the tested run. |
| QiAX, QoAX, QiAY, QoAY, QiAZ, QoAZ and more | IRF540N | Half of a switch for alternating current: two MOSFETs back to back can block the voltage in both directions. | Rating: 100 V voltage, 27 % used (26.9 V) in the tested run. |
| LoadX, LoadY, LoadZ | 20 Ω | The load that uses the output: 20 Ω. | Rating: 10 W power, 66 % used (6.58 W) in the tested run. Heat: 6.58 W, about 91 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| Craw | 470 µF | Smooths the rectified mains between two peaks, so that the small regulator always has enough input voltage. | Rating: 500 mA ripple current, 74 % used (372 mA); 50 V voltage, 59 % used (29.6 V) in the tested run. |
| U2 | LM7812 | Makes 12 V for the control side from the input. | Heat: 4.45 W, about 103 °C, with the heat sink chosen under Cooling (allowed: 125 °C). Some values behind this are assumed, so it is only a first idea. |
| C12 | 1 µF | Smooths the output of the small supply and keeps its regulator stable. 1 µF covers short current needs until the regulator reacts. | Rating: 25 V voltage, 48 % used (12 V) in the tested run. |
| U3 | TLV1117-50 | Makes the 5 V for the controller and the sensors. A linear regulator is simple and quiet, and the current is small enough for it. | Heat: 199 mW, about 44 °C (allowed: 125 °C). |
| C5 | 10 µF | Smooths the output of the small supply and keeps its regulator stable. 10 µF covers short current needs until the regulator reacts. | Rating: 10 V voltage, 50 % used (5 V) in the tested run. |
| Rva0, Rva1, Rva2 | 100 kΩ | Upper half of a voltage divider with Rvb0. It divides the voltage by 11, so that the part that measures it gets only a few volts. The large value wastes little: 9.09 µA per volt. | Rating: 250 mW power, under 1 % used (2.32 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Rvb0, Rvb1, Rvb2 | 10 kΩ | Lower half of the voltage divider with Rva0. The two values together set the ratio: the voltage is divided by 11. | Rating: 250 mW power, under 1 % used (232 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Rvf0, Rvf1, Rvf2 | 1 kΩ | Smooths the measured signal together with Cvf0: they let changes slower than about 16 kHz through and stop faster noise. | Rating: 250 mW power, under 1 % used (245 pW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Cvf0, Cvf1, Cvf2 | 1 nF | Smooths the measured signal together with Rvf0: they let changes slower than about 16 kHz through and stop faster noise. | Rating: 16 V voltage, 17 % used (2.78 V) in the tested run. |
| U1 | Arduino Uno / ATmega328P | Runs the control program and drives DrvAX, DrvAY, DrvAZ, DrvBX and more. A ready board is used, because it can be bought and programmed as it is. | - |

## Parts
199 parts: IRF540N × 18; UCC14141-Q1 × 9; UCC5390SC × 9; 1N4007 × 6; Three-phase AC power source; LM7812; TLV1117-50; 96 resistors, 54 capacitors, 3 inductors; Arduino Uno.

## The program
Written in C++ (Arduino). From its first lines:

```
Matrix converter used as a three-phase switch matrix, on an Arduino Uno. Output x starts on input a, y on b, z on c; after
10 ms each output moves on by one input (x to b, y to c, z to a). An output only moves when its old and new input have the
same voltage (their difference changes sign), so the switch over takes no current spike; the old switch opens 20 us before
the new one closes. Gates: switch (input j, output k) on pin 2 + 3 j + k, through a UCC5390SC isolated driver.
The line voltages come on A0, A1, A2 (against the minus of the logic-supply bridge, 1/11 dividers).
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
