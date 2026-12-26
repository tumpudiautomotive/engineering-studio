# Bridge rectifier, three-phase

> Real parts. Nothing in this circuit needs a controller. Tested on 2026-12-26.

## What it is
Three-phase six-diode bridge: six 1N5408, 1000 uF, 20 ohm load. The secondary's star point is left unconnected and the DC minus is the ground, as in a real supply.

## How to use it
1. In the Studio choose **File > Examples > Mains, rectifiers and inverters > Bridge rectifier, three-phase**. An AI assistant uses `get_example` with the key `rectifier_three_phase`.
2. Press **Run**. It simulates 100 ms and can take up to about 10 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Select a part, change a value in **Properties**, and run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Voltage at Cfilter, pin P: 40.5 V (39.1 to 41.8)

## Parts
12 parts: 1N5408 × 6; Three-phase AC power source; 4 resistors, 1 capacitor.

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
