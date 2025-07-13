To access the web interface and create or make changes to the settings and options, enter the IP address of the controller in a browser.  If you do not know the IP address, use your router or other sources to find it.

### Current Limitations and Notices

The configuration and option changes are stored in a special configuration file on the ESP8266/ESP32 and loaded at boot time.  For a brand new controller, this file does not yet exist and one is created with default values.  For example, the number of LED pixels is set to 30.  If you have more pixels than that, you will notice that initially all your pixels are not lighting up.  For this reason, you **must** visit the settings and options web page, make the changes for your install and save your configuration as boot defaults before the system will function as expectled.  After the initial save and reboot, you can return and make additional changes or test different settings.

Changes or new features may be added in the future.  While I will attempt to keep the wiki updated with the latest changes, you should always check the release notes, which can be found in the releases section of this repository, for the lastest updates.

_Please be a bit patient waiting for a web page to load_.  Remember that the web server is running on an ESP board, and not a powerful web server, and the ESP is also running other processes at the same time.  Initial load of a web page may take a few seconds.  This is more pronounced on the ESP8266 than the ESP32.

Changes to the settings via the web interface are valid for the _current running session_ unless you check the box to save the current settings as the new boot defaults.  This allows you to experiment with different settings before saving them as the new defaults.  However, if the controller is restarted, loses power, etc. the default boot options will be loaded upon restart.  To permanently change the default boot options, assure you check the box.  The controller will reboot and the current settings will be saved as the new defaults.

### The Settings and Control Page

This is the primary web page for all the settings and options.  To access, simply enter the IP address of the controller (e.g. 192.168.1.180) in a web browser using a device on the same WiFi network.

![Image](https://github.com/user-attachments/assets/0cbf54bf-5b06-40fd-9066-7ec9a110ef3e)

The top of the page contains some handy information.  This includes the current firmware version, device name, WiFi network, MAC and IP Addresses, etc.  Note that the device name, WiFi network and maximum millamp setting are specified during the onboarding process.  If you wish to change any of these settings, you must reset the controller and onboard again (see below). 

Most of the other settings are self-explanatory and described on the web page itself, but I will cover each of them here.  Just remember that you can test any settings changes (except MQTT changes) by clicking the 'Update' button without the checking the 'boot defaults' box.

**Number of LEDs and LED Brightness**

![Image](https://github.com/user-attachments/assets/fd57a155-4fa7-4666-9f0b-e0da11c7755e)

_Number of Pixels_: Enter the _total_ number of LEDs in your install.  Due to limitations of the ESP8266, this value is limited to 100 pixels max.

_Active LED Brightness_:  Enter a value up to 255 indicating the brightness level of the LEDs when the system is in 'active' parking mode... in other words, when a car is detected and approaching.

_Standby LED Brightness_:  Enter a value from 0-255 to set the brightness of the standby pixels when the the system is in standby or sleep mode.  In sleep mode, the two outer most pixels will be lit in the color you select below, under LED colors.  If you wish to disable standby pixels, simply enter a brightness of 0.

_LED Wiring Connection_: Indicates whether the LED strip is wired on the left (bottom) or right (top) end.

![Image](https://github.com/user-attachments/assets/640812da-cd3b-4f3a-b3c3-18b5431dc672)

See the side sensor section in [Understanding the Parking Zones](https://github.com/Resinchem/ESP-Parking-Assistant/wiki/04-Understanding-the-Parking-Zones) for more info.

**Active Parking and Exit Times**

![22_WebMain_ParkTimes](https://user-images.githubusercontent.com/55962781/202246385-1da0abfa-9f39-4ee5-8ca3-2f68e3f26504.jpg)

_Active Park Time_:  The amount of time (in seconds) that a system remains active when an object first appears in any of the parking zones.  This should be set to a value that allows the driver ample time to park the vehicle.  Once the time expires, the system will enter standby/sleep mode and show the standy pixels (if enabled).  

_Active Exit Time_: The amount of time (in seconds) that the system remains active once no vehicle or object is detected in any parking zone.

**IMPORTANT: Additional Notes on Active and Exit Settings:**
The parking system will _only_ wake up from standby mode when a vehicle or object enters a parking zone (car detected) and there was nothing in the parking zones previously (no car detected).  This means that the system will not wake up when backing a car out of the parking spot (a car was already detected, so the system remains in sleep mode).  This might lead you to believe the system has quit responding when you are testing and the system goes into standby mode.  Once in standby mode, the system will not reawake until all zones have cleared and an object then reenters one of the zones.

Then, what's up with the exit time?  The exit time is used to put the system back into standby mode if an object briefly enters a parking zone, but then exits it again.  For example, if all zones are empty and you simply walk across the path of the sensor.  The system will detect an object an object and 'wake up'.  But if that object doesn't remain in the parking zone (returns to no car detected status), the system will return to sleep/standby mode after the exit time has expired.

The system is setup in this manner so that it doesn't wake up until all parking zones have been cleared and an object once again enters a parking zone.  Remember this during testing.  If the system goes into sleep mode, all zones must be cleared before the system will wake up again.  This includes your garage door if you set the wake zone distance too large and your garage door is within that zone.  The only exception is if you make a change to the settings, which will wake the system so that you can see any changes.  This is described further in the following section Testing and Saving Settings.

For this reason, you may wish to set the active park time to a higher value during initial setup and testing, then shorten it when ready to use the system.

**Parking Zone Distances**

![Image](https://github.com/user-attachments/assets/83d0e42c-9b1e-4389-943b-99810bf5cb55)

If you haven't read the wiki section on understanding the parking zones, it is highly recommended you do so before setting these distances.  The zone distances are a key component of how the system works and setting these incorrectly will likely result in unsatisfactory results in how your system operates.  The application supports a maximum distance of 192" (4980 mm) and a minimum of 12" (305 mm) for the zone settings.

![Parking Zones_small](https://user-images.githubusercontent.com/55962781/202267172-0622a4fa-8729-4892-8d1e-717428da5fe8.jpg)

_Unit of Measure_: Starting with release 0.41, You may select to display and enter your distances in inches or millimeters.  If you wish to change the unit of measure, you must click the 'update' button at the bottom of the page to switch the display and calculations to the new selection.  To make your unit of measure change permanent (after verifying the distances in the new units), check the box to save as new boot defaults and update the settings.  Note that this selection also alters the MQTT value output if you have MQTT enabled.

_Wake Distance_: The distance from the sensor to the outer edge of the wake zone.  Be sure to set this inside any permanent objects, such as your garage door, so that nothing is detected when a vehicle is not present.

_Active Distance_:  The distance from the sensor to the beginning of the active zone.  The LEDs will change color and start the approach effect when the vehicle first enters this zone.

_Parked Distance_: The distance to from the sensor to the start of the parked zone.  The front edge of the vehicle should rest in this zone when properly parked in the desired position.

_Backup Distance_:  The distance from the front of the sensor to the start of the backup zone.  If a vehicle reaches this zone, all LEDs will rapidly flash to indicate the vehicle should back up.

Again, see the wiki section on Understanding the Parking Zones for more information and recommendations on setting your zones.

### Calibration Mode

Beginning with release v0.52, a new calibration button is available for getting real-time data from the front, and if installed and enabled, the side sensor.  This can assist is determining final distances or to troubleshoot issues with sensor readings.

![Image](https://github.com/user-attachments/assets/2b90d86a-a0a6-40d3-9a39-ae04a83d972c)

When the calibration page is shown, the sensor distances will be updated once per second with raw values (raw values are reported in millimeters and converted to inches).  But note the additional information at the top of this page:

- Values of **9999/999** means that the measurement is out of range, or no object is detected within range of the sensor.  Move an object within the published range.
- A value of **Err** means no reading was received or the sensor returned an error code.
- **N/A** (side sensor only) means the sensor is not available or enabled.

The system does not function fully when in calibration mode so the LED display may be delayed or unreliable during calibration.  For this reason, you should close the calibration page or return to the main settings page when calibration is complete.

### Sensor Settings

![Image](https://github.com/user-attachments/assets/fe8fe6ae-2ced-4409-890a-6a18ce6f185a)

These settings are used to setup and adjust the system's sensor(s).  

_No Car Debounce_: If the system appears to randomly wake when a vehicle is parked, increase this debounce setting. A value of 5-10 is adequate in most cases, but can be increased to 25 cycles if necessary.  Do not set any higher than necessary to stop false triggers.

The remaining settings are only applicable if using an ESP32 and have installed the optional secondary side sensor. If you are using the ESP8266 version, then the following settings are replaced with:

![Image](https://github.com/user-attachments/assets/6cc66a11-0347-4cfd-a5be-f017e15d8f07)

_Secondary Side Sensor_: This is used to enable/disable the side sensor functionality.  If you have not installed a side sensor, leave this set to 'Disabled'.  But even if a side sensor is installed, you can toggle the feature off or on at any time with this setting.

_Side Sensor Position_: Indicate whether the side sensor is installed on the left or right side of the vehicle's parked position.  This is from the driver's perspective when facing forward.  In other words, when pulling forward, the sensor is either on the driver's side (left) or passenger side (right).

_Left/Right Distance_: The distances will vary based on whether the sensor is on the left or right and whether the LED strip is wired on the left or right.  See the discussion of the side sensor zone on the [Understanding the Parking Zones](https://github.com/Resinchem/ESP-Parking-Assistant/wiki/04-Understanding-the-Parking-Zones) wiki page to understand how to properly set these values for your situation.  Due to sensor limitations, side sensor distances must be between 2"-48" (50-1220 mm).

The Side Sensor indicators share the same LED color as the Backup Color of the primary sensor.  For lateral guidance functionality, the side sensor must be enabled, a sensor position selected and both distances must be non-zero.

**LED Colors and Active Zone Effect**

![24_WebColors_Effect](https://user-images.githubusercontent.com/55962781/202268993-bcd34664-c7c5-4cb7-9a0e-7533ef550d45.jpg)

Select the color to be used for each of the four parking zones, plus the LED stanby color (if enabled by setting a standby LED brightness greater than 0).  You may duplicate colors for different zones or select any value from the dropdown list for each zone.  Currently, only the colors provided in the dropdowns are available.  The application may be updated at some point to allow you to enter your own RGB color.

_Note: If using a side sensor for lateral guidance (ESP32 only - release v0.50 or later), then the lateral LED indicators will use the same color as the Backup Color_.

The Effect setting controls how the LEDs behave when the vehicle is in the active zone and approaching the parked zone.  Additional effects may be added in later versions.  You can see the list of available colors and examples/descriptions of the various effects in the wiki section on Colors and Effects.

### MQTT Settings

![Image](https://github.com/user-attachments/assets/8a9d70ed-09b2-4c88-ad6a-e9c29b37216c)

Use of MQTT is entirely optional and not required.  You **do not** need an MQTT broker for the system to function.  However, if you do have an MQTT broker and wish to use data from the parking assistant in your home automation system, you can enable it in this section.  Just enter your broker's IP address, port, user ID and password.

If you do not have an MQTT broker, or wish to disable MQTT at any point, just enter a Broker IP Address of ````0.0.0.0````.  All other values will be ignored when this is the IP address entered, so they may be set to any values or left blank.  See the important note below about changes to MQTT values however, as the changes will not go into effect until saved as boot defaults.

When enabled, the parking system will send a retained message of 'connected' to the topic ````stat/parkasst/mqtt```` when it successfully connects to your broker.  While other MQTT topics may be added in the future, the parking system currently publishes whether a car is detected or not (i.e. vehicle presence) and the current measured distance from the sensor.

_MQTT Topic_: The parking assistant will publish updates to the topic ```stat/``` plus whatever value you specify in this field.  However, note that the topic must be no more than 16 characters and can only contain numbers and letters (no spaces or symbols).  Errors may occur or you may not receive MQTT values if you enter an invalid topic.  By default, a topic of ```stat/parkasst``` is assigned.  But if you have more than one parking assistant that uses MQTT, each **must** have a unique topic or they will overwrite each other's data.

_Telemetry Period_: MQTT values are automatically published whenever the car presence state changes and when the system goes from active to sleep mode. When the system is idle or static, the entered telemetry period indicates how often, in seconds, the car detection and measured distance are updated and published to the broker.  There really isn't a reason to flood the broker with a bunch of messages when the system isn't really changing.  The period cannot be set any lower than once per minute (60 seconds) and the maximum allowable telemetry period is 10 minutes (600 seconds).  Use the calibration option described above if you need to see real-time data from the sensors.

See the wiki section on [MQTT and Home Assistant](https://github.com/Resinchem/ESP-Parking-Assistant/wiki/08-MQTT-and-Home-Assistant) for more details, including how to use the MQTT discovery feature to automatically add your device and entities to Home Assistant.

**IMPORTANT NOTE** - The MQTT settings are the only ones that require that you check the box and save the settings as boot defaults to take effect.  You cannot just 'test' the MQTT settings by leaving this box unchecked like all the other settings.  This is because the MQTT connection is made at boot time with values stored in the special configuration file.

### Testing and Saving Settings

![26_Save and Update_Small](https://user-images.githubusercontent.com/55962781/202275085-999c7597-f6b6-42f5-90d0-ddd2b2f3d0e3.jpg)

This was mentioned above, but you can test all settings (except MQTT) without saving them by leaving the checkbox unchecked and clicking the update button.  This is especially handy when testing or first setting up the system as you can adjust parking zone distances and try out different colors and effects without saving them and without needing to reboot the controller each time.

Each time you update the settings, the system will wake up (whether a vehicle is present or not) so that your can immediately see your changes.  If you have opted to save new boot settings, the reboot will occur before the system wakes up from standby.

Once you have the settings you are happy with, simply check the box to save the settings as the new boot defaults.  The controller will save your settings, reboot and the settings will now become the defaults and will always be reloaded whenever the system is restarted.

Regardless of whether you have the box checked or not, an updated settings page will be displayed when the new settings are accepted and applied to the parking system.

![Image](https://github.com/user-attachments/assets/6a2fb16f-0b4b-40a5-a5ca-00dc5fdb33d8)

If you did check the box to save the settings as the new boot defaults, an additional message will be displayed that the controller is about to reboot.  After a couple of seconds, the controller will reboot and restart with your new saved settings.  After that process completes (see the next wiki section on The Boot Process to determine when a boot is complete), you can return to the settings page to make further changes if desired.

### Controller Commands
There are also a few controller commands available on the settings page.

![Image](https://github.com/user-attachments/assets/bc69be44-c3cb-4295-9a9e-79b1196ba6f7)

**Restart**: This simply reboots the controller and reloads the last _saved_ settings values.  You can use this, for example, to 'wake' the controller even if a vehicle is present (although you can also do this with any settings change), as the system will remain active for the currently defined active wake period when it first boots and a vehicle (or other object) is detected in one of the parking zones.

_Note: You can also restart the controller by simply adding /restart to the IP address in your browser._  For example, if your controller's IP address is 192.168.1.123, going to ````192.168.1.123/restart```` in your browser will issue a restart/reboot command to the controller.

**Firmware Upgrade** This will take you to another web page where you can install a newer version of the firmware over-the-air (OTA) via the wifi connection.  See the wiki section on Performing Upgrades and Updates for more details.

**Arduino OTA** If you are modifying or compiling your own source code using the Arduino IDE, it is still possible to flash updates over-the-air. For this to work, the controller has to be placed in 'OTA Update' mode. Clicking this button will place the system in OTA Update mode so the new source code can be sent.

![Image](https://github.com/user-attachments/assets/13d68a34-f1a9-41c9-ac80-a0d683d57551)

The LEDs (if connected) will show alternating red/green LEDs when in this state.  If no connection is established within approximately 20 seconds, the controller will return to normal operation. See the [Performing Updates and Upgrades](https://github.com/Resinchem/ESP-Parking-Assistant/wiki/09-Performing-Updates-and-Upgrades) section of the wiki for more details on making code changes and using the Arduino IDE.

**RESET ALL** Only use this option if you wish to clear **ALL** setting, including WiFi.  This is much like a 'factory reset'. You must use this process if you wish to change the parking assistant's device name, WiFi settings or the maximum milliamp setting.  If you do reset the controller, you must complete the onboarding again with your phone or other device, as described in [First Time Setup](https://github.com/Resinchem/ESP-Parking-Assistant/wiki/03-First-Time-Setup).  This will give you the option to supply a new device name. You must also reenter all other settings and options on the settings and options web page.  You would normally only do this if you need to update or change the wifi settings, the device name or switch to a different sized power supply.

