# STM32F4DISCOVERY — target configuration

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.

[Current component entry](../reference/0305.html)


Status: instructional draft; not executed in Alpha V2. Historical catalogue references: board:STM32F4DISCOVERY.

Historical target: STM32F4DISCOVERY
Chip: STM32F407VGT6
Backend: renode
Mode: target platform required; standalone and experimental local electrical adapter
Accepted formats: resc, elf
Nominal voltage: 3.3
ADC bits: 12
Reported capabilities: GPIO, ADC, PWM, timer callback, input-edge callback, UART transmit console, virtual I²C text display
Physical pinout flag: False

Catalogue and host profiles do not establish native CPU/peripheral coverage or physical pinout. Firmware target plan requires its backend and acceptance evidence.

Configuration: choose exact target, confirm current board pin map, select matching SDK and clock, compile and retain artifact. Confirm backend installation and target platform, load an accepted artifact, run a GPIO smoke test and record actual output. If adapter is standalone, do not claim circuit feedback. For ADC/PWM and communication, use the relevant tutorial only after confirming peripheral support and physical pin mapping.
