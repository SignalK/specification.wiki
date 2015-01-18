### The use cases

Lets assume we have engine1.rpm as a key/value in Signal K. We want to display it on our dashboard, and monitor alarms for temp, oil, rpm etc.

We can drop a generic dial gauge on our dash and display rpm, but it cant know maxRpm, or alarms unless its an engine-specific gauge, and knows where to look in the Signal K schema. So we will end up with a profusion of role specific gauges etc to maintain. We also have non standard key names for max,min,high,low, etc which pollute the schema.

Currently the Signal K server has a set of specific alarm keys. These grow over time and are becoming awkward. The server can only monitor these specific keys at present as there is no mechanism for arbitrary alarm definition.

### Metadata for a data value

Each data key should have an optional ```.settings``` object. This holds data in a standard way which enables the max/min/alarm and display to be automatically derived.
```json
{
  "displayName": "Tachometer, Engine 1",
  "shortName": "RPM",
  "zones": {
    [0, 4000, "background"],
    [3000, 3500, "warn"],
    [3500, 4000, "alarm"]
  }
}
```