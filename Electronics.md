### Time to take control of ZAF 

At this point you should have managed to build ZAF's frame and main hardware components. Let's now give a nervous system to our feeding robot. 
The electronic core of the design is based on:
* A Raspberry Pi a credit card size computer.
* A Servo Hat board to drive [PWM](https://en.wikipedia.org/wiki/Pulse-width_modulation) outputs like the pumps and valve. 
* Motor drivers to control or DC motors (pumps and valve).

We will describe in this section how to connect together the different components in order to control ZAF with the software we developed (described in the last section).

All the pumps and valve connected to the motor drivers are plugged on a 12 volts 10 amps [power supply converter ](https://www.amazon.com/ALITOVE-100-240V-Converter-Transformer-5-5x2-1mm/dp/B07MXXXBV8/ref=sr_1_24?keywords=12v+power+supply&qid=1558743571&s=gateway&sr=8-24-spell). To help stabilise the voltage and reduce voltage ripples due to the motors turning on and off, we connected 1000uF capacitors in parallel between the 12V power supply and the motor controllers. The Raspberry Pi, the servo hat and all the electronic connected to the servo hat are running with 5 volts through the Raspberry power supply. 

You can find a complete description of the electronic setup in the following figure.  
 


![](https://user-images.githubusercontent.com/45827938/82367275-65e16280-99c8-11ea-8d04-7f7ab2a8a429.png)