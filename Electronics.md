### Time to take control of ZAF 

At this point you should have managed to build ZAF's frame and main hardware components. Let's now give a nervous system to our feeding robot. 
The electronic core of the design is based on:
* A Raspberry [Pi 3 B+](https://www.amazon.com/CanaKit-Raspberry-Premium-Clear-Supply/dp/B07BC7BMHY/ref=sr_1_fkmr0_2?keywords=raspberry+pi+wifiaspberry+pi+kit&qid=1558744967&s=gateway&sr=8-2-fkmr0) a credit card size computer.
* A [Servo Hat Board ](https://www.amazon.com/Waveshare-Servo-Driver-Raspberry-Resolution/dp/B07GYFTKZD/ref=sr_1_8?crid=3R3V751IKOLZ3&keywords=servo+hat+raspberry+pi&qid=1572908937&sprefix=servo+hat+ra%252Caps%252C202&sr=8-8) to drive [PWM](https://en.wikipedia.org/wiki/Pulse-width_modulation) outputs like the pumps and valve. 
* [Motor Controller](https://www.amazon.com/Qunqi-2Packs-Controller-Stepper-Arduino/dp/B01M29YK5U/ref=sr_1_10?crid=1GJ9C2BSPIKLE&keywords=arduino+motor+shield&qid=1555286935&s=gateway&sprefix=arduino+motor%252Caps%252C190&sr=8-10) to control the DC motors (pumps and valve).

We will describe in this section how to connect together the different components in order to control ZAF with the software we developed (described in the last section).

All the pumps and valve connected to the motor drivers are plugged on a 12 volts 10 amps [power supply converter ](https://www.amazon.com/ALITOVE-100-240V-Converter-Transformer-5-5x2-1mm/dp/B07MXXXBV8/ref=sr_1_24?keywords=12v+power+supply&qid=1558743571&s=gateway&sr=8-24-spell). To help stabilise the voltage and reduce voltage ripples due to the motors turning on and off, we connected 1000uF capacitors in parallel between the 12V power supply and the motor controllers. The Raspberry Pi, the servo hat and all the electronic connected to the servo hat are running with 5 volts through the Raspberry power supply. 

You can find a complete description of the electronic setup in the following figure:  
 


![](https://user-images.githubusercontent.com/45827938/82367275-65e16280-99c8-11ea-8d04-7f7ab2a8a429.png)