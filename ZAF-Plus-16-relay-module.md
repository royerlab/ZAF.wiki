### The 16 relay module to control the valve openings. 

The Relays are control 12V lines that are controlled by 5V digital pins from the Arduino Mega. Each relay board controls 15 12V lines that are used to open 15 corresponding valves. We have 30 tanks in our ZAF+ setup, therefore we need two 16 relay modules. Of course, you can scale up your ZAF+ by adding more relays by daisy chaining more arduinos. The main issue with the relays is the large number of connections. As described [herein](https://github.com/royerlab/ZAF/wiki/ZAF-Plus---Box-safety-and-connectivity) it is just a matter of planning and good wiring and soldering practices. The 16 relay module inputs and outputs are organised with a [solder breadboard](https://www.sparkfun.com/products/12699) connected to each valve outside of the electronic box through a screw terminal. 

In the following picture and schema, you can see how to connect and organise the wiring of the 16 module relays.

![](https://user-images.githubusercontent.com/45827938/106340398-8697d280-624e-11eb-95ca-3190b430cfc5.png)
![](https://user-images.githubusercontent.com/45827938/106340403-8bf51d00-624e-11eb-80e3-96306d29396a.png)
