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

# Telegram Type : 3E, 48, 52, 5C

These are EMS1.0 type broadcasted from an RC35 compatible thermostat (typically with a device ID of 0x10) as a Heating Controller Monitor Message. The data block is 16 bytes. We use this telegram to read the current room temperature, the setpoint temperature for up to 4 Heating Controllers 0x3E (HC1), 0x48 (HC2), 0x52 (HC3) and 0x5C (HC4)

Examples:
```
 10 0B 3E 00   00 00 00 7D 00 00 00 00 00 00 00 00 00 11 05 04
 10 00 48 00   00 00 00 00 E4 00 00 00 00 00 00 00 00 11 05 04
 10 0B 52 00   00 00 00 00 00 00 00 00 00 00 00 00 00 11 00 00
 10 0B 5C 00   00 00 00 00 00 00 00 00 00 00 00 00 00 11 00 00
```
in night mode:
```
 10 00 3E 00   04 03 00 7D 00 00 00 00 00 00 00 00 00 11 05 00
 10 00 48 00   00 00 10 00 E9 00 00 00 00 00 00 00 00 11 05 00
```
in day mode:
```
 10 0B 3E 00   04 03 00 7D 00 00 00 00 00 00 00 00 00 11 05 00
 10 0B 48 00   00 00 10 00 E8 00 00 00 00 00 00 00 00 11 05 00
```
in auto day mode:
```
 10 00 3E 00   04 03 00 7D 00 00 00 00 00 00 00 00 00 11 05 00
 10 0B 48 00   04 03 00 00 EB 00 00 00 00 00 00 00 00 11 05 00
```


