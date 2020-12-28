### Overview

| Display | Video Interface | Hardware Resolution | File Name | Zip File Size |
|:--------|:----------------|:------------------|:----------|:--------------|
| [Waveshare 7.9" HDMI LCD](https://www.amazon.com/Raspberry-Capacitive-400%D71280-Toughened-XYGStudy/dp/B08937XDG1) | HDMI | 1280*400 | [hokusai-waveshare.7.9.zip](https://github.com/project-owner/Peppy/releases/download/2020.12.25/hokusai-waveshare.7.9.zip) | 1.69 GB (1,821,524,125 bytes) |

The login is **pi** the password **Hokusai**. It's highly recommended to change the password after the first login using **raspi-config** utility.

<p align="left">
[[https://raw.githubusercontent.com/project-owner/PeppyPlayers.doc/master/images/waveshare-7.9.jpg|alt=waveshare-7.9]]
</p>

### Dsik Image Content

This disk image is based on the Headless Disk Image and has the following additional software and configuration:
* Screen was rotated (lcd_rotate=2 in /boot/config.txt).
* Rainbow splash disabled (disable_splash=1 in /boot/config.txt)
* Peppy Player was configured to work with GUI displayed in LCD, Peppy Player splash screen was configured.

### Hardware

[Waveshare 7.9" HDMI LCD](https://www.amazon.com/Raspberry-Capacitive-400%D71280-Toughened-XYGStudy/dp/B08937XDG1) connected to Raspberry Pi via HDMI and USB connectors.

### Installation and Configuration

Here are the steps which were used to create the Disk Image for the Waveshare 7.9" touchscreen.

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
width = 1280
height = 400
hdmi = True
headless = False
```
Edit VU Meter screensaver configuration:
```
nano Peppy/screensaver/peppymeter/config.txt
```
Set property:
```
screen.size = wide
```

#### Configure the touchscreen

Edit the system configuration file:
```
sudo nano /boot/config.txt
```
Set the parameters:
```
max_usb_current=1
hdmi_group=2
hdmi_mode=87
hdmi_timings=400 0 100 10 140 1280 10 20 20 2 0 0 0 60 0 43000000 3
display_rotate=3
disable_splash=1
```
Install library for PIL:
```
sudo apt-get install libopenjp2-7-dev
```
Install touchscreen library:
```
sudo apt-get install libts-bin
```
Disable Peppy Player in the startup script:
```
sudo nano /etc/rc.local
```
Comment out the line:
```
su pi -c 'cd /home/pi/Peppy; openvt -s -- python3 peppy.py'
```
```
sudo reboot
```
Calibrate touchscreen:
```
sudo TSLIB_FBDEVICE=/dev/fb0 TSLIB_TSDEVICE=/dev/input/event0 ts_calibrate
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
To switch from HDMI to the on-board audio run:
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

#### Remove console messages during booting

Edit the configuration file:
```
sudo nano /boot/cmdline.txt
```
Add parameter
```
fbcon=map:2
```

#### Enable Player / Reboot / Test / Cleanup

Enable the player:
```
sudo nano /etc/rc.local
```
remove comment at line:
```
su pi -c 'cd /home/pi/Peppy; openvt -s -- python3 peppy.py'
```
```
sudo reboot
```
Test player functionality.<br />
Cleanup:
```
rm .wget_hsts .bash_history
sudo poweroff
```
