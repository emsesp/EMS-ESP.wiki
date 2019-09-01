### Using PlatformIO Standalone



**On Windows using the IDE:**

- Download [Git](https://git-scm.com/download/win) (install using the default settings)
- Download and install [Visual Studio Code](https://code.visualstudio.com/docs/?dv=win) (VSC)
- Restart the PC (if using Windows) to apply the new PATH settings. It should now detect Git
- Install the VSC extension "PlatformIO IDE"
- Git clone this repo with "git clone" from the command palette and using the URL https://github.com/proddy/EMS-ESP.git
- Create a `platformio.ini` based on the `platformio.ini-example` making the necessary changes for your board type. Also decide between debug or release.
- Install NodeJS version 10 from [here](https://nodejs.org/en/download/)
- Test if Node is installed correctly by `node --version` 
- Install the gulp module in the `tools/webfilesbuilder` folder with:
```
cd tools/webfilesbuilder
npm install gulp gulp-cli
```
(ignore any deprecation warnings as the gulp file is still based on the old version 3 format.)
- Check you can build the web files by typing `gulp` or `node .\node_modules\gulp\bin\gulp.js`. Do this command from within the `webfilesbuilder` folder.
- Finally use the build targets in PlatformIO's side bar or the buttons in the bottom bar to build & upload

**On Ubuntu using Command Line Interface:**

- install python 2.7: `% sudo apt install python-pip`
- install platformio (see  https://docs.platformio.org/en/latest/installation.html): `% python -c "$(curl -fsSL https://raw.githubusercontent.com/platformio/platformio/develop/scripts/get-platformio.py)"`
- edit `~/.profile` and add: `export PATH=$PATH:~/.platformio/penv/bin` to the end, then `exit`, and start a new shell
- get the EMS-ESP code: `git clone https://github.com/proddy/EMS-ESP.git`
- create your own platformio.ini file: `cp platformio.ini-example platformio.ini`
- install NodeJS and Gulp as shown above
- build the firmware: `pio run`
- upload to firmware: `pio run -t upload`

quick debug tip: To analyze stack dumps from crashes use: `% python scripts/decoder_linux.py -s -e .pio/build/debug/firmware_d1_mini.elf scripts/stackdmp.txt`

## Using the pre-built Firmware

A pre-baked firmware for the Wemos D1 mini is available in the GitHub [releases](https://github.com/proddy/EMS-ESP/releases) which you can upload yourself using the [esptool](https://github.com/espressif/esptool) bootloader.

**Here's how to install for the first time:**

- Install ESPTool by running `pip install esptool`. You'll need [Python](https://www.python.org/downloads/) installed.
- Download the firmware with
 `wget https://github.com/proddy/EMS-ESP/releases/latest/download/firmware_*.bin`
- `esptool -p COM3 write_flash 0x00000 firmware_d1_mini.bin` (use COM* for windows, /dev/tty* for Linux/OSX)

The ESP8266 will start in Access Point (AP) mode which you can connect using a WiFi enabled laptop/tablet/phone to the SSID **ems-esp** and then open the URL http://ems-esp or http://192.168.4.1 to set the wifi and mqtt settings.

**For upgrading via OTA (Over The Air):**

- `wget https://raw.githubusercontent.com/esp8266/Arduino/master/tools/espota.py`
- `wget https://github.com/proddy/EMS-ESP/releases/latest/download/firmware_*.bin`
- `python espota.py -i ems-esp -f firmware_*.bin`
