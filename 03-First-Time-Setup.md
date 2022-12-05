The following process needs to be completed after initial firmware installation or anytime the controller is reset from the web interface.

**Note: Currently, you must connected the TFMini to the microcontroller before the controller will boot and begin broadcasting a hotspot.**

If you haven't yet built your parking assistant, you can temporarily connect the TFMini to the ESP8266 via Dupont jumpers, breadboard, etc.  For wiring and build instructions, please see the written [blog article](https://resinchemtech.blogspot.com/2022/11/esp-parking-assistant.html). If you do not connect the TFMini, the board will simply wait for a serial connection and will not finish the setup process (this will hopefully change in a later release).

### Joining the Parking Assistant Hotspot
When the board is powered up for the first time after installation, or the reset command has been issued, the board will broadcast a local access point called 'ESP_ParkingAsst'.

![05_PhoneSelect Hotspot_annotated](https://user-images.githubusercontent.com/55962781/202213332-e0aa60ce-2590-46a4-8ac5-32c20921144f.jpg)

(If you do not see this hotspot after a minute or so, look for one called ESP-xxxxxx as this may be the hotpost broadcast instead).

Use your phone, tablet or laptop to connect to this local AP.  If asked if you want to stay connected to this network, select YES.  Your device may also prompt you to log into this network, which will open a browser and take you to inital setup page.  If this doesn't happen, open a browser and enter ````192.168.4.1```` in the browser's address bar.

### The Settings and Option Screens

![06_Phone_ConfigureScreen1_annotated](https://user-images.githubusercontent.com/55962781/205647573-efd295f3-892e-4a82-a8c9-3611d85a4587.jpg)

The first step is to join the controller to your wifi network.  You may select the first option (Configure Wifi) which will perform a scan of all wifi networks in the area.  This could take up to 30-60 seconds, so be patient.  If you want to skip the scan and enter your wifi SSID manually, select the second option (Configure Wifi no scan). 

![07_Phone_ConfigureScreen2_annotated](https://user-images.githubusercontent.com/55962781/205647671-5bdd4044-8d21-4992-a0a5-212b3240412f.jpg)

If you selected the scan option, all visible wifi networks will displayed.  Simply tap the desired network.  Otherwise, manually enter your wifi's name (SSID), then enter the wifi password.

Scroll down and enter a unique device name for this parking assistant installation.

![07_Phone_ConfigureScreen3_annotated](https://user-images.githubusercontent.com/55962781/205648198-e1ec9237-f3d1-4a04-b778-6b4169f72129.jpg)

### Device Names 
The device name is used for multiple purposes.  Not only does it help you identify a particular system if you have more than one parking assistant installed, it is also used to create the Wifi Hostname, the OTA Hostname and the MQTT Client name (if MQTT is enabled).  For this reason, each device installed on your network should have a unique name.  

The device name cannot be more than 16 characters in length and should only consist of letters and numbers (A-Z, a-z, 0-9).  Do not include spaces or any symbols.  Unexpected results may occur, or the system may not function properly if you do not follow these rules.

If you are upgrading your system from a version prior to v0.41, a default device name of ```parkasst``` will be created.  If you wish to change this name, you must reset your controller from the web interface.

After you have entered all values, tap the save button.  Your values are written to the controller and the following screen will display if successful:

![07_Phone_ConfigureScreen4_annotated](https://user-images.githubusercontent.com/55962781/205653787-9b49eac0-a43f-4a46-9e2e-6bbad22b9010.jpg)


At this point, the controller will reboot and attempt to join your wifi network.  If it fails, it will once again broadcast the hotspot network.  Rejoin this network, carefully check that your wifi network password was entered correctly and try again.

You may need to use your router or other options to find the IP address of the controller once it is on your wifi.  The controller will use the unique device name you entered as the wifi hostname, but this may or may not be recognized by your router.  You can use the MAC address to assist if you captured it during the installation. 

![08_Router_IPAddress_annotated](https://user-images.githubusercontent.com/55962781/205656002-421ed80c-59f2-4dd5-bf2d-8bf679804d17.jpg)


If you need to later join a different wifi network or wish to change the device name, you can use the IP address to access the web interface and reset the controller and return to the above form. See [Using the Web Interface](https://github.com/Resinchem/ESP-Parking-Assistant/wiki/05-Using-the-Web-Interface) in the wiki.  Because the settings and options are writting into a special configuration file on the ESP8266, defaults are used to initially create this file and likely won't match your system (e.g. number of LEDs).  You should visit this page and configure your system to match your installation.