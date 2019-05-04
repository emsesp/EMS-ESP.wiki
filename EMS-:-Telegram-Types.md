# Telegram Type : A2

This message is a EMS 1.0 message 

Display code and Cause

```
(00:28:29.966) Thermostat -> all, type 0xA2 telegram: 10 00 A2 00 00 00 00 00 00 (CRC=CA) #data=5
```


| data position (0..n) in decimal | description | format | notes | 
| - | - | - | - |
| 0-2 | Display code | 3 bytes | HEX To Decimal |
| 3-4 | Cause Code | 2 bytes | HEX To Decimal |