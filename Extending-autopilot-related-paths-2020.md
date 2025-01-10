This doc is a draft for extending Signal K autopilot related paths to improve integration with different autopilots.

**Contents:** 
- [Course API / Paths](#course-paths)
- [Autopilot API](#autopilot-api)
- [Notifications](#notifications)
- [Control vs State](#control-vs-informing-about-a-state)
- [Operation / Usage](#operation--usage)
- [Real World Setups](#real-world-setups)

## Autopilot paths:

List of relevant paths, proposed extensions in _italic_

- autopilot/state
  - _enum: `enabled` `disabled` `error`_
- autopilot/mode
  - current mode: e.g. `compass`
- _autopilot/availableModes_
  - array of modes supported by the Auto-pilot e.g. [`compass`, `gps`, `windApparent`, `windTrue`]
- autopilot/target/windAngleApparent `(Q: should the path just be _autopilot/target_ which is a numeric value (-179 -> 359) as the mode will dtermine what the value represents?)`
- _autopilot/target/windAngleTrue_
- autopilot/target/headingTrue
- autopilot/target/headingMagnetic
- _autopilot/target/courseTrue_
- _autopilot/target/courseMagnetic_ (not really relevant?)
- autopilot/deadZone
- autopilot/backlash
- autopilot/gain
  - _what subkeys should we have here?_
  - _<insert pypilot gains here>_
- autopilot/maxDriveCurrent
- autopilot/maxDriveRate
- autopilot/portLock
- autopilot/starboardLock
- _ slew speeds ??_


## Course paths:

Autopilot operation is interlinked with course information so outlined below are the relevant course paths.

**Ref:** [Signal K Server Course API](https://demo.signalk.org/documentation/develop/rest-api/course_api.html)

### V1 specification:
- navigation/courseGreatCircle/crossTrackError
- navigation/courseGreatCircle/bearingTrackTrue
- navigation/courseGreatCircle/bearingTrackMagnetic
- navigation/courseGreatCircle/activeRoute
- navigation/courseGreatCircle/activeRoute/estimatedTimeOfArrival
- navigation/courseGreatCircle/activeRoute/startTime
- navigation/courseGreatCircle/nextPoint {type + href}
- _navigation/courseGreatCircle/nextPoint/distance_ (tkurki: no idea why these are missing)
- _navigation/courseGreatCircle/nextPoint/position_
- _navigation/courseGreatCircle/nextPoint/arrivalCircle_ (size in m)
- navigation/courseGreatCircle/previousPoint {type + href}
- navigation/courseGreatCircle/previousPoint/distance
- navigation/courseGreatCircle/previousPoint/position

### V2 specification:
- navigation/course/calcValues/calcMethod {great circle | rhumbline}
- navigation/course/calcValues/crossTrackError
- navigation/course/calcValues/bearingTrackTrue
- navigation/course/calcValues/bearingTrackMagnetic
- navigation/course/calcValues/estimatedTimeOfArrival
- navigation/course/calcValues/distance
- navigation/course/calcValues/bearingTrue
- navigation/course/calcValues/bearingMagnetic
- navigation/course/calcValues/velocityMadeGood
- navigation/course/calcValues/timeToGo


## Autopilot API:

**Ref:** [Signal K Server Autopilot API](https://demo.signalk.org/documentation/develop/rest-api/autopilot_api.html)

Signal K Server 2.13.0 implements an Autopilot API that:
1. Accepts requests via HTTP for performing common autopilot operations
2. Defines an interface for AutopilotProvider plugins to process requests and provide updates from autopilot devices

The Signal K Server handles AutoPilot API requests, validates the supplied data and then passes the request to an AutopilotProvider plugin which manages communication with the autopilot device.

Autopilot API endpoints are available at the path `/signalk/v2/api/vessels/self/autopilots`

_Example: Retrieve autopilot configuration options from the default provider:_
```javascript
// Request:
HTTP GET /signalk/v2/api/vessels/self/autopilots/_default

// Response:
{
   states: [  // valid values for state
      {
         "name": "auto",
         "engaged": true
      },
      {
         "name": "standby",
         "engaged": false
      },
   ],    
      modes: ['gps', 'compass', 'wind']   // valid values for mode
}
```

### Common Autopilot Operations
- Engage / Disengage`
- Set State
- Set Mode
- Set / Adjust Target
- Tack / Gybe

## Notifications
- What well defined `notification/*` paths should there be?


## Control vs informing about a state

Data pertaining to the current value of the autopilot should be sent as a delta update message where it can be retrieved via the server published endpoints.

Control / command is performed via the proposed Autopilot API using HTTP PUT requests. 

| SK Server | Network  | Plugin | CAN / serial / IP | Autopilot |
|:-------|:---|:-----------------|:---|------|
| /stream<br>context: self| <------------ status ----------------------<br>`steering.autopilot.state`<br>`steering.autopilot.mode` | **N2K to SK**<br><hr>**websocket**  |  <------<br><hr><------<br> |  NMEA Pilot<br><hr>SK aware pilot |
| /stream<br>context: self | <------------ target details ------------<br>`steering.autopilot.target`  | **N2K to SK**<br><hr>**websocket** |  <------<br><hr><------<br> |  NMEA Pilot<br><hr>SK aware pilot |
| /stream<br>context: self | --------------- course data ------------><br>`navigation.course.nextPoint`<br>`navigation.course.calcValues`  | **SK to 0183**<br><hr>**SK to N2K**<br><hr>**websocket** | ----------><br>RMB, APB, XTE<hr>----------><br>PGN 12928x<hr>----------> |  NMEA0183 Pilot<br><hr>NMEA2000 Pilot<br><hr>SK aware pilot |
| HTTP GET | <---------------- config / options -------------------<br>`./autopilots/{id}/options` | **AP Plugin** | <------<br> |  |
| HTTP PUT | --------------- engage / activate ------------><br>POST `./autopilots/{id}/engage`  | **AP Plugin** | ------><br> |   |
| HTTP PUT | --------------- disengage / deactivate ------------><br>POST `./autopilots/{id}/disengage`  | **AP Plugin** | ------><br> |   |
| HTTP PUT  |  --------------- set state ------------><br>PUT `./autopilots/{id}/state` {value: string} | **AP Plugin** | ------><br> |   |
| HTTP PUT | --------------- set mode ------------><br>PUT `./autopilots/{id}/mode` {value: string} | **AP Plugin** | ------><br> |   |
| HTTP PUT | --------------- set target ------------><br>PUT `./autopilots/{id}/target` {value: number, units: 'deg' or 'rad'}  | **AP Plugin** | ------><br> |   |
| HTTP PUT | --------------- adjust target ------------><br>PUT `./autopilots/{id}/target/adjust` {value: number, units: 'deg' or 'rad'}  | **AP Plugin** | ------><br> |   |
| HTTP PUT | --------------- tack port ------------><br>POST `./autopilots/{id}/tack/port`  | **AP Plugin** | ------><br> |   |
| HTTP PUT | --------------- tack starboard ------------><br>POST `./autopilots/{id}/tack/starboard`  | **AP Plugin** | ------><br> |   |

## Operation / Usage:

**Assumption:** Autopilot is a standalone device operating autonomously. It can accept commands and course settings via:
- Direct input on the device / built-in UI
- NMEA0183, NMEA200, SeaTalk messages
- Signal K delta messages

**Signal K Course API:** Signal K Server implements a `course API` that provides operations for setting an active route or destination point and facilitates the maintenance of `navigation.course` path values.

**Assumption:** `navigation.courseGreatCircle` and/or `navigation.courseRhumbline` _(v1 specification)_, `navigation.course.calculations` _(v2 specification)_ path values are populated through the use of a course data provider plugin. 

| Action| Signal K aware Autopilot| Plugin/Provider |
|:------|:------------------|:----------------|
| **1. SK Server startup** | Send status in `steering/autopilot/mode` path(s) to server. | Connect to autopilot and retrieve status. Send `steering/autopilot`deltas with retrieved values. |
| **2. Autopilot engaged (autopilot UI)** | Send deltas containing updated autopilot path values. | Detect change in autopilot status, retrieve status from autopilot, send deltas containing updated autopilot path values. |
| **3. Changes to Autopilot status (autopilot UI)** | Send deltas containing updated autopilot path values. | Detect change in autopilot status, retrieve status from autopilot, send deltas containing updated autopilot path values. |
| **4. Destination set via Signal K Course API** | Receives `course/nextPoint`, `course/calcValues` deltas and uses values to set course to steer. | Receives `course/nextPoint`, `course/calcValues` deltas and sends values to autopilot to set course to steer. |
| **5. Send command to autopilot via Signal K Autopilot API** | Receives `steering/autopilot` deltas and adjusts operation based on received values. | Receives `steering/autopilot` deltas and sends values to autopilot to adjust operation based on values supplied. |
|   |   |   |

---

# Real World setups

How about describing some real world setups to get context and depth. 

A start point would be current NMEA0183 and N2K systems and OpenCpn & pypilot, then we could construct a "pure" Signal K system.

Related resources:
- https://github.com/SignalK/signalk-autopilot

---



