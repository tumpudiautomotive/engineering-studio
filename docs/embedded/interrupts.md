# External interrupts and debounce

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.

[Current component entry](../reference/0294.html)


Status: instructional draft; not run in the Studio. Catalogue references: board:Arduino Uno / ATmega328P.

Uno D2 with pull-up and switch to ground. Use `attachInterrupt(digitalPinToInterrupt(2), onEdge, FALLING);` and a `volatile uint8_t events` incremented in onEdge. Print snapshots outside ISR; reset counter only with appropriate atomic handling. Apply five clean falling edges separated by 100 ms; expect count five. Mechanical bounce can produce extra events; test separately with a 20 ms debounce policy. Avoid serial printing or blocking delays inside ISR. STM32 EXTI and ESP GPIO interrupts require configured edge and interrupt routing.
