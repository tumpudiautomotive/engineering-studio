# UART serial communication

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.

[Current component entry](../reference/0294.html)


Status: instructional draft; not executed in Alpha V2. Historical catalogue references: board:Arduino Uno / ATmega328P.

Connect TX of one endpoint to RX of the other, with common ground and compatible logic voltage. Use 9600 baud, 8 data bits, no parity, one stop bit. Uno sketch: `void setup(){Serial.begin(9600);} void loop(){Serial.write(0x55);delay(100);}`. Expected byte 0x55 and bit period 104.17 µs; frame length about 1.042 ms. Check waveform and decoded data independently. UART console output alone does not establish pin-level electrical simulation. Avoid connecting two driven TX pins.
