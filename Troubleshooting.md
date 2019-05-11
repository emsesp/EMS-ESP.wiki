FAQ on common issues:

### Can't connect to the EMS-ESP

The EMS-ESP is probably in Access Point mode. Look for a wifi ssid 'ems-esp', connect to this and telnet to `192.168.1.4` to access the control settings. Alternatively, hook it up to the USB and go via the COM port. When flashing for the first time the Serial port is enabled by default with baud 115200. Remember to disable the serial (set serial off) when connecting to the EMS lines.

### EMS Bus shows as disconnected

The onboard LED will flash if there is no connection with the EMS bus. You can disable LED support by the 'set led' command from the telnet client. Two possible reasons why the bus shows as disabled:

1) The board is running in Serial mode. This will be shown in the telnet session and you can use `set serial off` to disable it.
2) There is no Rx data coming in. The connection to the EMS bus (2-wires or the jack) is faulty or connected to the wrong GPIO pins on the ESP. Rx is D7 and Tx is D8.

### ESP is un-stable and reboots frequently

Make sure you have all the latest libraries. In PlatformIO do:
```
platformio init
platformio update
platformio upgrade
```

and erase the flash with:

`pio run -t erase` which will wipe the onboard flash including the SPIFFs where all the settings are stored.

### Tx is not working

If you are unable to send this will be shown in the `info`. A quick test is to manually send a command with verbose logging enabled, for example

`log v`

`send 0B 90 02 00 20`

will request the version details from the Device ID 0x10 (which is an RC30 thermostat). If no response is returned then try `set tx_delay on` which will add extra time between sending data along the UART line to the bus.

### Anything else

Log a GitHub issue. Include all details and a copy of the `system` command.



