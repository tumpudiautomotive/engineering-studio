# Three-level (NPC) inverter leg

> Real parts, controlled by a program on a NUCLEO-F401RE. Tested on 2026-12-26.

## What it is
One leg of a three-level (NPC) inverter: a 24 V bus split by two 2200 uF capacitors, four IRF540N with UCC5390SC isolated drivers and UCC14141-Q1 isolated supplies, two MUR460 clamp diodes, and a 10 ohm load to the middle point. A NUCLEO-F401RE makes a 50 Hz sine wave from three voltage levels at 1 kHz and keeps the middle point balanced.

## How to use it
1. In the Studio choose **File > Examples > Mains, rectifiers and inverters > Three-level (NPC) inverter leg**. An AI assistant uses `get_example` with the key `npc_switching`.
2. Press **Run** and confirm that you trust the program. It simulates 24 ms and can take up to about 65 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Voltage at LoadA, pin P: 5.13 V (0.0891 to 23.9)
- Voltage at Cup, pin N: 12 V (11.7 to 12.6)

## Parts
89 parts: UCC14141-Q1 × 4; UCC5390SC × 4; IRF540N × 4; MUR460 × 2; DC supply; LM7812; TLV1117-33; 43 resistors, 28 capacitors; NUCLEO-F401RE.

## The program
Written in C. From its first lines:

```
One leg of a three-level NPC inverter (single-phase, load to the middle point), 24 V bus split by two capacitors, 50 Hz sine PWM at 1 kHz, on a NUCLEO-F401RE.
Each leg has four switches Q1..Q4 (from + to -) and two clamp diodes to the middle point. Positive half: Q2 on, Q1 pulses,
Q3 is its complement. Negative half: Q3 on, Q4 pulses, Q2 is its complement. Every switch has its own UCC5390SC isolated driver.
Timers count at 1 MHz (1000 ticks a period). TIM1 and TIM4 (PWM1) drive Q1 and Q4; TIM2 and TIM3 (PWM2) drive the complements
Q3 and Q2 and run 2 us ahead, so every complement turns on 2 us after its partner turns off and off 2 us before it turns on.
leg A: Q1 TIM1 CH1 PA8 (D7)   Q3 TIM2 CH1 PA0 (A0)   Q4 TIM1 CH2 PA9 (D8)   Q2 TIM2 CH2 PA1 (A1)
leg B: Q1 TIM1 CH3 PA10 (D2)  Q3 TIM2 CH3 PA2 (D1)   Q4 TIM4 CH1 PB6 (D10)  Q2 TIM2 CH4 PA3 (D0)
leg C: Q1 TIM4 CH3 PB8 (D15)  Q3 TIM3 CH1 PA6 (D12)  Q4 TIM4 CH4 PB9 (D14)  Q2 TIM3 CH2 PA7 (D11)
(D0 and D1 are also the ST-LINK serial port: open SB13/SB14 on a real board.)
Feedback: the bus on PA4 (A2) and the middle point on PC1 (A4), both through 10:1 dividers. A small common offset added to all
three references moves charge between the two capacitors and keeps the middle point at half the bus.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
