This page outlines the api's and the conventions we use for ports, urls, and misc details
## Short names
* `self` refers to the current vessels unique name. Normally used in ` vessels.self...`

## URL and PORTS
The signal K server SHOULD be found on the usual ports (http=80, https=443) but MAY be found on http=8080, and https=8443. It MUST be found on one of these. Redirects from these ports to another port is allowed.

* MAY offer signalk over tcp, SHOULD be on port=5555
* MAY offer signalk over udp, SHOULD be on port=5554
* MAY offer NMEA0183 over tcp, SHOULD be on port=5557
* MAY offer NMEA0183 over udp, SHOULD be on port=5556
* MAY offer a STOMP broker, SHOULD be on port=61613
* MAY offer an MQTT broker, SHOULD be on port=1883

## Default URLs
The signal K applications start from the `/signalk/` root. This provides some protection against name collisions with other applications on the same server. Therefore the Signal K entry point will always be found by loading http(s)://[server_name]:[port]/signalk

### /signalk/auth/v1
Authorises a session. Add /user/password to obtain a session cookie in the reply. SHOULD be done over https for security.


### /signalk/api/v1
If the path following the base is `list` GET will return an array of valid paths the server understands.
eg:`/signalk/api/v1/list/vessels.*.navigation.gnss*` returns:
```json


[
  "vessels.*.navigation.gnss",
  "vessels.*.navigation.gnss.antennaAltitude",
  "vessels.*.navigation.gnss.differentialAge",
  "vessels.*.navigation.gnss.differentialReference",
  "vessels.*.navigation.gnss.geoidalSeparation",
  "vessels.*.navigation.gnss.horizontalDilution",
  "vessels.*.navigation.gnss.quality",
  "vessels.*.navigation.gnss.satellites"
]
```
If the path following the base is a valid signal K path  GET will retrieve the signal K branch named by the path .eg `/signalk/api/v1/vessels/123456789/navigation/position` returns
```json
{
  "vessels": {
    "123456789": {
      "navigation": {
        "position": {
          "latitude": 60.07979701,
          "longitude": 23.5330315,
          "source": "vessels.motu.sources.nmea.0183.GLL",
          "timestamp": "2015-04-13T01:13:50.524Z"
        }
      }
    }
  }
}
```
### /signalk/api/v1/addresses
GET will retrieve the signal K service address list as a json object. 
It SHOULD provides a full url for the available connections. This may be on a different host:port from the webserver. 

The websocket entry MUST end in the stream url, eg `/signalk/stream/v1`
SHOULD use the recommended port 3000
```
{
  "stompPort": "61613",
  "websocketUrl": "ws://full.domain.name:3000/signalk/stream/v1",
  "signalkTcpPort": "full.domain.name:5555",
  "signalkUdpPort": "full.domain.name:5554",
  "mqttPort": "full.domain.name:1883",
  "nmeaUdpPort": "full.domain.name:5556",
  "nmeaTcpPort": "full.domain.name:5557"
}
```

### /signalk/stream/v1
Upgrade to a websocket connection. The `/signalk/api/v1/addresses` should be obtained first in case of host or port redirections.

### Connection Hello
Upon connection a 'hello' message is sent as follows:
```
{
  "version": "0.1",
  "timestamp": "2015-04-13T01:13:50.524Z",
  "self": "123456789"
}
```


