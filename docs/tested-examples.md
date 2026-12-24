# Ready examples

Open one in the Studio with **File > Examples**, or let an AI assistant copy it with `get_example`. Change it, run it again, and see what happens.

## Start here: an RC circuit
Place a 5 V DC source, a 1 kΩ resistor and a 1 µF capacitor. Source negative and capacitor negative go to ground, source positive to the resistor, and the other end of the resistor to the capacitor. Run 4 ms. The capacitor reaches about 3.16 V after 1 ms, 4.32 V after 2 ms and 4.91 V after 4 ms.

## Converters built from real parts
These 31 examples use real part numbers, one input supply and a NUCLEO-F401RE board that measures the output and controls the switches. The output is the mean over the last 2 ms of a 12 ms run, then the peak-to-peak ripple. Simulated on 2026-12-23.

| Example | Output | Parts |
|---|---|---|
| [LLC frequency feedback](reference/1215.html) | 8.12 V, 0.11 V p-p | 45 |
| [Buck converter](reference/0411.html) | 12.00 V, 0.13 V p-p | 24 |
| [Boost converter](reference/0410.html) | 23.95 V, 0.43 V p-p | 18 |
| [Inverting buck-boost converter](reference/0412.html) | −12.01 V, 0.31 V p-p | 25 |
| [Sync buck converter](reference/0429.html) | 12.00 V, 0.13 V p-p | 25 |
| [Sync boost converter](reference/0428.html) | 24.06 V, 0.32 V p-p | 22 |
| [Four switch converter](reference/0419.html) | 30.02 V, 0.87 V p-p | 35 |
| [SEPIC converter](reference/0426.html) | 11.80 V, 0.52 V p-p | 23 |
| [Ćuk converter](reference/0415.html) | −12.12 V, 0.49 V p-p | 23 |
| [Zeta converter](reference/0430.html) | 11.88 V, 0.27 V p-p | 27 |
| [Interleaved buck converter](reference/0423.html) | 12.00 V, 0.15 V p-p | 34 |
| [Interleaved boost converter](reference/0422.html) | 23.93 V, 0.12 V p-p | 25 |
| [Flyback converter](reference/0417.html) | 12.01 V, 0.80 V p-p, Vds 74 V | 33 |
| [Forward converter](reference/0418.html) | 12.05 V, 0.45 V p-p, Vds 57 V | 38 |
| [Push pull converter](reference/0425.html) | 12.03 V, 0.40 V p-p, Vds 61 V | 40 |
| [Half bridge converter](reference/0421.html) | 12.04 V, 0.35 V p-p | 43 |
| [Full bridge converter](reference/0420.html) | 12.03 V, 0.44 V p-p | 53 |
| [LLC converter](reference/0424.html) | 12.09 V, 0.09 V p-p | 45 |
| [Series resonant converter](reference/0427.html) | 12.12 V, 0.03 V p-p | 54 |
| [Rectifier half single](reference/0458.html) | 20.36 V mean (16.63–24.31 V) | 5 |
| [Rectifier single phase](reference/0460.html) | 21.94 V mean (20.07–23.75 V) | 8 |
| [Rectifier half three](reference/0459.html) | 22.48 V mean | 9 |
| [Rectifier three phase](reference/0461.html) | 40.54 V mean (39.05–41.75 V) | 12 |
| [SCR full-wave rectifier](reference/1217.html) | 11.02 V mean, 14.75 V RMS at 60° | 26 |
| [TRIAC phase controller](reference/1214.html) | 19.51 V RMS at 60°, mean −0.16 V | 17 |
| [AC voltage controller](reference/0397.html) | 16.55 V RMS (one cycle on, one off), mean 0.13 V | 20 |
| [Overmodulation switching inverter](reference/0452.html) | fundamental 14.75 V peak, 5th 1.92 V, 7th 0.87 V | 41 |
| [Closed-loop boost PFC](reference/1216.html) | 37.14 V at 50 ms (rising to 40 V), PF 0.996, 22.1 W in | 35 |
| [PFC boost](reference/0453.html) | 35.07 V at 50 ms (rising to 40 V), PF 0.830, 23.9 W in | 32 |
| [PFC interleaved](reference/0454.html) | 37.16 V at 50 ms (rising to 40 V), PF 0.994, 22.1 W in | 42 |
| [PFC totem pole](reference/0455.html) | 30.31 V at 50 ms (rising to 32 V), PF 0.985, 14.9 W in | 49 |

## The other examples
The Studio has 118 examples in all. The rest cover rectifiers, inverters, power factor correction, motors and motor control. They still use some ideal blocks and are being changed to real parts one by one.

## Before you build one
Simulation uses approximate models. Check each part against its datasheet and measure a prototype.
