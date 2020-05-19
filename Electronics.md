### Time to take the control of ZAF 

We build the body of ZAF let's now give some organs to our feeding robot. 
The electronic core of the design is based on a
* Raspberry Pi a credit card size computer.
* A Servo Hat board to drive [PWM](https://en.wikipedia.org/wiki/Pulse-width_modulation) outputs like the pumps and valve. 
* The motor drivers to control or DC motors (pumps and valve).

We will describe in this section how to connect the different components together in order to control ZAF with the software we developed and described in the last section.

All the pumps and valve connected to the motor drivers are plug on 12 volts 10A [power supply converter ](https://www.amazon.com/ALITOVE-100-240V-Converter-Transformer-5-5x2-1mm/dp/B07MXXXBV8/ref=sr_1_24?keywords=12v+power+supply&qid=1558743571&s=gateway&sr=8-24-spell). To prevent any wring current propagation with connected 1000uF capacitor between the 12V power supply and the motor controllers. The Raspberry Pi the hat and all the electronic directly connected to the hat are running with 5 volts through the Raspberry Pi power supply.  

You can find a complete description of the setup in the following figure.  
 


![](https://user-images.githubusercontent.com/45827938/82367275-65e16280-99c8-11ea-8d04-7f7ab2a8a429.png)