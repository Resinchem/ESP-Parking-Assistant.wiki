Since there isn't any sort of display other then the LEDs themselves, the LEDs are used to provide some information regarding the boot up process when power is first applied, or when the controller is rebooted for any reason.

You must have completed the onboarding process and saved at least some initial boot settings via the web interface before this boot process will be shown.

### Boot Process is Complete

![boot_Cropped](https://user-images.githubusercontent.com/55962781/202853459-741a9741-7834-4fba-b61c-c9e3600bf452.png)

Once the primary boot process has completed successfully, all LEDs will light up in blue for approximately 2 seconds at specified active LED brightness.  A successful boot means the controller has read and loaded your settings configuration file, connected to Wifi, connected to your MQTT broker (if enabled in settings) and started the web server.

If you do not see the solid blue lights after 15-30 seconds, try recycling the power.  If you still do not get an indication of a successful boot, try accessing the web settings page.  If the web server is running, then it is likely the problem may be with your settings or your connection to the LEDs from the controller.  Check both of these carefully.

### OTA Updates are enabled

![OTAUpdate_Cropped](https://user-images.githubusercontent.com/55962781/202853242-3d27ec36-029d-4d1d-89b1-e72b6765daa6.png)

After the boot process completes, the LEDs will turn an alternating red and green for about another 2 seconds.  This shows that over-the-air (OTA) updates are enabled.  OTA updates are used to apply firmware upgrades, or to do manual updates from an IDE, via WiFi.  This same pattern is shown during any active updates, but during the boot process, they are only lit for a couple of seconds to show that this feature is active and enabled.

### After the boot process

Once both the boot and OTA processes are complete, what is displayed next depends on whether the system detects an vehicle (or other object) in any of the parking zones.  If an object is detected, the LEDs will show whatever color (or color and effect if the object is in the active zone) you have defined for that particular zone.  The system will remain active for the time specified in the 'Park Time' setting.

If no vehicle or object is detected in any parking zone, then the system will go into standby/sleep mode after the specified exit time has elapses.

![StandBy_Cropped](https://user-images.githubusercontent.com/55962781/202853486-6eea8b5e-3031-440b-b9d5-dff407a1aaa0.png)

Standby LEDs will only be shown if enable in setting by specifying a standby brightness of greater than zero.  Otherwise, all pixels will simply be turned off.