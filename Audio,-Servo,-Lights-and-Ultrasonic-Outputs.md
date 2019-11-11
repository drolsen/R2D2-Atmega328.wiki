A number of components mounted and soldered onto the Lynxes board are there for variations of communication, power regulation and logic controlling, but near the bottom of the board is also all the outputs to common droid devices.

## Installing
To install the output connections its recommened you use the following components (but pin for all work too FYI).
- 1x 3mm two lead screw terminal (Audio output)
- 6x 3mm three lead screw terminals (2 for light outputs and 4 for servo outputs)
- 20x pin headers broken down into 5 groups of 4 pins (5 ultrasonic sensors)

## Audio Output
This is where you will want to bring int the two wires from your main droid speaker and screw them down tightly. There is no polarity in reality with these wires or the output terminals, so don't worry too much about positive and negative here.


## Panel Lights
Some droid body panel lighting systems are sets of PCB's that have micro controllers already built into them and only require power. In these cases a builder only needs to run power wires to the Panel Lights positive and negative screw leads. However other lighting systems are neopixel lights that require the Lynxes arduino mega to individually address the lights and can use the data screw terminal to send data out to their lighting.

Note: It is impossible for Lynxes team to know your lighting configuration if indeed it is a neopixel type of setup that requires data line, so you will need to work your lighting into the Main.ino sketch as you see fit.

## Dome Lights
Some droid dome lighting systems are sets of PCB's that have micro controllers already built into them and only require power. In these cases a builder only needs to run power wires to the Dome Lights positive and negative screw leads. However other lighting systems such as neopixel lights, require the Lynxes arduino mega to individually address the lights and can use the data screw terminal to send data out to their lighting.

Note: It is impossible for Lynxes team to know your lighting configuration if indeed it is a neopixel type of setup that requires data line, so you will need to work your lighting into the Main.ino sketch as you see fit.

## Body Servos
This block of screw terminals is for the PCA9685 servo driver(s) that can drive 16 servos from a single board AND you can chain more PCA9685s onto it. The block of screw terminals is broken down into two parts; power for the servos side of PCA9685 and power / data for the logic side of PCA9685. Never mix up the power for servers and power for logic side unless you like having the capacitor on the PCA9685 pop like a fire cracker.

## Dome Servos
This block of screw terminals is for the dome PCA9685 servo driver(s) that can drive 16 servos from a single board AND you can chain more PCA9685s onto it. The block of screw terminals is broken down into two parts; power for the servos side of PCA9685 and power / data for the logic side of PCA9685. Never mix up the power for servers and power for logic side unless you like having the capacitor on the PCA9685 pop like a fire cracker.

## Ultrasonic Sensors
These outputs allow builders to include up to 5 ultrasonic sensors to their droids if they see fit. By no means is this part of any official build requirement for droids, but will reduce if not remove any chance of you bumping into walls or people and save you from dents and dings. Don't think of ultrasonic sensors as a AI tool, think of it as a dings and dents prevention.