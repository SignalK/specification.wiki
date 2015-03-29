This page outlines basic mapping from Signalk json formats to common messaging protocols, and a describes a provisional implementation of Signalk over STOMP and MQTT. This is a pretty rough mapping to explore the similarities. Feel free to edit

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

For instance if we have a sensor on MQTT QOS2 (guaranteed once only) the MQTT layer should honor that. But once beyond that layer the next protocol may or may not provide the same. Hence its guaranteed for MQTT, but not for the next jump over UDP. If a reply never arrives via UDP, then MQTT will never know and not care. If QOS is important, then appropriate end-to-end protocols should be used.

One improvement that should be made is for each signalk message to have a unique id. This would then map to the STOMP and MQTT ids, making better end-to-end co-ordination. These ids are sometimes used in replys, so they should be consistent across protocols.

Overlapping paths are considered in MQTT, so its reasonable to assume each broker will be smart enough to handle overlapping paths (queues).

Both STOMP and MQTT use the SUBSCRIBE header to initiate a queue subscription. Since the Signalk server will be a client of the broker, and responsible for sending to the brokers clients, a method of propagating the subscription to the signalk server is required. 

In the current implementation this is achieved by having a common queue `queue://signalk.put`. This is a receive-only queue for the signalk-server, and all conversations between client and signalk server start here.

After connecting and authenticating to the STOMP/MQTT server, the client posts a normal signalk message into `queue://signalk.put` Lets assume the case of a subscribe message:

* The client generates a unique-id and sends a STOMP/MQTT SUBSCRIBE request for a suitable temporary queue name, using the unique-id `signalk.3202a939-1681-4a74-ad4b-3a90212e4f33.vessels.motu.navigation`. 
* The client then sends a signalk subscribe message to `signalk.put` with the `repy-to` header set to a unique temporary queue name eg `repy-to=signalk.3202a939-1681-4a74-ad4b-3a90212e4f33.vessels.motu.navigation`
* The client then listens on `signalk.3202a939-1681-4a74-ad4b-3a90212e4f33.vessels.motu.navigation` for the subscribed signalk messages
* The client sends a signalk unsubscribe message to `signalk.put` to stop the process.

Hence a client can subscribe to a queue (path) in the broker, and the subscription will be notified to the signak server, so that the appropriate signalk updates can be sent to the appropriate queue periodically. 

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