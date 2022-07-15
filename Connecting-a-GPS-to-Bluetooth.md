I had a need to connect my GPS to my PC or any other devices that support Bluetooth and especially the HC-05 module.

Here is a pretty simple way to do it. You need:

- a module to convert data to TTL levels (rs232 to TTL device)
- a Bluetooth module like the HC-05
- a Bluetooth dongle if connecting to your PC
- a way to program the HC-05 (see [here](https://github.com/daturach/Documentation/wiki/Programming-the-HC-05-with-Teensy-board) for an example)
- a power supply (battery, etc.) that can deliver 3.3 VDC


Schematic:

![](https://github.com/daturach/Teensy/blob/main/schematic_bt_gps.png)