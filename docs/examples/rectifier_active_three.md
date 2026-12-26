# Active rectifier, three-phase

> Real parts, controlled by a program on an STM32F4 Discovery. Tested on 2026-12-26.

## What it is
Three-phase active rectifier: 10 V RMS per phase (star point left open), 2 mH line inductors, three LM5109B half bridges with six IRLZ44N, 1000 uF bus, 20 ohm load at 34 V. Two INA240A1 on 15 mohm shunts measure the phase currents; an STM32F4 Discovery runs a voltage loop and three current loops so the currents are sine waves in phase with the voltages. A 4.7 nF capacitor with 680 ohm from each line to the DC minus keeps the open mains side quiet when the switches change over.

## How to use it
1. In the Studio choose **File > Examples > Mains, rectifiers and inverters > Active rectifier, three-phase**. An AI assistant uses `get_example` with the key `rectifier_active_three`.
2. Press **Run** and confirm that you trust the program. It simulates 35 ms and can take up to about 295 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Output voltage (Cout, pin P): 34 V (31.5 to 34.3)
- Voltage at LA, pin P: 15.2 V (-16.9 to 35.4)

## Parts
76 parts: IRLZ44N MOSFET × 6; LM5109B gate driver × 3; STPS1H100 × 3; 1N4007 × 3; INA240A1 current-sense amplifier × 2; Three-phase AC power source; LM7812; TLV1117-33; 33 resistors, 19 capacitors, 3 inductors; STM32F4 Discovery.

## The program
Written in C. From its first lines:

```
Three-phase active rectifier (boost, unity power factor), 10 V RMS per phase -> 34 V DC, on a STM32F4DISCOVERY (16 MHz).
PWM 5 kHz, 250 ns dead time, all from TIM1: leg A CH1 PA8 / CH1N PA7, leg B CH2 PA9 / CH2N PB0, leg C CH3 PA10 / CH3N PB1.
No output starts until the first control step is ready.
TIM2 at 10 kHz reads: line A and line B against the DC minus (PA0, PA1, x13), the DC bus (PA4, x13), and the
currents of phases A and B from two INA240A1 (PC1, PC0: 1.65 V at zero, 0.3 V per A).
The line angle follows the A-B voltage: it is set again at each zero crossing of it. A voltage loop sets the current
amplitude; each phase current follows a sine in phase with its voltage (the third current is minus the other two).
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
