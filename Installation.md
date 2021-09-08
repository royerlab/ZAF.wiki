# Installation


#### Preparing the Raspberry Pi

<a href="http://www.raspberrypi.org"><img src="https://www.raspberrypi.org/app/uploads/2011/10/Raspi-PGB001.png" height="158"></a>

ZAF code is written and tested on only Raspbian Buster >=10.

- First, we recommend you first have a look at the official [documentation](https://www.raspberrypi.org/documentation/).
- To get started first download the Raspbian OS and burn it in your microSD card. We recommend doing this with the help of [Raspberry Pi Imager](https://www.raspberrypi.org/software/) which makes this process painless.

- Then you need to get command line access to your Raspberry Pi. You can [connect](https://docs.dataplicity.com/docs/get-pi-connected-to-the-internet) it to a local network via ethernet or [wifi](https://raspberrypihq.com/how-to-connect-your-raspberry-pi-to-wifi/). Once connected to the network, you can access a remote terminal using the [ssh protocol](https://www.raspberrypi.org/documentation/remote-access/ssh/). A simpler approach consists in connecting a monitor and keyboard to your Raspberry Pi and [opening the terminal](https://projects.raspberrypi.org/en/projects/raspberry-pi-using/8).

- After having access to Raspberry Pi terminal, follow the commands listed below one-by-one:

You can basically get the ZAF source code by cloning our repository into your raspberry pi and start using.

You can get ZAF source code by:
```bash
pip install click
git clone https://github.com/royerlab/ZAF.git
```

- Congratulations! You successfully installed ZAF software.
