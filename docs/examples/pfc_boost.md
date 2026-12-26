# Boost PFC, voltage loop only

> Real parts, controlled by a program on a NUCLEO-F401RE. Tested on 2026-12-26.

## What it is
Boost converter behind a mains-type rectifier with a voltage loop only. The output is steady, but the input current follows the input voltage only roughly. Compare it with the closed-loop version. It is asynchronous: a MUR460 diode leads to the output, not a second MOSFET. Why: the load takes only about 0.4 A, so the diode loss stays small, and one low-side gate signal per stage is enough. The synchronous way, without a diode bridge, is shown in the example "Totem-pole PFC".

## How to use it
1. In the Studio choose **File > Examples > Mains, rectifiers and inverters > Boost PFC, voltage loop only**. An AI assistant uses `get_example` with the key `pfc_boost`.
2. Press **Run** and confirm that you trust the program. It simulates 50 ms and can take up to about 195 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Output voltage (Cout, pin P): 35.4 V (34.1 to 36.9)
- Voltage at Rshunt, pin N: -0.0457 V (-0.222 to 0.00656)
- Voltage at D1, pin K: 13.7 V (0.0044 to 24.2)

## Parts
32 parts: 1N5408 × 4; AC power source; 1N4007; LM7812; TLV1117-33; LM5109B gate driver; IRLZ44N MOSFET; MUR460; 11 resistors, 8 capacitors, 1 inductor; NUCLEO-F401RE.

## The program
Written in C. From its first lines:

```
Boost PFC, voltage loop only, on a NUCLEO-F401RE (STM32F401RE, 16 MHz).
TIM1 CH1 on PA8 (D7) -> LM5109B LI, 50 kHz.
TIM2 interrupts every 50 us: read the rectified input (PA0, A0) and the output (PA1, A1).
The voltage loop sets the duty (g); there is no current loop, so the current only roughly follows the input voltage.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
