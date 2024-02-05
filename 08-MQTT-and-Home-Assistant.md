MQTT is entirely optional and not required for use of the parking assistant. However, if you do have an MQTT broker and a home automation system that can also communicate with the broker (like Home Assistant), you can use the parking system as a vehicle presense sensor and can also utilize the current measured distance in your automations.

MQTT is somewhat limited at this point, but additional features may be added based on feedback and example use cases.

Setup of MQTT is covered in the Using the Web Interface section of the wiki, but if you've used MQTT in other applications, it should be pretty self-explanatory.

![25_MQTT](https://user-images.githubusercontent.com/55962781/205738867-57cc52ae-59ce-43ed-a3f6-6428e37a53ad.jpg)

**Entering a topic**: All messages will be published with a topic prefix of ```stat/``` and the topic value you enter.  The topic you enter must be 16 alphanumeric characters or less.  Do not include spaces or symbols.  Each parking assistant device that you have connected to MQTT must have a unique topic defined or they will overwrite each other's data.

Just remember that any changes to these settings require that you save the settings as new boot defaults and reboot the server, as described on the settings page.

Currently, the application published messages on the following topics:

Topic|Payload|Values/Notes
-----|-------|------------
````stat/your_topic/mqtt````|connected|Only published at boot time and shows a successful connection to broker.
````stat/your_topic/cardetected````| 0 or 1| 0 if no car (or object) detected in any parking zone, 1 otherwise
````stat/your_topic/parkdistance````| nnnn.n | Current measurement from the TFMini sensor.  In millimeters if you selected millimeters as the unit of measure for distances on the web settings page, inches otherwise (see following note).

All messages are published with the retain flag set to true.

**Note on reported distance**: Starting with version 0.42, an MQTT distance of 200" (or 5080 mm) will be published if an out-of-range measurement is returned from the TFMini.  This is done to distinguish between an error (generally returned with a distance of 60,000+) and a simply out-of-range condition, such as when a car or no object is in range.  If you see an MQTT reported distance value of greater than 50000 published (whether using inches or millimeters), then it means that the TFMini is reporting an error condition instead of an actual measurement.

As of the current version, there are no MQTT commands to topics that can be issued to control the parking assistant.  I haven't come up with a good use case for this (yet).  Setting must be entered via the web interface to be saved to the configuration file upon a reboot, so MQTT commands to update any settings would be practically meaningless.  I suppose there may be a desire to use MQTT to turn the LEDs on/off and I may consider implementing that in some future release.  But the current code is close to maxing out what the ESP8266 can handle, so any significant increase in features will like also involve a port to ESP32.

This is also why the telemetry period (how often the controller updates the MQTT values) has a minimum value of 60 seconds.  

If you are a Home Assistant user, the /examples folder of this repository has a few examples of setting up MQTT sensors in Home Assistant that you can use on dashboards or in your automations.