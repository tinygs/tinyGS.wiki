This quick guide show you how to easily upload the code to your board module using the Web TinyGS installer.
TinyGS installer detects the chipset of the connected ESP device and automatically selects the right firmware variant.

In one click, and available for Linux, Windows y Mac using Google Chrome and Microsoft Edge browsers.

## Upload the firmware
Go to the [web installer page](https://installer.tinygs.com/) and follow the instructions . 
 

The TinyGS web installer  is still a experimental tool, if you have problems with it we recommend you to try the tradicional way using [Platformio](https://github.com/G4lile0/tinyGS/wiki/Platformio).

## Configure the board
The first time the board boot it will generate an AP with the name: My TinyGS. Once connected to that network you should be prompted with a web panel to configure the basic parameters of your station. If that were not the case, you can access the web panel using a web browser and going to the url `192.168.4.1`.

<p float="left" align="center">
  <img src="images/config_ap.jpg" width="300" />
  <img src="images/config_wifimanager.jpg" width="270" /> 
</p>

For more information about the board configuration you can follow this link: https://github.com/G4lile0/tinyGS/wiki/Ground-Station-configuration