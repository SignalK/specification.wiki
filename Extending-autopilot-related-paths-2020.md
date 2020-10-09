This doc is a draft for extending Signal K autopilot related paths to improve integration with different autopilots/

List of relevant paths, proposed extensions in _italic_

- autopilot/state
  - _enum: `enabled` `disabled` `error`_
- autopilot/mode
  - _enum: `heading` (compass), `course` (gps/courseOverGround), `windApparent`, `windTrue`_
- autopilot/target/windAngleApparent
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


"Navigation computer" related paths:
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

# Todo 
- Dodging - what does it mean in real life?
- Tacking
- +/- adjustments
- - what well defined `notification/*` paths should there be?

# Control vs informing about a state

In Signal K control/command is usually separate from "sensor data", eg. data about the current value of something. Control messages are HTTP PUTs or (ws) messages with put syntax: https://github.com/SignalK/specification/blob/master/gitbook-docs/put.md

## Usage Scenarios 

### Signal K App User Actions:

#### 1: Set Active Route

|   |   |
| ---: | --- |
| . | User selects available route |
| .                   | User marks Route as `Active` |
| . | SKApp PUTs path to route data value to `navigation.courseGreatCircle.activeRoute.href` Example: ```"/resources/routes/urn:mrn:signalk:uuid:455459b1-df7e-4806-a16c-1336554bb9fc"``` |
| . | SKApp PUTs current time to `navigation.courseGreatCircle.activeRoute.startTime` |
| . |  Get location data for first point in `route` |
| . |  SKApp PUTs starting position in `navigation.courseGreatCircle.previousPoint.position`|
| . |  [goto Set Destination](#4:-Set-Destination) |

---

#### 2: Set Next / Previous Point

|   |   |
| ---: | --- |
| . |  SKApp gets location data for next point in `route` |
| . |  SSKApp PUTs starting position in `navigation.courseGreatCircle.previousPoint.position`|
| . |  [goto Set Destination](#4:-Set-Destination) |

---

#### 3: Steer to Destination (Autopilot)

|   |   |
| ---: | --- |
| . | _pre-requisite:_ [Set Destination](#4:-Set-Destination) |
| . | SKApp PUTs desired Autopilot operation mode value -> `steering.autopilot.mode` |
| . | SKApp PUTs enabled value to Autopilot operational state path -> `steering.autopilot.state` |
| . | _triggers:_ [Send data to AutoPilot](#Send-data-to-AutoPilot)

---

#### 4: Set Destination

|   |   |
| ---: | --- |
| . | SKApp PUTs destination location to `navigation.courseGreatCircle.nextPoint.position` |

---

## SK Server / Nav Computer Actions:


#### Calculate Nav Data

|   |   |
| ---: | --- |
| . | Detect valid value in `navigation.courseGreatCircle.nextPoint.position` |
| . | Calculate and place values in appropriate paths under `navigation.courseGreatCircle.nextPoint` : `velocityMadeGood, bearingTrue, etc.` |

---

#### Send data to AutoPilot

|   |   |
| ---: | --- |
| . | Detect value in `steering.autopilot.state` |
| . | Emit deltas for appropriate paths `steering.autopilot`
| . | _optionally:_ emit `nmea2000`, `nmea0183`


# Real World setups

How about describing some real world setups to get context and depth. 

A start point would be current NMEA0183 and N2K systems and OpenCpn & pypilot, then we could construct a "pure" Signal K system.

Related resources:
- https://github.com/SignalK/signalk-autopilot