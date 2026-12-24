# Wound-field synchronous motor dq

> Real parts, controlled by a program on an STM32F4 Discovery. Tested on 2026-12-24.

## What it is
Speed control of an 11 kW synchronous motor with a field winding, at the low end: its heavy rotor on a 3 A inverter gains 40 rad/s in a second, so this short run only shows how it starts to turn. The field is already on at the start, because it needs 1 s to build up.

## How to use it
1. In the Studio choose **File > Examples > Motor control > Wound-field synchronous motor dq**. An AI assistant uses `get_example` with the key `control_wound_sync_motor`.
2. Press **Run** and confirm that you trust the program. It simulates 25 ms and can take up to about 225 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Speed of Motor: 0.522 rad/s (0.454 to 0.587)
- Current sensor signal (SenseU, pin VIOUT): 2.5 V
- Current sensor signal (SenseV, pin VIOUT): 2.64 V (2.58 to 2.72)
- Current sensor signal (Amp, pin OUT): 1.74 V

## Parts
42 parts: ACS724-20AB isolated current sensor × 2; DC supply; MEAN WELL IRM-10-15 supply module; LM7812; TLV1117-33; STGIPN3H60-E inverter module; EM Brno SVY 132M-4 wound-field synchronous machine; maxon DCT 22 DC tachometer (118909); maxon RE 40 DC motor (148867); TLV1117-50; TLE5501 angle sensor; INA240A1 current-sense amplifier; IRLZ44N MOSFET; MUR460; 10 resistors, 16 capacitors; STM32F4 Discovery.

## The program
Written in C. From its first lines:

```
Speed control: synchronous motor with field winding, field-oriented control, on an STM32F4DISCOVERY (16 MHz HSI clock after reset).
TIM1: PA8/PA7 phase U, PA9/PB0 phase V, PA10/PB1 phase W, 4 kHz, 2 us dead time. The lower inputs of the module are active low.
PB12: shutdown input of the module.  PA1: bus voltage through a divider of 1:151.
PA2, PA3: sine and cosine of the shaft angle (TLE5501).  PA4, PA5: currents of phase U and V (ACS724, 0.1 V per ampere around 2.5 V).
PB4: field transistor, 8 kHz.  PA6: field current (INA240A1 on 5 mohm, 0.1 V per ampere around 1.65 V).
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
