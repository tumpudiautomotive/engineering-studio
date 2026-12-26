# First steps, with pictures

For beginners. You run a circuit, build it yourself and turn it into a circuit board.

## 1. Get in

Nothing to install. You need a computer with a web browser.

1. Open [studio.tumpudi.in/login](https://studio.tumpudi.in/login) and type your **username**.
2. Type your **password**.
3. Press **Sign in**.

![The sign-in page](assets/first-steps/login.jpg)

No account yet? [Ask for beta access](../contact#beta). An administrator makes your account.

## 2. Know the screen

These six places are all you need to start.

1. **Component Library:** the parts you can use.
2. **Drawing:** your circuit goes here.
3. **Properties:** the values of the part you clicked.
4. **Results:** curves and checks appear here.
5. **Run:** starts the simulation.
6. **Circuit, Schematic, PCB:** three views of the same design. Stay in Circuit for now.

![The Studio after signing in](assets/first-steps/screen.jpg)

## 3. Run a ready example

See it work before you build anything.

1. In the middle of the empty drawing, press **Examples**. Then click **RC filter step response**. It has only 3 parts.

![The list of examples](assets/first-steps/examples.jpg)

1. Press **Run**. It takes about 10 seconds.

![The example is open: a 5 V supply, a resistor and a capacitor](assets/first-steps/example-open.jpg)

1. The small labels show the voltages and the current at the end of the run.
2. The curves show how they changed. The blue-green one is the capacitor filling up to almost 5 V.
3. It says **Finished**. You have run your first simulation.

![The example after the run](assets/first-steps/example-run.jpg)

## 4. Build the same circuit yourself

Three parts and three wires. Press **New** at the top left first. If it asks, choose **Open anyway**.

1. In the library on the right, click **Resistor**. Type `1k` in the **Value** box.
2. Click a **1 kΩ resistor** in the list.
3. Press **Place part**, then click on the drawing where it should go.

![Choosing a resistor](assets/first-steps/resistor.jpg)

Do the same with **Capacitor**: type `1u` as the value, choose the 1 µF ceramic capacitor and place it.

1. Type `DC supply` in the search box of the library.
2. Click **DC supply**, then click on the drawing.

![Finding the supply](assets/first-steps/supply.jpg)

1. The supply. It brings its own ground, the small symbol under it.
2. The resistor.
3. The capacitor.
4. Click the supply. On the left, change **Voltage** from 12 to `5` and press Enter.

![All three parts are on the drawing](assets/first-steps/placed.jpg)

Now the wires. Every part has small round pins at its ends. Press on a pin, hold, and drag to the next pin.

1. From the **top of the supply** to the **left of the resistor**.
2. From the **right of the resistor** to the **top of the capacitor**.
3. From the **bottom of the capacitor** back to the **bottom of the supply**.

![The three wires](assets/first-steps/wired.jpg)

1. Press **Run** and wait for **Finished**.
2. Tick **Wire 2** in the list. That is the voltage of the capacitor.
3. It rises to 5 V in about 5 ms. That is what a real one does.

![Your own circuit after the run](assets/first-steps/result.jpg)

Made a mistake? Press **Undo** at the top, as often as you like.

## 5. Turn it into a circuit board

The Studio can make the first board for you.

1. Click **PCB** at the bottom.
2. Click **Automatic board**. The Studio places the parts and draws the tracks. Wait until it is done.

![The board view, still empty](assets/first-steps/pcb.jpg)

1. This board was made for you. Your own one stays untouched under **My board**.
2. Click **3D** to see it as a real object.

![The finished board](assets/first-steps/board.jpg)

1. Drag with the mouse to turn it. Click **2D** to go back.

![The same board in 3D](assets/first-steps/board-3d.jpg)

1. Open **Make Files**.
2. **Files for a board maker** saves one ZIP file with everything a board maker asks for. Check it against their rules before you order.

![Files to order the board](assets/first-steps/files.jpg)

## 6. Save your work

Do this before you close the page.

1. **File > Save** puts the project on your computer. **File > Open…** brings it back.
2. **File > Save to my account** keeps it on the server. Find it again under **My account projects…**.

![The File menu](assets/first-steps/save.jpg)

## If you get stuck

| What you see | What to do |
|---|---|
| Run gives an error about ground | Choose **Place > Ground** and click the minus wire of the supply. |
| Something is not connected | Press **Check** at the top. It lists what is missing. |
| "The drawing changed after this run" | You changed something. Press **Run** again. |
| "The server is busy" | Someone else is running. Yours starts by itself. |
| I do not know which part I need | Use the buttons under **Not sure which part?** in the library. |
| I am still stuck | Write to info@tumpudi.in and say what you see on the screen. |

## What next?

- [Ten circuits for beginners](beginner-circuits.md): Small Arduino circuits: a blinking LED, a button, a thermometer, a keypad
- [All steps in more detail](how-to-use.md): Program an Arduino, check temperatures, cool a hot part, draw the board by hand
- [Ready examples](tested-examples.md): Power supplies, chargers, motor drives
- [User guide](user-guide.md): Every screen explained

The results are good estimates, not a guarantee. Build a prototype and measure it, and take special care with mains voltage, batteries and motors.
