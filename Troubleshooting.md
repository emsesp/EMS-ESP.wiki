FAQ on common issues:

### Can't connect via WiFi to the EMS-ESP?

The EMS-ESP is probably in Access Point mode. Look for a wifi ssid 'ems-esp', connect to this and open a browser to 'https://192.168.4.1'. If you have configured a WiFi client your router would have appointed an IP address via DHCP. You should be able to connect via https://ems-esp or https://ems-esp.local.

If you're still unable to connect to the EMS-ESP, hook it up to the USB and open a serial monitor to the COM port to see what is happening. The serial output will always automatically be switched off when there is a connection to the EMS bus. To force it on at boot up, re-compile the code by adding `-DFORCE_SERIAL` to the `general_flags` in `platformio.ini`. Note make sure you re-compile without this flag when putting the EMS-ESP back into production use.

### EMS Bus shows as disconnected?

The on-board blue LED will flash if there is no connection with the EMS bus. If the LED is disabled re-enable it using the telnet command `set led` or the web interface. The two possible reasons why the bus shows as disabled or disconnected:

1) The board is running in Serial mode. This will be shown in the telnet session and you can use `set serial off` to disable it or via the web interface.
2) There is no Rx data coming in. The connection to the EMS bus (2-wires or the jack) is faulty or connected to the wrong GPIO pins on the ESP. Rx is D7 and Tx is D8.

### ESP is un-stable and reboots frequently?

If you have compiled yourself, make sure you are using the latest libraries. In PlatformIO do:
```
pio init
pio update
pio upgrade
```

First thing to do is isolate the root cause of the problem. Things to try
1. Perhaps its the Tx logic, which you can disabled using `set listen_mode on` (or via the web)
2. Perhaps the MQTT is failing which can be disabled with `set publish_time 0` or `set mqtt_enabled false`. (or via the web)
3. Perhaps the UART low level code to read the signals from the circuit is causing interference. Run the ESP without any connection to the circuit and see if its more stable.

Note, if the EMS-ESP restarts more than 10 times within a 60 second window of booting it is considered unstable and Serial mode will automatically be enabled to help debug the root cause. Typing `system` will show the number of restarts and the system health.

If compiled with the `debug` target the firmware will capture the stack dump of a crash. Use `crash dump` to output the stack, copy this to a file in scripts/stackdmp.txt (you may need to clean up the formatting) and run the `analyze_stackdmp.py` file to see where in the code the crash occurred. You can also do a `system` which will tell you what caused the last crash. Try and reproduce and log an issue in the GitHub project page if you have a repeatable and reproducible case.

To analyze stack dumps on OSX/Linux use: `% python scripts/decoder_linux.py -s -e .pio/build/debug/firmware_*_.elf scripts/stackdmp.txt`

In extreme cases erase the ESP's flash with `pio run -t erase` which will wipe the firmware and the SPIFFs storage where all the EMS-ESP's settings are stored. Then upload the firmware again.

### Tx is not working?

Make sure 'listen_mode' is not on as this disables and writing to the EMS bus (called Tx). Verify this with the `set` command.

A quick test is to manually send a command with verbose logging enabled, for example

`log v`

`send 0B 90 02 00 20`

will request the version details from the Device ID 0x10 (which is an RC30 thermostat). The 0x90 value is the target ID (0x10) with the 7th bit set. 

Try a different Tx setting with `set tx_mode`. 1 is default, 2 works well for EMS+ and 3 is Junkers specific.

### Still not working?

Log a GitHub issue. Include as much details as you can about the environment and a copy of the `system` command output.
