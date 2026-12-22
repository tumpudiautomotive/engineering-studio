# PWM duty cycle and filtering

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.

[Current component entry](../reference/0294.html)


Status: instructional draft; not executed in Alpha V2. Historical catalogue references: board:Arduino Uno / ATmega328P, action:mcu-lab:pwm.

Uno D9: `analogWrite(9,64);` after setting OUTPUT. Observe duty near 25% with a scope; exact frequency depends on core/timer configuration. Repeat 128 and 192 for approximately 50% and 75%. Connect a 10 kΩ resistor from D9 to a 10 µF capacitor to GND; ideal settled averages are about 1.25, 2.5 and 3.75 V for 5 V pulses. Allow at least 0.5 s to settle. Check ripple and timestep. STM32 timer PWM and ESP32 LEDC require target-specific setup. Do not infer complementary outputs or dead time from ordinary PWM.
