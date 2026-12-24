# Arduino Pro Mini 5V / ATmega328P — target configuration

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.

[Current component entry](../reference/0296.html)


Status: instructional draft; not executed in Alpha V2. Historical catalogue references: board:Arduino Pro Mini 5V / ATmega328P.

Historical target: Arduino Pro Mini 5V / ATmega328P
Chip: ATmega328P
Backend: avr8js
Mode: experimental circuit adapter
Accepted formats: hex
Nominal voltage: 5.0
ADC bits: 10
Reported capabilities: GPIO, ADC, PWM, timer callback, input-edge callback, UART transmit console, virtual I²C text display
Physical pinout flag: False

Catalogue and host profiles do not establish native CPU/peripheral coverage or physical pinout. Firmware target plan requires its backend and acceptance evidence.

Configuration: choose exact target, confirm current board pin map, select matching SDK and clock, compile and retain artifact. Confirm backend installation and target platform, load an accepted artifact, run a GPIO smoke test and record actual output. If adapter is standalone, do not claim circuit feedback. For ADC/PWM and communication, use the relevant tutorial only after confirming peripheral support and physical pin mapping.
