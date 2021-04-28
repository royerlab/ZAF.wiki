## How to install?

#### Installation on Arduino

<img src="https://www.arduino.cc/en/uploads/Trademark/ArduinoCommunityLogo.png" height="158">

The main sketch (controlbox) must be uploaded to both arduino megas. Nothing else needs to be done.

#### Installation on Raspberry Pi

<a href="http://www.raspberrypi.org"><img src="https://www.raspberrypi.org/app/uploads/2011/10/Raspi-PGB001.png" height="158"></a>


ZAF+ code is written and tested on only Raspbian Buster >=10.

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