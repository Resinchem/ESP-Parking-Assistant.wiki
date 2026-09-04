## ESP Parking Assistant Wiki

![Version](https://img.shields.io/badge/firmware-v0.60+-brightgreen)
### For version 0.60+, please see the [New Firmware Documentation Site]( https://resinchem.github.io/ESP-Parking-Assistant/) 


---

<br>

![Version](https://img.shields.io/badge/firmware-v0.5x-blue)

> [!IMPORTANT]
> The information in this wiki is only applicable to firmware versions 0.52 and earlier! Use the link above for versions 0.60 and later. At some point, this legacy Wiki information will be removed
### Legacy Documentation for versions 0.52 and Earlier ONLY!

![OTAUpdate_Cropped](https://user-images.githubusercontent.com/55962781/202853242-3d27ec36-029d-4d1d-89b1-e72b6765daa6.png)

This wiki covers the installation, configuration and general use of the firmware for the ESP8266/ESP32 and WS2812b Parking Assistant.  It is designed to be followed from the top down in the order listed at the pages to the right.  

### ESP8266 Sunsetting (v0.52+)
**_Important Note_**: Due to the increasing size and complexity of the firmware required for new features, support for the ESP8266 was dropped beginning with release v0.52. If you wish to use an ESP8266, you _must_ use firmware version 0.51 or earlier.  Some pages in this wiki may show features only available in the later versions (v0.52+) which are only available on the ESP32, which should be used for all new builds.

If you are just interested in seeing some of the features, I'd recommend looking at the [Using the Web Interface](https://github.com/Resinchem/ESP-Parking-Assistant/wiki/05-Using-the-Web-Interface) to see the various settings and options of the system and the Colors and Effects to see some of the LED display options.

This wiki **does not** include any of the physical build details, parts or wiring of the system.  To see highlights of both the build and use of the system, you can refer to the following YouTube video.  For more details, including parts list, wiring diagrams and a step-by-step build process, refer to the written blog article.

YouTube (original build): 

<img width="400" height="225" alt="Image" src="https://github.com/user-attachments/assets/f2ab4d04-5ca0-497a-b167-3e2b9e754e6e" />

[A New Parking Assistant using ESP8266 and WS2812b LEDs](https://youtu.be/HqqlY4_3kQ8)

Updated Video*: 

<img width="400" height="225" alt="Image" src="https://github.com/user-attachments/assets/a166f596-bfcc-403d-a03d-d33a84d8622e" />

[Parking Assistant Update - ESP32 & Lateral Guidance](https://youtu.be/Eps6QCgKzaM )

_*The update video only covers some of the new features introduced in Release v0.50, specifically support for the ESP32 and adding a secondary lateral guidance sensor. Watch the origial video first, then the update video if you are unfamiliar with the system._

Written Blog with build details: [A New Parking Assistant using ESP8266 and WS2812b LEDs](https://resinchemtech.blogspot.com/2022/11/esp-parking-assistant.html)

As always, check the latest release notes in the release section of this repo for the latest changes.

I welcome questions or comments on the system, but ask that you please use the comment section of either the YouTube video or the written blog article for questions related to the build.  The [Discussions](https://github.com/Resinchem/ESP-Parking-Assistant/discussions) area of this repo can be used for general questions related to the firmware and/or use of the system. Please reserve use of the issues portion of this repo for true bugs or problems related to the firmware.
