>***Subject to change*** _feel free to modify as you see fit Teppo_


# Introduction
By default a Signal K server will provide a new websocket client with a delta stream of the full json data tree. eg
`/signalk/stream`
will provide the delta stream. This equates to a subscription for 'vessels.*`

These two give you all the data the server receives with as high update rate as the original sources provide - all updates are passed on. You may get data for several vessels (AIS data feed).

There are however several use cases where you do not want the whole update stream but part thereof. You may also want to request derived data, for example depth below keel calculated from depth below transducer and transducer and keel depth.

As the streaming connection is WebSocket there are three possible ways to parameterize the connection:
* set up different url paths for different stream content
* use query parameters (WS initial connection is a GET; limited by url length, but easy to use)
* pass (json) commands upstream to the server

Different url paths is not really a feasible solution because of the combinatorial nature of the different parameters. In effect it would be the same as query parameters.

A subscription stream (a stream that starts with no subscriptions and nothing sent to the client) is opened with a url with `stream=subscribe` parameter.

>from Teppo:Below you will find solution proposals for different use cases in url and json command format. I think both may prove useful, for example url is a lot easier to use from the command line. I also think that we should create a SignalK Javascript client library that would accept the subscription commands and the connection would emit events such as 
* connection
* disconnnection
* reconnection
* change (tree)
* change:delta (delta)
** Side note: I think these should be changed in Multiplexer and js client to something like data:tree and data:delta 
* diagnostic (for example the server could echo back a subscription message with status information? how do you collate with sent messages? client.send(command) returns a sequence id?)

#Use Cases and Proposed Solutions

### Local boat individual instruments

A gauge-type display for just one or a few data items for the 'self' vessel should be able to specify that it only wants those items for the self vessel.

`/signalk/stream?context=self&stream=delta&path=navigation.speedThroughWater&path=environment.depth.belowTransducer`

```JavaScript
{
  "type": "subscribe",
  "context": "self",
  "paths": [
    "navigation.speedThroughWater",
    "environment.depth.belowTransducer"
  ]
}
````

Result is delta stream with just speedThroughWater and depth.belowTransducer for the local boat.

>From Rob:I think the message format can be improved, and be more standardised with a variation on the current delta format. This would allow for the subscribe, unsubscribe, and command use cases, plus allow for combination messages
```JavaScript
{
    "context": "vessels.230099999",
    "updates": [...],
    "subscribe": [
        {
                    "path": "navigation.logTrip",
                    "interval": 60000
                },
         {
                    "path": "navigation.speedThroughWater",
                    "interval": 1000
                }
        ],
     "unsubscribe": [
        {
                    "path": "environment.depth.belowTransducer",
                }
         ]
}
```
To try to send the above as a GET url will become difficult for large requests, so I suspect the GET method will be limited to simple requests only. Ive been experimenting with a REST url for GET subscriptions, so you request /signalk/subscribe/vessels/self/navigation?period=1000 and the results are transmitted over the (session) associated websocket. This allows dynamic changes via REST calls and is very simple to use from command line etc.
The REST calls are also consistent with the REST api calls, eg /signalk/api/vessels/self/navigation, and nicely handle /signalk/unsubscribe, /signalk/command etc


### Map display with all known vessel positions & directions, served over 3G cellular connection

`/signalk/stream?stream=tree&path=navigation.position&path=navigation.courseOverGround&interval=120000`

```JavaScript
{
  "type": "subscribe",
  "interval": 120000 "paths": [
    "navigation.position",
    "environment.depth.belowTransducer"
  ]
}
````
The result is a complete SignalK data tree with just position and courseOverGround branches for all known vessels, sent every 2 minutes (120 seconds) even if no data has been updated.

### Position of a certain vessel, once per minute at most
`/signalk/stream?stream=delta&context=vessels.230029970&path=navigation.position&mininterval=60000`

```JavaScript
{
  "type": "subscribe",
  "mininterval": 60000,
  "context": "vessels.230029970"
  "paths": [
    "navigation.speedThroughWater",
    "environment.depth.belowTransducer"
  ]
}
````

The result will be delta position messages for vessel 230029970, broadcast with minumum interval of 60 seconds. Messages are delayed to meet the minimum interval with newer messages overriding the previous message in the buffer.

### Different update rates for different items

Different update rates can be specified by using several subscription commands.

***

Tip: http://jsbeautifier.org/ for authoring & indenting the json snippets