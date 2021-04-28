## How to install?

#### Installation on Arduino

<img src="https://www.arduino.cc/en/uploads/Trademark/ArduinoCommunityLogo.png" height="158">

The [main sketch](https://github.com/royerlab/ZAF/tree/master/arduino/controlbox) (controlbox) must be uploaded to both arduino megas. Nothing else needs to be done. If you need help with loading the sketch to your Arduino [here](https://learn.adafruit.com/ladyadas-learn-arduino-lesson-number-1/upload-your-first-sketch) you can find a nice tutorial.

#### Installation on Raspberry Pi

<a href="http://www.raspberrypi.org"><img src="https://www.raspberrypi.org/app/uploads/2011/10/Raspi-PGB001.png" height="158"></a>

ZAF+ code is written and tested on only Raspbian Buster >=10.

- First, we recommend you first have a look at the official [documentation](https://www.raspberrypi.org/documentation/).
- To get started first download the Raspbian OS and burn it in your microSD card. We recommend doing this with the help of [Raspberry Pi Imager](https://www.raspberrypi.org/software/) which makes this process painless.

- Then you need to get command line access to your Raspberry Pi. You can [connect](https://docs.dataplicity.com/docs/get-pi-connected-to-the-internet) it to a local network via ethernet or [wifi](https://raspberrypihq.com/how-to-connect-your-raspberry-pi-to-wifi/). Once connected to the network, you can access a remote terminal using the [ssh protocol](https://www.raspberrypi.org/documentation/remote-access/ssh/). A simpler approach consists in connecting a monitor and keyboard to your Raspberry Pi and [opening the terminal](https://projects.raspberrypi.org/en/projects/raspberry-pi-using/8).

- After having access to Raspberry Pi terminal, follow the commands listed below one-by-one:

```bash
# Install dependencies
sudo apt install python3-pyqt5
python3 -m pip install python-crontab==2.5.1 arbol==2020.11.6

# Create the required folder structures
mkdir -p ~/Dev/prod/zaf_data
cd Dev/prod/

# Get ZAF+ software
git clone https://github.com/royerlab/zaf.git
cd zaf
```

- Congratulations! You successfully installed ZAF+ software.