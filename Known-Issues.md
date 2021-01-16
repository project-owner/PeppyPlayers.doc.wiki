### Hokusai Edition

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