### Time to plugin the micro computer and the servo hat.

For ZAF you need to use a Raspberry Pi 3 B+. We used a [kit](https://www.amazon.com/CanaKit-Raspberry-Premium-Clear-Supply/dp/B07BC7BMHY/ref=sr_1_fkmr0_2?keywords=raspberry+pi+wifiaspberry+pi+kit&qid=1558744967&s=gateway&sr=8-2-fkmr0) to get most parts needed to operate the Raspberry Pi -- including the case. To attach the Raspberry to ZAF's frame we use  [velcro ](https://www.uline.com/Product/Detail/S-5751/Velcro-Brand-Tape/Velcro-Brand-Combo-Industrial-Strips-Pack-2-x-15-Black) as described in the [tubing section ](https://github.com/royerlab/ZAF/wiki/Tubing). To setup your Raspberry Pi please go [here ](https://www.raspberrypi.org/help/quick-start-guide/2/). 

Then we need to connect Raspberry Pi and the [servo hat board ](https://www.adafruit.com/product/2327). HAT is for hardware attached on top, and need to be attached to the top of the Raspberry Pi through the GPIO connectors, well describe [here](https://www.raspberrypi.org/blog/introducing-raspberry-pi-hats/). 
 
### Servo Hat connection.

Your servo hate send PWM signal to the motor controller for precise tuning of the pump and valve. You can also directly control 5v device like the servo and safety pump. 

We describe in the next scheme the connection between the devices and the servo hat board. 
![](https://user-images.githubusercontent.com/45827938/82389836-fd0ee000-99f1-11ea-9e86-8640eda1e74f.png)
* For the wire coming from the Motor controller connect the Input 1 and 3 (IN1 & IN3) to the raw "S" for signal on the Servo hat. And the Input 2 and 4 (IN2 & IN4) to the ground. You can see the details of the connections on the motor drivers [page](https://github.com/royerlab/ZAF/wiki/Motor-drivers).
* For the direct connection (water sensor, servo and safety pump), connect directly voltage plus and minus and the signal on the servo hat board.