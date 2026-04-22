## Overview
This page provides an overview of Mason McGaffin's contribution to the Piano Tiles AESD Final Project.

Mason was tasked with primarily the input handling, core game logic, config parsing, and overall integration of the different subsystems in the game.  
Mason utilized the linux evdev interface to discover, configure, and read input from a USB Keyboard. He polled for input using a detached child thread and used atomic operations to ensure safe data access between the main thread and the user input thread.  
The core game logic and integration went hand in hand. Mason was tasked with integrating the frame generator, user input configuration, and server. He also developed the logic for checking user input against active lanes, player scoring, game pace, and start/stop conditions.  
Lastly, Mason integrated the config reader which red a configuration file to configure the gameplay. However, at the team's request due to timing constraints and associated risk, we were not able to fully integrate the parsed configs into the frame generator submodule. 

## Video Outline
See **[VIDEO LINK](https://o365coloradoedu-my.sharepoint.com/:v:/g/personal/mamc3334_colorado_edu/IQBfqulDEWzAT5u9ds2L28MiAU17-_Goch8HiYEKQqGf3Ng?e=WwBn3A)**

The video demonstrates:

* The Input Handler
* The scoring and hit detection Logic
* The Config Reader
* The Overall Game Functionality

## Challenges
My most difficult challenge when implementing this project were:

* Integrating the Frame Generator with the core logic
* Getting the RPI to boot with Buildroot  

## Lessons Learned
The most important topics I learned from this project were:

* How to utilize and safely clean up detached child threads 
* Understanding the linux evdev interface
* How to generate and parse config files
* Integration is an iterative process and should not be delayed. It should happen in small chunks, early and often.