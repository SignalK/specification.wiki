
# Introduction
By default a Signal K server will provide a new websocket client with a delta stream of the full json data tree, once per second. eg
`/signalk/stream`
will provide the delta stream, every 1 sec. This equates to a subscription for context=vessels.* with a period of 1000 milliseconds. You may get data for several vessels (AIS data feed). 

There are many use cases where you do not want the whole update stream but part thereof. The recommended way to adjust the subscription to the required criteria is by sending a json message over the websocket:

> from Teppo: Do you mean that the first subscribe/unsubscribe changes ws connection from 'full tree once per second' to 'delta by subscription'? I think the change from full to delta is not following the pattern of least surprise. My suggestion would be that you specify the type of stream you want in a query parameter, not in a command.

This makes it consistent with the delta format, and allows dynamic changing of subscriptions over time, which is not possible with the REST interface

```json
{
    "context": "vessels.230099999",
    "subscribe": [
        {
                    "path": "navigation.speedThroughWater",
                    "period": 1000,
                    "format": "delta",
                    "policy": "ideal",
                    "minPeriod": 200
                },
         {
                    "path": "navigation.logTrip",
                    "period": 10000
                }
        ],
     "unsubscribe": [
        {
                    "path": "environment.depth.belowTransducer",
                }
         ]
}
```

* `path=[path.to.key]` is appended to the context to specify subsets of the context. The path value can use jsonPath syntax.
* `period=[millisecs]` becomes the transmission rate, eg every `period/1000` seconds.
* `format=[delta|full]` specifies delta or full format. Delta format is provided by default

>from Teppo: see suggestion above for doing this with a query param

* `policy=[instant|ideal|fixed]`
 * `instant` means send all changes as fast as they are received, but no faster than `minPeriod`. By default the reply to this policy will contain the current data for the subscription so that the client has an immediate copy of the current state of the server.
 * `ideal` means use `instant` policy, but if no changes are received before `period`, then resend the last known values.
 * `fixed` means simply send the last known values every period. This is the default.
* `minPeriod=[millisecs]` becomes the fastest transmission rate allowed, eg every `minPeriod/1000` seconds. This is only relevant for policy='instant' below to avoid swamping the client
>from Teppo: to me minPeriod is confusing. minimumInterval would be my suggestion. That way we would have periodic or throttled-by-minimum-interval subscriptions. BTW why do we need *policy* if it is in effect specified by *period* xor *minPeriod/minInterval*? My suggestion: period xor minInterval.

For convienience the websocket url supports the following parameters:

>from Teppo: I prefer query parameters, as they are a lot easier to work with in node land. For path parameter works for multiple values (as stated below). The only thing I would consider different paths for is the type of stream, eg. signalk/stream/delta signalk/stream/tree.

* the path beyond the `signalk/stream` becomes the context. By default it is `vessels`, eg all
* the parameter `path=[path.to.key]`. It can be added many times.
* the parameter `period=[millisecs]` 
* the parameter `format=[delta|full]` 
* the parameter `policy=[instant|ideal|fixed]`
* the parameter `minPeriod=[millisecs]`

>from Teppo: I  think that we should create a SignalK Javascript client library that would accept the subscription commands and the connection would emit events such as 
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

`/signalk/stream/vessels/self?path=navigation.speedThroughWater&path=environment.depth.belowTransducer`

The result is delta stream with just speedThroughWater and depth.belowTransducer for the local boat, with default `&format=delta&period=1000&policy=fixed`

This can also be achieved by a default websocket connection ``/signalk/stream`, then sending a json message:
```Json
{
  "context": "vessels.self",
  "subscribe": [
        {
                    "path": "environment.depth.belowTransducer",
                },
         {
                    "path": "navigation.speedThroughWater",
                }
        ],
}
````
The REST format mirrors the json format, with the REST parameters mapped to json attributes. 
To send the above as a REST url will become difficult for complex requests, and will be very difficult to support dynamic addition of display componentss from the client so I suspect the GET method will be limited to simple requests only. 

The json format is also viable over a simple TCP or serial transport, and is therefore supported as the primary subscription method.


### Map display with all known vessel positions & directions, served over 3G cellular connection

`/signalk/stream?format=full&path=*.navigation.position&path=*.navigation.courseOverGround&period=120000`

```JavaScript
{
    "context": "vessels.*",
    "subscribe": [
        {
                    "path": "navigation.position",
                    "period": 120000,
                    "format": "full",
                    "policy": "fixed"
                },
         {
                   "path": "navigation.courseOverGround",
                    "period": 120000,
                    "format": "full",
                    "policy": "fixed"
                }
        ]
}
````
The result is a complete SignalK data tree with just position and courseOverGround branches for all known vessels, sent every 2 minutes (120 seconds) even if no data has been updated.

### Position of a certain vessel, once per minute at most
`/signalk/stream/vessels/230029970?format=delta&path=navigation.position&minPeriod=60000&policy=instant`

```JavaScript
{
    "context": "vessels.230029970",
    "subscribe": [
        {
                    "path": "navigation.position",
                    "minPeriod": 60000,
                    "format": "delta",
                    "policy": "instant"
                }
        ]
}
````

The result will be delta position messages for vessel 230029970, broadcast whenever it changes, but with minumum interval of 60 seconds. Messages are delayed to meet the minimum interval with newer messages overriding the previous message in the buffer.

### Different update rates for different items

Different update rates and other complex subscriptions are difficult using the REST interface as they can only be setup at initiation. They can be easily managed by sending json messages.

***

Tip: http://jsbeautifier.org/ for authoring & indenting the json snippets