Data will be reported clean, lean and mean:

```javascript
{
    "temperature": { 
        "air": 26.7,      // allowed
        "water": {        // also allowed
            "value": 18.2,
            "timestamp": "2014-08-15-16: 00: 00.081"
        },
        "water_01": {
            "value": 18.3,
        },
        "masthead": 26.7, // what is this?
        "engine": 66.7
    }
    ...
    
    "navigation": {
        "depthBelowKeel": 12.3
    }

}
```

Hey! I just defined my own properties in the data model! A list of all sources discovered first. Can be fetched and subscribed to for changes:

```javascript
"metadata" : {
    "sources": {
        "n2k1-12-0": {
            "value": 26.7,   // not a good way to get raw sensor data here, too many updates
            "label": "Outside Ambient Masthead",
            "bus": "/dev/ttyUSB1"
        },
        "n2k1-12-1": {
            "value": 18.2,
            "label": "Water Temperature",
            "bus": "/dev/ttyUSB1",
            "deviceid": "Rymrn01",
            "pgn": "129026"
        },
        // a second water temp sensor, discovered later
        "n2k1-12-2": {
            "value": 18.2,
            "label": "Water Temperature",
            "bus": "/dev/ttyUSB1",
            "deviceid": "Rymrn02",
            "pgn": "129026"
        },
        "n2k1-12-3": {
            "value": 18.2,
            "label": "Depth",
            "bus": "/dev/ttyUSB1",
            "deviceid": "Airmar42",
            "pgn": "128267"
        },
        "n2k2-201-0": {
            "value": 66.7,
            "type": "nmea2000",
            "label": "Engine Room",
            "bus": "/dev/ttyUSB2",
        }
    }
}
```

Now we'll do the mapping in the data model and everyone can see how the new labels are defined (and sourced):

```javascript
"mapping" : {
    "environment": {
        "temperature": {
            "air": {
                "source": "n2k1-12-0",
                // my custom label for a standard value:
                "label": "my very own masthead sensor"   
            },
            "water" : {
                // automatic standard mapping based on source type and PGN
                "source": "n2k1-12-1" 
            },
            "water_01" : {
                // automatic standard mapping based on source type, PGN
                // for a second sensor with the same PGN
                "source": "n2k1-12-2" 
            },
            "masthead" : { 
                // just defined my custom new temperatur
                "source": "n2k1-12-0",
                "label": "we'll repeat the same value from the same source here"  
            },
            "engine" : {
                "source": "n2k1-201-0",
                "label": "Engine Room"  
            }
        }
    },
    "navigation": {
        "depthBelowKeel": {
             "source": "n2k1-12-3",
             "label": "Depth below keel"   
         },
         "depth": {
            "source": {
               "calculation": "metadata.sources.n2k1-12-3 - ressources.keel.actual"
            }
         }
    },


}
```

Only needs to be fetched once in the beginning. Can be easily written back to server for reconfiguration. Subscribe to updates from admin. 