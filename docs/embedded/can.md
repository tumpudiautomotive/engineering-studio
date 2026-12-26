# CAN and CAN-FD communication

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.


Status: instructional draft; not run in the Studio. Catalogue references: action:mcu-advanced:can, action:engineering-tools:can-timing.

Use two compatible CAN controllers and transceivers; connect CAN_H to CAN_H and CAN_L to CAN_L, common reference as required, and 120 Ω termination at each bus end. For classic CAN configure 500 kbit/s, standard ID 0x123, payload 11 22 33 44 (hex). Expected bit time 2 µs, matching received ID and payload, ACK from another active receiver. Test mismatched bitrate and missing ACK separately. Uno requires an external CAN controller/transceiver; STM32 support depends on chip, ESP TWAI generally means classic CAN unless target explicitly supports FD. For CAN-FD verify controller, transceiver, arbitration/data rates, CRC and payload lengths separately. Historical CAN analysis actions do not prove native MCU CAN execution.
