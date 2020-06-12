### It's time to setup your key devices

The pumps are key to distribute the mix of food and water. We decided to use [micro gear pumps](https://www.robotgeek.com/large-liquid-pump), that are self-priming, safe for food, and can move up to 2 liters per minute. We added a [solenoid valve](https://www.amazon.com/DIGITEN-Solenoid-Connect-normally-Closed/dp/B016MP1HX0/ref=sr_1_1?keywords=arduino+valve&qid=1573606841&sr=8-1&th=1) downstream of the "water in" pump to avoid water from the reservoir tank from accidentally leaking into the robot. 

As previously mentioned, ZAF is modular, and therefore the number of pumps can be modulated. In our original design, presented here, we have two pumps, and each pump can deliver food to 8 tanks. yet, it is very easy for the user to develop a system for more pumps etc...

In this section, we will describe how to position the pumps and the valve in ZAF. Refer to the following scheme to see where we placed the pumps and the valve. For the attachment we simply used nylon [cable tie](https://www.mcmaster.com/cable-ties/cable-ties-and-mounts/cable-tie-assortments-6/). 

In the presented system we have one valve and four pumps (see scheme bellow) : 
* Pump food 1 & Pump food 2 --> Two pump for the water and food distribution to the fish tanks (feeding to 16 tanks).
* Water in --> One pump to bring the water.
* Mixing --> One air pump to stir the food in the water. 
* Air pump --> to mix the food and water.
![](https://user-images.githubusercontent.com/45827938/81872420-8d4eb000-952e-11ea-8b1e-ebe4aa750538.png)
* A. Model of the micro gears pump used, with the in and out pipe.
* B. View of the three top pumps attached with nylon cable tie. 
* C. Bottom pump and valve.  