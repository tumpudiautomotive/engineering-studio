# Full-bridge converter

> Real parts, controlled by a program on a NUCLEO-F401RE. Tested on 2026-12-24.

## What it is
24 V to 12 V, 1 A isolated full bridge: two LM5109B half bridges (four IRLZ44N), custom transformer 1 : 0.75 : 0.75, full-wave Schottky rectifier, TL431 + PC817 feedback. Diagonal switches are on together. The output uses two diodes, not synchronous rectifiers. Why: MOSFETs in their place would need gate signals on the isolated side, timed to the switches on the input side. The price is about 0.7 W in the diodes, near 6 % of the output power; at higher currents or lower output voltages synchronous rectifiers pay off.

## How to use it
1. In the Studio choose **File > Examples > DC converters > Full-bridge converter**. An AI assistant uses `get_example` with the key `converter_full_bridge`.
2. Press **Run** and confirm that you trust the program. It simulates 12 ms and can take up to about 185 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Output voltage (Cout, pin P): 12 V (11.8 to 12.3)
- Voltage at Q1A, pin S: 12 V (-0.58 to 24.5)

## Parts
53 parts: IRLZ44N MOSFET × 4; LM5109B gate driver × 2; STPS1H100 × 2; SB3H100 × 2; DC supply; LM7812; TLV1117-33; HF transformer, 3 windings (custom wound); PC817; TL431; 19 resistors, 16 capacitors, 1 inductor; NUCLEO-F401RE.

## The program
Written in C. From its first lines:

```
Full bridge 24 V -> 12 V, 1 A, isolated, on a NUCLEO-F401RE (STM32F401RE, 16 MHz HSI clock after reset).
TIM1 CH1 on PA8 (D7) -> leg A HI and leg B LI; CH2 on PA9 (D8, PWM2 mode) -> leg B HI and leg A LI. Each at most 44 % of the 50 kHz period, at opposite ends.
The output is measured on the isolated side by a TL431 and sent across with a PC817 optocoupler. The more the output
rises, the more the opto pulls PA0 down, and the shorter the pulses. This is what the COMP pin of a PWM controller does.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
