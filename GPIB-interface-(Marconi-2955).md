## Introduction
I was looking at a GPIB interface for my Marconi 2955 but couldn't find any. So, I decided to build one. I first looked at different schematics and they were all using the same drivers but Marconi, at that time, implemented the MC3448 which is nearly impossible to get these days.
The other main difference is the GPIB controller. I decided to go for the Intel 8291a. It was an easy decision because it appears I had one chip salvaged from another test equipment (not Marconi thought). 

## Hardware
A picture is worth a thousand words. Here is the [schematic](something here). Sorry, it's not "digital" but should be usable. The [wiring](something here) looks complex so don't try to follow the wires :-). As Monty Don from Gardeners' World would say: "this is a job for the weekend!"

A couple of pictures for the finished board inside its case.

### Bill of material
You will need some connectors that are pretty standard:
* 2x10 pins female, pitch 2.54mm. to connect to the Marconi motherboard; Part Number 09185206813 from Harting 





### References:
[GPIB stuff, excellent](http://www.hp9845.net/9845/tutorials/hpib/)