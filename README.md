# ETSI CoAP Plugtests

ETSI CoAP Plugtests are interoperablity-tests defined by [ETSI](https://www.etsi.org/). This project contains an implementation of these plugtests using [Mule](https://github.com/mulesoft/mule). 
The CoAP Plugtests are described in [IoT_CoAP_3_Plugtests_TestDescriptions](https://portal.etsi.org/cti/downloads/TestSpecifications/IoT_CoAP_3_Plugtests_TestDescriptions_v005.pdf). 
The plugtests are implementented as a Mule 4 application using the [Mule CoAP Connector](https:///www.teslanet.nl/). 

![Image](src/site/images/plugtest-about.png "plugtests web-front-end")

## Usage

To use the plugtests clone the project in [Anypoint Studio](https://www.mulesoft.com/lp/dl/anypoint-mule-studio) and build the project. Run the application in Studio or deploy it on a Mule 4 runtime instance.
When started locally the web-front-end is accessible on [http://localhost:8081/](http://localhost:8081/) using any internet-browser. 

By default the built-in CoAP server is used in the plugtests. To use another server that implements the ETSI plugtests, such as _californium.eclipseprojects.io_, the CoAP host and and port can be changed on the settings page. Click _setttings_ in the navigation panel of the web-front-end to select another server.

![Image](src/site/images/plugtest-settings.png "plugtests settings")

To run a test select it in the navigation panel and click the Run button. 

![Image](src/site/images/plugtest-core-01.png "plugtests core 01")

A series of tests can also be selected in the navigation panel to be performed at once.

## Reporting Issues

You can report issues and feature requests at [github](https://github.com/teslanet-nl/mule-coap-connector-plugtests/issues).

## Contact

Questions or remarks? Create an issue on [github](https://github.com/teslanet-nl/mule-coap-connector-plugtests/issues).

## Contributing

Use issues or pull-requests on your fork.

