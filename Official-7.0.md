### Overview

| Display | Video Interface | Hardware Resolution | File Name | Zip File Size |
|:--------|:----------------|:------------------|:----------|:--------------|
| [Official 7.0" Touchscreen](https://www.amazon.com/Raspberry-Pi-7-Touchscreen-Display/dp/B0153R2A9I) | DSI | 800*480 | [hokusai-official.7.0.zip](https://github.com/project-owner/Peppy/releases/download/2020.12.25/hokusai-official.7.0.zip) | 1.70 GB (1,826,209,276 bytes) |

The login is **pi** the password **Hokusai**. It's highly recommended to change the password after the first login using **raspi-config** utility.

<p align="left">
[[https://raw.githubusercontent.com/project-owner/PeppyPlayers.doc/master/images/official-7.0.jpg|alt=official-7.0]]
</p>

### Dsik Image Content

This disk image is based on the Headless Disk Image and has the following additional software and configuration:
* Screen was rotated (lcd_rotate=2 in /boot/config.txt).
* Rainbow splash disabled (disable_splash=1 in /boot/config.txt)
* Peppy Player was configured to work with GUI displayed in LCD, Peppy Player splash screen was configured.

### Hardware

[Official 7.0" Touchscreen](https://www.amazon.com/Raspberry-Pi-7-Touchscreen-Display/dp/B0153R2A9I) connected to Raspberry Pi via DSI and GPIO connectors.

Connect display to the DSI connector - blue side down at display side.

Connect display to the GPIO connector:
- 5V (Red) to the pin #4
- GND (Black) to the pin #6
- SDA (Green) to the pin #3
- SCL (Yellow) to the pin #5

### Installation and Configuration

Here are the steps which were used to create the Disk Image for the Raspberry Official 7.0" touchscreen.

#### Install the Headless Disk Image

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
multi.touch = True
touchscreen = False
headless = False
use.display.backlight = True
```
Edit VU Meter screensaver configuration:
```
nano Peppy/screensaver/peppymeter/config.txt
```
Set property:
```
screen.size = large
```

#### Configure the touchscreen

Edit the system configuration file:
```
sudo nano /boot/config.txt
```
Set the parameters:
```
lcd_rotate=2
disable_splash=1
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
Run command:
```
alsamixer
```
and set value 20 using arrow keys.

#### Configure **peppyalsa** plugin

Switch to edited file and test audio:
```
cp .asoundrc-equal-peppyalsa .asoundrc
speaker-test -t wav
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
rm .wget_hsts .bash_history
sudo poweroff
```
