# Arduino Mega ADK — target configuration

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.

[Current component entry](../reference/0297.html)


Status: instructional draft; not run in the Studio. Catalogue references: board:Arduino Mega ADK.

Target: Arduino Mega ADK
Chip: ATmega2560
Backend: simavr
Mode: standalone launcher and experimental local electrical adapter; native runtime unverified
Accepted formats: elf
Nominal voltage: None
ADC bits: None
Reported capabilities: none recorded
Physical pinout flag: False

Catalogue and host profiles do not establish native CPU/peripheral coverage or physical pinout. Firmware target plan requires its backend and acceptance evidence.

Configuration: choose exact target, confirm current board pin map, select matching SDK and clock, compile and retain artifact. Confirm backend installation and target platform, load an accepted artifact, run a GPIO smoke test and record actual output. If adapter is standalone, do not claim circuit feedback. For ADC/PWM and communication, use the relevant tutorial only after confirming peripheral support and physical pin mapping.
