# Forward converter

> Real parts, controlled by a program on a NUCLEO-F401RE. Tested on 2026-12-26.

## What it is
24 V to 12 V, 1 A isolated forward: IRF640N (200 V), custom transformer with a 1:1 reset winding (1 : 1.5 to the output), two Schottky diodes and a 100 uH output inductor, TL431 + PC817 feedback. The output uses two Schottky diodes, not synchronous rectifiers. Why: MOSFETs in their place would need gate signals on the isolated side, timed to the switch on the input side. The price is about 0.7 W in the diodes, near 6 % of the 12 W output; at higher currents synchronous rectifiers pay off.

## How to use it
1. In the Studio choose **File > Examples > DC converters > Forward converter**. An AI assistant uses `get_example` with the key `converter_forward`.
2. Press **Run** and confirm that you trust the program. It simulates 12 ms and can take up to about 110 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Output voltage (Cout, pin P): 12 V (11.8 to 12.3)
- Voltage at Q1, pin D: 23.6 V (-0.00827 to 73.7)

## Parts
38 parts: SB3H100 × 2; DC supply; LM7812; TLV1117-33; LM5109B gate driver; IRF640N; MUR120; HF transformer, 3 windings (custom wound); STPS1H100; PC817; TL431; 13 resistors, 11 capacitors, 1 inductor; NUCLEO-F401RE.

## The program
Written in C. From its first lines:

```
Forward 24 V -> 12 V, 1 A, isolated, on a NUCLEO-F401RE (STM32F401RE, 16 MHz HSI clock after reset).
TIM1 CH1 on PA8 (D7) -> LM5109B LI (low side), 50 kHz, at most 45 % so the core resets. PA0 (A0) <- PC817 collector.
The output is measured on the isolated side by a TL431 and sent across with a PC817 optocoupler. The more the output
rises, the more the opto pulls PA0 down, and the shorter the pulses. This is what the COMP pin of a PWM controller does.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
