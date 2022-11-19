The following process needs to be completed after initial firmware installation or anytime the controller is reset from the web interface.

**Note: Currently, you must connected the TFMini to the microcontroller before the controller will boot and begin broadcasting a hotspot.**

If you haven't yet built your parking assistant, you can temporarily connect the TFMini to the ESP8266 via Dupont jumpers, breadboard, etc.  For wiring and build instructions, please see the written [blog article](https://resinchemtech.blogspot.com/2022/11/esp-parking-assistant.html). If you do not connect the TFMini, the board will simply wait for a serial connection and will not finish the setup process (this will hopefully change in a later release).

### Joining the Parking Assistant Hotspot
When the board is powered up for the first time after installation, or the reset command has been issued, the board will broadcast a local access point called 'ESP_ParkingAsst'.

![05_PhoneSelect Hotspot_annotated](https://user-images.githubusercontent.com/55962781/202213332-e0aa60ce-2590-46a4-8ac5-32c20921144f.jpg)

(If you do not see this hotspot after a minute or so, look for one called ESP-xxxxxx as this may be the hotpost broadcast instead).

Use your phone, tablet or laptop to connect to this local AP.  If asked if you want to stay connected to this network, select YES.  Your device may also prompt you to log into this network, which will open a browser and take you to inital setup page.  If this doesn't happen, open a browser and enter ````192.168.4.1```` in the browser's address bar.

### The Settings and Option Screens

![06_Phone_ConfigureScreen1_annotated](https://user-images.githubusercontent.com/55962781/202215386-ac273e09-d7a4-4f8b-9649-7285a1af2aeb.jpg)

The first step is to join the controller to your wifi network.  You may select the first option (Configure Wifi) which will perform a scan of all wifi networks in the area.  This could take up to 30-60 seconds, so be patient.  If you want to skip the scan and enter your wifi SSID manually, select the second option (Configure Wifi no scan). 

![07_Phone_ConfgureScreen2_annotated](https://user-images.githubusercontent.com/55962781/202215792-db5f0403-5fce-4c04-a0ec-86ef5448fc92.jpg)

If you selected the scan option, all visible wifi networks will displayed.  Simply tap the desired network.  Otherwise, manually enter your wifi's name (SSID), then enter the wifi password.

Enter an initial number of LEDs for your install.  This can later be changed in the web interface, but you must enter an initial value here.  *Note that the maximum number of LEDs supported by the application is 100, so enter a number equal to or lower than 100.*

After you have entered all values, tap the save button.  Your values are written to the controller and the following screen will display if successful:

![SETUP-PICTURE04_cropped](https://user-images.githubusercontent.com/55962781/145701362-e5ca9581-3a1a-4703-8520-807c2fe5c251.jpg)

At this point, the controller will reboot and attempt to join your wifi network.  If it fails, it will once again broadcast the hotspot network.  Rejoin this network, carefully check that your wifi network password was entered correctly and try again.

You may need to use your router or other options to find the IP address of the controller once it is on your wifi.  The controller will use a hostname of  ESP_ParkAsst, but this may or may not be recognized by your router.  You can use the MAC address to assist if your captured it during the installation. 

![08_Router_IPAddress](https://user-images.githubusercontent.com/55962781/202220365-d0016411-3c31-45d8-b09d-69f3086cd398.jpg)


If you need to later join a different wifi network, you can use the IP address to access the web interface and reset the controller and return to the above form. See [Using the Web Interface](https://github.com/Resinchem/ESP-Parking-Assistant/wiki/05-Using-the-Web-Interface) in the wiki.  Because the settings and options are writting into a special configuration file on the ESP8266, you must visit and complete the settings web page at least once to create the configuration file before the parking system will work and show any LEDs.