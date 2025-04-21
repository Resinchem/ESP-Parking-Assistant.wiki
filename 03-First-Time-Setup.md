The following process needs to be completed after initial firmware installation or anytime the controller is reset from the web interface.

To complete this step, you will need your WiFi information, the total number of LEDs used in your build and the size (amps) of your power supply.  The onboarding process can be completed with a standalone ESP or with the completed controller.

### Joining the Parking Assistant Hotspot
When the board is powered up for the first time after installation, or the reset command has been issued, the board will broadcast a local access point called 'ESP_ParkingAsst'.

![Image](https://github.com/user-attachments/assets/0a35f456-351a-423f-8720-53048a7a1c14)

(If you do not see this hotspot after a minute or so, look for one called ESP-xxxxxx as this may be the hotpost broadcast instead).

Use your phone, tablet or laptop to connect to this local AP.  If asked if you want to stay connected to this network, select YES.  Your device may also prompt you to log into this network, which will open a browser and take you to inital setup page.  If this doesn't happen, open a browser and enter ````192.168.4.1```` in the browser's address bar.

### The Onboarding Form

_Note: The screen shots below show the new onboarding process introduced in release v0.50.  If using an earlier version, the form may look different, but the field values/meanings are the same._

**WiFi Information**

![Image](https://github.com/user-attachments/assets/79c10058-6dd3-44f5-af9a-6beab57fc1de)

The first step is to join the controller to your wifi network.  The parking assistant _does not_ require Internet connectivity, but it must be on a WiFi network so that the settings page can be reached after onboarding.  

Enter your desired WiFi network name (SSID) and password.  These are **case-sensitive** so assure the values entered here match your WiFi credentials.

### Device Name 

![Image](https://github.com/user-attachments/assets/f34501b2-d512-41c5-bac8-45228479d24d)

The device name is used for multiple purposes.  Not only does it help you identify a particular system if you have more than one parking assistant installed, it is also used to create the Wifi Hostname, the OTA Hostname and the MQTT Client name (if MQTT is enabled).  For this reason, each device installed on your network should have a unique name.  

The device name cannot be more than 16 characters in length and should only consist of letters and numbers (A-Z, a-z, 0-9) but you may also include an underscore or hyphen.  Do not include spaces or any other symbols.  Unexpected results may occur, or the system may not function properly if you do not follow these rules.

If you are upgrading your system from a version prior to v0.41, a default device name of ```parkasst``` will be created.  If you wish to change this name, you must reset your controller from the web interface.

### Max Milliamps

![Image](https://github.com/user-attachments/assets/e43de010-c2bf-45e4-86ec-8e3ffed4169e)

As a safety precaution, the firmware will attempt to limit the current draw of the LED strip so that it does not exceed the rated max of the power supply and/or other components in the controller.  You should enter a value here equal to no more than 80% of the peak rated maximum amps of the power supply.

For example, if using a 5V 10A power supply, then a value of 8000 or less should be entered here:

```
10A = 10,000 mA
10,000 mA x 80% = 8,000 mA
```
After you have entered all values, tap the 'Submit'' button.  Your values are written to the controller and the following screen will display if successful:

![Image](https://github.com/user-attachments/assets/07046060-4ba4-45be-9c5d-8af5b819520a)


At this point, the controller will reboot and attempt to join your wifi network.  If successful, the blue LED on the ESP board (if present) will illuminate and remain lit. In addition, if the controller is connected to the LED strip, the LEDs will also briefly turn blue to indicate a successful WiFi connection.  If the connection fails, it will once again broadcast the hotspot network.  Rejoin this network, carefully check that your wifi network password was entered correctly and try again.

### Obtaining the IP Address

You may need to use your router or other options to find the IP address of the controller once it is on your wifi.  The controller will use the unique device name you entered as the wifi hostname, but this may or may not be recognized by your router.  You can use the MAC address to assist if you captured it during the installation. 

![08_Router_IPAddress_annotated](https://user-images.githubusercontent.com/55962781/205656002-421ed80c-59f2-4dd5-bf2d-8bf679804d17.jpg)


If you need to later join a different wifi network or wish to change the device name, you can use the IP address to access the web interface and reset the controller and return to the above form. See [Using the Web Interface](https://github.com/Resinchem/ESP-Parking-Assistant/wiki/05-Using-the-Web-Interface) in the wiki.  Because the settings and options are writting into a special configuration file on the ESP board, defaults are used to initially create this file and likely won't match your system (e.g. number of LEDs).  You should visit this page and configure your system to match your installation.