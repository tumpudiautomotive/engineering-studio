# GPIO output and input

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.

[Current component entry](../reference/0294.html)


Status: instructional draft; not run in the Studio. Catalogue references: board:Arduino Uno / ATmega328P, action:mcu-lab:gpio-demo.

Arduino Uno: connect D8 through 330 ohms and an LED to GND; connect D2 to a switch to GND. Use INPUT_PULLUP so open reads HIGH and closed LOW. Configure D8 OUTPUT. Sketch:
```cpp
void setup(){pinMode(8,OUTPUT);pinMode(2,INPUT_PULLUP);}
void loop(){digitalWrite(8,!digitalRead(2));}
```
Expected: LED on when pressed, off when released. With ideal 5 V output and 2 V LED drop, current is 9.1 mA. Verify output voltage and branch current, not merely a console message. STM32 and ESP32 typically use 3.3 V logic; use board-specific pins and voltage limits. Check common ground and input direction.
