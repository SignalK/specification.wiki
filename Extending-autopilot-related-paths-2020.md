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


# Real World setups

How about describing some real world setups to get context and depth. 

A start point would be current NMEA0183 and N2K systems and OpenCpn & pypilot, then we could construct a "pure" Signal K system.

Related resources:
- https://github.com/SignalK/signalk-autopilot