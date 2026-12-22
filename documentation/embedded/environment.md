# Environment and firmware compilation

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.

[Current component entry](../reference/0294.html)


Status: instructional draft; not executed in Alpha V2. Historical catalogue references: board:Arduino Uno / ATmega328P, action:mcu-lab:compile, action:mcu-advanced:build-plan.

Use an isolated local environment. Record OS, ES release hash, compiler version, board core/SDK version, emulator version and executable paths. Do not assume an installed compiler implies an available emulator.

Arduino: run `arduino-cli version`, `arduino-cli core update-index`, `arduino-cli core install arduino:avr`, then `arduino-cli compile --fqbn arduino:avr:uno --output-dir build Blink` from the sketch parent directory. Blink/Blink.ino must exist. Select the application HEX rather than the bootloader-inclusive HEX unless the adapter explicitly requires it.

STM32: generate a board-specific Cube project with the correct clock, startup code, linker script and peripheral settings. For a generated CMake project use `cmake -S . -B build -DCMAKE_TOOLCHAIN_FILE=<project-toolchain-file>` and `cmake --build build`; replace the placeholder with the actual file. Check `arm-none-eabi-gcc --version`. Preserve ELF and map file. Renode needs a compatible platform description; a generic ARM CPU is not sufficient.

ESP32: activate the installed ESP-IDF environment, run `idf.py --version`, `idf.py set-target esp32c3` for a C3 project, then `idf.py build`. Preserve ELF, application BIN and flash layout. QEMU may require a complete flash image rather than an application BIN. Do not substitute Xtensa firmware for RISC-V firmware.

ES historical actions: mcu-lab/compile, mcu-advanced/build-plan, build-start, build-status. Request schemas and current GUI labels must be audited. Load only the artifact accepted by the selected backend. Check reset vector, clock and pin mapping; run a blink smoke test before adding peripherals. Never run untrusted firmware on a public host without isolation.
