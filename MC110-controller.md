The various types from newer EMS+ controllers like the MC110 found in GB125's.

This information was compiled with most if it coming from https://github.com/Th3M3/buderus_ems-wiki 

## D1 - UBAOutdoorTempMessage

Sent every minute.
The first 2 bytes is a short value * 10

Example: `08 00 D1 00 00 80` is 12.8 °C

- #### Type 0x14: MC110 -> RC310: Response UBABetriebszeit
  Answer on request by RC (`10 88 14 00 03 6e 00`)

  | Transmitter | Goal | Type | Offset | Byte No. | Bit | Factor & Unit | Remark
  | ------: | ------: | ------: | ------: |: --------: |: - -: |: --------------: |: --------
  | ** `08` ** | **` 10` ** | ** `14` ** | **` 00` ** | | | |
  | | | | | ** 5-7 ** | | min | total operating time
  | | | | | ** 8 ** | | | CRC
  | | | | | ** 9 ** | | | BREAK (0x00)

<br>

- #### Type 0xbf: UBAErrorMessage
  Telegram Repeat ** every 10min. ** and immediately with coming u. going event

  | Transmitter | Goal | Type | Offset | Byte No. | Bit | Factor & Unit | Remark
  | ------: | ------: | ------: | ------: |: --------: |: - -: |: --------------: |: --------
  | ** `08` ** | **` 00` ** | ** `bf` ** | **` 00` ** | | | |
  | | | | | ** 5 ** | | | always 0x08 (own address?)
  | | | | | ** 6 ** | | | Model ID, 0x85 =? MC110 / GB125?
  | | | | | ** 8 ** | | Decimal | with blocking error: always 0x0a (fault class, see service manual)
  | | | | | ** 9 ** | | | with blocking error: so far always 0x11 (possibly 0x10 = interlocking error, 0x11 = blocking error, 0x12 = system error, 0x13 = reset system error)
  | | | | | ** 10 ** | | ASCII | Fault code 0. character (possibly 0x0a = space)
  | | | | | ** 11 ** | | ASCII | Fault code (operation code) 1st character
  | | | | | ** 12 ** | | ASCII | Fault code (operation code) 2nd character
  | | | | | ** 13-14 ** | | Decimal | additional code (status code)
  | | | | | ** 29 ** | | | CRC
  | | | | | ** 30 ** | | | BREAK (0x00)

<br>

- #### Type 0xd1: UBAOutdoorTempMessage
  Telegram Repeat ** every 60sec. **

  | Transmitter | Goal | Type | Offset | Byte No. | Bit | Factor & Unit | Remark
  | ------: | ------: | ------: | ------: |: --------: |: - -: |: --------------: |: --------
  | ** `08` ** | **` 00` ** | ** `d1` ** | **` 00` ** | | | |
  | | | | | ** 5-6 ** | | 0.1 ° C | outdoor temperature
  | | | | | ** 7 ** | | | CRC
  | | | | | ** 8 ** | | | BREAK (0x00)

<br>

- #### Type 0xe3:?
  Telegram Repeat ** every 10sec. **

  | Transmitter | Goal | Type | Offset | Byte No. | Bit | Factor & Unit | Remark
  | ------: | ------: | ------: | ------: |: --------: |: - -: |: --------------: |: --------
  | ** `08` ** | **` 00` ** | ** `e3` ** | **` 00` ** | | | |
  | | | | | ** 5. ** | ** 0 ** | yes / no |? _1 as long as byte 23 = 0x64 (from approx. 23 °° change from bit 0 to ...
  | | | | | | ** 2 ** | yes / no |? _1 as long as byte 23 = 0x00 (... bit 2. At approx. 0:30 back again)
  | | | | | ** 7. ** | ** 0 ** | yes / no |? _ heat request (1 if 5.0 to 1, otherwise 0)
  | | | | | ** 9. ** | ** 1 ** | yes / no |? _
  | | | | | ** 10. ** | ** 1 ** | yes / no |? _Warming water
  | | | | | ** 12. ** | ** 2 ** | _ |?
  | | | | | ** 16-17 ** | | 0.1 ° C | boiler actual temperature
  | | | | | ** 18 ** | | % | Burner capacity-actual
  | | | | | ** 19 ** | | % | always 0x64 (= 100%)
  | | | | | ** 20 ** | | ° C | Boiler max. temperature
  | | | | | ** 22 ** | | _ |?
  | | | | | ** 23 ** | | % |? _0x64 = 100% if 5.1 is set to 1. Otherwise 0
  | | | | | ** 24 ** | | ° C |? _Coolset temperature for DHW preparation
  | | | | | ** 25 ** | | | CRC
  | | | | | ** 26 ** | | | BREAK (0x00)

<br>

- #### Type 0xe4: UBAMonitorFast
  Telegram repetition ** approx. every 3sec. **

  | Transmitter | Goal | Type | Offset | Byte No. | Bit | Factor & Unit | Remark
  | ------: | ------: | ------: | ------: |: --------: |: - -: |: --------------: |: --------
  | ** `08` ** | **` 00` ** | ** `e4` ** | **` 00` ** | | | |
  | | | | | ** 7 ** | | ASCII | operation code 1st character
  | | | | | ** 8 ** | | ASCII | operation code 2nd character
  | | | | | ** 9-10 ** | | numeric | status code
  | | | | | ** 11 ** | | ° C | Boiler set temperature
  | | | | | ** 12-13 ** | | 0.1 ° C | actual boiler temperature
  | | | | | ** 14 ** | | % | 0x64 (= 100%) in heating mode, 0x00 in DHW preparation
  | | | | | ** 15 ** | | % | Burner capacity-actual
  | | | | | ** 16. ** | ** 0 ** | yes / no |? _flame there
  | | | | | ** 16. ** | ** 1 ** | yes / no |? _day operation
  | | | | | ** 16. ** | ** 2 ** | yes / no |? _WW preparation
  | | | | | ** 24-25 ** | | 0.1 μA | flame current
  | | | | | ** 28-29 ** | | 0.1 ° C | same as 12 + 13
  | | | | | ** 32 ** | | | CRC
  | | | | | ** 33 ** | | | BREAK (0x00)

  ** Extension with offset 0x1b **, directly after `08 00 e4 00`:

  | Transmitter | Goal | Type | Offset | Byte No. | Bit | Factor & Unit | Remark
  | ------: | ------: | ------: | ------: |: --------: |: - -: |: --------------: |: --------
  | ** `08` ** | **` 00` ** | ** `e4` ** | **` 1b` ** | | | |
  | | | | | ** 5-6 ** | | 0.1 ° C |? _2. Boiler temperature / intake     
  | | | | | ** 9-10 ** | | 0.1 ° C |
  | | | | | ** 13 ** | | | CRC
  | | | | | ** 14 ** | | | BREAK (0x00)

<br>

- #### Type 0xe5: UBAMonitorSlow
  Telegram repetition ** if changed in byte 7, otherwise every 60 seconds **

  | Transmitter | Goal | Type | Offset | Byte No. | Bit | Factor & Unit | Remark
  | ------: | ------: | ------: | ------: |: --------: |: - -: |: --------------: |: --------
  | ** `08` ** | **` 00` ** | ** `e5` ** | **` 00` ** | | | |
  | | | | | ** 7. ** | ** 0 ** | yes / no | Fuel valve 1 open
  | | | | | ** 7. ** | ** 1 ** | yes / no |? _Fuel valve 2 open
  | | | | | ** 7. ** | ** 2 ** | yes / no | blower on
  | | | | | ** 7. ** | ** 3 ** | yes / no | ignition on
  | | | | | ** 7. ** | ** 4 ** | yes / no |? _Ölvorwärmer ein
  | | | | | ** 7. ** | ** 5 ** | yes / no | Boiler circuit pump on
  | | | | | ** 7. ** | ** 6 ** | yes / no | 3-way valve on WW
  | | | | | ** 7. ** | ** 7 ** | yes / no | circulating pump on
  | | | | | ** 13. ** | ** 0 ** | yes / no |? _Fire control started
  | | | | | ** 15-17 ** | | numeric | burner starts (total)
  | | | | | ** 18-20 ** | | min | burner operating hours (total)
  | | | | | ** 21-23 ** | | min |? _Brenner Level 2 operating hours (total)
  | | | | | ** 24-26 ** | | min | Burner operating hours due to heating demand (excluding DHW preparation)
  | | | | | ** 27-29 ** | | numerical | Burner starting by heat demand (excluding WW-preparation)
  | | | | | ** 30 ** | | % |? _Heating circuit pump modulation
  | | | | | ** 32 ** | | | CRC
  | | | | | ** 33 ** | | | BREAK (0x00)

  ** Extension with offset 0x1b **, directly after `08 00 e5 00`:

  | Transmitter | Goal | Type | Offset | Byte No. | Bit | Factor & Unit | Remark
  | ------: | ------: | ------: | ------: |: --------: |: - -: |: --------------: |: --------
  | ** `08` ** | **` 00` ** | ** `e5` ** | **` 1b` ** | | | |
  | | | | | ** 10 ** | | | CRC
  | | | | | ** 11 ** | | | BREAK (0x00)

<br>

- #### Type 0xe9: DHW status
  Telegram Repeat ** every 10sec. **

  | Transmitter | Goal | Type | Offset | Byte No. | Bit | Factor & Unit | Remark
  | ------: | ------: | ------: | ------: |: --------: |: - -: |: --------------: |: --------
  | ** `08` ** | **` 00` ** | ** `e9` ** | **` 00` ** | | | |
  | | | | | ** 5 ** | | ° C | DHW setpoint (with setpoint = "off": 0x0a = 10 ° C)
  | | | | | ** 6-7 ** | | 0.1 ° C | hot water actual value
  | | | | | ** 8-9 ** | | 0.1 ° C | hot water actual value
  | | | | | ** 14 ** | | ° C | setpoint thermal disinfection
  | | | | | ** 15 ** | | ° C | setpoint daily heating temperature
  | | | | | ** 17. ** | ** 0 ** | yes / no | DHW preparation activated by automatic program
  | | | | | | ** 2 ** | yes / no | DHW preparation activated by one-time charge
  | | | | | | ** 3 ** | yes / no | DHW preparation activated by thermal disinfection
  | | | | | | ** 4 ** | yes / no | DHW preparation active (always 1 if bit 0, 2 or 3 also 1)
  | | | | | ** 18. ** | ** 0 ** | yes / no | Circulation day mode (or by single charge / th. disinfection activated)
  | | | | | | ** 2 ** | yes / no | circulating pump on
  | | | | | | ** 4 ** | yes / no |? _WW-preparation (when switching to daytime operation sometimes short 0, then again 1)
  | | | | | | ** 5 ** | yes / no |? _WW preparation
  | | | | | ** 19-21 ** | | numeric |? _Warmwater preparations
  | | | | | ** 22-24 ** | | min |? _Betr. hours water heating
  | | | | | ** 25 ** | | |? _Warming water (0x64 = 100%)
  | | | | | ** 28 ** | | |? _Set value of time program (if set = "off": 0x00)
  | | | | | ** 30 ** | | ° C | same as byte 5
  | | | | | ** 31 ** | | | CRC
  | | | | | ** 32 ** | | | BREAK (0x00)

<br>

- #### Type 0x01d6:? _UBA Status
  Telegram Repeat ** every 60sec. **

  | Transmitter | Goal | Type | Offset | EMS + type | Byte No. | Bit | Factor & Unit | Remark
  | ------: | ------: | ------: | ------: |: ---------: |: --------: |: ---: |: --------------: |: --------
  | ** `08` ** | **` 00` ** | ** `ff` ** | **` 00` ** | ** `01 d6` ** | | | |
  | | | | | | ** 7 ** | | | switches between 0x00 & 0x01
  | | | | | | ** 12 ** | | | switches between 0x00, 0x30, 0x2f, 0xe3
  | | | | | | ** 13 ** | | | CRC
  | | | | | | ** 14 ** | | | BREAK (0x00)

<br>

- #### Type 0x07da:? Settings
  Telegram will be sent once after changing value (s) (manually)!
  Telegrams arrived at the same time as 08 00 ea 00

  | Transmitter | Goal | Type | Offset | EMS + type | Byte No. | Bit | Factor & Unit | Remark
  | ------: | ------: | ------: | ------: |: ---------: |: --------: |: ---: |: --------------: |: --------
  | ** `08` ** | **` 00` ** | ** `ff` ** | **` 00` ** | ** `07 da` ** | | | |
  | | | | | | ** 17 ** | | | CRC
  | | | | | | ** 18 ** | | | BREAK (0x00)

<br>

- #### Type 0x07e4:? _UBA Status
  Telegram Repeat ** every 10sec. **

  | Transmitter | Goal | Type | Offset | EMS + type | Byte No. | Bit | Factor & Unit | Remark
  | ------: | ------: | ------: | ------: |: ---------: |: --------: |: ---: |: --------------: |: --------
  | ** `08` ** | **` 00` ** | ** `ff` ** | **` 00` ** | ** `07 e4` ** | | | |
  | | | | | | ** 10 ** | | ASCII | operation code 1st character
  | | | | | | ** 11 ** | | ASCII | operation code 2nd character
  | | | | | | ** 14 ** | | ° C | Boiler setpoint temperature during heating operation (0x00 with DHW preparation)
  | | | | | | ** 15 ** | | % | 0x64 (= 100%) in heating mode, 0x00 in DHW preparation or when night
  | | | | | | ** 16 ** | | ° C | Boiler setpoint temperature during DHW preparation (0x00 during heating operation or when night)
  | | | | | | ** 17 ** | | | CRC
  | | | | | | ** 18 ** | | | BREAK (0x00)