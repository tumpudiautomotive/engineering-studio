# Firmware debugging and closed-loop acceptance

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.


Status: instructional draft; not executed in Alpha V2. Historical catalogue references: action:mcu-advanced:debug-open, action:mcu-advanced:debug-watch.

Build with debug symbols and retain ELF. Use historical debug-open, debug-command, debug-watch, debug-locals, debug-stack and debug-close actions only after confirming current API schema. Start at reset/main, set a breakpoint before GPIO write, inspect variable, step and compare pin trace. For closed-loop test connect ADC input to a changing circuit voltage, compute PWM duty from reading and feed PWM back into an RC load. Change stimulus during execution; confirm ADC codes and duty change in synchronized simulation time. A host debugger or standalone CPU emulator is not proof of electrical feedback. Record firmware hash, target, backend, trace and observed results.
