## Startup and Operation

All signal k devices are peer-to peer, but not all devices have the same capabilities. Here we show an N2K gateway starting and in operation. 

It has reasonable capabilities, like an ethernet port, IP, mDNS discovery etc, but it does not provide capabilities to aggregate and distribute messages to multiple clients for which it depends on a more capable server. So the boot sequence is as follows:

![gateway-sequence.png](https://github.com/SignalK/signalk-server-java/blob/master/src/test/resources/docs/gateway-sequence.png)

