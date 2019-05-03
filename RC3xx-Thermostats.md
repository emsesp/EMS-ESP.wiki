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
   data block --> 00 01 02 03 04 06 07 08 09 0A etc...
```

The data starts at the 7th byte straight after the typeID of `x01A5`.

| data position (0..n) in decimal | description | format | notes | 
| -------- | ------ | ----------- | ----- |
| 0 + 1 | current room temperature | short, *10 |
| 2 | room night set point temperature | byte, *2 | to check! |
| 3 | set point temperature | byte, *2 |
| 4 | boiler set temp | byte, *2 | to check! |
| 8 | night or day mode | byte, 1st bit | 1=night, 0=day |


