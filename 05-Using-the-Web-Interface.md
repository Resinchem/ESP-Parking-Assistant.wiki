To access the web interface and create or make changes to the settings and options, enter the IP address of the controller in a browser.  If you do not know the IP address, use your router or other sources to find it.

### Current Limitations and Notices

The configuration and option changes are stored in a special configuration file on the ESP8266 and loaded at boot time.  For a brand new controller, this file does not yet exist and one is created with default values.  For example, the number of LED pixels is set to 30.  If you have more pixels than that, you will notice that initially all your pixels are not lighting up.  For this reason, you **must** visit the settings and options web page, make the changes for your install and save your configuration as boot defaults before the system will function as expectled.  After the initial save and reboot, you can return and make additional changes or test different settings.

Changes or new features may be added in the future.  While I will attempt to keep the wiki updated with the latest changes, you should always check the release notes, which can be found in the releases section of this repository, for the lastest updates.

_Please be a bit patient waiting for a web page to load_.  Remember that the web server is running on an ESP8266, and not a powerful web server, and the ESP8266 is also running other processes at the same time.  Initial load of a web page may take a few seconds.

Changes to the settings via the web interface are valid for the _current running session_ unless you check the box to save the current settings as the new boot defaults.  This allows you to experiment with different settings before saving them as the new defaults.  However, if the controller is restarted, loses power, etc. the default boot options will be loaded upon restart.  To permanently change the default boot options, assure you check the box.  The controller will reboot and the current settings will be saved as the new defaults.

### The Settings and Control Page

This is the primary web page for all the settings and options.  To access, simply enter the IP address of the controller (e.g. 192.168.1.123) in a web browser using a device on the same WiFi network.

![20_WebMain_Overview](https://user-images.githubusercontent.com/55962781/205735826-5eda7aa8-4f65-4440-9f0d-5bb51f3cad8a.jpg)

The device name you specified (or the default if you upgraded) is shown in parentheses at the top of the page.  If you wish to change the device name, you must reset the controller (see below). Most of the settings are self-explanatory and described on the page itself, but I will cover each of them here.  Just remember that you can test any settings changes (except MQTT changes) by clicking the 'Update' button without the checking the 'boot defaults' box.

**Number of LEDs and LED Brightness**

![20_WebMain_NumLEDsBrightness_Smaller](https://user-images.githubusercontent.com/55962781/202245173-01c6d0a4-0ee0-4b23-8639-6f3b37f3633d.jpg)

Number of Pixels: Enter the _total_ number of LEDs in your install.  Due to limitations of the ESP, this value is limited to 100 pixels max.

Active LED Brightness:  Enter a value up to 255 indicating the brightness level of the LEDs when the system is in 'active' parking mode... in other words, when a car is detected and approaching.

Standby LED Brightness:  Enter a value from 0-255 to set the brightness of the standby pixels when the the system is in standby or sleep mode.  In sleep mode, the two outer most pixels will be lit in the color you select below, under LED colors.  If you wish to disable standby pixels, simply enter a brightness of 0.

**Active Parking and Exit Times**

![22_WebMain_ParkTimes](https://user-images.githubusercontent.com/55962781/202246385-1da0abfa-9f39-4ee5-8ca3-2f68e3f26504.jpg)

Active Time:  The amount of time (in seconds) that a system remains active when an object first appears in any of the parking zones.  This should be set to a value that allows the driver ample time to park the vehicle.  Once the time expires, the system will enter standby/sleep mode and show the standy pixels (if enabled).  

Exit Time: The amount of time (in seconds) that the system remains active once no vehicle or object is detected in any parking zone.

**IMPORTANT: Additional Notes on Active and Exit Settings:**
The parking system will _only_ wake up from standby mode when a vehicle or object enters a parking zone (car detected) and there was nothing in the parking zones previously (no car detected).  This means that the system will not wake up when backing a car out of the parking spot (a car was already detected, so the system remains in sleep mode).  This might lead you to believe the system has quit responding when you are testing and the system goes into standby mode.  Once in standby mode, the system will no reawake until all zones have cleared and an object then reenters one of the zones.

Then, what's up with the exit time?  The exit time is used to put the system back into standby mode if an object briefly enters a parking zone, but then exits it again.  For example, if all zones are empty and you simply walk across the path of the sensor.  The system will detect an object an object and 'wake up'.  But if that object doesn't remain in the parking zone (returns to no car detected status), the system will return to sleep/standby mode after the exit time has expired.

The system is setup in this manner so that it doesn't wake up until all parking zones have been cleared and an object once again enters a parking zone.  Remember this during testing.  If the system goes into sleep mode, all zones must be cleared before the system will wake up again.  This includes your garage door if you set the wake zone distance too large and your garage door is within that zone.  The only exception is if you make a change to the settings, which will wake the system so that you can see any changes.  This is described further in the following section Testing and Saving Settings.

For this reason, you may wish to set the active park time to a higher value during initial setup and testing, then shorten it when ready to use the system.

**Parking Zone Distances**

![23_WebParkDistances](https://user-images.githubusercontent.com/55962781/205737169-ccf08b74-3afc-4759-9d8d-e56952ce626e.jpg)

If you haven't read the wiki section on understanding the parking zones, it is highly recommended you do so before setting these distances.  The zone distances are a key component of how the system works and setting these incorrectly will likely result in unsatisfactory results in how your system operates.  The application supports a maximum distance of 192" (4980 mm) and a minimum of 12" (305 mm) for the zone settings.

![Parking Zones_small](https://user-images.githubusercontent.com/55962781/202267172-0622a4fa-8729-4892-8d1e-717428da5fe8.jpg)

Unit of Measure: Starting with release 0.41, You may select to display and enter your distances in inches or millimeters.  If you wish to change the unit of measure, you must click the 'update' button at the bottom of the page to switch the display and calculations to the new selection.  To make your unit of measure change permanent (after verifying the distances in the new units), check the box to save as new boot defaults and update the settings.  Note that this selection also alters the MQTT value output if you have MQTT enabled.

Wake Distance: The distance from the sensor to the outer edge of the wake zone.  Be sure to set this inside any permanent objects, such as your garage door, so that nothing is detected when a vehicle is not present.

Active Distance:  The distance from the sensor to the beginning of the active zone.  The LEDs will change color and start the approach effect when the vehicle first enters this zone.

Parked Distance: The distance to from the sensor to the start of the parked zone.  The front edge of the vehicle should rest in this zone when properly parked in the desired position.

Backup Distance:  The distance from the front of the sensor to the start of the backup zone.  If a vehicle reaches this zone, all LEDs will rapidly flash to indicate the vehicle should back up.

Again, see the wiki section on Understanding the Parking Zones for more information and recommendations on setting your zones.

**LED Colors and Active Zone Effect**

![24_WebColors_Effect](https://user-images.githubusercontent.com/55962781/202268993-bcd34664-c7c5-4cb7-9a0e-7533ef550d45.jpg)

Select the color to be used for each of the four parking zones, plus the LED stanby color (if enabled by setting a standby LED brightness greater than 0).  You may duplicate colors for different zones or select any value from the dropdown list for each zone.  Currently, only the colors provided in the dropdowns are available.  The application may be updated at some point to allow you to enter your own RGB color.

The Effect setting controls how the LEDs behave when the vehicle is in the active zone and approaching the parked zone.  Additional effects may be added in later versions.  You can see the list of available colors and examples/descriptions of the various effects in the wiki section on Colors and Effects.

### MQTT Settings

![25_MQTT](https://user-images.githubusercontent.com/55962781/205738867-57cc52ae-59ce-43ed-a3f6-6428e37a53ad.jpg)

Use of MQTT is entirely optional and not required.  You **do not** need an MQTT broker for the system to function.  However, if you do have an MQTT broker and wish to use data from the parking assistant in your home automation system, you can enable it in this section.  Just enter your broker's IP address, port, user ID and password.

If you do not have an MQTT broker, or wish to disable MQTT at any point, just enter a Broker IP Address of ````0.0.0.0````.  All other values will be ignored when this is the IP address entered, so they may be set to any values or left blank.  See the important note below about changes to MQTT values however, as the changes will not go into effect until saved as boot defaults.

When enabled, the parking system will send a retained message of 'connected' to the topic ````stat/parkasst/mqtt```` when it successfully connects to your broker.  While other MQTT topics may be added in the future, the parking system currently publishes whether a car is detected or not (i.e. vehicle presence) and the current measured distance from the sensor.

MQTT Topic: The parking assistant will publish updates to the topic ```stat/``` plus whatever value you specify in this field.  However, note that the topic must be no more than 16 characters and can only contain numbers and letters (no spaces or symbols).  Errors may occur or you may not receive MQTT values if you enter an invalid topic.  By default, a topic of ```stat/parkasst``` is assigned.  But if you have more than one parking assistant that uses MQTT, each **must** have a unique topic or they will overwrite each other's data.

Telemetry Period:  The indicates how often, in seconds, the car detection and measured distance are updated and published to the broker.  Due to limitations of the ESP8266, this cannot be set any lower than once per minute (60 seconds).  The maximum allowable telemetry period is 10 minutes (600 seconds).

See the wiki section on [MQTT and Home Assistant](https://github.com/Resinchem/ESP-Parking-Assistant/wiki/08-MQTT-and-Home-Assistant) for more details, including how to use the MQTT discovery feature to automatically add your device and entities to Home Assistant.

**IMPORTANT NOTE** - The MQTT settings are the only ones that require that you check the box and save the settings as boot defaults to take effect.  You cannot just 'test' the MQTT settings by leaving this box unchecked like all the other settings.  This is because the MQTT connection is made at boot time with values stored in the special configuration file.

### Testing and Saving Settings

![26_Save and Update_Small](https://user-images.githubusercontent.com/55962781/202275085-999c7597-f6b6-42f5-90d0-ddd2b2f3d0e3.jpg)

This was mentioned above, but you can test all settings (except MQTT) without saving them by leaving the checkbox unchecked and clicking the update button.  This is especially handy when testing or first setting up the system as you can adjust parking zone distances and try out different colors and effects without saving them and without needing to reboot the controller each time.

Each time you update the settings, the system will wake up (whether a vehicle is present or not) so that your can immediately see your changes.  If you have opted to save new boot settings, the reboot will occur before the system wakes up from standby.

Once you have the settings you are happy with, simply check the box to save the settings as the new boot defaults.  The controller will save your settings, reboot and the settings will now become the defaults and will always be reloaded whenever the system is restarted.

Regardless of whether you have the box checked or not, an updated settings page will be displayed when the new settings are accepted and applied to the parking system.

![26a_SettingsUpdated_Small](https://user-images.githubusercontent.com/55962781/202279683-6222b32b-f5e3-4770-9e96-d7ed1fb744a4.jpg)

If you did check the box to save the settings as the new boot defaults, an additional message will be displayed that the controller is about to reboot.  After a couple of seconds, the controller will reboot and restart with your new saved settings.  After that process completes (see the next wiki section on The Boot Process to determine when a boot is complete), you can return to the settings page to make further changes if desired.

### Controller Commands
There are also a few controller commands available on the settings page.

![27_ControllerCommands_Small](https://user-images.githubusercontent.com/55962781/202280204-e8e93a9e-0266-4901-8529-d6bec485830f.jpg)

**Restart**: This simply reboots the controller and reloads the last _saved_ settings values.  You can use this, for example, to 'wake' the controller even if a vehicle is present (although you can also do this with any settings change), as the system will remain active for the currently defined active wake period when it first boots and a vehicle (or other object) is detected in one of the parking zones.

_Note: You can also restart the controller by simply adding /restart to the IP address in your browser._  For example, if your controller's IP address is 192.168.1.123, going to ````192.168.1.123/restart```` in your browser will issue a restart/reboot command to the controller.

**RESET ALL** Only use this option if you wish to clear **ALL** setting, including WiFi.  You must use this process if you wish to change the parking assistant's device name.  If you reset the controller, you must complete the onboarding again with your phone or other device, as described in First Time Setup.  This will give you the option to supply a new device name. You must also reenter all other settings and options on the settings and options web page.  You would normally only do this if you need to update or change the wifi settings or the device name for the controller.

**Firmware Upgrade** This will take you to another web page where you can update a newer version of the firmware over-the-air (OTA) via the wifi connection.  See the wiki section on Performing Upgrades and Updates for more details.

The current firmware version is also shown at the very bottom of this page.