### Using PlatformIO Standalone

**On Windows using the IDE:**

- Download [Git](https://git-scm.com/download/win) (install using the default settings)
- Download and install [Visual Studio Code](https://code.visualstudio.com/docs/?dv=win) (VSC). It's like 40MB so don't confuse with the commercial Microsoft Visual Studio.
- Restart the PC (if using Windows) to apply the new PATH settings. It should now detect Git
- Install the VSC extension "PlatformIO IDE"
- Git clone this repo with F1->git clone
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

**Here's how to install using Windows for the first time:**

1. Check if you have **python 2.7** installed. If not [download it](https://www.python.org/downloads/) and make sure you select the option to add Python to the windows PATH
2. Install ESPTool by running `pip install esptool` if you have PlatformIO pre-installed
3. Download the firmware with `wget https://github.com/proddy/EMS-ESP/releases/latest/firmware_d1_mini.bin`
4. `esptool.py -p COM3 write_flash 0x00000 firmware_d1_mini.bin` if your USB is on COM3

The ESP8266 will start in Access Point (AP) mode which you can connect using a WiFi computer/tablet/phone to the SSID **EMS-ESP** and then telnet to **192.168.4.1**. First thing is to set the wifi credentials with `set wifi_ssid` and `set wifi_password`. Alternatively, you can connect the ESP8266 to your PC and open a Serial monitor (with baud 115200) to configure these settings. Important! Make sure you disable Serial support before connecting the EMS lines using `set serial off`.

`set` will list all currently stored settings.

`set erase` will clear all settings.

**For upgrading:**

1. `wget https://raw.githubusercontent.com/esp8266/Arduino/master/tools/espota.py`
2. `wget https://github.com/proddy/EMS-ESP/releases/latest/firmware_d1_mini.bin`
3. `python espota.py -i ems-esp -f firmware_d1_mini.bin`
