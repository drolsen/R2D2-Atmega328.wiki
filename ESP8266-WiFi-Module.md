The ESP8266 ESP-01 WiFi Module allows for WiFi communication between the cloud or local networks and remote servers, or can even act as a server. This form of communication is different from Radio or Bluetooth which are considered local communications, the ESP8266 is a full remote communication from anywhere in the world.

To get started installing a ESP8266 on a Lynxes board, you will need a USB to Serial communication breakout board or in some versions you can use a Arduino nano as a USB to Serial communication device.

Once the ESP8266 is mounted and soldered to the Lynxes board, you can begin programming the module directly. First, take note of the jumper pin located near the ESP8266 labeld [flash / run]. Flash mode is what you must use when uploading new sketches to the ESP8266, while run mode is what the pin should be set to once you are happy with your sketch or want to test the sketch out in production.

With flash mode enabled on the jumper pin and no power applied to the Lynxes baord, go ahead and hook up the USB to Serial communication device to the ESP8266 breakpoint pins near the top right of the Lynxes board. Make sure that you only give 3.3v to the ESP8266 NOT 5V and that the power from the Serial Communication devices and ESP8266 are the same! Note: TX of Serial communication devices goes to RX of ESP8266, RX of Serial Communication devices toes to TX of ESP8266.

Now plug in the USB to Serial Communication device to a computer that has the Arduino IDE installed already.

In Arduino IDE, goto File -> Preferences and under "Additional Board Managers" input field, add this endpoint:
http://arduino.esp8266.com/stable/package_esp8266com_index.json

Click ok, and then move onto Tools -> Boards -> Board Manager and wait for it to finish downloading newly added endpoint. Once downloaded, scroll to the bottom of this list of boards and choose/install the community version of the ESP8266 board and make sure to choose version 2.3.0. Once ESP8266 board is installed, go back to Tools -> Boards and choose "General ESP8266" board.

Once you have the Arduino IDE now on the correct ESP8266 board, go ahead and open / configure the Lynxes provided ESP8266 sketch and upload it. Once uploaded, unplug the USB to Serial device from the computer and Lynxes board, put the pin mode back to "run" on the Lynxes board and you should be ready to apply power to the entire Lynxes board. Once the Lynxes board is powered on you should see a blinking blue light on the ESP8266 indicating communication is polling. You now should successfully have ESP8266 two way communication remotely through the internet over WiFi and be able to send information from the ESP8266 down to the Arduino Mega R3 / Lynxes board.


Recap:
- When programing ESP8266, always supply power from the USB to Serial communication device to the ESP8266. Do not try and power ESP8266 from Lynxes until after you are done programming it.
- When programming the ESP8266, make sure you have the jumper pin on the Lynxes board set to "Flash". When ready to run the uploaded sketch with Lynxes, make sure to put the pin back to "Run".
- Take note that RX and TX of USB Communication device needs to be flipped around once plugged into the ESP8266. Meaning RX (Uploader) -> TX (ESP8266) and TX (Uploader) -> RX (ESP8266) is the correct wiring.
