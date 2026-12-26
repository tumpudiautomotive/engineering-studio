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

- Voltage at LoadX, pin P: 14.4 V (-0.803 to 23.2)
- Voltage at LoadX, pin N: 11.2 V (6.5 to 14.3)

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
