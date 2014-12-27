# Introduction
The first two Signalk streaming methods consist of streaming all the data either as a full json data tree or as delta updates.

These two give you all the data the server receives with as high update rate as the original sources provide - all updates are passed on. You may get data for several vessels (AIS data feed).

There are however several use cases where you do not want the whole update stream but part thereof. You may also want to request derived data, for example depth below keel calculated from depth below transducer and transducer and keel depth.

As the streaming connection is WebSocket there are three possible ways to parameterize the connection:
* set up different url paths for different stream content
* use query parameters (WS initial connection is a GET; limited by url length, but easy to use)
* pass (json) commands upstream to the server

Different paths is not really feasible because the combinatorial nature of the different parameters.

#Use Cases and Proposed Solutions

### Local boat individual instruments

A gauge-type display for just one or a few data items for the 'self' vessel should be able to specify that it only wants those items for the self vessel.

**Solution proposal**

Url: 
`/signalk/stream?context=self&stream=delta&path=navigation.speedThroughWater&path=environment.depth.belowTransducer`

Json message:
```JavaScript
{
  "commands": [{
    "type": "subscribe",
    "context": "self",
    "paths": [
      "navigation.speedThroughWater",
      "environment.depth.belowTransducer"
    ]
  }]
}
````
Result is delta stream with just speedThroughWater and depth.belowTransducer for the local boat.

### Map display with all known vessel positions & directions, served over 3G cellular connection

Url: 
`/signalk/stream?stream=tree&path=navigation.position&path=navigation.courseOverGround&interval=120000`

Json message:
```JavaScript
{
  "commands": [{
    "type": "subscribe",
    "interval": 120000
    "paths": [
      "navigation.speedThroughWater",
      "environment.depth.belowTransducer"
    ]
  }]
}
````
The result is a complete SignalK data tree with just position and courseOverGround branches for all known vessels, sent every 2 minutes (120 seconds) even if no data has been updated.


Tip: http://jsbeautifier.org/ for authoring & indenting the json snippets