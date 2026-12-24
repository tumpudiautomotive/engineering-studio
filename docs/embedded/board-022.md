# STM32 Black Pill F401 — target configuration

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.

[Current component entry](../reference/0298.html)


Status: instructional draft; not executed in Alpha V2. Historical catalogue references: board:STM32 Black Pill F401.

Historical target: STM32 Black Pill F401
Chip: STM32F401CCU6
Backend: renode
Mode: target platform required; standalone and experimental local electrical adapter
Accepted formats: resc, elf
Nominal voltage: None
ADC bits: None
Reported capabilities: none recorded
Physical pinout flag: False

Catalogue and host profiles do not establish native CPU/peripheral coverage or physical pinout. Firmware target plan requires its backend and acceptance evidence.

Configuration: choose exact target, confirm current board pin map, select matching SDK and clock, compile and retain artifact. Confirm backend installation and target platform, load an accepted artifact, run a GPIO smoke test and record actual output. If adapter is standalone, do not claim circuit feedback. For ADC/PWM and communication, use the relevant tutorial only after confirming peripheral support and physical pin mapping.
