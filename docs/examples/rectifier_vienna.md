# Vienna rectifier, three-phase

> Real parts, controlled by a program on a NUCLEO-F401RE. Tested on 2026-12-26.

## What it is
Three-phase Vienna rectifier: draws sine-wave currents from the mains with only three switched points, and makes a DC bus split into two halves. The control runs at 10 kHz and the switching at 5 kHz. The two bus capacitors start at 20 V each, as when the rectifier is already running, so the run stays short.

## How to use it
1. In the Studio choose **File > Examples > Mains, rectifiers and inverters > Vienna rectifier, three-phase**. An AI assistant uses `get_example` with the key `rectifier_vienna`.
2. Press **Run** and confirm that you trust the program. It simulates 25 ms and can take up to about 235 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Voltage at Cup, pin P: 41.7 V (37.8 to 43.2)
- Voltage at Cup, pin N: 20.6 V (18.8 to 21.8)

## Parts
105 parts: MUR460 × 6; IRF540N × 6; UCC14141-Q1 × 3; UCC5390SC × 3; 1N4007 × 3; INA240A1 current-sense amplifier × 2; Three-phase AC power source; LM7812; TLV1117-33; 48 resistors, 27 capacitors, 3 inductors; NUCLEO-F401RE.

## The program
Written in C. From its first lines:

```
Vienna rectifier, 10 V RMS per phase -> 40 V DC split by two capacitors, unity power factor, on a NUCLEO-F401RE (16 MHz).
Each phase has a two-way switch (two MOSFETs back to back, one UCC5390SC isolated driver) from the phase node to the middle
point: on, the phase node is at the middle; off, the current flows through a diode to + (current positive) or - (negative).
So the switch on-time sets the phase voltage: d = 1 - |v| / (Vdc / 2). PWM 5 kHz on TIM1 CH1 PA8 (D7), CH2 PA9 (D8),
CH3 PA10 (D2). TIM2 at 10 kHz reads line A and line B against the minus rail (PA0 A0, PA1 A1, x13), the bus (PA4 A2, x13),
the middle point (PB0 A3, x13) and the currents of phases A and B from two INA240A1 (PC1 A4, PC0 A5: 1.65 V at zero, 0.3 V
per A). The angle locks to both zero crossings of the A-B voltage; a voltage loop sets the current amplitude, a current loop
per phase sets its voltage, and a small common offset keeps the middle point at half the bus.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
