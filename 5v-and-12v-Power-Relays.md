The Lynxes board suppers not only 5v and 12v extra dedicated power outputs, but also relay switched power outputs for both 5V and 12v. The relay power outputs are located between the buck boost converter and 2x32 sabortooth motor driver mounting locations.

These power relays use logic level N-Channel mosfets and HIGH / LOW digital writes from the Arduino mega to turn on or off.
These power outputs will not function until logic level N-Channel Mosfets have been installed on the Lynxes board and you have written the ditigal pin for an output to HIGH form the arduino.

## Installing

You will need three components to install power relay outputs.
- 8x straight pins grouped in sets of two. (two sets for 5v, two sets for 12v).
- 4x Logic level N-Channel Mosfets (There are lots out there, so long as it is N-Channel and Logic Level you are fine).
- 4x 10k ohm resistors

Start by soldering on the pins for 5v outputs and 12v outputs to the Lynxes board. I recommend you do this before mounting the buck boost converter and or saborthooth 2x32 motor driver to the Lynxes board.

Next, install the Mosfets onto the board being mindful of the boards markings of Gate, Drain and Source of your mosfet. The mosfet mounting locations are along side the 2X32 saborthooth motor driver.

Finally install the 4 10k ohm resistors along side the newly mounted mosfets. 

And that is it! You how have two dedicated 5v relay switch able power outputs and two 12v relay switchable power outputs to your droids disposal.

It is possible to use both 12v outputs to turn a motor in two directions and use a PWM library with it.. but it requires you to wire 1 motor up to a single 12v output in reverse of the other and you must be VERY VERY careful to only have one of the 12v outputs turned on at any given point via digitalWrites of HIGH and LOW code. We don't recommend doing this, but it is an option if you are very VERY careful about your code protocols on motor direction.