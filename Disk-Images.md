Disk images simplify Peppy player installation and configuration processes. That can save a lot of time especially for people who are not so familiar with Linux or don't want to learn all the details involved into the configuration process. All software components of Peppy Player can be also installed and configured manually by following the [Expert Installation Guide](https://github.com/project-owner/Peppy.doc/wiki/Expert).

To download the image just click on its file name. After downloading the file unzip it and write to your SD card [the same way you write any other OS](https://elinux.org/RPi_Easy_SD_Card_Setup). Minimum SD card size is 4GB. Insert SD card with image into your Raspberry Pi and you are ready to go. The initial startup process usually takes longer than the regular one. Please be patient.

The disk images for two releases will be always available. One disk image will be for the latest release and the other for the previous release. This way it will be possible to have access to the previous release if there are any issues  in the latest release.

The new features for each release can be found in the [Release Notes](https://github.com/project-owner/Peppy).

### Hardware Requirements
The following hardware is required for all disk images:
* Any model of Raspberry Pi.
* Micro SD flash card (4GB minimum).
* Powered Speaker(s) connected to 3.5mm audio jack on Raspberry Pi.

Any additional hardware (e.g. DAC or Amplifier) can be configured after the disk image installation.

### Turner Edition Disk Images (latest release 2020.06.06)
Base Operating System: Raspberry Pi OS (32-bit) Lite 05/27/2020

**IMPORTANT** The latest OS needs explicit Country parameter in the Wi-Fi configuration file for Raspberry Pi 3B+ model. Without this parameter the Wi-Fi will not work. Please follow the instructions described on the [Wi-Fi](https://github.com/project-owner/Peppy.doc/wiki/WiFi) wiki page to make it working.

| Display | Video Interface | Hardware Resolution | File Name | Zip File Size | Img File Size |
|:--------|:----------------|:------------------|:----------|:--------------|:--------------|
| [Headless](https://github.com/project-owner/Peppy.doc/wiki/Headless-Mode) | | 480*320 (default) | [turner-headless.zip](https://github.com/project-owner/Peppy/releases/download/2020.06.06/turner-headless.zip) | 1.70 GB (1,828,666,405 bytes) | 3.67 GB (3,945,976,320 bytes) |
| [Waveshare 2.8" LCD](https://www.amazon.com/WaveShare-2-8inch-RPi-LCD-12219/dp/B07Q41G6ZF) | SPI | 320*240 | [turner-waveshare.2.8.zip](https://github.com/project-owner/Peppy/releases/download/2020.06.06/turner-waveshare.2.8.zip) | 1.70 GB (1,834,068,274 bytes) | 3.68 GB (3,959,161,344 bytes) |
| [Waveshare 3.5" LCD (B) see instructions for Rev2.0 below](https://www.amazon.com/waveshare-3-5inch-RPi-LCD-Directly-pluggable/dp/B01N48NOXI) | SPI | 480*320 | [turner-waveshare.3.5.zip](https://github.com/project-owner/Peppy/releases/download/2020.06.06/turner-waveshare.3.5.zip) | 1.69 GB (1,816,145,528 bytes) | 3.59 GB (3,862,041,088 bytes) |
| [Adafruit 3.5" LCD](https://www.adafruit.com/product/2097) | SPI | 480*320 | [turner-adafruit.3.5.zip](https://github.com/project-owner/Peppy/releases/download/2020.06.06/turner-adafruit.3.5.zip) | 1.63 GB (1,752,048,022 bytes) | 3.70 GB (3,979,190,784 bytes) |
| [Waveshare 5.0" HDMI LCD](https://www.amazon.com/gp/product/B00TIA0PMQ) | HDMI | 800*480 | [turner-waveshare.5.0.zip](https://github.com/project-owner/Peppy/releases/download/2020.06.06/turner-waveshare.5.0.zip) | 1.70 GB (1,826,412,775 bytes) | 3.65 GB (3,927,339,520 bytes) |
| [Official 7.0" Touchscreen](https://www.amazon.com/Raspberry-Pi-7-Touchscreen-Display/dp/B0153R2A9I) | DSI | 800*480 | [turner-official.7.0.zip](https://github.com/project-owner/Peppy/releases/download/2020.06.06/turner-official.7.0.zip) | 1.70 GB (1,828,630,994 bytes)) | 3.61 GB (3,880,624,640 bytes) |

The login is **pi** the password **Turner**. It's highly recommended to change the password after the first login using **raspi-config** utility.

### Hogarth Edition Disk Images (previous release 2020.02.23)
Base Operating System: Raspbian Buster Lite 02/13/2020

**IMPORTANT** The latest Raspbian Buster OS needs explicit Country parameter in the Wi-Fi configuration file for Raspberry Pi 3B+ model. Without this parameter the Wi-Fi will not work. Please follow the instructions described on the [Wi-Fi](https://github.com/project-owner/Peppy.doc/wiki/WiFi) wiki page to make it working.

| Display | Video Interface | Hardware Resolution | File Name | Zip File Size | Img File Size |
|:--------|:----------------|:------------------|:----------|:--------------|:--------------|
| [Headless](https://github.com/project-owner/Peppy.doc/wiki/Headless-Mode) | | 480*320 (default) | [hogarth-headless.zip](https://github.com/project-owner/Peppy/releases/download/2020.02.23/hogarth-headless.zip) | 1.7 GB (1,736,916,167 bytes) | 3.9 GB (3,859,862,016 bytes) |
| [Waveshare 2.8" LCD](https://www.amazon.com/WaveShare-2-8inch-RPi-LCD-12219/dp/B07Q41G6ZF) | SPI | 320*240 | [hogarth-waveshare.2.8.zip](https://github.com/project-owner/Peppy/releases/download/2020.02.23/hogarth-waveshare.2.8.zip) | 1.8 GB (1,769,792,104 bytes) | 3.9 GB (3,892,457,984 bytes) |
| [Waveshare 3.5" LCD (B) see instructions for Rev2.0 below](https://www.amazon.com/waveshare-3-5inch-RPi-LCD-Directly-pluggable/dp/B01N48NOXI) | SPI | 480*320 | [hogarth-waveshare.3.5.zip](https://github.com/project-owner/Peppy/releases/download/2020.02.23/hogarth-waveshare.3.5.zip) | 1.5GB (1,466,698,484 bytes) | 3.6GB (3,640,181,248 bytes) |
| [Adafruit 3.5" LCD](https://www.adafruit.com/product/2097) | SPI | 480*320 | [hogarth-adafruit.3.5.zip](https://github.com/project-owner/Peppy/releases/download/2020.02.23/hogarth-adafruit.3.5.zip) | 1.8 GB (1,786,660,329 bytes) | 3.9 GB (3,893,137,920 bytes) |
| [Waveshare 5.0" HDMI LCD](https://www.amazon.com/gp/product/B00TIA0PMQ) | HDMI | 800*480 | [hogarth-waveshare.5.0.zip](https://github.com/project-owner/Peppy/releases/download/2020.02.23/hogarth-waveshare.5.0.zip) | 1.8 GB (1,754,448,296 bytes) | 3.9 GB (3,860,214,272 bytes) |
| [Official 7.0" Touchscreen](https://www.amazon.com/Raspberry-Pi-7-Touchscreen-Display/dp/B0153R2A9I) | DSI | 800*480 | [hogarth-official.7.0.zip](https://github.com/project-owner/Peppy/releases/download/2020.02.23/hogarth-official.7.0.zip) | 1.7 GB (1,701,256,748 bytes) | 3.8 GB (3,794,248,192 bytes) |

The login is **pi** the password **Hogarth**. It's highly recommended to change the password after the first login using **raspi-config** utility.

### Displays/Touchscreens
The following image shows all displays for which the disk images were provided.
<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/hardware/displays.jpg|alt=displays]]
</p>

### Headless Disk Image
This disk image has the following software and configuration:
* Raspbian Lite OS (release date depends on player release)
* pip3 Python3 package management utility.
* Eject Linux utility, required for CD Player.
* Audio signal level set to 80% using **amixer**.
* **Pygame** library, required for UI.
* Patched libsdl1.2 to fix touchscreen issues.
* RPi.GPIO library, required for Rotary Encoders, python3-serial for serial interface, python3-smbus for I2C interface.
* Tornado 4.5.3 Web Server (required for Web UI). Web Server enabled by default.
* ALSA Plugin **peppyalsa**, required for VU Meter and Spectrum Analyzer screensavers.
* LIRC/PyLIRC, patched for using with Python 3, configured for using with WD TV Live IR remote control, disabled in /boot/config.txt
* Library **discogs_client**, required for retrieving CD album art.
* Library **bluealsa**, required for configuring Bluetooth devices as ALSA devices.
* Library **pynanosvg**, required for displaying SVG vector images.
* Library **libasound2-plugin-equal**, required for Equalizer functionality.
* Library **oath2**, required for signing HTTP requests for Yahoo!Weather web service.
* Library **feedparser**, required for parsing podcasts feeds.
* Library **pexpect**, required for connecting Bluetooth devices.
* Library **Pillow**, required for image manipulations.
* Version control system **git**, required for installing software from GitHub.
* The following media players were installed and configured:
  * **vlc** - VLC media player 3.0.8 Vetinari. This is the default player.
  * **mpd** - Music Player Daemon 0.21.5. Configured for **pi** user.
  * **mplayer** - MPlayer 1.3.0 (Debian).
  * **mpv** - mpv 0.29.1
* **shairport-sync**, required to support streaming via AirPlay.
* **raspotify**, required to support streaming via Spotify Connect.
* **sqlite3** - command line tool for SQLite database.
* **rpi-backlight** - this library allows to control DSI Display Backlight.
* Peppy Player configured to start during booting process (/etc/rc.local). Peppy Player configured to work in Headless Mode. In this mode it can be controlled from Web UI, IR remote control and voice commands.

Hardware required for the Headless Disk Image:
* Any computer or mobile device with Web Browser to control Peppy Player via Web UI.

### Waveshare 2.8" Disk Image
This disk image is based on the Headless Disk Image and has the following additional software and configuration:
* Waveshare 2.8" LCD driver was installed and configured.
* libts-bin library for touchscreen calibration.
* Peppy Player was configured to work with GUI displayed in Waveshare LCD.

Additional hardware required for the Waveshare 2.8" Disk Image:
* [Waveshare 2.8" LCD](https://www.amazon.com/Waveshare-2-8inch-RPi-LCD-Resolution/dp/B01N3YNQ9W) connected to Raspberry Pi via GPIO connector.

### Waveshare 3.5" Disk Image
This disk image is based on the Headless Disk Image and has the following additional software and configuration:
* Waveshare 3.5" LCD driver was installed and configured.
* libts-bin library for touchscreen calibration.
* Peppy Player was configured to work with GUI displayed in Waveshare LCD.

Additional hardware required for the Waveshare 3.5" Disk Image:
* [Waveshare 3.5" LCD](https://www.amazon.com/waveshare-3-5inch-RPi-LCD-Directly-pluggable/dp/B01N48NOXI) connected to Raspberry Pi via GPIO connector.

Waveshare has several models of the 3.5" display. The provided disk image works for the model B. If you have Rev2.0 display you can install this image for model B and then install Rev2.0 driver by following the instructions in the chapter **Method 1. Driver installation** [on this page](https://www.waveshare.com/wiki/3.5inch_RPi_LCD_%28B%29). Then either comment out or remove three last lines in file **/etc/rc.local** starting from the line **fbcp &**. After that in the same file add the line which will start the player:
```
su pi -c 'cd /home/pi/Peppy; openvt -s -- python3 peppy.py'
```

### Adafruit 3.5" Disk Image
This disk image is based on the Headless Disk Image and has the following additional software and configuration:
* Adafruit 3.5" LCD driver was installed and configured.
* Peppy Player was configured to work with GUI displayed in Adafruit LCD, Peppy Player splash screen was configured.

Additional hardware required for the Adafruit Disk Image:
* [Adafruit 3.5" LCD](https://www.adafruit.com/product/2097) connected to Raspberry Pi via GPIO connector.

### Waveshare 5.0" Disk Image
This disk image is based on the Headless Disk Image and has the following additional software and configuration:
* Waveshare 5.0" LCD driver was installed and configured.
* libts-bin library for touchscreen calibration.
* Peppy Player was configured to work with GUI displayed in Waveshare LCD, Peppy Player splash screen was configured.

Additional hardware required for the Waveshare 5.0" Disk Image:
* [Waveshare 5.0" LCD](https://www.amazon.com/gp/product/B00TIA0PMQ) connected to Raspberry Pi via GPIO and HDMI connectors.

Waveshare has several [versions of 5" display](https://www.waveshare.com/wiki/Main_Page#Raspberry_Pi). Despite the statement on their web site that all displays shipped after 2016 should have firmware version 2.1 I received display with firmware version 1.1. In this case driver installation is required. If you have display with firmware version 2.1 then more likely the touchscreen functionality will not be available with this disk image. Unfortunately it's not so easy to define the firmware version number for the particular display. The only way is to ask seller or switch the display on.

### Official 7.0" Touchscreen Disk Image
This disk image is based on the Headless Disk Image and has the following additional software and configuration:
* Multi-touch driver was installed and configured.
* Screen was rotated (lcd_rotate=2 in /boot/config.txt).
* Rainbow splash disabled (disable_splash=1 in /boot/config.txt)
* Peppy Player was configured to work with GUI displayed in LCD, Peppy Player splash screen was configured.

Additional hardware required for the Official 7.0" Disk Image:
* [Official 7.0" Touchscreen](https://www.amazon.com/Raspberry-Pi-7-Touchscreen-Display/dp/B0153R2A9I) connected to Raspberry Pi via DSI and GPIO connectors.
