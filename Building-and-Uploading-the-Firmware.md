## A. Building yourself from the source code

This requires PlatformIO.

### On Windows using the PlatformIO IDE:

- Download [Git](https://git-scm.com/download/win) (install using the default settings)
- Download and install [Visual Studio Code](https://code.visualstudio.com/docs/?dv=win) (VSC)
- Restart the PC (if using Windows) to apply the new PATH settings. It should now detect Git
- Install the VSC extension "PlatformIO IDE"
- Git clone this repo with "git clone" from the command palette and using the URL https://github.com/proddy/EMS-ESP.git
- Install NodeJS version 10 from [here](https://nodejs.org/en/download/)
- Test if Node is installed correctly by `node --version` 
- Install the gulp module in the `tools/webfilesbuilder` folder with:
```
cd tools/webfilesbuilder
npm install
```
(ignore any warnings)
- Check you can build the web files by typing `gulp` or `node .\node_modules\gulp\bin\gulp.js`. Do this command from within the `webfilesbuilder` folder.
- Finally use the build targets in PlatformIO's side bar or the buttons in the bottom bar to build & upload

If you seeing fatal errors in the npm install and came from an earlier build then you'll may need to refresh the library, like
1. Remove the local `node_modules` & `package-lock.json`
2. Clean npm cache by `npm cache verify`
3. Update the global npm by `sudo npm i -g npm`
4. Reinstall the local `node_modules` by `npm i`

### On Ubuntu using Command Line Interface:

- Install python: `% sudo apt install python-pip`
- Install PlatformIO (see  https://docs.platformio.org/en/latest/installation.html): `% python -c "$(curl -fsSL https://raw.githubusercontent.com/platformio/platformio/develop/scripts/get-platformio.py)"`
- Edit `~/.profile` and add: `export PATH=$PATH:~/.platformio/penv/bin` to the end, then `exit`, and start a new shell
- Grab the EMS-ESP code: `git clone https://github.com/proddy/EMS-ESP.git`
- Create your own platformio.ini file: `cp platformio.ini-example platformio.ini`
- Install NodeJS and Gulp as shown above
- Build the firmware: `pio run`
- Upload to firmware: `pio run -t upload`

### Modifying the web front end

If you plan to make changes to the web (css/html/js) you can simulate the front-end by installing the npm modules in the wsemulator folder:
```
cd tools\wsemulator
npm install
```
for the first time and then using the `run` script to start it. e.g. `./run` or `./run.sh` just `run` depending on the OS.
The password for the web admin user is **neo**.

## B. Using the pre-built Firmware

A pre-baked firmware for the Wemos D1 mini is available in the GitHub [releases](https://github.com/proddy/EMS-ESP/releases) which you can upload yourself using the [esptool](https://github.com/espressif/esptool) bootloader.

**Here's how to install for the first time:**

- Install ESPTool by running `pip install esptool`. You'll need [Python](https://www.python.org/downloads/) installed.
- Download the firmware with
 `wget https://github.com/proddy/EMS-ESP/releases/latest/download/firmware_*.bin`
- `esptool -p COM3 write_flash 0x00000 firmware_d1_mini.bin` (use COM* for windows, /dev/tty* for Linux/OSX)

The ESP8266 will start in Access Point (AP) mode which you can connect using a WiFi enabled laptop/tablet/phone to the SSID **ems-esp** and then open the URL http://ems-esp or http://192.168.4.1 to set the wifi and mqtt settings. The default web password is **admin**. 

**For upgrading via OTA (Over The Air):**

- `wget https://raw.githubusercontent.com/esp8266/Arduino/master/tools/espota.py`
- `wget https://github.com/proddy/EMS-ESP/releases/latest/download/firmware_*.bin`
- `python espota.py -i ems-esp -f firmware_*.bin`
