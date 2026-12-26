# Getting started

You need an account to work in the Studio. During the beta, accounts are made by an administrator: [contact us](https://studio.tumpudi.in/contact). Reading this documentation needs no account.

**First read [Real parts first](real-parts-first.html):** build with parts you can buy, and use an ideal block only when no real part exists.

**Want every step, with the button names?** Read [how to use the Studio](how-to-use.md).

## Your first circuit
1. Sign in at https://studio.tumpudi.in/login.
2. In the **Component Library** on the right, click a type. A window shows its parts, with ratings you can filter. Double-click a part, then click on the sheet.
3. Drag from one pin to another to wire them. Every circuit needs one ground.
4. Click a part to change its values, for example `4.7k` or `100n`.
5. Press **Run** (F5) and look at the waveforms at the bottom.

Try a 5 V source, a 1 kΩ resistor and a 1 µF capacitor. After 1 ms the capacitor is at about 3.16 V.

## From circuit to board
- **Start from an example.** File > Examples. New to microcontrollers? Take the [ten circuits for beginners](beginner-circuits.html). See all [ready examples](tested-examples.html).
- **Tidy the drawing.** Tools > Schematic layout > Auto organise circuit.
- **Check it.** After each run, Results shows ratings, temperatures and noise. Use Upgrade for overloaded parts and [Cooling](gui/cooling.html) for hot ones.
- **Make the board.** Switch to PCB at the bottom. **Automatic board** shows one made for you; **My board** is the one you build yourself. Look at it in 3D with the switch at the top right.
- **Check the board.** Design > Final check of the board.

The [user guide](user-guide.html) explains every screen.

## Before you build it
Simulation uses approximate models. Check important values against the datasheets and measure a prototype. Take special care with mains voltage, batteries and motors.
