### Become a soldering master 

The electronics is probably the most technical part during the construction of ZAF+. There is nothing super complex but a lot of serial solder to connect the different electrical components and therefore good planification ahead. 
The electronic is composed of four different components: 
* A Raspberry [Pi 3 B+](https://www.amazon.com/CanaKit-Raspberry-Premium-Clear-Supply/dp/B07BC7BMHY/ref=sr_1_fkmr0_2?keywords=raspberry+pi+wifiaspberry+pi+kit&qid=1558744967&s=gateway&sr=8-2-fkmr0) to run the software and control the electronics.
* Two Mega [Arduino 2560 R3](https://www.sparkfun.com/products/11061). Arduino are microcontrollers controlling digital devices. 
* Some [Motor Controller](https://www.amazon.com/Qunqi-2Packs-Controller-Stepper-Arduino/dp/B01M29YK5U/ref=sr_1_10?crid=1GJ9C2BSPIKLE&keywords=arduino+motor+shield&qid=1555286935&s=gateway&sprefix=arduino+motor%252Caps%252C190&sr=8-10) to control the different pumps.
* 16 Module [Relay ](https://www.amazon.com/SainSmart-Channel-Acrylic-Arduino-Intelligent/dp/B01MT1MI8N/ref=sr_1_5?crid=3BA7SQAU4YHTD&keywords=arduino+mega+relay+shield&qid=1578684644&sprefix=arduino+mega+relay%2Caps%2C194&sr=8-5)interface board to drive current and control the valves.

Tu summarised the connections - the Raspberry Pi is connected directly on a Mega Arduino using a USB cable. The two Mega Arduino are serial connected and then, trough PWM signals, control the Motor controllers. The Mega Arduino are controlling the opening of each individual valves through the 16 module relays. A 12 volts power supply provide the electricity to the electronics expect the Raspberry Pi.

The following figure is summarising ZAF+ electronic connections.

![](https://user-images.githubusercontent.com/45827938/105909230-26015f00-5fdc-11eb-8dbc-4390b6530ef8.png)
