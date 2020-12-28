### Overview

| Display | Video Interface | Hardware Resolution | File Name | Zip File Size |
|:--------|:----------------|:------------------|:----------|:--------------|
| [Waveshare 3.5" LCD (B)](https://www.amazon.com/waveshare-3-5inch-RPi-LCD-Directly-pluggable/dp/B01N48NOXI) see instructions for Rev2.0 below | SPI | 480*320 | [hokusai-waveshare.3.5.zip](https://github.com/project-owner/Peppy/releases/download/2020.12.25/hokusai-waveshare.3.5.zip) | 1.69 GB (1,821,278,662 bytes) |

The login is **pi** the password **Hokusai**. It's highly recommended to change the password after the first login using **raspi-config** utility.

<p align="left">
[[https://raw.githubusercontent.com/project-owner/PeppyPlayers.doc/master/images/waveshare-3.5.jpg|alt=waveshare-3.5]]
</p>

### Dsik Image Content

This disk image is based on the Headless Disk Image and has the following additional software and configuration:
* Waveshare 3.5" LCD driver was installed and configured.
* libts-bin library for touchscreen calibration.
* Peppy Player was configured to work with GUI displayed in Waveshare LCD, Peppy Player splash screen was configured.

Waveshare has several models of the 3.5" display. The provided disk image works for the model B. If you have Rev2.0 display you can install this image for model B and then install Rev2.0 driver by following the instructions in the chapter **Method 1. Driver installation** [on this page](https://www.waveshare.com/wiki/3.5inch_RPi_LCD_%28B%29). Then either comment out or remove three last lines in file **/etc/rc.local** starting from the line **fbcp &**. After that in the same file add the line which will start the player:
```
su pi -c 'cd /home/pi/Peppy; openvt -s -- python3 peppy.py'
```

### Hardware

* [Waveshare 3.5" LCD](https://www.amazon.com/waveshare-3-5inch-RPi-LCD-Directly-pluggable/dp/B01N48NOXI) connected to Raspberry Pi via GPIO connector.

### Installation and Configuration

Here are the steps which were used to create the Disk Image for the Waveshare 3.5" touchscreen.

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
headless = False
```

#### Configure the touchscreen functionality

Install the display driver:
```
git clone https://github.com/waveshare/LCD-show.git
cd LCD-show/
./LCD35B-show lite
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
Change parameter from:
```
fbcon=map:10
```
to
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
