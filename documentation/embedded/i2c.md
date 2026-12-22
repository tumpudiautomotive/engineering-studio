# I²C addressing and display

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.

[Current component entry](../reference/0294.html)


Status: instructional draft; not executed in Alpha V2. Historical catalogue references: board:Arduino Uno / ATmega328P.

Uno A4 SDA, A5 SCL; use compatible pull-ups (e.g. 4.7 kΩ to the bus logic supply) and common ground. Include Wire.h; Wire.begin(); Wire.beginTransmission(0x27); uint8_t rc=Wire.endTransmission();. Address 0x27 is an example only; configure the actual slave address. Expected rc=0 for an acknowledging slave, otherwise nonzero. Observe START, address byte 0x4E for write, ACK and STOP. At 100 kHz nominal clock period is 10 µs. A virtual text display may not implement real bus waveforms; document which mode is used.
