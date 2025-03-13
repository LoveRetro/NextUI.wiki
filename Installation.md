> [!IMPORTANT]
> Since now NextUI supposes to support TrimUI Brick and TrimUI Smart Pro, these steps are based on these devices with stock OS. As NextUI is built on top of stock firmware, please upgrade to the latest.<br/>For TrimUI deveices, please checkout its [**official repositories**](https://github.com/trimui).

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
6. Unpack the downloaded zip firmware file(like `firmware_BRICK_tg3040_20241215_v1.0.6.zip`) to a destination folder of your choosing.
7. In _Raspberry Pi Imager_, choose the image file you just unzipped(like `sd_recovery_tg3040_brick_ver1.0.6_20241215.img`) by selecting _Choose OS_ and scrolling down to _Use Custom_.
8. When prompted if you’d like to apply OS customization settings, select _NO_. Confirm that by writing the image you will lose any previous data on the card.
9. Remove the SD card from your computer reader and insert it into the Brick. Long press Power button to boot, then you will see a green progress bar. Allow the installation process to finish. This can take some time, so be patient.
10. After installation is complete, the Brick will power off. Remove the card, and reinsert into your computer.
11. **Reformat the SD scard in _Raspberry Pi Imager_ like Step 3 to 5.** **This is very important!** Without reformating, you will get green progress bar _**EVERY TIME**_ you try to power on the Brick with the SD card(and after progress bar dispears, the Brick will turn off). If you still get trouble with the progress bar with the SD card inserted, use [Rufus](https://github.com/pbatard/rufus) to format your SD card. In _Rufus_, select _Non bootable_ in _Boot selection_, _MBR_ for _Partition scheme_, _Large FAT32(Default)_ or _exFAT_ for _File system_.

# Download

Download the latest NextUI from [**release page**](https://github.com/LoveRetro/NextUI/releases).

* For NextUI itself and basic emulators, just download the **base** zip file.

* For extra emulators and tools, please download the **extra** zip file along with **base** zip file(you need **both** of them).

> [!NOTE]
> The two zip file will be merged into one for easy setup in the future. It's on our roadmap!

# Installation / Update

NextUI is distributed as `*.zip` files.

## Base Zip File Installation

1. Unzip the **base** zip file to a destination folder of your choosing.
2. Copy `MinUI.zip`(don't unzip this file, just copy as zip file) and the `trimui` folder from the **base** folder you just unzipped to the root of your SD Card to update / install. On the root of the SD card, there should have `MinUI.zip` file and `trimui` folder.
3. Power on the Brick and you should be greeted with a screen that NextUI is being installed. Be patient. The Brick may turn off after installation, so mmanually turn it on after installation.
4. Welcome to the new world of NextUI!

## Extra Zip File Installation

The **extra** zip file is inheritaged from MinUI's project, with more emulators and tools.

After successfully installed the **base** zip file, remove the SD card from the Brick and insert it into your computer. Unzip the **extra** zip file to a destination folder of your choosing. Copy everything (except `README.txt` file) to the root of the SD card. You may get prompted to merge similar folders, just click yes if that happens.

> [!NOTE]
> As the **extra** zip file is maintained by MinUI, in the future we will keep a single for all supported systems. We are now busy adding essential cool features and many code clean-up. Stay tunned! 