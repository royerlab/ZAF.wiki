### Time to plugin the micro computer and the servo hat.

For ZAF you need to use a Raspberry Pi 3 B+ microcomputer. We used a [kit](https://www.amazon.com/CanaKit-Raspberry-Premium-Clear-Supply/dp/B07BC7BMHY/ref=sr_1_fkmr0_2?keywords=raspberry+pi+wifiaspberry+pi+kit&qid=1558744967&s=gateway&sr=8-2-fkmr0) to get most parts needed to operate the Raspberry Pi -- including the case. To attach the Raspberry to ZAF's frame we used  [velcro ](https://www.uline.com/Product/Detail/S-5751/Velcro-Brand-Tape/Velcro-Brand-Combo-Industrial-Strips-Pack-2-x-15-Black) as described in the [tubing section ](https://github.com/royerlab/ZAF/wiki/Tubing). To setup your Raspberry Pi please go [here](https://www.raspberrypi.org/help/quick-start-guide/2/). 

Next you will need to connect Raspberry Pi to the [servo hat board ](https://www.adafruit.com/product/2327). This board is called a 'hat' because it is attached on top of the Raspberry Pi and communicates with the Raspberry Pi through the GPIO connectors ([here](https://www.raspberrypi.org/blog/introducing-raspberry-pi-hats/) for a detailed explanation). 
 
### Servo Hat connection.

Your servo hat sends PWM signals to the motor controllers to control the pumps and valves. Other devices, such as the servo or safety pumps, can be directly controlled with 5V TTL lines directly from the servo hat. 

Next, we describe the connections between the electronics devices and the servo hat board:


![](https://user-images.githubusercontent.com/45827938/82389836-fd0ee000-99f1-11ea-9e86-8640eda1e74f.png)


* For the wires coming from the Motor controller connect the Input 1 and 3 (IN1 & IN3) to the raw "S", for signal, on the Servo hat. And the Input 2 and 4 (IN2 & IN4)on the ground "G". You can check the details on the motor drivers [page](https://github.com/royerlab/ZAF/wiki/Motor-drivers).
* For the direct connection (water sensor, servo and safety pump), connect directly voltage plus and minus and the signal "S" on the servo hat board.



![](https://user-images.githubusercontent.com/45827938/132418967-45206c0d-5b3c-4a3e-91f0-cf5b4c671359.jpg)