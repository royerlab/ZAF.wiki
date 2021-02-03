To build the ZAF+ "food kitchen" with a servo and a food preparation container you can copy what we have done for ZAF [here](https://github.com/royerlab/ZAF/wiki/Servo-and--Food-container), or you can use a bigger flask. We decided to use a larger container for the food preparation because there is more water volume engage when ZAF+ is running. 

We used a servo motor to rotate a food container and distribute a certain amount of dry food pellets to each tanks. The system used for ZAF+ is the same described for the simple ZAF [here](https://github.com/royerlab/ZAF/wiki/Servo-and--Food-container). Note - we also tested the sytem with fresh _Artemia_ nauplii and it works well. If your fish diet includes _Artemia_ nauplii you can use ZAF for the food delivery but you will have to prepare the food daily, it is why for less supervision we recommend to use ZAF with dry food. 

ZAF+ can control the quantity of food per tanks, that can be defined in the Graphic User Interface (GUI). We implemented four food quantities, tiny, small, medium, large. Each quantity can be defined depending of the user needs, during the GUI calibration (see here_add link to the page explaining GUI rotation). To adjust the amount of food we change the rotation of the servo, and therefore the amount of food delivered to an individual tank.

Based on out dry food seller recommendation (we used the Gemma 500 from [Skretting ](https://zebrafish.skrettingusa.com/)) adult fish needs arround 15mg of food per day. Therefore based on this number we calibrated our ZAF+ for:
- Tiny - for 2 to 4 fish approx 60mg of food delivery 
- Small - for 5 to 8 approx 120mg of food delivery 
- Medium - for 9 to 14 approx 220mg of food delivery 
- Large - 15 up to 20 approx 315mg of food delivery 
