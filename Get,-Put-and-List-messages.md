The `get`, `put` and `list` messages are json messages that provide stream connected clients (eg tcp, serial, or pub/sub protocols like MQTT/STOMP/WAMP or XMPP) with the same capabilities as REST GET, PUT and LIST requests.

In these cases the clients cannot use the REST interface as it assumes http(s) and a current connection. In many cases the connection will be intermittent, and the client will not have http(s) ability.

These messages are variations on the `updates`, `subscribe` and `unsubscribe` messages, using a similar delta format. The reply message will be the same as the REST interface equivalent.

REST GET vs json get
====================
The REST api uses a GET call to obtain a specific subset of the signalk full tree, eg

`https://motu:8080/signalk/v1/api/vessels/self/navigation/position` returns the object at that location, since the request was synchronous it can be used to provide the context `vessels.self.navigation.position`
```
{
  "altitude": 0,
  "latitude": 37.81309475,
  "source": {
    "value": "$ECRMC,194310,A,3748.788,N,12226.836,W,8.3,316.0,140708,015.0,E,A*10",
    "$source": "unknown",
    "timestamp": "2016-08-05T01:59:33.890Z"
  },
  "$source": "demo.NMEA0183.RMC",
  "longitude": -122.44721844,
  "timestamp": "2016-08-05T01:59:33.890Z"
}
```
The equivalent json message is:
```
{
  "context": "vessels.self",
  "get": [
     {
       "path": "navigation.position"
      }
   ]
}
```
which returns the same data, but in normal delta format. This is because the request was made asynchronously, hence it cannot give context to the response as in the REST interface:
```
{
	"context": "vessels.self.navigation",
	"updates": [{
		"values": [{
			"path": "position.longitude",
			"value": 173.1693
		}, {
			"path": "position.latitude",
			"value": -41.156426
		}, {
			"path": "position.altitude",
			"value": 0
		}],
		"source": "0183.serial0.GP.RMC",
		"timestamp": "2015-03-07T12:37:10.523+13:00"

	}]
}
```