Support for Domoticz was added by @Gert05

to install the plugin:
- copy the directory 'nefit' (https://github.com/proddy/EMS-ESP/tree/master/doc/Domoticz/nefit) to the domoticz/plugins directory
- make sure that 'Accept new Hardware Devices' is enabled in settings/system
- create new hardware with type 'Nefit EMS-ESP with Proddy firmware'
- set MQTT server and port

The plugin currently creates 3 devices:
- a room temperature meter
- a system pressure meter
- a thermostat setpoint control


