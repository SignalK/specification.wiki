This page summarises the major technical aspects of the SignalK model for developers.

The architecturel model for the SignalK model is based loosely on the UNIX model. In UNIX/Linux every resource is a file, including IO, CPU, RAM etc. In Signalk every datapoint or resource is an object in the SignalK tree. The tree equates to a traditional hierarchical filesystem.

```json
{
    "vessels": {
        "9334562": {
            "version": "0.1",
            "name": "motu",
            "mmsi": "2345678",
            "source": "self",
            "timezone": "NZDT",
            "navigation": {
                "state": { },
                "headingTrue": {},
                "roll": { },
                "rateOfTurn": {}
            }
        }
    }
}

```
The branches equate to folders, and the leaves equate to files. The structure is entirely 'virtual', you are free to implement it however it best suits. It is quite valid to implement it REST style, where a leaf value like `roll` is derived by a function on the fly. But in terms of external representation, SignalK capable devices will be assuming the 'filesystem' model, and the json representation will also reflect that. (The path representation is generally dot-separated, but sometimes `/` separated in situations where dot is ambiguous, eg relative uri's are awful in dot-syntax ` ...path.to.goal` vs `../path/to/goal`)

Navigation of the tree is accomplished in a similar way to any filesystem. `*` and `?` wildcards can be used to define paths which are used in data requests.

```
"vessels.366982320.navigation.position"
"vessels.*.navigation.position"
"vessels.*.navigation.position.l*"
```
Each node on the tree has several optional sub-nodes

```javascript
       "air": {
            "value": 26.7,            //obvious really...
            "source": "../n2k1-12-0", // a uri to the source of the data, possibly even http://..
            "_attr":{                 // filesystem specific data, eg security, possibly more later
		"_mode": 644,         // unix style permissions, often written in `owner:group:other` form, `-rw-r--r--`
		"_owner" : "self",    // owner, surprisingly
		"_group": "self"      // group
	    }
        }```