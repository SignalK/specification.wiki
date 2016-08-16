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
which returns the same data, but with the full path, as the request was sent asynchronously, so it cannot be used to give the response a context:
```
{
	"vessels": {
		"self": {
			"navigation": {
				"position": {
					"altitude": 0,
					"latitude": 37.81309475,
					"longitude": -122.44721844,
					"$source": "demo.NMEA0183.RMC",
					"timestamp": "2016-08-05T01:59:33.890Z"
				}
			}
		}
	}
}
```