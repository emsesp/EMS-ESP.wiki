The Monitor telegram is on type IDs

```
01A5 --> HC1
01A6 --> HC2
01A7 --> HC3
01A8 --> HC4
```

for example:

```
10 00 FF 00 01 A5 00 D7 21 00 00 00 00 30 01 84 01 01 03 01 84 01 F1 00 00 11 01 00 08 63 00
   data block --> 00 01 02 03 04 06 07 08 09 0A...
                  ^
                  | 
             start of data
```

The data starts at the 7th byte straight after the typeID of `x01A5`.

| data position (0..n) in decimal | description | format | notes | 
| - | - | - | - |
| 0 + 1 | current room temperature | 2 bytes, *10 |
| 2 | room night set point temperature | 1 byte, *2 | to check! |
| 3 | set point temperature | 1 byte, *2 | current target value |
| 4 | boiler set temp | 1 byte, *2 | to check! |
| 6 | reference set point | 1 byte, *2 | same as #2 |
| 7 | next setpoint | 1 byte, *2 | note, only when in auto mode |
| 8 | night or day mode | 1 byte, 1st bit | 1=night, 0=day TO Be checked|
| 8 | remaining time to next setpoint | 2 bytes | remaining time in minutes. triggered every 5" by RC300|
| A | | 1 byte|
| B | temperature Level | 1 byte  | eco : 1, comfort1 : 2, comfort2 : 3, comfort3 : 4 |
| C | | 1 byte |
| D | | 2 bytes |
| F | Return Temp | 2 bytes, *10 |   
