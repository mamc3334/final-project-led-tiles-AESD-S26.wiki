## Overview
This page provides an overview of Hyounjun's contribution to the AESD Final Project

## Video Outline
See [Hyounjun's Demo Video](https://youtu.be/L85wgT_80q4)

The video demonstrates:

* Overview of the Game and Gameplay
* Physical Connection of LED grid and SPI bus Data Transfer for lighting up LED Grid
* Simultaneous Audio Output (.mp3 playback) and Sound Device selection
* Downloading Beatmap from a Server

## Challenges
My most difficult challenge when implementing this project were:

* Breadth of Topics: SPI bus/peripherals, mpg123/ALSA audio, client/server, multithreading
* Finding correct Required Packages/Libraries/Drivers for Buildroot, CPU scaling setup, and Hardware
* Integration of Peripherals, some of which were dependent on other Tasks
* Maintaining version control, and handling merge conflicts with multiple developers

## Lessons Learned
The most important topics I learned from this project were:

* Coordinating a project with multiple developers requires good version control, and good communication. Not all tasks will be finished in one sprint, and goals need to be modified.
* Linux Kernel is very complex, and minimizing the image in Buildroot requires specific knowledge of packages and drivers required.
* Performance issues arise when handling multiple tasks, especially when it is timing specific like SPI bus control.
* Keeping documentation of tasks done, and maintaining project schedule is crucial to a larger developmental setting.