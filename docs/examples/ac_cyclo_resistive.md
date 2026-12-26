# Cycloconverter

> Real parts, controlled by a program on an Arduino Uno. Tested on 2026-12-26.

## What it is
Single-phase SCR cycloconverter: 18-0-18 V centre-tapped winding, four BT151-800R (two groups of two), 10 ohm load from the joined cathodes / anodes to the centre tap. Gates through UCC5390SC isolated drivers (470 ohm on and off, 1 kohm gate to cathode) on the +15 V side of UCC14141-Q1 supplies, one per cathode node (the gate is off at 0 V: a thyristor needs no negative bias); logic and 12 V from the winding itself. The LM7812 turns about 2 W into heat, so it has a small heat sink (Boyd (Aavid) 577202B00000G). The mains comes in through a noise filter: a 47 µH coil in each wire between two film capacitors of 4.7 µF (class X2 for mains).

## How to use it
1. In the Studio choose **File > Examples > Mains, rectifiers and inverters > Cycloconverter**. An AI assistant uses `get_example` with the key `ac_cyclo_resistive`.
2. Press **Run** and confirm that you trust the program. It simulates 130 ms and can take up to about 100 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Voltage at Load, pin P: -3.9 V (-25.3 to 23.8)
- Voltage at P1, pin A: 4.26 V (-25.3 to 25.4)

## Why it is built this way
These figures describe this design: its parts, values and filter. A noise or load figure over a limit is something to tune in the circuit, not an error of the calculation. How exactly the Studio calculates is measured separately in the [accuracy benchmark](../benchmark.html).

- **Noise filter:** Cx1A, LfiltA, Cx2A, Cx1B, LfiltB, Cx2B keep the switching noise off the supply cable. Calculated result: 28 dB below the limit for homes (CISPR 32 class B). The wires of your real layout change this, so it is only a first idea.
- **Heat:** The hottest part for its limit is U2: about 82 °C, allowed are 125 °C, with the heat sink chosen under Cooling. Some values behind this are assumed. Type the datasheet values to make it reliable.
- **Ratings:** The most heavily used rating is the ripple current of Craw: 378 mA of 500 mA, 76 %. All other parts have more reserve, which they need for peaks, heat and age.
- **Run time and time step:** It simulates 130 ms, in steps of at most 20 µs. A longer run shows slower changes and takes longer to calculate.

## Why these parts, values and ratings
"Used" is the highest load in the tested run. Parts with the same task share a row; the text then names the neighbours of the first one.

| Part | Value or type | Why it is there and why this value | How hard it works |
|---|---|---|---|
| Mains | - | The input: 18 V, 50 Hz. This low voltage comes from a safety transformer, so the circuit can be tried without touching mains voltage. | - |
| Cx1A, Cx2A, Cx1B, Cx2B | 4.7 µF | Part of the noise filter at the input: it short-circuits the noise between the wires. | Rating: 100 V voltage, 27 % used (26.6 V); 3 A ripple current, 2 % used (66.1 mA) in the tested run. |
| LfiltA, LfiltB | 47 µH | Coil of the noise filter at the input. It holds the switching noise back and lets the supply current through. With Cx1A (4.7 µF) it works above about 11 kHz. | Rating: 15 A peak current, 26 % used (3.86 A) in the tested run. |
| RwA, RwB | 200 mΩ | Stands for the resistance of the wires and the source (200 mΩ). Without it the simulation would show currents that are too good to be true. | Rating: 5 W power, 7 % used (355 mW) in the tested run. Heat: 355 mW, about 32 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| P1, P2, N1, N2 | BT151-800R | Switches on with a gate pulse at a chosen moment of the mains wave and goes off by itself when the current ends. The later the pulse, the less voltage reaches the load. | - |
| Load | 10 Ω | The load that uses the output: 10 Ω. | Rating: 50 W power, 43 % used (21.5 W) in the tested run. Heat: 21.5 W, about 68 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| IsoO, IsoB, IsoA | UCC14141-Q1 | Makes an isolated supply for one gate driver, because the switch it feeds sits on a wire that moves with the mains. | - |
| CviO, CviB, CviA | 10 µF | Feeds the isolated gate supply, which takes its current in pulses. | Rating: 25 V voltage, 48 % used (12 V) in the tested run. |
| RpgO, RpgB, RpgA | 10 kΩ | Holds the "power good" wire high until the isolated supply pulls it down. | Rating: 250 mW power, under 1 % used (2.45 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| RfaO, RfaB, RfaA | 69.8 kΩ | Sets the output voltage of the isolated gate supply together with its partner: the supply compares their middle with 2.5 V. | Rating: 250 mW power, 2 % used (4.42 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| RfbO, RfbB, RfbA | 10 kΩ | Sets the output voltage of the isolated gate supply together with its partner: the supply compares their middle with 2.5 V. | Rating: 250 mW power, under 1 % used (633 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| RfcO, RfdO, RfcB, RfdB, RfcA, RfdA | 10 kΩ | Sets the negative side of the isolated gate supply (its middle is compared with 2.5 V). A small negative gate voltage keeps the switch safely off. | Rating: 250 mW power, under 1 % used (652 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| RlimO, RlimB, RlimA | 1 kΩ | Lets the isolated supply balance its plus and minus side. | Rating: 250 mW power, 5 % used (12.6 mW) in the tested run. |
| CposO, CposB, CposA | 10 µF | Holds the positive gate voltage. The gate is filled from this capacitor. | Rating: 25 V voltage, 60 % used (15.1 V) in the tested run. |
| CnegO, CnegB, CnegA | 33 µF | Holds the negative gate voltage, which keeps the switch safely off. | Rating: 16 V voltage, 35 % used (5.6 V); 500 mA ripple current, under 1 % used (3.81 mA) in the tested run. |
| DrvP1, DrvP2, DrvN1, DrvN2 | UCC5390SC | Drives a switch across an isolation gap. The controller stays on the safe side although the switch sits at mains or bus voltage. | - |
| Cd1P1, Cd1P2, Cd1N1, Cd1N2 | 100 nF | Covers the short current needs of the driver on the controller side. | Rating: 16 V voltage, 31 % used (5 V) in the tested run. |
| Cd2P1, Cd2P2, Cd2N1, Cd2N2 | 1 µF | Sits right at the gate driver and delivers the short gate current. | Rating: 50 V voltage, 30 % used (15.1 V) in the tested run. |
| RonP10, RonP20, RonN10, RonN20 | 470 Ω | Limits the gate current of the thyristor to what it needs to switch on. | Rating: 250 mW power, 4 % used (9.65 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| RoffP10, RoffP20, RoffN10, RoffN20 | 470 Ω | Lets the gate current of the thyristor end quickly. | Rating: 250 mW power, under 1 % used (4.01 nW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| RgsP10, RgsP20, RgsN10, RgsN20 | 1 kΩ | Keeps the switch off while nothing drives its gate, for example during the start. 1 kΩ is small enough to hold the gate and large enough not to load the driver. | Rating: 250 mW power, under 1 % used (10.3 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Drail1, Drail2 | 1N4007 | Rectifies a little mains power for the control electronics. | Heat: 67.2 mW, about 32 °C (allowed: 150 °C). Some values behind this are assumed, so it is only a first idea. |
| Craw | 470 µF | Smooths the rectified mains between two peaks, so that the small regulator always has enough input voltage. | Rating: 500 mA ripple current, 76 % used (378 mA); 50 V voltage, 49 % used (24.6 V) in the tested run. |
| U2 | LM7812 | Makes 12 V for the control side from the input. | Heat: 1.9 W, about 82 °C, with the heat sink chosen under Cooling (allowed: 125 °C). Some values behind this are assumed, so it is only a first idea. |
| C12 | 1 µF | Smooths the output of the small supply and keeps its regulator stable. 1 µF covers short current needs until the regulator reacts. | Rating: 25 V voltage, 48 % used (12 V) in the tested run. |
| U3 | TLV1117-50 | Makes the 5 V for the controller and the sensors. A linear regulator is simple and quiet, and the current is small enough for it. | Heat: 118 mW, about 36 °C (allowed: 125 °C). |
| C5 | 10 µF | Smooths the output of the small supply and keeps its regulator stable. 10 µF covers short current needs until the regulator reacts. | Rating: 10 V voltage, 50 % used (5 V) in the tested run. |
| RzA, RzB | 47 kΩ | Upper half of a voltage divider with RzbA. It divides the voltage by 5.7, so that the part that measures it gets only a few volts. The large value wastes little: 17.5 µA per volt. | Rating: 500 mW power, 1 % used (5.3 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| RzbA, RzbB | 10 kΩ | Lower half of the voltage divider with RzA. The two values together set the ratio: the voltage is divided by 5.7. | Rating: 250 mW power, under 1 % used (552 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| RzfA, RzfB | 1 kΩ | Limits the current into the controller pin, so that the small diode can hold the voltage within its limits. | Rating: 250 mW power, under 1 % used (37.4 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| DzA, DzB | 1N4148 | Keeps the voltage at the controller pin within its limits during the negative half wave. | - |
| U1 | Arduino Uno / ATmega328P | Runs the control program and drives DrvN1, DrvN2, DrvP1, DrvP2. A ready board is used, because it can be bought and programmed as it is. | - |

## Parts
84 parts: BT151-800R × 4; UCC5390SC × 4; UCC14141-Q1 × 3; 1N4007 × 2; 1N4148 × 2; Centre-tapped AC source; LM7812; TLV1117-50; 39 resistors, 24 capacitors, 2 inductors; Arduino Uno.

## The program
Written in C++ (Arduino). From its first lines:

```
SCR cycloconverter on an Arduino Uno: 50 Hz in, 16.7 Hz out (a third), into a 10 ohm load from an 18-0-18 V winding.
Positive group: SCR P1 (end A -> load, gate D9) and P2 (end B -> load, D10). Negative group: N1 (load -> end B, D11) and
N2 (load -> end A, D12). Each gate goes through a UCC5390SC isolated driver: three of the four cathodes are on line nodes.
Dividers on A0 (end A) and A1 (end B) show which half wave runs. Three half waves come from the positive group, the next
three from the negative group; in each one the SCR is fired 60 degrees after the zero crossing with a 500 us pulse.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
