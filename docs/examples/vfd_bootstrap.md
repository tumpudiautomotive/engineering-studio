# V/f drive: bootstrap supply

> Real parts, controlled by a program on an STM32F4 Discovery. Tested on 2026-12-24.

## What it is
Induction motor drive seen at the bootstrap capacitors, which feed the upper transistors of the inverter. They float with the outputs and are charged whenever the lower transistor is on.

## How to use it
1. In the Studio choose **File > Examples > Motors and drives > V/f drive: bootstrap supply**. An AI assistant uses `get_example` with the key `vfd_bootstrap`.
2. Press **Run** and confirm that you trust the program. It simulates 30 ms and can take up to about 70 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Voltage at Inverter, pin VBOOTU: 218 V (14.4 to 340)
- Voltage at Inverter, pin U: 201 V (-2.43 to 323)
- Speed of Motor: 2.4 rad/s (0.37 to 5.89)

## Parts
26 parts: DC supply; MEAN WELL IRM-10-15 supply module; LM7812; TLV1117-33; STGIPN3H60-E inverter module; Marathon 056H17T2011 induction motor; maxon DCT 22 DC tachometer (118909); maxon RE 40 DC motor (148867); 7 resistors, 10 capacitors; STM32F4 Discovery.

## The program
Written in C. From its first lines:

```
Induction motor with constant V/f: bootstrap supplies of the module on an STM32F4DISCOVERY (16 MHz HSI clock after reset).
TIM1: PA8/PA7 phase U, PA9/PB0 phase V, PA10/PB1 phase W, 2 kHz, 2 us dead time. The lower inputs of the module are active low.
PB12: shutdown input of the module.  PA1: bus voltage through a divider of 1:151.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
