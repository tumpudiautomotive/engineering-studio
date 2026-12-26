# Wound-field AVR

> Real parts, controlled by a program on an STM32F4 Discovery. Tested on 2026-12-26.

## What it is
Voltage regulator of an alternator: it changes the field current until the phases reach 195 V peak, and holds them there while the rotor slows down. The field circuit runs from 24 V.

## How to use it
1. In the Studio choose **File > Examples > Motor control > Wound-field AVR**. An AI assistant uses `get_example` with the key `control_wound_alternator_avr`.
2. Press **Run** and confirm that you trust the program. It simulates 150 ms and can take up to about 85 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Voltage at Alternator, pin U: 6.32 V (-193 to 196)
- Speed of Alternator: 152 rad/s
- Current sensor signal (Amp, pin OUT): 1.85 V

## Parts
33 parts: EM Brno SVY 132M-4 wound-field synchronous machine; maxon DCT 22 DC tachometer (118909); DC supply; LM7812; TLV1117-33; TLV1117-50; INA240A1 current-sense amplifier; MBR1060; IRLZ44N MOSFET; 17 resistors, 6 capacitors; STM32F4 Discovery.

## The program
Written in C. From its first lines:

```
Voltage regulator of an alternator, on an STM32F4DISCOVERY (16 MHz HSI clock after reset).
TIM1 PA8: IRLZ44N in the field circuit, 5 kHz.  PA1, PA2, PA3: phase voltages through 1 Mohm and 3.3 kohm around 1.65 V.
PA4: field current, 0.1 V per ampere around 1.65 V (INA240A1 on 5 mohm).
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
