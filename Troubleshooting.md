FAQ on common issues:

### Can't connect to the EMS-ESP?

The EMS-ESP is probably in Access Point mode. Look for a wifi ssid 'ems-esp', connect to this and open a browser to 'https://192.168.4.1'.

If this still fails hook it up to the USB and open a serial monitor to see what is happening. The serial output will be switched off when there is a connection to the EMS bus. To force it on, re-compile the code by adding `-DFORCE_SERIAL` to the `general_flags` in `platformio.ini`.

### EMS Bus shows as disconnected?

The onboard LED will flash if there is no connection with the EMS bus. You can disable LED support by the 'set led' command from the telnet client. Two possible reasons why the bus shows as disabled:

1) The board is running in Serial mode. This will be shown in the telnet session and you can use `set serial off` to disable it, or via the web interface.
2) There is no Rx data coming in. The connection to the EMS bus (2-wires or the jack) is faulty or connected to the wrong GPIO pins on the ESP. Rx is D7 and Tx is D8.

### ESP is un-stable and reboots frequently?

If you have compiled yourself, make sure you are using the latest libraries. In PlatformIO do:
```
pio init
pio update
pio upgrade
```

First thing to do is isolate the root cause of the problem. Perhaps its the Tx logic, which you can disabled using `set listen_mode on`. Or perhaps the MQTT is failing which can be disabled with `set publish_time 0`. Or via the web interface.

If compiled with the `debug` target the firmware will capture the stack dump of a crash. Use `crash dump` to output the stack, copy this to a file in scripts/stackdmp.txt (you may need to clean up the formatting) and run the `analyze_stackdmp.py` file to see where in the code the crash occurred. You can also do a `system` which will tell you what caused the last crash. Try and reproduce and log an issue in the GitHub project page if you have a repeatable and reproducible case.

To analyze stack dumps on OSX/Linux use: `% python scripts/decoder_linux.py -s -e .pio/build/debug/firmware_*_.elf scripts/stackdmp.txt`

In extreme cases erase the flash with `pio run -t erase` which will wipe the onboard flash including the SPIFFs where all the settings are stored, re-flash and add all your settings again.

### Tx is not working?

If Tx is disabled or there are problems you'll see a warning (check the `info` command). 

A quick test is to manually send a command with verbose logging enabled, for example

`log v`

`send 0B 90 02 00 20`

will request the version details from the Device ID 0x10 (which is an RC30 thermostat).

Try a different Tx setting with `set tx_mode`. 1 is default, 2 works well for EMS+ and 3 is Junkers specific.

### Still not working?

Log a GitHub issue. Include all details and a copy of the `system` command output.

