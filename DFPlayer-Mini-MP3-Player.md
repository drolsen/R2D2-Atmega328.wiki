The DFPlayer Mini MP3 Player is used to play all of our droid sound effects from beeps and boops, to music and more. With the built in Micro SD card read, and modern MP3 file size, you can have thousands of sound effects available to your droid.

## Installing

To install the DFPlayer Mini MP3 module, you will need two components.
- 2x 1k resistors
- DFPlayer Mini MP3 module

First, start by soldering in the two 1k ohm resistors onto the Lynxes board in the MP3 module's mounting location. Once done, simply mount and solder on the DFPlayer Mini to the Lynxes board being mindful to orientate the DFPlayer mini correctly to the mounting label on the Lynxes board before soldering.

Once everything is mounted, you can begin to configure the Lynxes provided Main.ino sketch as needed to perform your custom sound effects based on inputs or events.

## MP3 Files
You can use a micro sd card shield to plug the sd card into a computer and upload files you wish to play to the card.

However, MP3 files must be encoded using 128kb,s and must start with a numerical file name of 00xx and must live in a folder named MP3 at the root of the SD card. You can have appended unique names to the files, but they must start with unique numbers.

For example say I have four MP3 files, they should be named / organize them on the SD card like so:
D:/mp3/0001__Beeping.mp3
D:/mp3/0002__Whooping.mp3
D:/mp3/0003__Screaming.mp3
D:/mp3/0004__AnyNameIwant.mp3