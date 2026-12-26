# Bridge rectifier, single-phase

> Real parts. Nothing in this circuit needs a controller. Tested on 2026-12-26.

## What it is
Full-wave bridge: 18 V RMS secondary, four 1N5408, 2200 uF, 20 ohm load. The DC minus is the bridge's own return.

## How to use it
1. In the Studio choose **File > Examples > Mains, rectifiers and inverters > Bridge rectifier, single-phase**. An AI assistant uses `get_example` with the key `rectifier_single_phase`.
2. Press **Run**. It simulates 100 ms and can take up to about 10 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Select a part, change a value in **Properties**, and run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Voltage at Cfilter, pin P: 9.44 V (-0.671 to 24.3)
- Voltage at Cfilter, pin N: -12.7 V (-24.3 to 0.671)

## Parts
8 parts: 1N5408 × 4; AC power source; 2 resistors, 1 capacitor.

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
