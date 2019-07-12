The boiler data is collected and sent as a single JSON object to MQTT TOPIC `home/ems-esp/boiler_data`. The `home` preifx is the MQTT topic prefix and can be customized in `my_config.h`. A hash is generated (CRC32 based) to determine if the payload has changed, otherwise it will not be sent. An example payload looks like:

`{"wWSelTemp":"60","selFlowTemp":"5.0","outdoorTemp":"?","wWActivated":"on","wWComfort":"Comfort","wWCurTmp":"46.0","wWCurFlow":"0.0","wWHeat":"on","curFlowTemp":"54.2","retTemp":"51.5","burnGas":"off","heatPmp":"off","fanWork":"off","ignWork":"off","wWCirc":"off","selBurnPow":"0","curBurnPow":"0","sysPress":"1.2","boilTemp":"56.7","pumpMod":"0","ServiceCode":"0H"}`

Similarly the thermostat values are also sent as a JSON package with the topic `home/ems-esp/thermostat_data` along with the current mode, room temperature and set temperature:

`{"thermostat_currtemp":"19.8","thermostat_seltemp":"16.0","thermostat_mode":"manual"}`

These incoming MQTT topics are currently supported:

| topic               | ID in my_config.h         | Payload                | Description                              |
| ------------------- | ------------------------- | ---------------------- | ---------------------------------------- |
| thermostat_cmd_temp | TOPIC_THERMOSTAT_CMD_TEMP | temperature as a float | sets the thermostat current setpoint     |
| thermostat_cmd_mode | TOPIC_THERMOSTAT_CMD_MODE | auto, day, night       | sets the thermostat mode                 |
| wwactivated         | TOPIC_BOILER_WWACTIVATED  | 0 or 1                 | turns boiler warm water on/off (not tap) |
| boiler_cmd_wwtemp   | TOPIC_BOILER_CMD_WWTEMP   | temperature as a float | sets the boiler wwtemp current setpoint  |
| thermostat_cmd_hc | TOPIC_THERMOSTAT_CMD_HC | 1, 2, 3 | choose which heating circuit | 
| thermostat_nighttemp | TOPIC_THERMOSTAT_CMD_NIGHTTEMP | temperature as float | sets the night temperature |
| thermostat_daytemp | TOPIC_THERMOSTAT_CMD_DAYTEMP | temperature as float | sets the day temperature |
| thermostat_holidaytemp | TOPIC_THERMOSTAT_CMD_HOLIDAYTEMP | temperature as float | sets the holiday temperature |
| thermostat_comfort | TOPIC_BOILER_CMD_COMFORT | temperature as float | sets the comfort temperature |
| shower_timer | TOPIC_SHOWER_TIMER | 0 or 1 | enables/disables shower timer |
| shower_alert | TOPIC_SHOWER_ALERT | 0 or 1 | enables/disables shower alert |

If MQTT is not used use 'set mqtt_host' to remove it.

Some home automation systems such as Domoticz and OpenHab have special formats for their MQTT messages so I would advise to use [node-red](https://nodered.org/) as a parser like in [this example](https://www.domoticz.com/forum/download/file.php?id=18977&sid=67d048f1b4c8833822175eac6b55ecff).