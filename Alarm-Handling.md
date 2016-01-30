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

The alarm is : `vessels.mmsi.alarms.navigation.anchor.currentRadius.[UUID]`
The UUID is used to make the alarm object unique, and to ensure that other Signal K keys are not over-ridden.

The alarm object is 
```{ "method": ["sound"], 
     "state": "alarm", 
     "message": "Dragging anchor!",
     "timestamp":..,
     "source":{..}
}```

The server alarm manager will see this new entry and turn on the alarm. Using a manager process allows flexibility in situations where multiple alarms are triggered and your vessel is a mass of flashing and beeping. eg A single 'Pause' button can give you 5-10 minutes to take action, stopping annoying noise, and removing popup messages from screens.

Since the `vessels.self.alarms` tree mirrors the other data in the signal k model, we can selectively watch or react to specific branches or keys. When displaying multiple alarms a screen can also sort and filter them.

## Other Alarms
Above we have discussed monitoring values and raising alarms. There are other alarms that must be considered, eg MOB, fire, sinking etc, and misc alerts "GPS signal lost".etc.

The `vessels.[uuid].alarms' tree is the same as any other Signal k branch. Keys can be added and removed as required in the usual way. Since the branch is being monitored we only need to add a key of any sort to create a suitable alarm.

In the case of an emergency, create a unique key by generating a uuid:
The alarm is : `vessels.mmsi.alarms.[UUID]`

The alarm object is `{"method": ["visual","sound"], "state":"emergency", "message": "Man Overboard!", ...}`

Alarm objects that have been raised this way must be cleared manually, or by the process that created them.


In the case of an alert, create a unique key by generating a uuid:
The alarm is : `vessels.mmsi.alarms.navigation.[UUID]`

The alarm object is `{"alarmMethod": ["visual"], "alarmState":"alert", "message":"Gps signal lost!",...}`

### Well Known Names 

Some alarms are especially important, eg MOB. This is a current list of recommended keys for special alarms.
 * `..alarms.mob.*`
 * `..alarms.fire.*`
 * `..alarms.sinking.*`
 * `..alarms.flooding.*`
 * `..alarms.collision.*`
 * `..alarms.grounding.*`
 * `..alarms.listing.*`
 * `..alarms.adrift.*`
 * `..alarms.piracy.*`
 * `..alarms.abandon.*`

An example to send an MOB alarm from an N2K source, the gateway would convert and send something like:
```
{
  "context": "vessels.urn:mrn:signalk:uuid:c0d79334-4e25-4245-8892-54e8ccc8021d",
  "updates": [
    {
      "source": {
        "pgn": "128275",
...
        "timestamp": "2014-08-15-16:00:05.538",
      },
      "values": [
        {
          "path": "alarms.mob.c0d79334-4e25-4245-8892-54e8ccc80223",
          "value": {
            "message": "MOB",
            "state": "emergency",
            "method" : ["visual","sound"]
          }
        }
      ]
    }
}
```
The resulting full signalk tree would be:
```
{
  "vessels": {
    "urn:mrn:signalk:uuid:c0d79334-4e25-4245-8892-54e8ccc8021d": {
      "alarms": {
        "mob":{
          "c0d79334-4e25-4245-8892-54e8ccc80223": {
            "message": "MOB",
            "timestamp": "2014-04-10T08:33:53Z",
            "source": {
               ...
            },
            "state": "emergency",
            "method" : ["visual","sound"]
          }
        }
      }
    }
  }
}
```