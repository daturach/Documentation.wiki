Bla bla here

| Command  | Description |Returned value|
| ------------- | ------------- | ------------- |
|000A81000101FB| Read MEM 01 |004EC1000100000008005007D005DC02BC001200330062012C001400FA000000000000000000000F9C|

Example: 7h4 means position 7, 4 bytes, meaning 0001 in the above value. Note that there is one control char at the start of the sequence.

7h4: Memory number: from  0001 to 0014

11h4: Battery type: 0000:NiCd; 0001:NiMh; 0002:Lilo; 0003:LiPo; 0004:LiFe; 0005: Pb

15h4: Number of cells: 0001:1s, 0002:2s, 0003:3s .... 0008:8s

19h4: Capacity in mAh

23h4: Charge current in mA.

27h4: Discharge current in mA.

31h4: Discharge mV/cell

35h4: Peak sense in mV/cell

39h4: Cutoff Temp in °C

43h4: Charge capacity Limit in %

47h4: Safety timer in min.

51h4: Pre peak delay in min.

55h4: Trickle current in mA.

59h4: Don't know!!

63h4: Don't know!!

67h4: Don't know!!

71h4: Pb Bat Charger Voltage in V.

75h4: Set store in %

CRC: the rest!

| Command  | Description |Return|
| ------------- | ------------- | ------------- |
|000A81000201FC| Read MEM 02 |
|000A81000301FD| Read MEM 03 |
|000A81000401FE| Read MEM 04 |
|000A81000501FF| Read MEM 05 |
|000A8100060200| Read MEM 06 |
|000A8100070201| Read MEM 07 |
|000A8100080202| Read MEM 08 |
|000A8100090203| Read MEM 09 |
|000A81000A020B| Read MEM 10 |
|000A81000B020C| Read MEM 11 |
|000A81000C020D| Read MEM 12 |
|000A81000D020E| Read MEM 13 |
|000A81000E020F| Read MEM 14 |
|000A81000F0210| Read MEM 15 |
|000A81001001FB| Read MEM 16 |
|000A81001101FC| Read MEM 17 |
|000A81001201FD| Read MEM 18 |
|000A81001301FE| Read MEM 19 |
|000A81001401FF| Read MEM 20 |
|000A0C00010205| Read All MEM |
|000E050002000302BF| Charge, Solo Mode, Start! |
|000A09000001FA| Stop !|
|000E060002000302C0| Discharge|
|000E070002000302C1| Storage|
|000E110007000302C1| Start balance with balance connectors (6s)|
|000E070007000302C6| Start Storage 6 cells|
|000E060007000302C5| Start discharge 6 cells|
|0036030000000100010006000100010001000201180190000927100A60| User setup, Temperature mode: Fahrenheit|
|0036030000000000010006000100010001000201180190000927100A5F| User setup, Temperature mode: Celsius|
|0036030000000000010006000100010001000201180190000927100A5F| User setup, Sound enabled|
|0036030000000000010006000000010001000201180190000927100A5E| User setup, Sound disabled|
|0036030000000000010006000000000000000201180190000927100A5C| User setup, End sound disabled|
|0036030000000000000006000000000000000201180190000927100A5B| User setup, End sound time: No cutoff|
|0036030000000000010006000000000000000201180190000927100A5C| User setup, End sound time: 5 seconds|
|0036030000000000020006000000000000000201180190000927100A5D| User setup, End sound time: 15 seconds|
|0036030000000000030006000000000000000201180190000927100A5E| User setup, End sound time: 1 minute|
|0036030000000000040006000000000000000201180190000927100A5F| User setup, End sound time: 5 minutes|
