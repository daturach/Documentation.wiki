This is some info about the definition file ([Hyperion.txt](https://github.com/daturach/divers/blob/main/Hyperion.txt)) I made for the Hyperion EOS1420inet3 charger device,
tested with the Test Controller (TC) (https://lygte-info.dk/project/TestControllerIntro%20UK.html).
The main work that remains is to decipher the CRC/Checksum algorithm. A few weeks later...

Deciphering this checksum is a big word. It's more like when do you start looking at this problem? :-)
Well, now it's done and looks quite easy. As an example, let's take the below returned value without the spaces and without the checksum value (0F9C):
* First, convert this value to ASCII. **Result**: 48,48,52,69,67,49,48,48,48,49,48,48,48,48,48,48,48,56,48,48,53,48,48,55,68,48,48,53,68,67,48,50,66,67,48,48,49,50,48,48,51,51,48,48,54,50,48,49,50,67,48,48,49,52,48,48,70,65,48,48,48,48,48,48,48,48,48,48,48,48,48,48,48,48,48,48,48,48
* Calculate the SUM: **Result**: 3996
* Convert the result to HEX: **Result**: F9C
* Add a zero in front and you are done! Niiiice

That will allow sending any commands
to the device. See [here](https://www.eevblog.com/forum/testgear/program-that-can-log-from-many-multimeters/2625/) for a discussion about this topic.

| Command  | Description |Returned value|
| ------------- | ------------- | ------------- |
|000A81000101FB| Read MEM 01 |004EC1 0001 0000 0008 0050 07D0 05DC 02BC 0012 0033 0062 012C 0014 00FA 0000 0000 0000 0000 0000 0F9C|

Example: 7h4 means position 7, 4 bytes, meaning 0001 in the above value. Note that there is one control char at the start and at the end of the sequence. Space are added for clarity's sake.

7h4: Memory number: from  0001 to 0014

11h4: Battery type: 0000:NiCd; 0001:NiMh; 0002:Lilo; 0003:LiPo; 0004:LiFe; 0005: Pb

15h4: Number of cells: 0001:1s, 0002:2s, 0003:3s .... 0008:8s

19h4: Battery capacity in mAh (0050)

23h4: Charge current in mA (07D0)

27h4: Discharge current in mA (05DC)

31h4: Discharge mV/cell (02BC)

35h4: Peak sense in mV/cell (0012)

39h4: Cutoff Temp in °C (0033)

43h4: Charge capacity Limit (TCS Capacity) in % (0062)

47h4: Safety timer in min. (012C)

51h4: Pre peak delay in min. (0014)

55h4: Trickle current in mA. (00FA)

59h4: TCS End action (0000)

63h4: TVC adjust voltage in mV (0000)

67h4: Pb Bat floating voltage in V (0000)

71h4: Pb Bat charger voltage in V (0000)

75h4: TCS Set store in % (0000)

CRC: the rest!

| Command  | Returned value|
| ------------- | ------------- |
|000A8A0000020A|0186CA 0000 003B 0008 0000 4A52 048B 0001 0003 0001 0037 5453 0000 000F 0000 0000 0000 0000 0DDC 0E33 0E1D 0E13 0DFB 0E12 0000 0000 0000 0000 0000 0000 0000 0000 005F 0044 004C 0054 005E 0050 0000 0000 0000 0000 0000 0000 0000 0000 0009 0031 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 4BA1|

7h4: ???? (0000)

11h4: ???? (003B)

15h4: ???? (0008)

19h4: ???? (0000)

23h4: Input voltage in mV. (4A52)

27h4: Output current in mA. (048B)

31h4: Cycle number ???? (0001)

35h4: Battery type ???? (0003)

39h4: Channel 1 Discharge ???? (0001)

43h4: Charge time in seconds (0037)

47h4: Output voltage in mV. (5453)

51h4: Output current in mA. Charge/Discharge (0000)

55h4: Output capacity in mAh Charge/Discharge (000F)

59h4: ???? (0000)

63h4: ???? (0000)

67h4: ???? (0000)

71h4: ???? (0000)

75h4: Cell voltage 01 in mV. (0DDC)

79h4: Cell voltage 02 in mV. (0E33)

83h4: Cell voltage 03 in mV. (0E1D)

87h4: Cell voltage 04 in mV. (0E13)

91h4: Cell voltage 05 in mV. (0DFB)

95h4: Cell voltage 06 in mV. (0E12)

99h4: Cell voltage 07 in mV. (0000)

103h4: Cell voltage 08 in mV. (0000)

107h4: Cell voltage 09 in mV. (0000)

111h4: Cell voltage 10 in mV. (0000)

115h4: Cell voltage 11 in mV. (0000)

119h4: Cell voltage 12 in mV. (0000)

123h4: Cell voltage 13 in mV. (0000)

127h4: Cell voltage 14 in mV. (0000)

131h4: Internal Resistance Cell #1:  HEX:005F  DEC:95  (9.5 mOhm)

135h4: Internal Resistance Cell #2:  HEX:0044  DEC:68  (6.8 mOhm)

139h4: Internal Resistance Cell #3:  HEX:004C  DEC:76  (7.6 mOhm)

143h4: Internal Resistance Cell #4:  HEX:0054  DEC:84  (8.4 mOhm)

147h4: Internal Resistance Cell #5:  HEX:005E  DEC:94  (9.4 mOhm)

151h4: Internal Resistance Cell #6:  HEX:0050  DEC:80  (8.0 mOhm)

155h4: Internal Resistance Cell #7:

159h4: Internal Resistance Cell #8:

163h4: Internal Resistance Cell #9:

167h4: Internal Resistance Cell #10:

171h4: Internal Resistance Cell #11:

175h4: Internal Resistance Cell #12:

179h4: Internal Resistance Cell #13:

183h4: Internal Resistance Cell #14:

187h4: Charge Level %

191h4: Internal resistance Pack Ri mOhm  HEX:0031  DEC:49

195h4: ????

....

203h4: Output Voltage mV Discharge ????

207h4-391h4: Unknown !!

CRC: last 4 bytes (4BA1)

| Command (data viewer)  | Returned value|
| ------------- | ------------- |
|000A82000001FB|00EAC2 0000 4C1D 1EF5 0013 0000 0000 0000 0000 0000 0000 0000 0079 0036 03C1 0000 1F73 0000 0000 0000 03C1 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 2CE4|

11h4: Input voltage (4C1D)

15h4: Output voltage (1EF5)

19h4: Battery resistance (0013)

51h4: Discharge time in minutes (0079)

55h4: Discharge time in seconds (0036)

59h4: Cycle #1, Discharge: output capacity (03C1)

63h4: ???? (0000)

67h4: Charge avg voltage (1F73)

83h4: Output capacity ?? (03C1)


| Command  | Description |
| ------------- | ------------- |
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
|000E050002000302BF| Charge, Solo Mode, Param in MEM 02 |
|000A09000001FA| Stop !|
|000E060002000302C0| Discharge (06), Solo Mode, Param in MEM 02|
|000E070002000302C1| Storage (07), Solo Mode, Param in MEM 02|
|000E110007000302C1| Balance (11), Solo Mode, Param in MEM 07|
|000E070007000302C6| Storage (07), Solo Mode, Param in MEM 07|
|000E060007000302C5| Discharge (06), Solo Mode, Param in MEM 07|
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
|003603000000000004000A000000000000000201180190000927100A6A| User setup, End sound melody (10 different), HEX:000A, DEC:10|
|003603000000000004000A000000000000000601180190000927100A6E| User setup, Lipo max C, HEX:0006, DEC:6|
|003603000000000004000A000000000000000601180190000927100A6E| User setup, Power supply voltage, 28.0 Volts, HEX:0118, DEC:280|
|003603000000000004000A000000000000000601180190000927100A6E| User setup, Power supply current, 40.0 A, HEX:0190, DEC:400|
|003603000000000004000A000000000000000601180190000927100A6E| User setup, Input voltage low warning, 10.000 V, HEX:2710, DEC:10000|
|004E01000100000001001400C800C80320000000320064012C00000000000003E800000000003C0F57| Memory editor, Change in memory 01, Change Battery Type (NiCd), HEX: 0000, DEC:0|
|004E01000100010001001400C800C80320000000320064012C00000000000003E800000000003C0F58| Memory editor, Change in memory 01, Change Battery Type (NiMh), HEX:0001, DEC:1|
|004E01000100020001001400C800C80DAC000000320064012C00000000000003E800000000003C0F8C| Memory editor, Change in memory 01, Change Battery Type (Lilo), HEX:0002, DEC:2|
|004E01000100030001001400C800C80DAC000000320064012C00000000000003E800000000003C0F8D| Memory editor, Change in memory 01, Change Battery Type (LiPo), HEX:0003, DEC:3|
|004E01000100040001001400C800C80AF0000000320064012C00000000000003E800000000003C0F7D| Memory editor, Change in memory 01, Change Battery Type (LiFe), HEX:0004, DEC:4|
|004E01000100050001001400C800C80708000000320064012C00000000000003E800000000003C0F66| Memory editor, Change in memory 01, Change Battery Type (Pb), HEX:0005, DEC:5|
|004E01000100000002001400C800C80320000000320064012C00000000000003E800000000003C0F58| Memory editor, Change only in memory 01, NiCd, 2cells, HEX:0002, DEC:2|
|004E01000100000004001400C800C80320000000320064012C00000000000003E800000000003C0F5A| Memory editor, Change only in memory 01, NiCd, 4cells, HEX:0004, DEC:4|
|004E01000100000008001400C800C80320000000320064012C00000000000003E800000000003C0F5E| Memory editor, Change only in memory 01, NiCd, 8cells, HEX:0008, DEC:8|
|004E01000100000008001400C800C80320000000320064012C00000000000003E800000000003C0F5E| Memory editor, Change only in memory 01, NiCd, 8cells, Battery capacity:200mAh, HEX:0014, DEC:20|
|004E01000100000008004600C800C80320000000320064012C00000000000003E800000000003C0F63| Memory editor, Change only in memory 01, NiCd, 8cells, Battery capacity:700mAh, HEX:0046, DEC:70|
|004E01000100000008005003E800C80320000000320064012C00000000000003E800000000003C0F63| Memory editor, Change only in memory 01, NiCd, 8cells, Battery capacity:800mAh, Charge current:1A, HEX:03E8, DEC:1000|
|004E01000100000008005007D000C80320000000320064012C00000000000003E800000000003C0F5E| Memory editor, Change only in memory 01, NiCd, 8cells, Battery capacity:800mAh, Charge current:2A, HEX:07D0, DEC:2000|
|004E01000100000008005007D003E80320000000320064012C00000000000003E800000000003C0F63| Memory editor, Change only in memory 01, NiCd, 8cells, Battery capacity:800mAh, Charge current:2A, Discharge current:1A, HEX:03E8, DEC:1000|
|004E01000100000008005007D005DC0320000000320064012C00000000000003E800000000003C0F6F| Memory editor, Change only in memory 01, NiCd, 8cells, Battery capacity:800mAh, Charge current:2A, Discharge current:1.5A, HEX:05DC, DEC:1500|
|004E01000100000008005007D005DC02BC000000320064012C00000000000003E800000000003C0F91| Memory editor, Change only in memory 01, NiCd, 8cells, Battery capacity:800mAh, Charge current:2A, Discharge current:1.5A, Discharge volts: 0.7 volt/cell, HEX:02BC, DEC:700|
|004E01000100000008005007D005DC02BC000A00320064012C00000000000003E800000000003C0FA2| Memory editor, Change only in memory 01, NiCd, 8cells, Battery capacity:800mAh, Charge current:2A, Discharge current:1.5A, Discharge volts:0.7 volt/cell, Peak sens : 10 mV/C, HEX:000A, DEC:10|
|004E01000100000008005007D005DC02BC001200320064012C00000000000003E800000000003C0F94| Memory editor, Change only in memory 01, NiCd, 8cells, Battery capacity:800mAh, Charge current:2A, Discharge current:1.5A, Discharge volts:0.7 volt/cell, Peak sens:18 mV/C, HEX:0012, DEC:18|
|004E01000100000008005007D005DC02BC001200320064012C00000000000003E800000000003C0F94| Memory editor, Change only in memory 01, NiCd, 8cells, Battery capacity:800mAh, Charge current:2A, Discharge current:1.5A, Discharge volts:0.7 volt/cell, Peak sens:18 mV/C, Cutoff Temp:50 °C, HEX:0032, DEC:50|
|004E01000100000008005007D005DC02BC001200330064019000000000000003E800000000003C0F89| Memory editor, Change only in memory 01, NiCd, 8cells, Battery capacity:800mAh, Charge current:2A, Discharge current:1.5A, Discharge volts:0.7 volt/cell, Peak sens:18 mV/C, Cutoff Temp:50 °C, Safety Timer enable:400 min, HEX:0190, DEC:400|
|004E01000100000008005007D005DC02BC001200330064012C00140000000003E80000000000000F84| Memory editor, Change only in memory 01, NiCd, 8cells, Battery capacity:800mAh, Charge current:2A, Discharge current:1.5A, Discharge volts:0.7 volt/cell, Peak sens:18 mV/C, Cutoff Temp:50 °C, Safety Timer enable:400 min, Pre peak delay:20 min., HEX:0014, DEC:20|
|004E01000100000008005007D005DC02BC001200330064012C001400FA000003E80000000000000FAB| Memory editor, Change only in memory 01, NiCd, 8cells, Battery capacity:800mAh, Charge current:2A, Discharge current:1.5A, Discharge volts:0.7 volt/cell, Peak sens:18 mV/C, Cutoff Temp:50 °C, Safety Timer enable:400 min, Pre peak delay:20 min., Trickle Current:250 mA, HEX:00FA, DEC:250|
|004E01000100000008005007D005DC02BC001200330062012C001400FA000003E80000000000000FA9| Memory editor, Change only in memory 01, NiCd, 8cells, Battery capacity:800mAh, Charge current:2A, Discharge current:1.5A, Discharge volts:0.7 volt/cell, Peak sens:18 mV/C, Cutoff Temp:50 °C, Safety Timer enable:400 min, Pre peak delay:20 min., Trickle Current:250 mA, Charge Capacity Limit:98 %, HEX:0062, DEC:98|





























































