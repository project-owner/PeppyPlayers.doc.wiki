### Hokusai Edition

#### File Sorting Issue

There was the bug related to the file sorting in the **File Browser**. The bug fix is available on the GitHub. If you have the player installed already you can get the fix by following these steps:

* Login to Pi
* Go to the Peppy folder
```
cd Peppy
```
* run the following commands which will get the fixed file from the Github:
```
git fetch
git checkout origin/master -- util/fileutil.py
```
* reboot
```
sudo reboot
```

#### Airplay issue

It looks like the shairport-sync server is using the first listed ALSA audio output device which is HDMI. To use the on-board audio output (3.5mm audio jack) edit the configuration file:
```
sudo nano /etc/shairport-sync.conf
```
change the line:
```
output_device = "default"
```
to:
```
output_device = "hw:Headphones"
```



