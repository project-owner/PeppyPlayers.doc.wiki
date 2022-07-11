Disk images simplify Peppy player installation and configuration processes. That can save a lot of time especially for people who are not so familiar with Linux or don't want to learn all the details involved into the configuration process. All software components of Peppy Player can be also installed and configured manually by following the [Expert Installation Guide](https://github.com/project-owner/Peppy.doc/wiki/Expert).

To download the image just click on its file name. After downloading the file unzip it and write to your SD card [the same way you write any other OS](https://elinux.org/RPi_Easy_SD_Card_Setup). Minimum SD card size is 4GB. Insert SD card with image into your Raspberry Pi and you are ready to go. The initial startup process usually takes longer than the regular one. Please be patient.

The disk images for the previous releases can be found [here](https://github.com/project-owner/Peppy/releases). The username for each release is **pi** and the password is the name of the edition e.g. **Turner**.

The new features for each release can be found in the [Release Notes](https://github.com/project-owner/Peppy).

### Hardware Requirements
The following hardware is required for all disk images:
* Any model of Raspberry Pi.
* Micro SD flash card (4GB minimum).
* Powered Speaker(s) connected to 3.5mm audio jack on Raspberry Pi.

Any additional hardware (e.g. DAC or Amplifier) can be configured after the disk image installation.

### Cezanne Edition Disk Images (latest release 2022.07.09)
Base Operating System: Raspberry Pi OS (32-bit) Lite 05/07/2021 (Buster)

**IMPORTANT** The latest Raspberry Pi OS needs explicit Country parameter in the Wi-Fi configuration file. Without this parameter the Wi-Fi will not work. Please follow the instructions described on the [Wi-Fi](https://github.com/project-owner/Peppy.doc/wiki/WiFi) wiki page to make it working.

The login is **pi** the password **Cezanne**. It's highly recommended to change the password after the first login using **raspi-config** utility.

To keep the file size under 2 GB (GitHub requirement) the compression algorithm/file format was changed to **'xz'**. It provides better compression ratio. The image files can be extracted from these archives using such programs as [**7-Zip** (free, open-source)](https://www.7-zip.org/), **WinRAR** etc.

| Display | File Name | Zip File Size |
|:--------|:----------|:--------------|
| [Headless](https://github.com/project-owner/PeppyPlayers.doc/wiki/Headless) | [cezanne-headless.img.xz](https://github.com/project-owner/Peppy/releases/download/2022.07.09/cezanne-headless.img.xz) | 1.64 GB (1,768,702,568 bytes) |
| [Waveshare 2.8" LCD](https://github.com/project-owner/PeppyPlayers.doc/wiki/Waveshare-2.8) | [cezanne-waveshare.2.8.img.xz](https://github.com/project-owner/Peppy/releases/download/2022.07.09/cezanne-waveshare.2.8.img.xz) | 1.61 GB (1,737,447,244 bytes) |
| [Waveshare 3.5" LCD (B)](https://github.com/project-owner/PeppyPlayers.doc/wiki/Waveshare-3.5-(B)) | [cezanne-waveshare.3.5.img.xz](https://github.com/project-owner/Peppy/releases/download/2022.07.09/cezanne-waveshare.3.5.img.xz) | 1.64 GB (1,770,009,296 bytes) |
| [Adafruit 3.5" LCD](https://github.com/project-owner/PeppyPlayers.doc/wiki/Adafruit-3.5) | [cezanne-adafruit.3.5.img.xz](https://github.com/project-owner/Peppy/releases/download/2022.07.09/cezanne-adafruit.3.5.img.xz) | 1.69 GB (1,820,508,052 bytes) |
| [Waveshare 5.0" LCD](https://github.com/project-owner/PeppyPlayers.doc/wiki/Waveshare-5.0) | [cezanne-waveshare.5.0.img.xz](https://github.com/project-owner/Peppy/releases/download/2022.07.09/cezanne-waveshare.5.0.img.xz) | 1.59 GB (1,709,541,872 bytes) |
| [Official 7.0" Touchscreen](https://github.com/project-owner/PeppyPlayers.doc/wiki/Official-7.0) | [cezanne-official.7.0.img.xz](https://github.com/project-owner/Peppy/releases/download/2022.07.09/cezanne-official.7.0.img.xz) | 1.62 GB (1,748,972,708 bytes) |
| [Waveshare 7.9" HDMI LCD](https://github.com/project-owner/PeppyPlayers.doc/wiki/Waveshare-7.9) | [cezanne-waveshare.7.9.img.xz](https://github.com/project-owner/Peppy/releases/download/2022.07.09/cezanne-waveshare.7.9.img.xz) | 1.61 GB (1,734,681,388 bytes) |

### Disk Image File Creation Process

The steps below describe how the disk image files were created. They allow to reduce the file size from 8GB to 1.8GB.

- Prepare MicroSD card (8GB) with player for the particular display. Let's call this card the 'source'. Remove the card from the Raspberry Pi.
- Prepare another MicroSD card with size 16GB or more. It should be larger size as the image from the first step will be copied to this card. Let's call this card the 'compressor'. Insert the 'compressor' card into the Raspberry Pi.
- Install the program **pishrink** on the 'compressor' card:
```
wget https://raw.githubusercontent.com/Drewsif/PiShrink/master/pishrink.sh
chmod +x pishrink.sh
sudo mv pishrink.sh /usr/local/bin
```
- Connect USB Card Reader to the Raspberry Pi.
- Insert the 'source' card into the reader.
- Run the command which will copy the disk image (~8GB) from the 'source' card to the 'compressor' card. The filename (backup.img) can be any filename of your choice.
```
sudo dd bs=4M if=/dev/sdc of=backup.img status=progress
```
- Shrink/compress the disk image running the following command. This step will reduce the image file size 8GB->3.8GB
```
sudo pishrink.sh backup.img
```
- Copy the compressed disk image file to your host computer. For example use WinSCP for Windows computer.
- Compress the disk image file on your host machine using any ZIP program. This will further reduce the file size 3.8GB->1.8GB. This file size should satisfy the Github requirements for the maximum single file size which should not exceed 2GB.