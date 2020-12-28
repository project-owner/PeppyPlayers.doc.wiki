### Overview

| Display | Video Interface | Hardware Resolution | File Name | Zip File Size |
|:--------|:----------------|:------------------|:----------|:--------------|
| [Waveshare 5.0" HDMI LCD](https://www.amazon.com/gp/product/B00TIA0PMQ) | HDMI | 800*480 | [hokusai-waveshare.5.0.zip](https://github.com/project-owner/Peppy/releases/download/2020.12.25/hokusai-waveshare.5.0.zip) | 1.74 GB (1,869,569,298 bytes) |

The login is **pi** the password **Hokusai**. It's highly recommended to change the password after the first login using **raspi-config** utility.

<p align="left">
[[https://raw.githubusercontent.com/project-owner/PeppyPlayers.doc/master/images/waveshare-5.0.jpg|alt=waveshare-5.0]]
</p>

### Dsik Image Content

This disk image is based on the Headless Disk Image and has the following additional software and configuration:
* Waveshare 5.0" LCD driver was installed and configured.
* libts-bin library for touchscreen calibration.
* Peppy Player was configured to work with GUI displayed in Waveshare LCD, Peppy Player splash screen was configured.

Waveshare has several [versions of 5" display](https://www.waveshare.com/wiki/Main_Page#Raspberry_Pi). Despite the statement on their web site that all displays shipped after 2016 should have firmware version 2.1 I received display with firmware version 1.1. In this case driver installation is required. If you have display with firmware version 2.1 then more likely the touchscreen functionality will not be available with this disk image. Unfortunately it's not so easy to define the firmware version number for the particular display. The only way is to ask seller or switch the display on.

### Hardware

* [Waveshare 5.0" LCD](https://www.amazon.com/gp/product/B00TIA0PMQ) connected to Raspberry Pi via GPIO and HDMI connectors.

### Installation and Configuration

Here are the steps which were used to create the Disk Image for the Waveshare 5.0" touchscreen.

#### Install the Headless Disk Image

- Connect display to the GPIO connector.
- Download the [Headless Disk Image](https://github.com/project-owner/Peppy/releases/download/2020.12.25/hokusai-headless.zip)
- Write downloaded disk image to 8GB MicroSD card.
- Insert a MicroSD card to a Raspberry Pi, power on, login using **putty**.

#### Configure Peppy Player for display

Edit the player configuration file
```
nano Peppy/config.txt
```
Set parameters:
```
width = 800
height = 480
hdmi = True
headless = False
```
Edit VU Meter screensaver configuration:
```
nano Peppy/screensaver/peppymeter/config.txt
```
Set property:
```
screen.size = large
```

#### Configure the touchscreen functionality

Edit the system configuration file:
```
sudo nano /boot/config.txt
```
Set the parameters:
```
max_usb_current=1
hdmi_group=2
hdmi_mode=87
hdmi_cvt 800 480 60 6 0 0 0
hdmi_drive=1
disable_splash=1
```
Install the display driver:
```
git clone https://github.com/waveshare/LCD-show.git
cd LCD-show/
./LCD5-show
```
The Pi will be rebooted during installation.<br />
Create the rules file:
```
sudo nano /etc/udev/rules.d/95-ads7846.rules
```
with content:
```
SUBSYSTEM=="input", KERNEL=="event[0-9]*", ATTRS{name}=="ADS7846 Touchscreen", SYMLINK+="input/touchscreen"
```
Install touchscreen library and reboot:
```
sudo apt-get install libts-bin
sudo reboot
```
Calibrate the touchscreen:
```
sudo TSLIB_FBDEVICE=/dev/fb1 TSLIB_TSDEVICE=/dev/input/touchscreen ts_calibrate
```

#### Install the **Splash Screen**

```
sudo apt-get install fbi
wget https://raw.githubusercontent.com/project-owner/Peppy.doc/master/files/splash.service
```
Edit the service file:
```
nano splash.service
```
Change the properties from:
```
/dev/fb1
splash.png
```
to
```
/dev/fb0
splash-800.png
```
Start service:
```
sudo mv splash.service /etc/systemd/system
sudo systemctl enable splash
sudo systemctl start splash
```

#### Configure Audio
After display driver installation the system switches to HDMI audio. To switch back to the on-board audio run:
```
sudo raspi-config
```
Select System Options/Audio/Headphones.<br />
Run command:
```
alsamixer
```
and set value 20 using arrow keys.

#### Configure **peppyalsa** plugin

Change the audio card number from 0 (HDMI) to 1 (Headphones):
```
nano .asoundrc-equal-peppyalsa
```
Change the properties:
```
type hw card 0
...
slave.pcm "plughw:0,0"
```
to
```
type hw card 1
...
slave.pcm "plughw:1,0"
```
Switch to edited file and test audio:
```
cp .asoundrc-equal-peppyalsa .asoundrc
speaker-test -t wav
```

#### Restore the player startup (removed after display driver installation)

Edit the startup script:
```
sudo nano /etc/rc.local
```
Add the player startup command before the line **exit 0**:
```
su pi -c 'cd /home/pi/Peppy; openvt -s -- python3 peppy.py'
```

#### Remove console messages during booting

Edit the configuration file:
```
sudo nano /boot/cmdline.txt
```
Add parameter
```
fbcon=map:2
```

#### Reboot / Test / Cleanup

```
sudo reboot
```
Test player functionality.<br />
Cleanup:
```
rm -rf LCD-show/ .bash_history
sudo poweroff
```
