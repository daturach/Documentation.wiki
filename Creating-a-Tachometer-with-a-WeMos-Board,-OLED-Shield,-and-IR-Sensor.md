### Introduction
In this project, I'll walk you through the process of creating a tachometer using a WeMos board (d1 mini pro), an OLED shield (64x48), and an IR sensor (CNY70) to measure the revolutions per seconds (RPS) of a BLDC motor sourced from an old hard disk drive (separate article). This project showcases how you can repurpose electronics and integrate various components to build a functional device that displays real-time RPS data.

### Schematics

![](https://github.com/daturach/ESP8266/blob/master/tachometer/schematics_tacho.jpg)


### Sensor board
![](https://github.com/daturach/ESP8266/blob/master/tachometer/ir_sensor1.jpg)


### Sketch
The [Sketch](https://github.com/daturach/ESP8266/blob/master/tachometer/wemos_tachometer.ino) is compiled with Arduino IDE 2.3.2. It is commented and is easy to understand. 

The [OLED display libraries](https://github.com/daturach/ESP8266/tree/master/portable_thermometer/libraries) are pretty old and you must use them. The new ones won't work with this sketch.

