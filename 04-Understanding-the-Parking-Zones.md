Before moving on to the options and settings, it is important to understand how the application defines and uses 'parking zones'.

There are four parking zones defined as part of the parking process.

![Parking Zones](https://user-images.githubusercontent.com/55962781/202222293-be1a7c08-34b2-407a-80c0-8afb2db9a9dd.jpg)

(Note: You can define the color used for each zone in the settings, but for simplicity, I'll be using 'green', 'yellow' and 'red' to describe the zones).

### Wake Zone
This is the zone farthest away from the sensor and final parking location.  When the vehicle first enters the wake zone, the LEDs will wake up from standby/sleep mode and turn a solid color (green in my example).  This lets the driver know the system is now active and tracking the vehicle's approach.

### Active Zone
When the vehicle enters the active zone, the LEDs will switch to the active zone color (yellow) and begin applying the selected effect (e.g. LEDs begin to light up from the outside edges towards the center as the car gets closer to the parked zone).  See below for some notes on setting the size of the active and parked zones.  You can also see the currently available colors and effects in the Colors and Effects portion of this wiki.

### Parked Zone
As soon as the car enters the parked zone, all LEDs will turn solid (red here, but again, you specify the color).  This is the desired final parked spot for the vehicle.  Note that this should be a range, not an exact figure.  See the notes below on active and parked zone sizes.

### Backup Zone
If the driver pulls too far forward and enters the backup zone, all LEDs will begin to flash rapidly, warning the driver that they should back up the vehicle.  As soon as the vehicle leaves the backup zone and reenters the parked zone, the LEDs will quit flashing and again return to the parked zone solid color.

## Notes on setting zone sizes

While your particular parking situation will somewhat dictate how you define your zone, here are some general thoughts and recommendations:

**Active Zone**: You initial inclination might be to make the active zone as large as possible so that the parking effects begin sooner.  However, a larger active zone means less 'sensitivity' for each LED per distance traveled by the vehicle.

![Active Zone Size](https://user-images.githubusercontent.com/55962781/202228636-413f9eec-626f-49f7-821c-87ab696658a9.jpg)

The application takes the size of the active zone (found by subtracting the starting distance of the parked zone from the starting distance of the active zone) and divides it by the total number of LEDs available for indicators based on the chosen effect (effects such as Out-In and In-Out only have 1/2 the number of LEDs since both ends of the LED strip are used) to calculate an 'interval distance' to show the next LED or set of LEDs per distance travled.

For example, if you have a total of 24 LEDs and have defined an active zone that is 96" deep.  This means that a new LED will light up for each 4" traveled by the car.  However, if the active zone depth is reduced to 48", a new LED will light up for every 2" traveled by the car.  This greater sensitivity can be helpful as you approach the parked zone... especially if you have a narrow final parked zone.

The web settings page will let you experiment with distances of the zone before saving your settings, but you may decide that you don't want the active zone to begin until the vehicle has traveled about half of the distance between the wake zone and parked zone.  Just remember, the smaller the active zone, the more 'sensitive' the LEDs will be when applying the active zone effect.

**Parked Zone**: You should try to make the parked zone as large as possible while still maintaining an adequate desired final parking location.  While the TFMini sensor is pretty accurate, the driver parking the car may not be!  The distance can be impacted by the angle, or left to right distance of the car in orientation to the sensor.  This is most apparent if the front of the vehicle where the distance is being measured has some curve to it.

![Car_Curvature_Smaller](https://user-images.githubusercontent.com/55962781/202232099-62f9b87f-f55b-4cae-8c8a-892be81100cd.jpg)

As shown in the example above, a car can be parked the exact same distance from the wall, but have different parked distance readings due to the curved front end.  The car on the top has the front most portion of the car aligned with the sensor, while the car on the bottom has parked a little left of the sensor.  This means if your parked zone begins at 16", the car on the bottom must pull forward another inch to reach the parked zone.  For this reason, it is recommended that if your particular situation permits, you should make the parked zone size as wide as possible... a minimum of 6" is desirable if possible.  To set a 6" parked zone, you will set the starting distance value of the parked zone 6" greater than the starting distance of the backup zone.

And a few final notes about zone distances.  All distances in the web interface are entered in inches, but converted to millimeters for use by the application.  They are then converted back to distances for web display.  Due to limitations of the ESP8266 and floating point math, and due to rounding issues, it is possible that you can enter a decimal value for a distance (e.g 48.4") and when it is redisplayed the distanced displayed may change slightly (e.g. 48.3"), but the internal distance, in mm, doesn't change unless you update and save the actual value in the web interface.

**The maximum distance allowable for any zone is 192" and the minimum is 12".**

## Side Sensor (ESP32 Only)

Beginning with release 0.50 and ESP32 support, a new side sensor can be added for lateral guidance.  This works a bit differently from the front sensor so it is important to understand this difference when setting up and installing the side sensor.

**Only one side sensor is needed, but it may be placed on the right or left side of the vehicle's parking location.**  The diagram below shows both options, but you only need one.


![Image](https://github.com/user-attachments/assets/8195e825-3375-4599-b343-62bbbe8e2aa1)
_Image not to scale_


The side sensor is only 'active' when the system is active and a car is within the normal active zone.  As soon as the car enters the parked or wake zones, the side sensor is disabled.

Furthermore, the side sensor will only activate when the vehicle enters the field-of-view (FOV) of the sensor (shown as the green or blue triangle above). So placement of the sensor along a side wall may vary depending on where lateral guidance is most important for your situation.  As a general rule, you want the side sensor detection zone to be somewhere near the final parked zone.  But if your situation is that lateral guidance is more important earlier in the parking process, the sensor can be moved more towards the wake zone.  Some initial experimentation may be needed. 

The left/right distances will be 'opposite' depending upon the sensor situation.  Using the example diagram above and a right side sensor (blue triangle), a right distance of 10" and a left distance of 12" are specified.  If a vehicle moves outside these distanccs, then this will be reflected on the LEDs.

![Image](https://github.com/user-attachments/assets/f2395c4c-9f4d-44f0-a71e-61c5e26812fc)

When the vehicle is too close, then a number of LEDs on that side will rapidly flash (the number of LEDs is dependent on the total number of LEDS - it is approximately 15% of the total count).  In this case, this means the driver should steer away from the rapidly flashing LEDs.

![Image](https://github.com/user-attachments/assets/bf2a66a7-8b74-452d-8e79-dbe2c08c5c51)

Similarly, if the vehicle moves too far away from the side sensor, then the opposite end of the LEDs will light up, indicating the driver should steer _towards_ the sensor... or away from the flashing LEDs.

For a sensor on the opposite, or left side (as shown by the green triangle), the process works exactly the same but the left/right distances are reversed.

In summary:
- When the sensor is on the **RIGHT**, the right distance should be less than the left distance.  When the measured difference is _less_ than the right distance setting, the right LEDs will flash.  When the distance is _greater_ than the left distance setting, the left LEDs will flash.

- When the sensor is on the **LEFT**, the left distance should be less than the right distance.  When the measured distance is _less_ than the left distance setting, the left LEDs will flash.  When the distance is _greater_ than the right distance setting, the right LEDs will flash.

**IMPORTANT NOTE ON LEFT/RIGHT SETTINGS**

When discussing distances for the side sensor, left/right is currently relative based on where the first LED is located in your installation.  The default settings assume that the LEDs are wired on the left-hand side of the strip:

![Image](https://github.com/user-attachments/assets/f3f6acc7-8e1c-4964-8981-186d7b346e17)

The left/right distance settings assume the first LED/wiring is on the left-hand side of the LED strip.  If your installation has the wiring on the right-hand side of the LED strip, then you'll need to 'flip' the default LED wiring position via the main settings:

![Image](https://github.com/user-attachments/assets/dadb9ec3-d53b-4777-a100-e72f9678b26b)

Assure this setting matches your actual wiring.  If you've installed the strip vertically, then select "left" for bottom wiring and "right" for top wiring.  Currently this setting is only used for side sensing but may be used for additional features in later releases.

**Side Sensor Vertical Positioning**

Vertically, the side sensor should be located at a height of approximately the middle of the vehicle's doors, or at least higher than the bottom of the main car body.  Too low and it may end up reporting distance _under_ the car, between the tires.  Too high and might not return a distance until the cabin area of the vehicle enters the sensor's view.  Again, some experimentation may be needed.

**Side Sensor Cable/Wire Length**

Cable/wiring runs between the controller and side sensor of up to 10 feet (~3m) should work without issue.  However, for cable/wiring runs longer than this, voltage drop may result in a non-functioning sensor.  I2C boosters can be added to allow cable lengths of up to 100 ft (~30m) to work.  See the [blog article](https://resinchemtech.blogspot.com/2022/11/esp-parking-assistant.html) for info on adding boosters to your install for longer side sensor wiring runs.

### Additional Notes on the Side Sensor

To mimimize cost, a VL53L0X ToF (around $3) is used as the side sensor instead of the much more expensive TF-Mini (around $45).  As covered in the original video and blog, the VL53L0X offers a much more stable signal/better precision over something like the HC-SR04 ultrasonic sensor.

_If you wish to use a different sensor, then the source code will need to be modified and compiled into new firmware.  This is an exercise left to the reader!_  This repo will only maintain the code for a VL53L0X ToF side sensor.

Here are a few additional notes:

- Valid side sensor distances are 2" to 48" (50 - 1220 mm).  
    - If your vehicle's ideal lateral distance is more than 48" away from the sensor mounting location, you won't be able to use the side sensor option.
    - This is a limitation of the VL53L0X sensor and not the firmware.

- If you have a long cable run (> 10 ft or so), it may be necessary to add some sort of 3.3V signal booster (NOT a standard logic level shifter like you might use with LEDs as these convert the signal from 3.3V <-> 5V).  This is an example that I have implemented successfully: [SparkFun I2C signal extender](https://amzn.to/4jjWBrZ). 

- You may omit the side sensor completly, or disable it at any time via the settings page.

- **Side sensor is not available when using an ESP8266**

See the next section, [Using the Web Interface](https://github.com/Resinchem/ESP-Parking-Assistant/wiki/05-Using-the-Web-Interface) for more info on enabling/disabling or specifying settings for the side sensor.

