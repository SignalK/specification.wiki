>***Subject to change*** _feel free to modify as you see fit Teppo_


# Introduction
By default a Signal K server will provide a new websocket client with a delta stream of the full json data tree, once per second. eg
`/signalk/stream`
will provide the delta stream, every 1 sec. This equates to a subscription for context=vessels.* with a period of 1000 milliseconds. You may get data for several vessels (AIS data feed). 

There are many use cases where you do not want the whole update stream but part thereof. The recommended way to adjust the subscription to the required criteria is by sending a json message over the websocket:

This makes it consistent with the delta format, and allows dynamic changing of subscriptions over time, which is not possible with the REST interface

```json
{
    "context": "vessels.230099999",
    "subscribe": [
        {
                    "path": "navigation.speedThroughWater",
                    "period": 1000,
                    "format": delta,
                    "policy": "maximum",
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

* `path=[path.to.key]` is appended to the context to specify subsets of the context. 
* `period=[millisecs]` becomes the transmission rate, eg every `period/1000` seconds.
* `format=[delta|full]` specifies delta or full format. Delta format is provided by default
* `policy=[immediate|maximum|periodic]`
 * `immediate` means send all changes as fast as they are received, but no faster than `minPeriod`. By default the reply to this policy will contain the current data for the subscription so that the client has an immediate copy of the current state of the server.
 * `maximum` means use `immediate` policy, but if no changes are received before `period`, then resend the last known values.
 * `periodic` means simply send the last known values every period. This is the default.
* `minPeriod=[millisecs]` becomes the fastest transmission rate allowed, eg every `minPeriod/1000` seconds. This is only relevant for policy='immediate' below to avoid swamping the client

For convienience the websocket url supports the following parameters:

* the path beyond the `signalk/stream` becomes the context. By default it is `vessels`, eg all
* the parameter `path=[path.to.key]` is appended to the context to specify subsets of the context. `path` can be added many times.
* the parameter `period=[millisecs]` becomes the transmission rate, eg every `period/1000` seconds.
* the parameter `format=[delta|full]` specifies delta or full format. Delta format is provided by default
* the parameter `policy=[immediate|maximum|periodic]`
 * `immediate` means send all changes as fast as they are received, but no faster than `minPeriod`. By default the reply to this policy will contain the current data for the subscription so that the client has an immediate copy of the current state of the server.
 * `maximum` means use `immediate` policy, but if no changes are received before `period`, then resend the last known values.
 * `periodic` means simply send the last known values every period. This is the default.
* the parameter `minPeriod=[millisecs]` becomes the fastest transmission rate allowed, eg every `minPeriod/1000` seconds. This is only relevant for policy='immediate' below to avoid swamping the client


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

The result is delta stream with just speedThroughWater and depth.belowTransducer for the local boat, with default `&format=delta&period=1000&policy=periodic`

This can also be achieved by a default websocket connection ``/signalk/stream`, then sending a json message:
```Json
{
  "context": "vessels.self",
  "subscribe": [
        {
                    "path": "navigation.logTrip",
                },
         {
                    "path": "navigation.speedThroughWater",
                }
        ],
}
````
The json format mirrors the REST format, with the REST parameters mapped to json attributes. 
To send the above as a REST url will become difficult for complex requests, and will be very difficult to support dynamic addition of displays from the client so I suspect the GET method will be limited to simple requests only. 

The json format is also viable over a simple TCP or serial transport, and is supported as the primary subscription method.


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