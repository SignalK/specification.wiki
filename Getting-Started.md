**Feel free to add questions to this page and ping me on the mailing list or directly, I'll try to find reasonable answers to your questions. Teppo K**

# Get Your Hardware (Connected) 

Current SignalK implementations need a server to run on. This can be for example a Raspberry Pi or pretty much anything you can get either Java or Node.js running.

You can start out with the sample files in the server distributions, but if you want to get real world data in real time you will need to get your instruments/data sources connected to your server. The exact way to do that varies very much with what kind of hardware you have onboard.

For NMEA 2000 the easiest way is to to get Actisense NGT-1, which connects your NMEA 2000 bus to your server's USB port. You can use a Canboat software to see that your NMEA 2000 is working.

For NMEA 0183 there are multiple options that connect your NMEA0183 signals to your computer. One such product is http://www.digitalyachtamerica.com/index.php/en/products/interfacing/nmeausb/product/67-usb-to-nmea-adaptor. You can use for example Gpsd to verify that your setup is working.

You will also need to get either wired or wireless network going on your boat. You can do that with dedicated hardware or by running a Wireless Access Point on your server.

If you already have your instrument data available on your boat's wifi please contact SignalK developers on the mailing list - we have yet to add an adapter for pulling NMEA0183 over UDP or TCP to SignalK servers.

# Install SignalK server

* https://github.com/SignalK/signalk-server-node
* https://github.com/SignalK/signalk-server-java

# Install User Interfaces

All of these user interfaces can be installed with bower to the Node SignalK server. Run `bower` in the root directory of your Node SignalK server:
```
bower install https://github.com/SignalK/instrumentpanel.git
bower install https://github.com/SignalK/sailgauge.git
bower install https://github.com/SignalK/maptracker.git
bower install https://github.com/SignalK/simplegauges.git
```

After the installation you can access these with urls like http://localhost:3000/instrumentpanel. Your SignalK server must be running to serve the html files and provide the data stream.