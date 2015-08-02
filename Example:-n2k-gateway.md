## Startup and Operation

All signal k devices are peer-to peer, but not all devices have the same capabilities. Here we show an N2K gateway starting and in operation. 

It has reasonable capabilities, like an ethernet port, IP, mDNS discovery etc, but it does not provide capabilities to aggregate and distribute messages to multiple clients for which it depends on a more capable server. So the boot sequence is as follows:

![](https://github.com/SignalK/signalk-server-java/blob/master/src/test/resources/docs/gateway-sequence.png)

The two lower boxes represent two completely separate processes. 

One receives signalk messages and creates n2k messages. If other pgns are required to be transmitted onto the n2k network, then the gateway should subscribe for the signak data it needs to be able to create the required pgns. A normal subscription will cause the signalk server to send changes immediately, but send data once per second anyway, changed or not. A similar scheme could be used to send the equivalent n2k messages onto the n2k network.

The second process receives n2k pgns, and transmits signalk messages to the server. This process may be  simpler, in that it just maps and sends whatever it receives, but it could also provide filtering and other facilities.