### Become a soldering master 

The electronics are probably the most technical part of ZAF+ construction. There is nothing overly complex, but it does require a lot of serial solders to connect the different electrical components. We therefore advice that you plan ahead. 
The electronics are comprised of four different components: 
* A Raspberry [Pi 3 B+](https://www.amazon.com/CanaKit-Raspberry-Premium-Clear-Supply/dp/B07BC7BMHY/ref=sr_1_fkmr0_2?keywords=raspberry+pi+wifiaspberry+pi+kit&qid=1558744967&s=gateway&sr=8-2-fkmr0) to run the software and control the electronics.
* Two Mega [Arduino 2560 R3](https://www.sparkfun.com/products/11061) microcontrollers for the digital devices. 
* [Motor Controllers](https://www.amazon.com/Qunqi-2Packs-Controller-Stepper-Arduino/dp/B01M29YK5U/ref=sr_1_10?crid=1GJ9C2BSPIKLE&keywords=arduino+motor+shield&qid=1555286935&s=gateway&sprefix=arduino+motor%252Caps%252C190&sr=8-10) to control the various pumps.
* 16 Module [Relay ](https://www.amazon.com/SainSmart-Channel-Acrylic-Arduino-Intelligent/dp/B01MT1MI8N/ref=sr_1_5?crid=3BA7SQAU4YHTD&keywords=arduino+mega+relay+shield&qid=1578684644&sprefix=arduino+mega+relay%2Caps%2C194&sr=8-5)interface board to drive current and control the valves.

To summarise the connections: the Raspberry Pi is connected directly to one Mega Arduino using a USB cable. The two Mega Arduinos are serially to the Motor controllers through PWM signals. The Mega Arduinos control the opening of each individual valve through the 16 module relays. A 12V power supply provides power to the electronics, expect the Raspberry Pi and the two Mega Arduino.

The following figure summarises ZAF+ electronic connections:

![](https://user-images.githubusercontent.com/45827938/105909230-26015f00-5fdc-11eb-8dbc-4390b6530ef8.png)
