> [!IMPORTANT]
> As NextUI is built on top of stock firmware, please upgrade to the latest.<br/>For TrimUI deveices, please checkout its [**official repositories**](https://github.com/trimui).

# Preparation

* A micro SD card(Empty is recommanded)
* Install [Rasberry Pi Imager](https://github.com/raspberrypi/rpi-imager) on your computer.

## Check Stock OS version
### TrimUI Devices
1. Navigate to `Settings` page.
2. In `System` section, refer to `Firmware` version. Compare it to the latest on the [**official repositories**](https://github.com/trimui).
3. If firmware version is older than the lastes, update stock OS firmware first.


## Update Stock OS Firmware
### TrimUI Devices(Thanks to [Retro Handhelds](https://retrohandhelds.gg/trimui-brick-setup-guide/))
1. Go to the [**official repositories**](https://github.com/trimui), search for "[**firmware_brick**](https://github.com/trimui/firmware_brick)" or "[**firmware_smartpro**](https://github.com/trimui/firmware_smartpro)" repository. Head to **Releases** page, then download the latest firmware zip file(e.g. for TrimUI Brick, it's `firmware_BRICK_tg3040_20241215_v1.0.6.zip`).
2. Insert the SD card into your computer.
3. Open _Raspberry Pi Imager_ and click _Choose OS_ on the main screen.
4. Scroll down the options until you see _Erase – Format FAT32_ and click.
5. Next, under storage, click _Choose Storage_ and select the SD card to be formatted.
6.Unpack the downloaded zip firmware file(like `firmware_BRICK_tg3040_20241215_v1.0.6.zip`) to a destination folder of your choosing.

# Download

Download the latest NextUI from [**release page**](https://github.com/LoveRetro/NextUI/releases).

* For NextUI itself and basic emulators, just download the **base** zip file.

* For extra emulators and tools, please download the **extra** zip file along with **base** zip file(you need **both** of them).

> [!NOTE]
> The two zip file will be merge into one for easy setup in the future. It's on our roadmap!

# Extracting

NextUI is distributed as `*.zip` files. Just unzip the **base** zip file





## How to install
Copy MinUI.zip (don't unzip this file, just copy as zip file) and the trimui folder from the base zip file you downloaded to the root of your SD Card to update / install.   
   
So on your SD Card root you will have
* trimui folder
* MinUI.zip file

When you turn on your device it will say updating/installing and after it will be installed/updated :) If it doesn't say updating/installing you did it wrong.   
   
Extra's can be copied optionally to your SD Card for extra emulators and tools.