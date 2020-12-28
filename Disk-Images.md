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

### Hokusai Edition Disk Images (latest release 2020.12.25)
Base Operating System: Raspberry Pi OS (32-bit) Lite 12/02/2020

**IMPORTANT** The latest OS needs explicit Country parameter in the Wi-Fi configuration file for Raspberry Pi 3B+ model. Without this parameter the Wi-Fi will not work. Please follow the instructions described on the [Wi-Fi](https://github.com/project-owner/Peppy.doc/wiki/WiFi) wiki page to make it working.

| Display | File Name | Zip File Size |
|:--------|:----------|:--------------|
| [Headless](https://github.com/project-owner/PeppyPlayers.doc/wiki/Headless) | [hokusai-headless.zip](https://github.com/project-owner/Peppy/releases/download/2020.12.25/hokusai-headless.zip) | 1.78 GB (1,913,815,641 bytes) |
| [Waveshare 2.8" LCD](https://github.com/project-owner/PeppyPlayers.doc/wiki/Waveshare-2.8) | [hokusai-waveshare.2.8.zip](https://github.com/project-owner/Peppy/releases/download/2020.12.25/hokusai-waveshare.2.8.zip) | 1.69 GB (1,821,268,228 bytes) |
| [Waveshare 3.5" LCD (B)](https://github.com/project-owner/PeppyPlayers.doc/wiki/Waveshare-3.5-(B)) | [hokusai-waveshare.3.5.zip](https://github.com/project-owner/Peppy/releases/download/2020.12.25/hokusai-waveshare.3.5.zip) | 1.69 GB (1,821,278,662 bytes) |
| [Adafruit 3.5" LCD](https://github.com/project-owner/PeppyPlayers.doc/wiki/Adafruit-3.5) | [hokusai-adafruit.3.5.zip](https://github.com/project-owner/Peppy/releases/download/2020.12.25/hokusai-adafruit.3.5.zip) | 1.75 GB (1,886,705,511 bytes) |
| [Waveshare 5.0" LCD](https://github.com/project-owner/PeppyPlayers.doc/wiki/Waveshare-5.0) | [hokusai-waveshare.5.0.zip](https://github.com/project-owner/Peppy/releases/download/2020.12.25/hokusai-waveshare.5.0.zip) | 1.74 GB (1,869,569,298 bytes) |
| [Official 7.0" Touchscreen](https://github.com/project-owner/PeppyPlayers.doc/wiki/Official-7.0) | [hokusai-official.7.0.zip](https://github.com/project-owner/Peppy/releases/download/2020.12.25/hokusai-official.7.0.zip) | 1.70 GB (1,826,209,276 bytes) |
| [Waveshare 7.9" HDMI LCD](https://github.com/project-owner/PeppyPlayers.doc/wiki/Waveshare-7.9) | [hokusai-waveshare.7.9.zip](https://github.com/project-owner/Peppy/releases/download/2020.12.25/hokusai-waveshare.7.9.zip) | 1.69 GB (1,821,524,125 bytes) |

The login is **pi** the password **Hokusai**. It's highly recommended to change the password after the first login using **raspi-config** utility.
