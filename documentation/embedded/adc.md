# ADC and analog sensor input

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.

[Current component entry](../reference/0294.html)


Status: instructional draft; not executed in Alpha V2. Historical catalogue references: board:Arduino Uno / ATmega328P.

Uno A0: connect midpoint of two 10 kΩ resistors across 5 V and GND. Use `analogRead(A0)` and print the reading at 9600 baud. Expected near 512 for a 10-bit ADC with 5 V reference and 2.5 V input (quantization and reference error apply). Sweep 0, 1.25, 2.5, 3.75, 5 V; expect monotonic codes near 0,256,512,768,1023. Verify actual simulated node voltage. For STM32 use configured ADC resolution and reference; ESP32 attenuation and calibration are target-specific. Never exceed pin voltage limits.
