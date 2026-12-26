# Push-pull converter

> Real parts, controlled by a program on a NUCLEO-F401RE. Tested on 2026-12-26.

## What it is
24 V to 12 V, 1 A isolated push-pull: two IRF640N (200 V) on a centre-tapped custom transformer, one LM5109B driving both (HS tied to ground, so HO is a second low-side output), full-wave rectifier with MUR120 ultrafast diodes, 100 uH, TL431 + PC817 feedback. The output uses two diodes, not synchronous rectifiers. Why: MOSFETs in their place would need gate signals on the isolated side, timed to the switches on the input side. The price is about 0.9 W in the diodes, near 7 % of the output power; at higher currents or lower output voltages synchronous rectifiers pay off.

## How to use it
1. In the Studio choose **File > Examples > DC converters > Push-pull converter**. An AI assistant uses `get_example` with the key `converter_push_pull`.
2. Press **Run** and confirm that you trust the program. It simulates 12 ms and can take up to about 295 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Output voltage (Cout, pin P): 12 V (11.8 to 12.3)
- Voltage at Q1, pin D: 24 V (-0.0342 to 64.3)

## Parts
40 parts: IRF640N × 2; MUR120 × 2; DC supply; LM7812; TLV1117-33; LM5109B gate driver; HF transformer, 4 windings (custom wound); PC817; TL431; 15 resistors, 12 capacitors, 1 inductor; NUCLEO-F401RE.

## The program
Written in C. From its first lines:

```
Push-pull 24 V -> 12 V, 1 A, isolated, on a NUCLEO-F401RE (STM32F401RE, 16 MHz HSI clock after reset).
TIM1 CH1 on PA8 (D7) -> LM5109B LI -> Q1; CH2 on PA9 (D8, PWM2 mode) -> HI -> Q2. Each at most 44 % of the 50 kHz period, at opposite ends, so the core is driven both ways.
The output is measured on the isolated side by a TL431 and sent across with a PC817 optocoupler. The more the output
rises, the more the opto pulls PA0 down, and the shorter the pulses. This is what the COMP pin of a PWM controller does.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
