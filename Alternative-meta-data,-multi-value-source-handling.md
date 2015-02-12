Data will be reported clean, lean and mean:

```javascript
{
 "self": 123456789,
  "vessels": {
    "123456789": {
      "environmental": {
        "temperature": { 
          "air": 26.7,
          "water": 18.3,
          "masthead": 26.7, // what is this?
          "engine": 66.7
        }
      },
      "navigation": {
        "depthBelowKeel": 12.3
      }
    }
  },
}
```

Hey! I just defined my own properties in the data model! A list of all sources discovered first. Can be fetched and subscribed to for changes:

```javascript
"metadata" : {
  "sources": {
    "nmea0183-12-0": {
      "label": "Outside Ambient Masthead",
      "device": "/dev/ttyUSB1",
      "type": "nmea0183"
    },
    "n2k1-12-1": {
      "type": "nmea2000",
      "label": "Transducer Hull",
      "bus": "/dev/ttyUSB1",
      "deviceid": "Rymrn01"
    },
    "n2k1-12-2": {
      "type": "nmea2000",
      "label": "Transducer under keel",
      "bus": "/dev/ttyUSB1",
      "deviceid": "Rymrn02"
    },
    "n2k2-201-0": {
      "type": "nmea2000",
      "label": "Engine Room Temp",
      "bus": "/dev/ttyUSB2",
      "pgn": xxxx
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
        "source": "nmea0183-12-0",
        "shortName": "MHSensor",
        "label": "my very own masthead sensor",
        "units": "C"
      },
      "water" : {
        // automatic standard mapping based on source type and PGN
        "source": ["n2k1-12-1","n2k1-12-2"],
      },
      "masthead" : { 
        // just defined my custom new temperatur
        "source": "nmea0183-12-0",
        "label": "we'll repeat the same value from the same source here"  
      },
      "engine" : {
        "source": "n2k1-201-0",
        "label": "Engine Room Temp"
      }
    }
  },
  "navigation": {
    "depthBelowKeel": {
      "label": "Depth Below Keel",
      "shortName": "DBK",
      "units": "m",
      "min": 0,
      "max": 200,
      "source": "n2k1-12-2",
      "warnMethod": "visual",
      "alarmMethod": "audible",
      "zones": [
        [0, 2, "alarm"],
        [2, 4, "warn"],
        [4, 200, "normal"],
        [200, 1e10, "warn"]
      ]    
    }
  }
}
```

Only needs to be fetched once in the beginning. Can be easily written back to server for reconfiguration. Subscribe to updates from admin. 

## TODO/TBD
### PGNs, 0183 sentences
Where do the PGNs and 0183 sentences go? Into sources or into mapping? 

```javascript
"source.n2k1-12-1": {
  "type": "nmea2000",
  "label": "Transducer Hull",
  "pgn": [128267, 130310, 128259]
}
```

or

```javascript
"source": {
  "n2k1-12-1": {
    "type": "nmea2000",
    "label": "Transducer Hull Temp",
    "pgn": 130310,
    "deviceid": "Rymrn01"
  },
  "n2k1-12-2": {
    "type": "nmea2000",
    "label": "Transducer Hull Depth",
    "pgn": 128267,
    "deviceid": "Rymrn01"
  }
}
```

and

```javascript
"mapping.environment.temperature": {
  "water" : {
    "sources": [{
      "sensor": "n2k1-12-1",
      "pgn": 130310
    }]
  }
}
```

### Level of detail
How detailed should the mapping data model be? Should it go down to the level of e.g. 128259's "paddle wheel's" field or PGN 127488: Engine Parameter Rapid Update's engine instance?

Bernd's IMHO: no fine graned details, only PGN and sentence name. Leave room in the model for project/vendor specific configuration and details. Agree on the common denominator for interoperability. Rest is implementation specific.

### Sensors?

How do SK "smart sensors" report data? 