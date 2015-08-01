Handling alarms in Signal k is a multi-stage process. We need a flexible model to define alarm conditions, and a standard way to announce and record them.

## Alarm Process
* Define alarm states as zones in the meta object attached to any Signal K value.
* The server (or device) should monitor the current value and compare it to the defined zones.
* If the value is within an alarm zone raise the defined alarm.
* If the value goes out of the zone, remove the alarm
* Alarms are raised by placing an alarm object in the `vessels.self.alarms` tree

eg If we exceed our anchor alarm radius: 
`vessels.self.navigation.navigation.anchor.currentRadius` enters `vessels.self.navigation.navigation.anchor.currentRadius.meta.zones[[50,500, "alarm", "Dragging anchor!"]],`
The alarm is : `vessels.mmsi.alarms.navigation.anchor.currentRadius`
The alarm object is `{"alarmMethod": SOUND, "alarmState":ALARM, "message":" "Dragging anchor!"}`