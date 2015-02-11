Often sensors, vessels or stations deliver data with a certain time reference which is not specified by a timestamp. I'd propose a time reference mode which could be basically used everywhere throught the data model.

Examples: 

- "next" high tide
- "historic" sea level mean
- "last24h" average temperature
- "lastMonth" maximum wind speed 

I could come up with Based on "last", "now", "next", "last24h", "lastMonth", "lastYear", "historic" so far. 

> What about using `lastNx`, `nextNx` with N=number, and x = yMdhms as per time format rules? Then we can do `last5m`, for last 5 minutes, or `last3M` for last 3 months?

Makes it easy to subscribe e.g. to only .next tidal data but skip .last for a station. 

```json
{
    "environment": {
       "temperature": {
           "engine": {
               "last24h": {"max": 120.7, "min": 17.3},
               "last": {"value": 98.3, timestamp: "2014-01-30 ..."},
               "now": {"value": 98.7},
           }
       },
       "tide": {
           "sea level": {
               "historic": {"mean": 13.7}
           }
       }
    }
}
```



