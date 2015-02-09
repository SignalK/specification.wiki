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
