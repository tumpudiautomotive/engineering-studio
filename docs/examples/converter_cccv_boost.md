# Battery charger, 12 V to 4 cells (boost)

> Real parts, controlled by a program on a NUCLEO-F401RE. Tested on 2026-12-26.

## What it is
CC-CV charger for a 4S lithium-ion pack (four Molicel INR-18650-P28A, 16.8 V) from 12 V: boost with an IRLZ44N low-side switch through the LM5109B, Schottky output diode, 50 mohm shunt + INA240A1. The pack starts nearly full (99 %), so the charger holds 16.8 V and the current is below the 1.5 A limit: the constant-voltage phase. The output capacitor starts at the pack voltage (pack connected). It is asynchronous: a Schottky diode leads to the pack, not a second MOSFET. Why: the diode lets current flow only towards the battery, so the pack cannot discharge back into the supply through the converter, and one low-side gate signal is enough. A synchronous version loses less power but must switch its upper MOSFET off in time to stop that reverse current.

## How to use it
1. In the Studio choose **File > Examples > DC converters > Battery charger, 12 V to 4 cells (boost)**. An AI assistant uses `get_example` with the key `converter_cccv_boost`.
2. Press **Run** and confirm that you trust the program. It simulates 15 ms and can take up to about 110 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Voltage at Rsh, pin N: 16.8 V
- Voltage at Q2, pin D: 12.2 V (0.0166 to 17.4)

## Parts
25 parts: INR-18650-P28A × 4; DC supply; TLV1117-33; LM5109B gate driver; IRLZ44N MOSFET; 1N5822; INA240A1 current-sense amplifier; 7 resistors, 6 capacitors, 1 inductor; NUCLEO-F401RE.

## The program
Written in C. From its first lines:

```
CC-CV charger, boost 12 V -> 4S Li-ion (16.8 V, 1.5 A), on a NUCLEO-F401RE (STM32F401RE, 16 MHz).
TIM1 CH1 on PA8 (D7) -> LM5109B LI (low side), 50 kHz. HI is tied to ground: a Schottky diode passes the energy.
Every 100 us: pack voltage from the divider on PA0 (A0), charge current from the INA240A1 on PA1 (A1: 1.65 V at zero,
1 V per A with the 50 mohm shunt). CC: the current loop holds ICC. CV: when the pack reaches VCV the voltage loop lowers
the current reference, so the pack stays at VCV and the current falls as the cells fill. Soft start of the current in 2 ms.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
