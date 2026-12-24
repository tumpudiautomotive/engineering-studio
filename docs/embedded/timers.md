# Timers and periodic interrupts

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.

[Current component entry](../reference/0294.html)


Status: instructional draft; not executed in Alpha V2. Historical catalogue references: board:Arduino Uno / ATmega328P.

ATmega328P at 16 MHz: Timer1 CTC, prescaler 64, OCR1A=249 gives 1 kHz compare events. In an Arduino Uno sketch configure TCCR1A=0; TCCR1B=0; TCNT1=0; OCR1A=249; TCCR1B=_BV(WGM12)|_BV(CS11)|_BV(CS10); TIMSK1=_BV(OCIE1A). Define ISR(TIMER1_COMPA_vect){PINB=_BV(PB0);} and set D8 OUTPUT in setup. Include avr/interrupt.h. Expected D8 square wave 500 Hz (toggle per interrupt). Timer1 conflicts with PWM on D9/D10 and libraries using it. Observe simulated timestamps; distinguish timer callback from actual interrupt execution.
