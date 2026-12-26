# LLC converter, 8 V output

> Real parts, controlled by a program on a NUCLEO-F401RE. Tested on 2026-12-26.

## What it is
Isolated 24 V to 8 V resonant converter. The switches always run at half and half; the program keeps the output steady by changing the frequency. The output is sent back across the isolation with a TL431 and an optocoupler. The output uses two diodes, not synchronous rectifiers. Why: MOSFETs in their place would need gate signals on the isolated side, timed to the switches on the input side. The price is about 0.7 W in the diodes, near 8 % of the output power; at higher currents or lower output voltages synchronous rectifiers pay off.

## How to use it
1. In the Studio choose **File > Examples > DC converters > LLC converter, 8 V output**. An AI assistant uses `get_example` with the key `converter_llc_frequency`.
2. Press **Run** and confirm that you trust the program. It simulates 12 ms and can take up to about 155 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Output voltage (Cout, pin P): 8.26 V (8.11 to 8.46)
- Voltage at Lr, pin P: 12 V (-0.642 to 24.6)

## Parts
45 parts: IRLZ44N MOSFET × 2; SB3H100 × 2; DC supply; LM7812; TLV1117-33; LM5109B gate driver; STPS1H100; HF transformer, 3 windings (custom wound); PC817; TL431; 15 resistors, 15 capacitors, 2 inductors; NUCLEO-F401RE.

## The program
Written in C. From its first lines:

```
LLC 24 V -> 8 V, isolated, on a NUCLEO-F401RE (STM32F401RE, 16 MHz HSI clock after reset).
TIM1 CH1 on PA8 (D7) -> LM5109B HI, CH1N on PA7 (D11) -> LI, 50 % with 250 ns dead time, 60 to 150 kHz.
A resonant converter is controlled by its frequency, not its pulse width: both switches stay at 50 %. The output is
measured on the isolated side by a TL431 and sent across with a PC817; the lower PA0, the higher the frequency.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
