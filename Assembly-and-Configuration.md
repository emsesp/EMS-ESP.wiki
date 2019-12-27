1. Either build the circuit using the designs here or purchase a ready built board (e.g. from [bbqkees](https://bbqkees-electronics.nl/))
2. Grab any ESP8266 dev board. The latest bbqkees boards have a Wemos D1 pre-mounted with a copy of this firmware.
3. Optionally add external Dallas temperature sensors (to D1) and an external LED (to D5).
4. Decide whether to compile and upload the code yourself using PlatformIO or just upload the pre-baked firmware using the esptool. If you want to build yourself now is the time to customize your settings in `my_custom.h`. Upload the firmware via USB.
5. Connect an external USB 5v power adapter to the ESP8266 board.
6. When the ESP8266 starts up for the first time the onboard LED will be flashing. This is because the EMS bus is not yet connected and receiving data.
7. The ESP8266 is now in Access Point (AP) mode with the ssid name `ems-esp`. Connect a laptop/phone to this AP and use a web browser to http://ems-esp or http://192.168.4.1 to see if the EMS is working.
8. Enter the wireless network credentials of your own SSID. The ESP will reboot.
9. Hook up the ESP to the EMS board as follows:

| EMS board | ESP8266 dev board |
| ----------|------------------ |
| Ground/G/J2|  GND/G |
| Rx/J2 | D7/GPIO13 * |
| Tx/J2 | D8/GPIO15 *|
| VC/J2 | 3v3 |

\* Note the firmware purposely switches the UART0 from the standard GPIOs (Rx 1 and Tx 3) to pins 13 and 15 to prevent Serial traffic (e.g. via a USB connection) interfere with the EMS line. See [the official document](https://arduino-esp8266.readthedocs.io/en/latest/reference.html#serial). 

10.   Connect the EMS lines to the ESP. This can be done via the two EMS wires or via the 3.5mm service jack if you have a bbqkees board.
11.   The ESP will first perform an autodetect to try and discover all the EMS devices attached. If your boiler and thermostat are recognized it will remember these device types.
12.   To configure other settings such as GPIO pins, MQTT settings either use the web interface or telnet to the ESP and use the command `set` to see all options.

### Powering The EMS Circuit

The EMS circuit will work with both 3.3V and 5V. It's easiest though to power directly from the ESP8266's 3V3 line and run a steady 5V into the microcontroller. Powering the ESP8266 microcontroller can be either:

- via the USB if your dev board has one
- using an external 5V power supply into the 5V vin on the board
- powering from the 3.5mm service jack (stereo jack) on the boiler. This will give you 8V so you need a buck converter (like a [Pololu D24C22F5](https://www.pololu.com/product/2858)) to step this down to 5V to provide enough power to the ESP8266 (250mA at least)
- powering direct from the EMS line, which is 15V DC and using a buck converter as described above.

| With Power Circuit                              |
| ------------------------------------------ |
| ![Power circuit](https://github.com/proddy/EMS-ESP/raw/master/doc/schematics/Schematic_EMS-ESP-supercap.png) |

