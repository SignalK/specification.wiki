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

### Local boat instruments

A gauge-type display for just one or a few data items for the 'self' vessel should be able to specify that it only wants those items for the self vessel.

Solution proposal

Url: 
`/signalk/stream?context=self&path=navigation.speedThroughWater&path=environment.depth.belowTransducer`

Json message:
```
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
