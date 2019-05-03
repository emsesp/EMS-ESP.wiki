What we know so far

The Monitor telegram is on type ID **x01A5**, for example:

```
10 00 FF 00 01 A5 00 D7 21 00 00 00 00 30 01 84 01 01 03 01 84 01 F1 00 00 11 01 00 08 63 00
   data block --> 00 01 02 03 04 06 07 08 09 0A etc...
```

The data starts at the 7th byte straight after the typeID of x01A5.

current room temperature is a 2 byte short at data byte 0. The value is multiplied by 10.
Set point temperature is a single byte at data position 2. The value is multiplied by 2.

| data position (0..n) in decimal | format | description | notes | 
| -------- | ------ | ----------- | ----- |
| 0 + 1 | short, multiplied by 10 | current room temperature |
| 2 | byte, multiplied by 2 | set point temperature |
| 8 | byte, 1st bit | night or day mode | 1=night, 0=day |


