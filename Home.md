# Welcome to the Signal K Specification Wiki

With the imminent release of V1.0.0 of Signal K, this Wiki will provide developers with documentation, application notes and source code to help fast track Signal K implementation.

This Wiki will provide general information about all aspects of Signal K and as more Signal K compatible hardware becomes available we will also provide specific notes on working with different hardware, In the meantime a dedicated Wiki on iKommunicate, the first commercially available Signal K gateway can be found at [https://github.com//digitalyacht/ikommunicate](https://github.com//digitalyacht/ikommunicate)

Signal K development can be broken down in to five different categories;

* **Apps** - mobile or web apps that "consume" Signal K data. In particular web apps can be published so that users can find and install them in the app store accessible in the server's admin user interface
* **Server Plugins** - extensions to the server that allow processing and converting Signal K data to and from other formats and integration with external services
* **Sensors** - sensors or transducers that connect to a Signal K server/gateway or ultimately produce native Signal K data
* **Server** - central application server that receives marine data from multiple sources, processes it and serves it up to consumers
* **Cloud Services** - Applications running on Cloud servers that receive Signal K data from multiple vessels, process, log, archive and present the data to web clients or consumers
