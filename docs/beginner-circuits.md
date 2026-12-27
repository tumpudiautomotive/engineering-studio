# Ten circuits for beginners

Never used a microcontroller? Start here. Each circuit is ready: open it, press **Run**, then change one thing and run it again. Nothing can break.

All ten use an Arduino Uno and parts you can buy. So you can build them on a breadboard later, with the same program.

## How to do it

1. Sign in, then choose **File > Examples**. The circuits are at the top, under **Start here**.
2. Click one, for example **Blink an LED**. Press **Circuit** at the bottom to see the parts as pictures.
3. Press **Run**. The Studio asks if you trust the program of the example. Choose **I trust it, run**. The first run takes about half a minute, because the program is translated for the board.
4. When the run is finished, it plays once at its real speed: the LED blinks and the display counts on the drawing. Move the mouse over the curves to see any moment again.
5. Look at **Waveforms** for the voltages, and at **Serial Monitor** for the text the Arduino writes.
6. To read or change the program, click the Arduino and choose **Write code…**. To change a part, click it and type a new value in **Properties**.

## The circuits

| Circuit | What you learn | What you see | Try this |
|---|---|---|---|
| [Blink an LED](examples/beginner_blink.html) | Switch a pin on and off | The LED is on for half a second, then off for half a second | Change `delay(500)` to `delay(200)` |
| [Say Hi](examples/beginner_hello.html) | Write text | "Hi! I am an Arduino Uno." and a count of the seconds | Put your name in the text |
| [Traffic light](examples/beginner_traffic.html) | Several pins, one after the other | Red, green, yellow | Make green last longer |
| [Button switches an LED](examples/beginner_button.html) | Read a button | The LED is on while the button is pressed | Change **Hold** of the button |
| [Thermometer with alarm](examples/beginner_temperature.html) | Measure a voltage and calculate with it | The temperature rises; above 30 °C the LED lights | Click **Room** and change **Start** and **Stop** |
| [Night light](examples/beginner_night_light.html) | Use a light sensor | The LED comes on when it gets dark | Change the number 400 in the program |
| [Seven-segment counter](examples/beginner_counter.html) | Show a digit | 0 to 9 | Count down |
| [Keypad and display](examples/beginner_keypad.html) | Read 16 keys with 8 wires | The typed number appears on the display | Change **K1** to **K6** of the keypad to other keys |
| [Doorbell](examples/beginner_doorbell.html) | Make a tone | Two tones: 1000 Hz, then 800 Hz | Add a third tone |
| [Switch by text command](examples/beginner_command.html) | Receive commands | 1 switches the LED on, 0 switches it off | Type `110011` in the box under **Serial Monitor** |

## Who presses the button?

You decide before the run. Click the button, the keypad, **Room** (temperature) or **Daylight** (light) and set when and how it changes. For the button, **First** is the time of the first press, **Hold** is how long it stays pressed, and **Every** is the time until the next press, all in seconds.

## From your phone, with Bluetooth

An Arduino Uno has no Bluetooth of its own. The program of **Switch by text command** is made so that you can use it on a real Arduino: an HC-05 Bluetooth module on pins 0 and 1 passes on the text you send from a phone app. In the Studio, the box under **Serial Monitor** takes the place of the phone. With an ESP32 you can simulate the phone itself: see [Wi-Fi and Bluetooth](user-guide.html).

The receive pin of the HC-05 works with 3.3 V. Put a voltage divider between pin 1 of the Arduino and that pin. Unplug the module while you load the program, because both use the same two pins.

## Good to know

- An LED always needs a resistor. At 5 V, 330 Ω gives about 9 mA. That is enough to see it well, and safe for the pin.
- The buzzer makes no sound in the Studio. You see its signal as a curve.
- A real button bounces: it closes several times within a few milliseconds. The button in the Studio does not, but the programs wait a moment, so they also work with a real one.

## What next?

- [First steps, with pictures](first-steps.md): draw a circuit yourself and make a circuit board
- [Ready examples](tested-examples.md): a cooling fan, power supplies and motors
- [All steps in more detail](how-to-use.md)
