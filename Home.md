### Introduction
**Peppy Player** is the audio player which contains three components:
* **Hardware**
* **Software**
* **Woodware**

<p align="center">
[[https://github.com/project-owner/PeppyPlayers.doc/blob/master/peppy.png|alt=peppy]]
</p>

Why Peppy? This is the first word which came to my mind when I tried to find out any word which would contain three **P** characters for **P**ython **P**ygame **P**layer. That reflects the fact that the software component was written in Python language using Pygame library.

There are currently two different models of the Peppy Player:
* [**Peppy Player**](https://github.com/project-owner/Peppy.doc/wiki/Home). From now on called just **Peppy**

[[https://github.com/project-owner/PeppyPlayers.doc/blob/master/peppy-player.jpg|alt=peppy-player]]

* [**microPeppy Player**](https://github.com/project-owner/microPeppy.doc/wiki/Home). From now on called **µPeppy**

[[https://github.com/project-owner/PeppyPlayers.doc/blob/master/micro-peppy-player.jpg|alt=micro-peppy-player]]

The following image demonstrates the geometrical proportions of these two players:

[[https://github.com/project-owner/PeppyPlayers.doc/blob/master/all.jpg|alt=all]]

The individual **Hardware** features for each player can be found on its own wiki pages. Here are the key features of the **Hardware** component common for both players:
* It is based on popular single-board computer **Raspberry Pi**.
* High quality audio achieved either by using external Digital-to-Analog Converter like in [**µPeppy**](https://github.com/project-owner/microPeppy.doc/wiki/Home) model or by using single-board Integrated Amplifier like in [**Peppy**](https://github.com/project-owner/Peppy.doc/wiki/Home) model.
* The most common ways to control Peppy Players are:
    * **Infrared Remote Control**
    * **Web Browser** running on any computer/mobile device connected to your local network

Here are the key features of the **Software** component:
* This is application written in Python.
* It provides Graphical User Interface for audio players running in a headless mode. Currently Peppy Players can use '**mpd**', '**mplayer**' and '**vlc**' audio players.
* Tornado Web Server which should be installed separately allows to control audio playback from any Web Browser in your local network.
* The screen resolution of the player depends on the model. [**Peppy**](https://github.com/project-owner/Peppy.doc/wiki/Home) has resolution 480*320 pixels and [**µPeppy**](https://github.com/project-owner/microPeppy.doc/wiki/Home) has resolution 320x240 pixels.
* By default Peppy Players have playlists containing free radio stations for English, French, German and Russian languages. Users can add their own stations to the playlists.

The key features of the **Woodware** component include:
* Original custom design.
* Made of solid wood. Cherry and Walnut used for [**Peppy**](https://github.com/project-owner/Peppy.doc/wiki/Home) and Sapele was used for [**µPeppy**](https://github.com/project-owner/microPeppy.doc/wiki/Home).
* Natural finish - the variation of [French polish](https://en.wikipedia.org/wiki/French_polish).

### Powered by
Peppy player powered by the following software and services:

[[https://github.com/project-owner/PeppyPlayers.doc/blob/master/powered.png|alt=powered]]