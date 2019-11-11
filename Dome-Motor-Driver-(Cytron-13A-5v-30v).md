The Cytron 13A 5v-30v motor driver is used in conjunction with your droid's dome motor to spin the dome around. Some build mediums will find that 13A is way higher than they need, while other build mediums (talking to you aluminum / steel builders) will really appreciate having 13A for that swift dome rotation.

Like the Foot Motor Driver (Sabortooth 2x32), there is a single row of pins near the bottom of the mounting location on the Lynxes board that is required to be jumped onto the Cytron drive module using the provided jumper cable that comes with the module upon purchase.

Unlike the Foot Motor Driver (who's current far exceed safely running through a PCB) the Cytron Dome Motor driver does have pins that need to be soldered into both the module and used to mount into the Lynxes board.

## Installing

Start by installing the needed straight pins at the top of the Cytron module making sure to use the available pins closest to the top edge, then install one of the screw terminals to the back set of pin holes at the top of the motor driver module on the output side. This screw terminal is where we will connect out motor's positive and native wires into, but the polarity does not matter here.

Next, break 4 individual pins out and mount / solder the odd pins (1, 3) first and remove black plastic spacer, then mount and solder the even pins (2, 4) and again remove black plastic spacers.

Finally, mount the Cytron drive module to the lynxes board and solder it on and connect the jumper wires first to the motor driver, then the lynxes board (jump wire connection order is not important, I just found this order to be easier.)

Thats it! The Lynxes provided Main.ino sketch should already be ready and configured to use the Cytron API for all three communication types (radio, bluetooth and Wifi)