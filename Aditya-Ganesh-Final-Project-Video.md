# Overview

This page provides an overview of Aditya Ganesh's contribution to the Piano Tiles AESD Final Project.

# Video Link and Outline
https://o365coloradoedu-my.sharepoint.com/:v:/g/personal/adga5133_colorado_edu/IQBhrJyZhCbOS4Z-ZPYGwJiGAX1NMpAf6R4TH9MJf-MEKaY?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=wkfUIS

1. Shows the gameplay and how piano tiles works
2. Talks about the buildroot image for the piano tiles game
3. Talks about what frame generation apis involved and how that is reflected in the gameplay

# Tasks Allocated

* Development of frame generations library
* Parsing of beatmaps for frame generation 
* Buildroot setup for rpi

# Challenges

My most difficult challenge in the implementation of project were:

* Development of frame generation apis it required quite a lot of iterations frame generation was tightly integrated with core game logic 
* Buildroot setup took some time to get up and running for the project requirements which include spi driver , mpg123/asla audio , cpu scaling governor setup

# Lessons Learned

The things I learned in this project were:

* Coordination between team members working on closely related tasks is really important
* Buildroot setup becomes more and more complicated when the scope of the project starts increasing
* Documentation of tasks to be done have to be more verbose and more time on design should be spent to reduce changes during the project
