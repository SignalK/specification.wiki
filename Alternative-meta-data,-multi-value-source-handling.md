Data will be reported clean, lean and mean:

```json
{
    "temperature": { 
        "air": 26.7       // allowed
        "water": {        // also allowed
            "value": 18.2,
            "timestamp": "2014-08-15-16: 00: 00.081"
        },
        "masthead": 26.7, // what is this?
        "engine": 66.7
    }
    ...
    
    "navigation" : {
        "depthBelowKeel": 12.3
    }

}
```

Hey! I just defined my own properties in the data model!

```json
"metadata" : {
    "sources": {
        "n2k1-12-0": {
            "last": 26.7,
            "label": "Outside Ambient Masthead",
            "bus": "/dev/ttyUSB1"
        },
        "n2k1-12-1": {
            "last": 18.2,
            "label": "Water Temperature",
            "bus": "/dev/ttyUSB1"
        },
        "n2k2-201-0": {
            "last": 66.7,
            "type": nmea2000,
            "label": "Engine Room",
            "bus": "/dev/ttyUSB2",
        }
    }
}
```

Now we'll do the mapping in the data model and everyone can see how the new labels are defined (and sourced):

```json
"mapping" : {
    "environment": {
        "temperature": {
            "air": {
                "source": "n2k1-12-0",
                "label": "my very own masthead sensor"   // just defined my custom label for a standard value
            },
            "water" : { ...},
            "masthead" : { // just defined my custom new temperatur
                "source": "n2k1-12-0",
                "label": "we'll repeat the same value from the same source here"  
            },
            "engine" : {
                "source": "n2k1-201-0",
                "label": "Engine Room"  
            }
        }
    }
}
```

Only needs to be fetched once in the beginning. Can be easily written back to server for reconfiguration. Subscribe to updates from admin. 