The main buck boost converter is used to take power from a source and limit it down to require 12v output. However what is special about the buck boost converter is the boost part, in that as batteries that may be supplying power to it drain down, the boost feature of this module will keep the power up to 12v even as the voltage drops below 12v.

## Installing
DO NOT MOUNT AND SOLDER THE BUCK BOOST CONVERTER WITHOUT FIRST CONFIGURING THE POWER OUTPUT TO 12V!
I REPEAT; CONFIGURE THE BUCK BOOST CONVERTER POWER OUTPUT TO 12V PRIOR TO MOUNTING ONTO THE LYNXES BOARD!

The buck boost converter comes with terminal screws for input and output (left / right sides), but if you look closely, there are also mounting pin locations next to the terminals.

First, start by soldering on these pins to the buck boost converter next to the input and output screw terminals. Then simply mount the converter to the Lynxes board and solder it on.

You can run power direct to the buck boost converter or daisy chain power from the B+ B- of Sabortooth 2x32 motor driver.

## WARNING!
DO NOT EXCEED 12V POWER OUTPUT ON BUCK BOOST CONVERT EVER, YOU WILL BURN THE ARDUINO MEGA AND OTHER COMPONENTS!