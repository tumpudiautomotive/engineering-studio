# Flyback converter

> Real parts, controlled by a program on a NUCLEO-F401RE. Tested on 2026-12-26.

## What it is
24 V to 12 V, 1 A isolated flyback: IRF640N with RCD clamp, custom 200 uH : 72 uH (1 : 0.6) transformer, TL431 + PC817 feedback. The output uses a Schottky diode, not a synchronous rectifier. Why: a MOSFET in its place would need a gate signal on the isolated side, timed to the switch on the input side. The price is about 0.7 W in the diode, near 6 % of the 12 W output; at higher currents a synchronous rectifier pays off.

## How to use it
1. In the Studio choose **File > Examples > DC converters > Flyback converter**. An AI assistant uses `get_example` with the key `converter_flyback`.
2. Press **Run** and confirm that you trust the program. It simulates 12 ms and can take up to about 220 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Output voltage (Cout, pin P): 12 V (11.7 to 12.5)
- Voltage at Q1, pin D: 23.8 V (-0.0228 to 84.6)

## Parts
33 parts: DC supply; LM7812; TLV1117-33; LM5109B gate driver; IRF640N; MUR120; HF transformer, 2 windings (custom wound); SB3H100; PC817; TL431; 12 resistors, 10 capacitors; NUCLEO-F401RE.

## The program
Written in C. From its first lines:

```
Flyback 24 V -> 12 V, 1 A, isolated, on a NUCLEO-F401RE (STM32F401RE, 16 MHz HSI clock after reset).
TIM1 CH1 on PA8 (D7) -> LM5109B LI (low side), 50 kHz. PA0 (A0) <- PC817 collector.
The output is measured on the isolated side by a TL431 and sent across with a PC817 optocoupler. The more the output
rises, the more the opto pulls PA0 down, and the shorter the pulses. This is what the COMP pin of a PWM controller does.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
