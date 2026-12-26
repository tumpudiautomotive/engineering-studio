# Matrix converter, three-phase in, one out

> Real parts, controlled by a program on a NUCLEO-F401RE. Tested on 2026-12-26.

## What it is
Turns three-phase 50 Hz directly into one 100 Hz output, without a DC bus: 10 V RMS mains with 1 mH chokes (each with a 10 ohm damping resistor) and 100 uF non-polar capacitors to the neutral, three two-way switches (six IRF540N) with UCC5390SC drivers and UCC14141-Q1 supplies, and a 20 ohm load. A NUCLEO-F401RE measures the three inputs and calculates the switching at 1 kHz (Venturini method). A 100 kohm resistor across each input switch keeps its middle point from floating while it is off. The LM7812 turns about 2 W into heat, so it has a small heat sink (Boyd (Aavid) 577202B00000G).

## How to use it
1. In the Studio choose **File > Examples > Mains, rectifiers and inverters > Matrix converter, three-phase in, one out**. An AI assistant uses `get_example` with the key `ac_matrix_three`.
2. Press **Run** and confirm that you trust the program. It simulates 24 ms and can take up to about 120 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Voltage at LoadX, pin P: 14.4 V (-0.801 to 23.2)
- Voltage at LoadX, pin N: 11.2 V (6.5 to 14.3)

## Why it is built this way
These figures describe this design: its parts, values and filter. A noise or load figure over a limit is something to tune in the circuit, not an error of the calculation. How exactly the Studio calculates is measured separately in the [accuracy benchmark](../benchmark.html).

- **Switching frequency:** 1 kHz, so one period takes 1 ms. A higher frequency would allow a smaller LfA and smaller capacitors, but the switches lose power at every edge. A lower one would need larger parts.
- **Heat:** The hottest part for its limit is U2: about 81 °C, allowed are 125 °C, with the heat sink chosen under Cooling. Some values behind this are assumed. Type the datasheet values to make it reliable.
- **Ratings:** The most heavily used rating is the voltage of CposCX: 15.1 V of 25 V, 60 %. All other parts have more reserve, which they need for peaks, heat and age.
- **Run time and time step:** It simulates 24 ms, in steps of at most 5 µs: at least 200 points in every switching period, and the edges are calculated finer. A longer run shows slower changes and takes longer to calculate.

## Why these parts, values and ratings
"Used" is the highest load in the tested run. Parts with the same task share a row; the text then names the neighbours of the first one.

| Part | Value or type | Why it is there and why this value | How hard it works |
|---|---|---|---|
| Mains | - | The input: 10 V, 50 Hz, three phases. This low voltage comes from a safety transformer, so the circuit can be tried without touching mains voltage. | - |
| RlineA, RlineB, RlineC | 200 mΩ | Stands for the resistance of the wires and the source (200 mΩ). Without it the simulation would show currents that are too good to be true. | Rating: 5 W power, under 1 % used (39.6 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| LfA, LfB, LfC | 1 mH | Coil of the mains side filter: it keeps the current pulses of the switches away from the mains. | Rating: 15 A peak current, 58 % used (8.65 A) in the tested run. |
| CfA, CfB, CfC | 100 µF | Mains side filter of the switches: it delivers their current pulses, so that the mains sees an almost smooth current. | Rating: 63 V voltage, 32 % used (20.4 V); 3 A ripple current, 11 % used (322 mA) in the tested run. |
| Drl0, Drl1, Drl2, Drail1, Drail2, Drail3 | 1N4007 | Rectifies a little mains power for the control electronics. | - |
| IsoAX, IsoBX, IsoCX | UCC14141-Q1 | Makes an isolated supply for one gate driver, because the switch it feeds sits on a wire that moves with the mains. | - |
| CviAX, CviBX, CviCX | 10 µF | Feeds the isolated gate supply, which takes its current in pulses. | Rating: 25 V voltage, 48 % used (12 V) in the tested run. |
| RpgAX, RpgBX, RpgCX | 10 kΩ | Holds the "power good" wire high until the isolated supply pulls it down. | Rating: 250 mW power, under 1 % used (1.07 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| RfaAX, RfaBX, RfaCX | 69.8 kΩ | Sets the output voltage of the isolated gate supply together with its partner: the supply compares their middle with 2.5 V. | Rating: 250 mW power, 2 % used (4.42 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| RfbAX, RfbBX, RfbCX | 10 kΩ | Sets the output voltage of the isolated gate supply together with its partner: the supply compares their middle with 2.5 V. | Rating: 250 mW power, under 1 % used (633 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| RfcAX, RfdAX, RfcBX, RfdBX, RfcCX, RfdCX | 10 kΩ | Sets the negative side of the isolated gate supply (its middle is compared with 2.5 V). A small negative gate voltage keeps the switch safely off. | Rating: 250 mW power, under 1 % used (628 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| RlimAX, RlimBX, RlimCX | 1 kΩ | Lets the isolated supply balance its plus and minus side. | Rating: 250 mW power, under 1 % used (578 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| CposAX, CposBX, CposCX | 10 µF | Holds the positive gate voltage. The gate is filled from this capacitor. | Rating: 25 V voltage, 60 % used (15.1 V); 500 mA ripple current, 2 % used (11.3 mA) in the tested run. |
| CnegAX, CnegBX, CnegCX | 33 µF | Holds the negative gate voltage, which keeps the switch safely off. | Rating: 16 V voltage, 31 % used (5.03 V); 500 mA ripple current, 4 % used (18 mA) in the tested run. |
| DrvAX, DrvBX, DrvCX | UCC5390SC | Drives a switch across an isolation gap. The controller stays on the safe side although the switch sits at mains or bus voltage. | - |
| Cd1AX, Cd1BX, Cd1CX | 100 nF | Covers the short current needs of the driver on the controller side. | Rating: 16 V voltage, 21 % used (3.3 V) in the tested run. |
| Cd2AX, Cd2BX, Cd2CX | 1 µF | Sits right at the gate driver and delivers the short gate current. | Rating: 50 V voltage, 40 % used (20.1 V); 500 mA ripple current, under 1 % used (4.06 mA) in the tested run. |
| RonAX0, RonBX0, RonCX0 | 10 Ω | Sets how fast the switch turns on. 10 Ω keeps the edge from ringing. | Rating: 250 mW power, under 1 % used (1.61 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| RoffAX0, RoffBX0, RoffCX0 | 4.7 Ω | Sets how fast the switch turns off. It is smaller than the resistor for switching on, so the switch is off before the next one turns on. | Rating: 250 mW power, under 1 % used (1.79 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| RgsAX0, RgsBX0, RgsCX0 | 10 kΩ | Keeps the switch off while nothing drives its gate, for example during the start. 10 kΩ is small enough to hold the gate and large enough not to load the driver. | Rating: 250 mW power, 4 % used (10.7 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| QiAX, QoAX, QiBX, QoBX, QiCX, QoCX | IRF540N | Half of a switch for alternating current: two MOSFETs back to back can block the voltage in both directions. | Rating: 100 V voltage, 26 % used (25.7 V) in the tested run. |
| LoadX | 20 Ω | The load that uses the output: 20 Ω. | Rating: 10 W power, 49 % used (4.9 W) in the tested run. Heat: 4.9 W, about 74 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| Craw | 470 µF | Smooths the rectified mains between two peaks, so that the small regulator always has enough input voltage. | Rating: 50 V voltage, 58 % used (28.8 V); 500 mA ripple current, 25 % used (124 mA) in the tested run. |
| U2 | LM7812 | Makes 12 V for the control side from the input. | Heat: 1.87 W, about 81 °C, with the heat sink chosen under Cooling (allowed: 125 °C). Some values behind this are assumed, so it is only a first idea. |
| C12 | 1 µF | Smooths the output of the small supply and keeps its regulator stable. 1 µF covers short current needs until the regulator reacts. | Rating: 25 V voltage, 48 % used (12 V) in the tested run. |
| U3 | TLV1117-33 | Makes the 3.3 V for the controller and the sensors. A linear regulator is simple and quiet, and the current is small enough for it. | Heat: 113 mW, about 36 °C (allowed: 125 °C). |
| C5 | 10 µF | Smooths the output of the small supply and keeps its regulator stable. 10 µF covers short current needs until the regulator reacts. | Rating: 10 V voltage, 33 % used (3.3 V) in the tested run. |
| Rva0, Rva1, Rva2 | 100 kΩ | Upper half of a voltage divider with Rvb0. It divides the voltage by 11, so that the part that measures it gets only a few volts. The large value wastes little: 9.09 µA per volt. | Rating: 250 mW power, under 1 % used (1.18 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Rvb0, Rvb1, Rvb2 | 10 kΩ | Lower half of the voltage divider with Rva0. The two values together set the ratio: the voltage is divided by 11. | Rating: 250 mW power, under 1 % used (118 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Rvf0, Rvf1, Rvf2 | 1 kΩ | Smooths the measured signal together with Cvf0: they let changes slower than about 16 kHz through and stop only short spikes, so the measurement is hardly delayed. | Rating: 250 mW power, under 1 % used (133 pW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Cvf0, Cvf1, Cvf2 | 1 nF | Smooths the measured signal together with Rvf0: they let changes slower than about 16 kHz through and stop only short spikes, so the measurement is hardly delayed. | Rating: 16 V voltage, 17 % used (2.7 V) in the tested run. |
| U1 | NUCLEO-F401RE | Runs the control program and drives DrvAX, DrvBX, DrvCX. A ready board is used, because it can be bought and programmed as it is. | - |
| RbAX, RbBX, RbCX | 100 kΩ | Gives a part that is switched off a defined voltage. Its value is so large that it takes almost no current. | Rating: 250 mW power, under 1 % used (264 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| RdA, RdB, RdC | 10 Ω | Damps the mains filter, so that the coil and capacitor next to it cannot swing. | Rating: 5 W power, under 1 % used (18.8 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |

## Parts
95 parts: 1N4007 × 6; IRF540N × 6; UCC14141-Q1 × 3; UCC5390SC × 3; Three-phase AC power source; LM7812; TLV1117-33; 46 resistors, 24 capacitors, 3 inductors; NUCLEO-F401RE.

## The program
Written in C. From its first lines:

```
Matrix converter, three-phase 50 Hz in -> one output at 100 Hz (q = 0.45, load to the mains star point), Venturini modulation at 1 kHz, on a NUCLEO-F401RE (16 MHz).
Every period each output is joined to input a, then b, then c for times da, db, dc with da + db + dc = 1:
d(j,k) = 1/3 + 2 v(j) w(k) / (3 Vm^2), v(j) the measured input voltages, w(k) the wanted output voltages.
Each two-way switch has a UCC5390SC whose IN+ and IN- make the window: the driver is on while IN+ is high and IN- is low.
switch (a,k): IN+ = GAP (on after 2 us), IN- = EA(k) (off at da)
switch (b,k): IN+ = SB(k) (on at da + 2 us), IN- = EB(k) (off at da + db)
switch (c,k): IN+ = SC(k) (on at da + db + 2 us), IN- low; it ends with the period
So one switch opens 2 us before the next one closes. All 13 signals are PWM2 outputs of four timers counting together:
GAP TIM1 CH1 PA8 (D7)  | output x: EA TIM1 CH2 PA9 (D8)  SB TIM1 CH3 PA10 (D2) EB TIM2 CH1 PA0 (A0) SC TIM2 CH2 PA1 (A1)
output y: EA TIM2 CH3 PA2 (D1) SB TIM2 CH4 PA3 (D0) EB TIM3 CH1 PA6 (D12) SC TIM3 CH2 PA7 (D11)
output z: EA TIM3 CH3 PB0 (A3) SB TIM4 CH1 PB6 (D10) EB TIM4 CH3 PB8 (D15) SC TIM4 CH4 PB9 (D14)
(D0 and D1 are also the ST-LINK serial port: open SB13/SB14 on a real board.)
The input voltages come on PA4 (A2), PC1 (A4), PC0 (A5) against the minus of the logic-supply bridge (1/11 dividers);
their mean is taken off, so they are line-to-neutral.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
