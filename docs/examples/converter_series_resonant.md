# Series resonant converter

> Real parts, controlled by a program on a NUCLEO-F401RE. Tested on 2026-12-24.

## What it is
24 V to 12 V, 1 A isolated series resonant full bridge: two LM5109B half bridges, tank 20 uH + 470 nF (about 52 kHz), custom transformer 1 : 0.6 : 0.6 with a large magnetising inductance, run at or above resonance. The output uses two diodes, not synchronous rectifiers. Why: MOSFETs in their place would need gate signals on the isolated side, timed to the switches on the input side. The price is about 0.7 W in the diodes, near 6 % of the output power; at higher currents or lower output voltages synchronous rectifiers pay off.

## How to use it
1. In the Studio choose **File > Examples > DC converters > Series resonant converter**. An AI assistant uses `get_example` with the key `converter_series_resonant`.
2. Press **Run** and confirm that you trust the program. It simulates 12 ms and can take up to about 190 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Output voltage (Cout, pin P): 12.1 V
- Voltage at Lr, pin P: 12 V (-0.58 to 24.6)

## Parts
54 parts: IRLZ44N MOSFET × 4; LM5109B gate driver × 2; STPS1H100 × 2; SB3H100 × 2; DC supply; LM7812; TLV1117-33; HF transformer, 3 windings (custom wound); PC817; TL431; 19 resistors, 16 capacitors, 2 inductors; NUCLEO-F401RE.

## The program
Written in C. From its first lines:

```
Series resonant 24 V -> 12 V, isolated, on a NUCLEO-F401RE (STM32F401RE, 16 MHz HSI clock after reset).
TIM1 CH1 on PA8 (D7) -> leg A HI and leg B LI; CH1N on PA7 (D11) -> leg A LI and leg B HI. 50 % with 250 ns dead time, 52 to 100 kHz.
A resonant converter is controlled by its frequency, not its pulse width: both switches stay at 50 %. The output is
measured on the isolated side by a TL431 and sent across with a PC817; the lower PA0, the higher the frequency.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
