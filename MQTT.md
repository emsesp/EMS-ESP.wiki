The boiler data is collected and sent as a single JSON object to MQTT TOPIC `home/ems-esp/boiler_data`. The `home` prefix to the topic can be customized via MQTT_BASE in the `my_config.h`.

A hash is always generated to determine if the payload has changed, otherwise it will not be sent. This is done to prevent sending MQTT on every incoming telegram.

An example payload for the boiler data looks like:

`{"wWComfort":"Hot","wWSelTemp":60,"selFlowTemp":5,"selBurnPow":0,"curBurnPow":0,"pumpMod":0,"wWCurTmp":35.5,"wWCurFlow":0,"curFlowTemp":46.6,"retTemp":41.2,"sysPress":1.8,"boilTemp":49.7,"wWActivated":"on","burnGas":"off","heatPmp":"off","fanWork":"off","ignWork":"off","wWCirc":"off","wWHeat":"on","ServiceCode":"0H","ServiceCodeNumber":203}`

Similarly the thermostat values are also sent as a JSON package with the topic `home/ems-esp/thermostat_data` along with the current mode, room temperature, set temperature and which heating circuit is selected:

`{"thermostat_hc":"1","thermostat_seltemp":20.5,"thermostat_currtemp":22.4,"thermostat_mode":"auto"}`

These incoming MQTT topics are currently supported:

| Topic               | ID as defined in my_config.h         | Payload                | Description                              |
| ------------------- | ------------------------- | ---------------------- | ---------------------------------------- |
| thermostat_cmd_temp | TOPIC_THERMOSTAT_CMD_TEMP | temperature as a float | sets the thermostat current setpoint     |
| thermostat_cmd_mode | TOPIC_THERMOSTAT_CMD_MODE | auto, day, night       | sets the thermostat mode                 |
| wwactivated         | TOPIC_BOILER_WWACTIVATED  | 0 or 1                 | turns boiler warm water on/off (not tap) |
| boiler_cmd_wwtemp   | TOPIC_BOILER_CMD_WWTEMP   | temperature as a float | sets the boiler wwtemp  |
| boiler_cmd_flowtemp   | TOPIC_BOILER_CMD_FLOWTEMP   | temperature as a float | sets the boiler flowtemp |
| thermostat_cmd_hc | TOPIC_THERMOSTAT_CMD_HC | 1, 2, 3 | choose which heating circuit | 
| thermostat_nighttemp | TOPIC_THERMOSTAT_CMD_NIGHTTEMP | temperature as float | sets the night temperature |
| thermostat_daytemp | TOPIC_THERMOSTAT_CMD_DAYTEMP | temperature as float | sets the day temperature |
| thermostat_holidaytemp | TOPIC_THERMOSTAT_CMD_HOLIDAYTEMP | temperature as float | sets the holiday temperature |
| thermostat_comfort | TOPIC_BOILER_CMD_COMFORT | temperature as float | sets the comfort temperature |
| shower_timer | TOPIC_SHOWER_TIMER | 0 or 1 | enables/disables shower timer |
| shower_alert | TOPIC_SHOWER_ALERT | 0 or 1 | enables/disables shower alert |

For example to change the thermostat set temperature to 20 degrees send the value `20` as the payload to the topic `home/ems-esp/thermostat_cmd_temp`.

To see which MQTT topics the EMS-ESP is subscribed too use the command `mqttlog`. This will also show the recent topics and payloads the system has published.

## Supporting multiple Heating Circuits

When using more than 1 heating circuit with a thermometer, suffix the Heating Circuit (1 to 4) at the end of the topic name. For example `thermostat_cmd_temp1`

## External temperature sensors

If you have Dallas sensors attached, the values will be sent as a single payload to the MQTT topic **sensors** with JSON key/value string with _key_ **temp_<sensor number>** and value the floating point temperature values.




