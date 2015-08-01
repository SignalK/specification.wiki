Handling alarms in Signal k is a multi-stage process. We need a flexible model to define alarm conditions, and a standard way to announce and record them.

## Alarm Process
* Define alarm states as zones in the meta object attached to any Signal K value. See [[Metadata for Data Values]]
* The server (or device) should monitor the current value and compare it to the defined zones.
* If the value is within an alarm zone raise the defined alarm.
* If the value goes out of the zone, remove the alarm
* Alarms are raised by placing an alarm object in the `vessels.self.alarms` tree
* Alarms raised are monitored by an alarm process on the server, which takes appropriate action, sounding alarms, or displaying messages.

## Example
eg If we exceed our anchor alarm radius: 
`vessels.self.navigation.anchor.currentRadius` enters `vessels.self.navigation.anchor.currentRadius.meta.zones[[50,500, "alarm", "Dragging anchor!"]],`

The alarm is : `vessels.mmsi.alarms.navigation.anchor.currentRadius`

The alarm object is `{"alarmMethod": SOUND, "alarmState":ALARM, "message":" "Dragging anchor!"}`

The server alarm manager will see this new entry and turn on the alarm. Using a manager process allows flexibility in situations where multiple alarms are triggered and your vessel is a mass of flashing and beeping. eg A single 'Pause' button can give you 5-10 minutes to take action, stopping annoying noise, and removing popup messages from screens.

Since the `vessels.self.alarms` tree mirrors the other data in the signal k model, we can selectively watch or react to specific branches or keys. When displaying multiple alarms a screen can also sort and filter them.