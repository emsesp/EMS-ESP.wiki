### Using PlatformIO Standalone

**On Windows using the IDE:**

- Download [Git](https://git-scm.com/download/win) (install using the default settings)
- Download and install [Visual Studio Code](https://code.visualstudio.com/docs/?dv=win) (VSC). It's like 40MB so don't confuse with the commercial Microsoft Visual Studio.
- Restart the PC (if using Windows) to apply the new PATH settings. It should now detect Git
- Install the VSC extension "PlatformIO IDE"
- Git clone this repo with "git clone" from the command palette and using the URL https://github.com/proddy/EMS-ESP.git
- Create a `platformio.ini` based on the `platformio.ini-example` making the necessary changes for your board type. Also decide between debug or release.
- Upgrade PlatformIO to the latest with `pio upgrade --dev` if you're not on version 4.0 yet
- Use the build targets in PlatformIO's side bar or the buttons in the bottom bar to build & upload

**On Linux/Ubuntu using Command Line Interface:**

install python 2.7: `% sudo apt install python-pip`

double check you have Python version 2.7 installed: `% python`

install platformio (see  https://docs.platformio.org/en/latest/installation.html): `% python -c "$(curl -fsSL https://raw.githubusercontent.com/platformio/platformio/develop/scripts/get-platformio.py)"`

edit `~/.profile` and add: `export PATH=$PATH:~/.platformio/penv/bin` to the end

`exit`, and start a new shell

upgrade to latest dev build of platformio to get on version 4: `% pio upgrade --dev`

get the EMS-ESP code: `git clone https://github.com/proddy/EMS-ESP.git`

create your own platformio.ini file: `cp platformio.ini-example platformio.ini`

edit the `platformio.ini` to set the board type

build the firmware: `pio run`

upload to firmware: `pio run -t upload`

quick debug tip: To analyze stack dumps from crashes use: `% python scripts/decoder_linux.py -s -e .pio/build/debug/firmware_d1_mini.elf scripts/stackdmp.txt`

## Using the pre-built Firmware

A pre-baked firmware for the Wemos D1 mini is available in the GitHub [releases](https://github.com/proddy/EMS-ESP/releases) which you can upload yourself using the [esptool](https://github.com/espressif/esptool) bootloader.

**Here's how to install for the first time:**

1. Check if you have **python 2.7** installed. If not [download it](https://www.python.org/downloads/) and make sure you select the option to add Python to the windows PATH
2. Install ESPTool by running `pip install esptool`
3. Download the firmware with
 `wget https://github.com/proddy/EMS-ESP/releases/latest/download/firmware_d1_mini.bin`
4. `esptool -p COM3 write_flash 0x00000 firmware_d1_mini.bin` (use COM* for windows, /dev/tty* for Linux/OSX)

The ESP8266 will start in Access Point (AP) mode which you can connect using a WiFi enabled laptop/tablet/phone to the SSID **ems-esp** and then open the URL http://ems-esp or http://192.168.4.1 to set the wifi and mqtt settings.

**For upgrading via OTA (Over The Air):**

1. `wget https://raw.githubusercontent.com/esp8266/Arduino/master/tools/espota.py`
2. `wget https://github.com/proddy/EMS-ESP/releases/latest/download/firmware_d1_mini.bin`
3. `python espota.py -i ems-esp -f firmware_d1_mini.bin`
