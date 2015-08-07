This page outlines basic mapping from Signalk json formats to common messaging protocols, and a describes a provisional implementation of Signalk over STOMP and MQTT. This is a pretty rough mapping but seems to work well enough. An implementation of this scheme is built into the signalk-java-server.

Signalk  | STOMP  | MQTT  | notes  | notes
-------  | -----  | ----  | ----  | ----
  | CONNECT or STOMP  | CONNECT  | username, password  | 
 | CONNECTED  | CONNACK? |  | 
get, list, put, updates | SEND  | PUBLISH | PUBACK,PUBREC, PUBREL, PUBCOMP | * client sends
subscribe | SUBSCRIBE  | SUBSCRIBE |  | 
unsubscribe | UNSUBSCRIBE  | UNSUBSCRIBE |  | 
 | ACK or NACK  |  | SUBACK, UNSUBACK, CONNACK | 
 | BEGIN or COMMIT or ABORT  |  |  | 
 | DISCONNECT  | DISCONNECT |  | 
updates, pathlist | MESSAGE  | PUBLISH |  | *Server sends
 | RECEIPT  |  |  | 
 | ERROR  |  |  | 
 |  |  |  | 
heartbeat? | heartbeat? | PINGREQ |  | 
heartbeat? | heartbeat? | PINGRESP |  | 

Based on the above it is quite simple to transport a signalK message on these protocols by simply putting it in the payload. In  terms of the delta format messages there is a high level of correspondence between the signalK `context`, and the message queue. Hence it is practical to subscribe to a temporary message queue based on an implicit context. The full signalk message can be sent as payload, as this makes further protocol swapping or processing simpler.

MQTT and STOMP differ in their wider capabilities. If we take the MQTT QOS concept, there is no equivalent in STOMP or signalk. But if we limit these additional capabilities to the relevant protocol only, then they provide no real issues.

### Basic method

STOMP and MQTT use a message broker to route messages between clients. Both STOMP and MQTT use the SUBSCRIBE header to initiate a queue subscription to the message broker. Since the Signalk server will also be a client of the broker, and responsible for sending vai the brokers queues to the clients, a method of propagating the subscription to the signalk server is required. 

![](https://github.com/SignalK/signalk-server-java/blob/master/src/test/resources/docs/mqtt-sequence.png)

In the current implementation this is achieved by having a common queue `queue://signalk.put`. This is a receive-only queue for the signalk-server, and all conversations between client and signalk server start here. It is also used to send updates etc to the server.

After connecting and authenticating to the STOMP/MQTT server, the client posts a normal signalk message into `queue://signalk.put` Lets assume the case of a subscribe message:

```javascript

{
    "context": "vessels.230099999",
    "websocket.connectionkey":"d2f691ac-a5ed-4cb7-b361-9072a24ce6bc", //a unique session id
//websocket.connectionkey does not refer to any sort of websocket, its just the original sessionId name thats getting a bit out-dated :-)
    "reply-to":"signalk.3202a939-1681-4a74-ad4b-3a90212e4f33.vessels.motu.navigation" //a private reply queue

    "subscribe": [
        {
                    "path": "navigation.speedThroughWater",
                    "period": 1000,
                    "format": "delta",
                    "policy": "ideal",
                    "minPeriod": 200
                },
         {
                    "path": "navigation.logTrip",
                    "period": 10000
                }
        ],
}

```
* The client generates a unique-id `3202a939-1681-4a74-ad4b-3a90212e4f33` 
* It sends a STOMP/MQTT SUBSCRIBE request for a suitable temporary queue name, using the unique-id `signalk.3202a939-1681-4a74-ad4b-3a90212e4f33.vessels.motu.navigation`. It listens on this queue.
* The client then sends the signalk subscribe message to queue `signalk.put` with the `repy-to` header set to the temporary queue name eg `repy-to=signalk.3202a939-1681-4a74-ad4b-3a90212e4f33.vessels.motu.navigation`
* The server will enable the subscription and send it to `signalk.3202a939-1681-4a74-ad4b-3a90212e4f33.vessels.motu.navigation`
* The client is already listening for the subscribed signalk messages on the private queue
* The client sends a signalk unsubscribe message to `signalk.put` to stop the process.

Hence a client can subscribe to a queue (path) in the broker, and the subscription will be notified to the signak server, so that the appropriate signalk updates can be sent to the reply queue periodically. 

In Signalk we have proposed a series of 'verbs' (subscribe, unsubscribe, list, get, put) which can also be sent to the `signalk.put` queue. Sending a signalk `get` message to this queue could cause the signalk server to respond, probably in a synchronous reply (or on a temporary queue). This allows for similar symantics to the current messaging.

Ive added this scheme to the signalk java server using STOMP and an embedded activeMq instance. It all seems to work quite well, the result of a subscribe in STOMP format is regular messages:

```
MESSAGE
signalk_format:delta
message-id:ID:rth-40439-1423720220574-2:1:-1:1:468
ttl:3000
websocket.connectionkey:d2f691ac-a5ed-4cb7-b361-9072a24ce6bc
destination:/queue/signalk.d2f691ac-a5ed-4cb7-b361-9072a24ce6bc.vessels
timestamp:1423720711416
breadcrumbid:ID-rth-35890-1423720222312-0-151746
expires:0
subscription:5564
content-length:244
priority:4

{"context":"vessels","updates":[{"values":[{"path":"366982320.navigation.position.longitude","value":-122.41818333333335}],"source":"AIS"},{"values":[{"path":"366982320.navigation.position.latitude","value":37.87668333333333}],"source":"AIS"}]}

```