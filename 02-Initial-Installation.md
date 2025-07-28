**Please follow these steps for a successful installation**

Note that these steps only have to be done once for a new controller.  After this initial upgrade, all future firmware upgrades can be loaded over-the-air (OTA) via the web interface.

### Requirements
_Support for the ESP8266 ended with release v0.51.  Beginning with v0.52, only the ESP32 is supported._
* An ESP8266 (v0.51 or earlier) or ESP32 development board (v0.52+) with at least 4 MB of flash.  The ESP8266 Wemos D1 Mini or the ESP32 Mini are recommended and have been the most extensively tested. See the notes below on other boards.
* A USB-to-micro USB data cable.
* Flashing software suitable for your computer's operating system.
* **A downloaded copy of the latest .bin file from [this repository's releases](https://github.com/Resinchem/ESP-Parking-Assistant/releases)** for your board type (e.g. ParkingAsst_ESP8266_vx.xx.bin or ParkingAsst_ESP32_vx.xx.bin).

**Notes on other ESP8266/ESP32 boards**

The firmware was compiled using the generic ESP8266 and the ESP32 Dev modules. Most common ESP8266 or ESP32 development boards, such as a NodeMCU _should_ work but have not been tested.  ESP32 variants, such as the 'S-series' or 'C-series', have not been tested, but recompilation with a different board type and/or code changes may be required.  This is left to the reader if support for other boards is needed.

&ast;_Note:  It has been confirmed that the ESP8266 firmware versions do not work properly with the newer D1-Mini v4 (with USB-C).  Work on a fix is in under investigation, but until a fix is released to address the issue, you must use the older D1-Mini v3 (with microUSB)._

For flashing, I recommend [ESPHome Flasher](https://github.com/esphome/esphome-flasher) (Windows, Mac, Linux) as it has been reported as the most reliable option for this project.  But [NodeMCU PyFlasher](https://github.com/marcelstoer/nodemcu-pyflasher) (Windows or Mac) is an alternative option as well.

Neither of the above require installation.  Just go to the releases, download the executable file for your operating system and launch.  

_** You CANNOT use [newer the web-based ESPHome flasher](https://web.esphome.io/) as this online utility prepares a board for an ESPHome configuration and will not work with the Arduino sketch.  This is NOT the same as the ESPHome flasher desktop  utility.  Please use one of the two desktop utilities for the best results._


### Installation Steps

**If you have already built your parking assistant, assure that you remove any external 5V power source from your controller before proceeding.  NEVER connct a controller to both external power and USB at the same time.  Doing so may destroy your controller and could also damage your PC!**

Launch the flashing software (ESPHome Flasher shown here, but both are nearly identical except NodeMCU PyFlasher has a few extra options).  Do not plug in the controller yet.

At the top of the window, drop down the box to see if any COM ports are listed.  Note the ones that are listed.

![Image](https://github.com/user-attachments/assets/c5ea698c-36e4-46b5-bcb1-464722b959a9)


Now use the USB-to-micro USB cable to connect the ESP8266/ESP32 board to your computer.  Click the refresh/reload button next to the COM port in the flashing software and drop down the list again.  A new COM port should have appeared.  If so, select it.  If not, try unplugging and plugging in the USB cable again.  If a COM port still does not appear, you may need to install a USB-to-TTL driver on your machine.

If you are not sure which COM port to select, you can also check Windows Device Manager (or your OS equivalent).  Look for the COM port that is shown as ```USB-SERIAL CH340```. This is the ESP8266 and the COM port you want to select (some boards may use ```CP210x``` instead of the CH340 for USB-to-Serial).

Once the proper COM port is selected, load the ParkingAsst .bin file you downloaded from this repository as the firmware.  Be sure you've downloaded the proper .bin file for your board type (ESP8266 or ESP32). Then select other options as shown below:

![Image](https://github.com/user-attachments/assets/c07a3a52-aa81-44b5-a266-b56482cfe1a6)

If using a different utility and options are provided, set those options to the following values:
- Baud: 115300
- Flash mode: DualI/O (DIO)
- Erase Flash: YES

Click the install button and watch the output window.  The MAC address of the board will be shown and you may want to record this to assist you in identifying the IP address of the controller once it is added to your WiFi network.

![Image](https://github.com/user-attachments/assets/f6206e70-83ee-4bd9-8164-6ed71ef4889b)

When the installation is complete, the board should reset and you should see some initial log output that looks similar to the following:

![Image](https://github.com/user-attachments/assets/a3044242-2863-4305-9d49-92e80cd60230)

There are a few apparent "error" messages in the log, but these exist because the configuration file has not yet been created (it will get created in the onboarding step).  But the log should only show a few of these messages and then the output should stop.

If your log output looks something like this:

![Image](https://github.com/user-attachments/assets/15fbe138-3a05-4fe0-90e0-973b6e573ff5)

... and the output just repeats over and over, the board is in a boot loop which indicates an invalid or corrupt flash occurred.  The system will not work in this state.  Try erasing/flashing the board again or use a different flashing utility (again, others have reported the best luck with [ESPHome Flasher](https://github.com/esphome/esphome-flasher))

Once you have a good flash, you can unplug the USB cable and reconnect the ESP board to another 5V source or place it back into your Parking Assistant build.  All other setup and configuration steps can be completed wirelessly.

But you must first join your new controller to your local Wifi, which is covered under First Time Setup.