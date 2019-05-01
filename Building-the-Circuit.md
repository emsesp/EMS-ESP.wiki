Included is a prototype board you can build yourself on a breadboard.

The breadboard layout was done using [DIY Layout Creator](https://github.com/bancika/diy-layout-creator) and sources files are included in this repo.

![Breadboard Circuit](https://github.com/proddy/EMS-ESP/raw/master/doc/schematics/breadboard.png)

The schematic used:

![Schematic](https://github.com/proddy/EMS-ESP/raw/master/doc/schematics/circuit.png)

*Optionally I've also added 2 0.5A/72V polyfuses between the EMS and the two inductors L1 and L2 for extra protection.*

And here's a version using an early prototype board from **bbqkees**:

![WemosD1](https://github.com/proddy/EMS-ESP/raw/master/doc/schematics/wemos_kees.png)

### Powering The EMS Circuit

The EMS circuit will work with both 3.3V and 5V. It's easiest though to power directly from the ESP8266's 3V3 line and run a steady 5V into the microcontroller. Powering the ESP8266 microcontroller can be either:

- via the USB if your dev board has one
- using an external 5V power supply into the 5V vin on the board
- powering from the 3.5mm service jack (stereo jack) on the boiler. This will give you 8V so you need a buck converter (like a [Pololu D24C22F5](https://www.pololu.com/product/2858)) to step this down to 5V to provide enough power to the ESP8266 (250mA at least)
- powering direct from the EMS line, which is 15V DC and using a buck converter as described above.

| With Power Circuit                              |
| ------------------------------------------ |
| ![Power circuit](https://github.com/proddy/EMS-ESP/raw/master/doc/schematics/Schematic_EMS-ESP-supercap.png) |
