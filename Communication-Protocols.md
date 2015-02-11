This page outlines possible mapping from Signalk json formats to common messaging protocols. This is a pretty rough mapping to explore the similarities. Feel free to edit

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

Based on the above it would seem pretty simple to transport a signalK message on these protocols by simply putting it in the payload. In  terms of the delta format messages there is a high level of correspondence between the signalK 'context', and the message queue. Hence it may be practical to subscribe to a message queue, which is then an implicit context. The full signalk message can be sent as payload, as this makes further protocol swapping or processing simpler.

MQTT and STOMP differ in their wider capabilities. If we take the MQTT QOS concept, there is no equivalent in STOMP or signalk. But if we limit these additional capabilities to the relevant protocol only, then they provide no real issues.

For instance if we have a sensor on MQTT QOS2 (guaranteed once only) the MQTT layer should honor that. But once beyond that layer the next protocol may or may not provide the same. Hence its guaranteed for MQTT, but not for the next jump over UDP. If a reply never arrives via UDP, then MQTT will never know and not care. If QOS is important, then appropriate end-to-end protocols should be used.

One improvement that should be made is for each signalk message to have a unique id. This would then map to the STOMP and MQTT ids, making better end-to-end co-ordination. These ids are sometimes used in replys, so they should be consistent across protocols.

Overlapping paths are considered in MQTT, so its reasonable to assume each broker will be smart enough to handle overlapping paths (queues).

Both STOMP and MQTT use the SUBSCRIBE header to initiate a queue subscription. Since the Signalk server will be a client of the broker, and responsible for sending to the brokers clients, some method of propagating the subscription to the signalk server will be required. 

Some brokers will be able to send an event message that the signalk server can respond to, but this is likely implementation dependant. In any case the signalk server can listen to a specific queue for control messages, and the broker implementation must notify on that queue in whatever way is possible.

One such server is Moquette https://github.com/andsel/moquette which is java based and fires events on subscribe and unsubscibe (among others). By adding a listener it should be easy to propagate the subscription message to Signalk. 

ActiveMQ (java based) has an Advisory.* queue structure where subscriptions are notified. http://activemq.apache.org/advisory-message.html

Hence a client can subscribe to a queue (path) in the broker, and the subscription will be notified to the signak server, so that the appropriate signalk updates can be sent to the appropriate queue periodically. The client may have to subscribe with a filter on the client session to avoid cross-contamination of subscriptions? Or maybe a queue prefixed with the client sessionid?

In Signalk we have proposed a series of 'verbs' (SUBSCRIBE, UNSUBSCRIBE, LIST, GET, PUT) which can also be represented as queues, eg /signalk/get. Sending a signalk GET message to this queue could cause the signalk server to respond, probably in a synchronous reply (on a temporary queue). This would allow for similar symantics as the current messaging.