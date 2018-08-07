Disk images simplify Peppy player installation and configuration processes. That can save a lot of time especially for people who are not so familiar with Linux or don't want to learn all the details involved into the configuration process. To download the image just click on its file name. After downloading the file unzip it and write to your SD card [the same way you write any other OS](https://elinux.org/RPi_Easy_SD_Card_Setup). Minimum SD card size is 4GB. Insert SD card with image into your Raspberry Pi and you are ready to go. The initial startup process usually takes longer than the regular one. Please be patient.

All software components of Peppy Player can be also installed and configured manually by following the [Expert Installation Guide](https://github.com/project-owner/Peppy.doc/wiki/Expert).

The disk images for two releases will be always available. One disk image will be for the latest release and the other for the previous release. This way it will be possible to have access to the previous release if there are any issues  in the latest release.

Any additional hardware (e.g. DAC or Amplifier) can be configured after the disk image installation.

The new features for each release can be found in [Release Notes](https://github.com/project-owner/Peppy).

### Hardware Requirements
The following hardware is required for all disk images:
* Any model of Raspberry Pi.
* Micro SD flash card (4GB minimum).
* Speaker(s) connected to 3.5mm audio jack on Raspberry Pi.

### Rubens Edition Disk Images (latest release 2018.07.22)
Base Operating System: Raspbian Stretch Lite 06/27/2018

| Display | File Name | Zip File Size | Img File Size |
|:------|:----------|:--------------|:--------------|
| [Headless](https://github.com/project-owner/Peppy.doc/wiki/Headless-Mode) | [rubens-headless.zip](https://github.com/project-owner/Peppy/releases/download/2018.07.22/rubens-headless.zip) | 1.2GB (1,239,609,344 bytes) | 3.1GB (3,106,914,304 bytes) |
| [Waveshare 3.5" LCD](https://www.amazon.com/Designed-Raspberry-Supports-revision-directly-pluggable/dp/B071RGXRDK) | [rubens-waveshare.3.5.zip](https://github.com/project-owner/Peppy/releases/download/2018.07.22/rubens-waveshare.3.5.zip) | 1.2GB (1,228,718,080 bytes) | 3.0GB (3,038,875,648 bytes) |
| [Adafruit 3.5" LCD](https://www.adafruit.com/product/2097) | [rubens-adafruit.3.5.zip](https://github.com/project-owner/Peppy/releases/download/2018.07.22/rubens-adafruit.3.5.zip) | 1.4GB (1,373,370,081 bytes) | 3.4GB (3,389,125,120 bytes) |

The login is **pi** the password **Rubens**. It's highly recommended to change the password after the first login using **raspi-config** utility.

All Rubens Edition disk images have the following software installed in addition to the software for Vermeer Edition:
* Library **discogs_client**, required for retrieving CD album art.
* Library **bluealsa**, required for configuring Bluetooth devices as ALSA devices.
* Version control system **git**, required for installing software from GitHub.

### Vermeer Edition Disk Images (previous release 2018.06.02)
Base Operating System: Raspbian Stretch Lite 04/18/2018

| Display | File Name | Zip File Size | Img File Size |
|:------|:----------|:--------------|:--------------|
| [Headless](https://github.com/project-owner/Peppy.doc/wiki/Headless-Mode) | [vermeer-headless.zip](https://github.com/project-owner/Peppy/releases/download/2018.06.02/vermeer-headless.zip) | 1.1GB (1,094,824,651 bytes) | 3.1GB (3,054,187,008 bytes) |
| [Waveshare 3.5" LCD](https://www.amazon.com/Designed-Raspberry-Supports-revision-directly-pluggable/dp/B071RGXRDK) | [vermeer-waveshare.3.5.zip](https://github.com/project-owner/Peppy/releases/download/2018.06.02/vermeer-waveshare.3.5.zip) | 1.2GB (1,184,008,038 bytes) | 3.2GB (3,181,597,184 bytes) |
| [Adafruit 3.5" LCD](https://www.adafruit.com/product/2097) | [vermeer-adafruit.3.5.zip](https://github.com/project-owner/Peppy/releases/download/2018.06.02/vermeer-adafruit.3.5.zip) | 1.3GB (1,293,541,996 bytes) | 3.4GB (3,369,251,328 bytes) |

The login is **pi** the password **Vermeer**. It's highly recommended to change the password after the first login using **raspi-config** utility.

### Headless Disk Image
This disk image has the following software and configuration:
* Raspbian Stretch Lite (release date depends on player release)
* pip3 Python3 package management utility.
* Eject Linux utility, required for CD Player.
* Audio signal level set to 90% using **amixer**.
* Media Players: mpd/mpc (version 20.18 configured for **pi** user), vlc and mplayer. vlc is the default player (configured in players.txt).
* Pygame, patched to fix touchscreen issues.
* RPi.GPIO library, required for Rotary Encoders, python3-serial for serial interface, python3-smbus for I2C interface.
* Tornado 4.5.3 Web Server (required for Web UI).
* LIRC/PyLIRC, patched for using with Python 3, configured for using with WD TV Live IR remote control, disabled in /boot/config.txt
* Peppy Player Vermeer Edition, configured to start during booting process (/etc/rc.local). Peppy Player configured to work in Headless Mode. In this mode it can be controlled from Web UI, IR remote control and voice commands.

Hardware required for Headless Disk Image:
* Any mobile device with Web Browser to control Peppy Player.

### Waveshare 3.5" Disk Image
This disk image is based on the Headless Disk Image and has the following additional software and configuration:
* Waveshare 3.5" LCD driver was installed and configured.
* libts-bin library for touchscreen calibration.
* Peppy Player was configured to work with GUI displayed in Waveshare LCD.

Additional hardware required for Waveshare Disk Image:
* [Waveshare 3.5" LCD](https://www.amazon.com/Designed-Raspberry-Supports-revision-directly-pluggable/dp/B071RGXRDK) connected to Raspberry Pi via GPIO connector.

### Adafruit 3.5" Disk Image
This disk image is based on the Headless Disk Image and has the following additional software and configuration:
* Adafruit 3.5" LCD driver was installed and configured.
* Peppy Player was configured to work with GUI displayed in Adafruit LCD, Peppy Player splash screen was configured.

Additional hardware required for Adafruit Disk Image:
* [Adafruit 3.5" LCD](https://www.adafruit.com/product/2097) connected to Raspberry Pi via GPIO connector.
