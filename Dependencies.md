## Streamer
This plugin streams objects, pickups, checkpoints, race checkpoints, map icons, 3D text labels, and actors at user-defined server ticks. Basic area detection is also included. Because it is written entirely in C++, much of the overhead from PAWN is avoided. This streamer, as a result, is quite a bit faster than any other implementation currently available in PAWN.

### Instructions
* Create a directory called plugins inside of the server directory if one does not already exist.
* Place the plugin file (streamer.dll and/or streamer.so) inside of the directory that was just created.
* Add the following line to server.cfg so that the plugin will load the next time the server starts:
  * plugins streamer.dll (Windows)
  * plugins streamer.so (Linux)
* On Windows, add streamer.inc to the pawno\include folder.

**The Windows version requires the Microsoft Visual C++ 2015 Redistributable Package (x86).**
_Credits to Incognito for his installation guide inside of streamer's wiki on GitHub._

***

## iZCMD
This is literally just a command processor. Except its faster, hence why its dubbed improved ZCMD.

### Instructions
* You won't need this if you're using a build of this, found in the releases section. Otherwise, read on.
* Download iZCMD.inc from [here](https://github.com/YashasSamaga/I-ZCMD).
* Copy and paste it into your server directories' pawno/include folder.
* Done!
