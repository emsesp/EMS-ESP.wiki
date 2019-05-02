This page is a collection of findings to figure out how the newer EMS+ / EMS 2.0 protocol works.

This is still not 100% functional in the code as there are differences between EMS devices (e.g. Junkers vs K200 gateway and traditional RC thermostats).

***


```
sr = source ID
de = destination ID (read has 8th bit set)
e+ = EMS flag
of = offset
TYPE = Type ID

if 3rd byte = FF

                                                   sr de FF of TYPE   DATA
                                                   -- -- -- -- ----   ----------------------------------------------------------------------------------   

(00:19:38.092) Gateway -> Thermostat,    telegram: 48 10 FF 0A 01B9   28 (write 1 byte, offset 0A, type 01B9, value 28 = 20.0 deg)
(00:22:27.249) Gateway -> Thermostat,    telegram: 48 10 FF 0A 01B9   29 (write 1 byte, offset 0A, type 01B9, value 29 = 20.5 deg)

(00:02:24.523) Gateway -> Thermostat,    telegram: 48 10 FF 00 01B9   FF (write 1 byte, type 01B9, value FF)

(00:05:58.090) Gateway -> Thermostat,    telegram: 48 90 FF 25 0101      (read byte 25 from 0101?)
(00:05:58.116) Thermostat -> Gateway,    telegram: 10 48 FF 25 01A8      (why no data. an acknowledgement?)

(00:06:25.666) Gateway -> Thermostat,    telegram: 48 90 FF 1B 0201   A8 (why does a read have a value?)
(00:06:25.693) Thermostat -> Gateway,    telegram: 10 48 FF 1B 01A8      (why no data. an acknowledgement?)

                                         telegram: 09 B0 FF 00 FF00   01 (type FF00?)
                                         
                                                                       
broadcast messages (where de = 00):

                                                   sr 00 FF of TYPE   DATA
                                                   -- -- -- -- ----   ----------------------------------------------------------------------------------

(04:22:17.123) Thermostat -> all,        telegram: 10 00 FF 00 01B9   FF
(04:22:18.194) Thermostat -> all,        telegram: 10 00 FF 12 01B9   00
(04:22:18.388) Thermostat -> all,        telegram: 10 00 FF 08 01A5   01 99
(04:22:18.874) Thermostat -> all,        telegram: 10 00 FF 0A 01A5   01
                                         telegram: 10 00 FF 19 01A5   06 04 00 00 00 00 FF 64 37 00 3C 01 FF 01
                                         telegram: 10 00 FF 00 01A5   80 00 01 30 28 00 30 28 01 54 03 03 01 01 54 02 A8 00 00 11 01 03 FF FF 00
                                         telegram: 10 00 FF 00 01A5   00 D7 21 00 00 00 00 30 01 84 01 01 03 01 84 01 F1 00 00 11 01 00 08 63 00
                                         telegram: 30 00 FF 00 0262   01 FB 01 9E 80 00 80 00 80 00 80 00 80 00 80 00 80 00 80 00 80 00 80 00 2B (SM100)
                                         telegram: 30 00 FF 00 0264   00 00 00 04 00 00 FF 00 00 1E 0C 20 64 00 00 00 00 E9 (SM100)
                                         telegram: 90 00 FF 00 006F   01 01 00 46 00 B9 (FR10)
                                         telegram: 10 00 FF 00 01A5   80 00 01 30 28 00 30 28 01 54 03 03 01 01 54 02 A8 00 00 11 01 03 FF FF 00 (RC310)
                                         telegram: 10 00 FF 00 01A5   00 D7 21 00 00 00 00 30 01 84 01 01 03 01 84 01 F1 00 00 11 01 00 08 63 00 (RC1010)
                                                                                                                                                                                        
(00:23:35.979) SM -> 0x09,               telegram: 30 09 FF 00 0001  (this doesn't look correct)

                                         

if 3rd byte = F9 or F7

                                                   sr de F9 00 no FF TYPE ??   DATA
                                                   -- -- -- -- -- -- ---- --   ----------------------------------------------------------------------------------   

(02:52:18.527) Thermostat -> Gateway,    telegram: 10 48 F9 00    FF 016C 08   4F 00 00 00 02 00 00 00 02 00 03 00 03 00 03 00 02 (data, type 016C)

(02:52:19.436) Gateway -> Thermostat,    telegram: 48 90 F9 00 11 FF 016D 08   (read 17 bytes, type 016D)
(02:52:19.503) Thermostat -> Gateway,    telegram: 10 48 F9 00    FF 016D 08   4F 00 00 00 02 00 00 00 02 00 03 00 03 00 03 00 02

(00:05:55.767) Gateway -> Thermostat,    telegram: 48 90 F9 00 11 FF 019E 00   (read 17 bytes, type 019E)
(00:05:55.829) Thermostat -> Gateway,    telegram: 10 48 F9 00    FF 019E 00   4B 00 00 00 01 00 00 00 01 00 1B 00 06 00 1B 00 01

                                         telegram: 10 00 F7 00    FF 01B9 35   19 (broadcast, type 01B9, value 19) 
                                                                                                
```