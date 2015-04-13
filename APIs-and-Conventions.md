This page outlines the api's and the conventions we use for ports, urls, and misc details

## REST API
The signal K REST api starts from the `/signalk/` root. This provides some protection against name collisions with other apis on the same server.

### /signalk/api/v1/get
GETs the signal K branch named by the path following the url.eg `/signalk/api/v1/get/vessels/123456789/navigation/position` returns
```json
{
  "vessels": {
    "123456789": {
      "navigation": {
        "position": {
          "latitude": 60.07979701,
          "longitude": 23.5330315,
          "source": "vessels.motu.sources.nmea.0183.GLL",
          "timestamp": "2015-04-13T01:13:50.524Z"
        }
      }
    }
  }
}
```


