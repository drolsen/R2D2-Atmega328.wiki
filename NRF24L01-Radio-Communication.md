The NRF24L01 is considered a local communication module that allows for radio communication to your Lynxes board. This is considered local (Like bluetooth) because unlike the ESP8266 WiFi module, this form of communication has a range limit and can't be accessed remotely from anywhere in the world.

The Lynxes provided sketches supports a DIY remote control that is recommened builders utilize to keep updated with code changes to this repository at a later point. For more information about buildings this radio remote control, please read here.

## Installing
There are three needed components to installing the NRF24L07 radio communication to the Lynxes board:
- HT7333 3.3v regulator
- 10uF Capacitor
- NRF24L01 module

Solder on the 3.3v regulator fist, then the capacitor to the Lynxes board near the NRF24L01 mounting location. Make sure you are mindful of the polarity (positive / negative) sides of the 10uF capacitor being installed on the Lynxes board, as it should be clearly marked. Now apply power to the board and with a multimeter, test the voltage of the unmounted pin holes of the NRF24L01 making sure it is getting around 3.3v. Go ahead and power the Lynxes board down now and proceed.

Next we can mount / solder the actual module to the Lynxes board and begin configuring our Main.ino sketch for Radio communication to another NRF24LO1 module on our remote control.

Please note that the Lynxes provided arduino sketch assumes a very specific radio remote button configuration that is recommended to be used with Lynxes. However, if you wish to use another remote that utilizes NRF24L01, you can certainly do so, just know it will require customizing both the Remote.ino and Main.ino provided sketches.

