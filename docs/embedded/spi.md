# SPI transfer

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.

[Current component entry](../reference/0294.html)


Status: instructional draft; not run in the Studio. Catalogue references: board:Arduino Uno / ATmega328P.

Uno hardware SPI: D13 SCK, D11 MOSI, D12 MISO, D10 chip select. Connect a compatible slave or loop MOSI to MISO with no other driver. Include SPI.h; call SPI.begin(), SPI.beginTransaction(SPISettings(1000000,MSBFIRST,SPI_MODE0)), assert CS low, transfer 0xA5, release CS, endTransaction. Loopback expected 0xA5, eight clocks, 1 µs clock period. Check CPOL/CPHA, CS timing and logic levels. A transaction model is not proof of native SPI register or electrical timing support.
