## Security Model

The security model for Signal K is based on the UNIX file permissions model. this was first developed in the late 1970's and is still perfectly suited to the internet today. So we adapted it for Signal K.

Each key in Signal K has an options `_attr` value.
```javascript
"vessels": {
    "self":{
             //the usual signal k keys, navigation, environment, etc
            
       "_attr":{                 // filesystem specific data, eg security, possibly more later
                "_mode": 644,         // unix style permissions, often written in `owner:group:other` form, `-rw-r--r--`
                "_owner" : "self",    // owner, surprisingly
                "_group": "self"      // group
             }
           }
        }
```
By default the `vessels.self` key has the above `_attr`. This effectively means that only the current vessel can read and write from this key or any of its sub-keys.