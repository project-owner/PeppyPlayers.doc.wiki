### Overview

| Display | Video Interface | Hardware Resolution | Touch Type | File Name | Zip File Size |
|:--------|:----------------|:--------------------|:-----------|:----------|:--------------|
| [Waveshare 2.8" LCD](https://www.amazon.com/Waveshare-2-8inch-RPi-LCD-Resolution/dp/B01N3YNQ9W) | SPI | 320*240 | Resistive | [hokusai-waveshare.2.8.zip](https://github.com/project-owner/Peppy/releases/download/2020.12.25/hokusai-waveshare.2.8.zip) | 1.69 GB (1,821,268,228 bytes) |

The login is **pi** the password **Hokusai**. It's highly recommended to change the password after the first login using **raspi-config** utility.

<p align="left">
[[https://raw.githubusercontent.com/project-owner/PeppyPlayers.doc/master/images/waveshare-2.8.jpg|alt=waveshare-2.8]]
</p>

### Dsik Image Content

This disk image is based on the Headless Disk Image and has the following additional software and configuration:
* Waveshare 2.8" LCD driver was installed and configured.
* libts-bin library for touchscreen calibration.
* Peppy Player was configured to work with GUI displayed in Waveshare LCD, Peppy Player splash screen was configured.

### Hardware

* [Waveshare 2.8" LCD](https://www.amazon.com/Waveshare-2-8inch-RPi-LCD-Resolution/dp/B01N3YNQ9W) connected to Raspberry Pi via GPIO connector.


### Installation and Configuration

Here are the steps which were used to create the Disk Image for the Waveshare 2.8" touchscreen.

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
width = 320
height = 240
headless = False
```
Edit VU Meter screensaver configuration:
```
nano Peppy/screensaver/peppymeter/config.txt
```
Set property:
```
screen.size = small
```

#### Configure the touchscreen functionality

Install the display driver:
```
git clone https://github.com/waveshare/LCD-show.git
cd LCD-show/
./LCD28-show lite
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
rm -rf LCD-show/
rm .bash_history
sudo poweroff
```
