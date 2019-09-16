Within Home Assistant it renders as:

![Home Assistant panel)](https://github.com/proddy/EMS-ESP/raw/master/doc/home_assistant/ha.png)

and the alerts on an iOS/Android device using PushBullet, PushOver or any notification service would look like:

![Home Assistant iPhone notify)](https://github.com/proddy/EMS-ESP/raw/master/doc/home_assistant/ha_notify.jpg)

You can find the .yaml configuration files under `doc/ha`. See also this [HA forum post](https://community.home-assistant.io/t/thermostat-and-boiler-controller-for-ems-based-boilers-nefit-buderus-bosch-using-esp/53382). Make sure you include the .yaml files from your `configuration.yaml` file like

```
script: !include scripts.yaml
sensor: !include sensors.yaml
switch: !include switches.yaml
notify: !include notify.yaml
climate: !include climate.yaml
automation: !include automations.yaml
binary_sensor: !include binary_sensor.yaml
customize: !include customize.yaml
```

## Supporting multiple heating circuits with a thermostat

Create a component for each, using the HC number appended to the end of the topics. For example

```
 - platform: mqtt
   name: Thermostat HC1
   modes:
     - "auto"
     - "manual"
     - "off"

   mode_state_topic: "home/ems-esp/thermostat_data1"
   current_temperature_topic: "home/ems-esp/thermostat_data1"
   temperature_state_topic: "home/ems-esp/thermostat_data1"

   temperature_command_topic: "home/ems-esp/thermostat_cmd_temp1"
   mode_command_topic: "home/ems-esp/thermostat_cmd_mode1"

   mode_state_template: "{{ value_json.thermostat_mode1 }}"
   current_temperature_template: "{{ value_json.thermostat_currtemp1 }}"
   temperature_state_template: "{{ value_json.thermostat_seltemp1 }}"

```

