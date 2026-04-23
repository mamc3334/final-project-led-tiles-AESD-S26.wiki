# Overview

**Project Overview:**
LED-tiles is a "Piano Tiles" game implemented on Raspberry Pi with an interface through 16x16 ws281x LED strip. It will be a simpler version of piano tile games such as [osu_mania](https://osu.ppy.sh/wiki/en/Game_mode/osu%21mania), but with notes falling down visually on WS2812b LED. 

Our motivation for this project is our collective interest in video games and music.

**Goals:** 
- :white_check_mark: Create functional and interactive Piano Tiles Game
- :white_check_mark: Demonstrate Linux build system using Buildroot on Raspberry Pi
- :white_check_mark: Use SPI bus to control WS2812B LED Strip during frame generation
- :white_check_mark: Receive input from USB Keyboard including holding key down for extended time without blocking other threads
- :white_check_mark: Handle audio/hardware configurations in buildroot/compilation so audio could be played over the game 
- :x: Create and output distinct audio samples over audio jack (dropped)
- **REACH**: :white_check_mark: Demonstrate ability to perform remote updates (download beatmap)
- **REACH**: :x: Deploy build server using docker - (maybe remote server too)
- **REACH**: :x: Local multiplayer mode
   - Implemented everywhere except for frame generation

**Block Diagram:**

<img width="600" alt="image" src="https://github.com/user-attachments/assets/3f14897d-5636-4fd0-afdb-d97bbf00e873" />

# Target Build System
Buildroot will be used for the build system.

# Hardware Platform
Target hardware for this project is Raspberry Pi 4B. Each member has obtained one board each.
### Peripherals
16 x 16 WS2812b LED strip is used as a peripheral for the project, such as this [16x16 WS2812b LED](https://www.amazon.com/SVFISHKK-Individually-1Pack-16X16-256Pixels/dp/B0CPJ1NG4Q/ref=sr_1_8?crid=35W24WYTWM3GZ&dib=eyJ2IjoiMSJ9.0K_KJP7CUIFgTWW3RMXmeYRNQ01nHNsFYEfzFgJfr9IiJHTjitFzR2h-BQeIDttQiBb6TX4czzFuyge8ZHaam0C1854C2wPn-m_bx97e7VHNL-WBgjAlZKNa-a8Lg4DMP2S1v0AE71sZVL5sCcl3O3060KbgqClHNkZeceVWFf_iYSTlj-s51Y_zacp3bxJ3oHfkeIzLncADZNmdPetO7GQ7xQOpktkZAPvoI9EmpKm9kIuDg1-CxpCQ20ppHLWNHQjTvEI7FMwK6dJeHSkk4t54aIrd1693B_LcfrVRTck.HSbYfXZmZexELUb14w5we4Du9Wlk-JdxlyqFn4ihXyI&dib_tag=se&keywords=ws2812b%2Bled%2Bstrip%2B16x16%2Bmatrix&qid=1774802151&sprefix=%2Caps%2C250&sr=8-8&th=1) available on Amazon or Aliexpress. 

USB Keyboard for keyboard inputs (Keys: A,S,D,F used for player 1)

Audio Jack: Current known Buildroot build does not have audio driver support for 3.5mm Headphone Jack despite being listed in the audio hardware. HDMI audio output is verified to be working.

# Open Source Projects Used
[rpi_ws281x](https://github.com/jgarff/rpi_ws281x): Library for WS2812B LED strip

[mpg123](https://www.mpg123.de/): libmpg123 + libout123, Wrapper Library around ALSA to handle MP3 file playback/audio buffer
[ALSA library for Audio/MIDI](https://github.com/alsa-project/alsa-lib): Not used directly in the project, but necessary for mpg123 to handle PCM

# Previously Discussed Content
Some components will be reused from previous assignments.

Assignment 2: File I/O (partially re-used): for file-handling configuration files and beat-maps

Assignment 4: Buildroot Environment Bring-up (mostly or completely re-used): for a fresh build system with functional game

Assignment 5: Socket Server (partial re-use for aesdsocket): for potential updates from server (beatmap)

Assignment 8: Multithreading (partial re-use for multi-threading handling structure): to distribute workload and handle multiple tasks simultaneously (keyboard input, game logic, audio playback, LED light strip)

Kernel drivers will not be used for this project, but using modprobe to insert audio driver for Pi 4b was necessary.

# New Content
Handling Peripherals (WS2812B): Display a grid of lights, which follows [WS2812b specs](https://cdn-shop.adafruit.com/datasheets/WS2812B.pdf)

Remote updates (from a server): Update configuration and beat-maps from a remote server

Real-Time handling and resource allocation: Handle deadlines (frame-rendering), gracefully transitioning on missed deadline

Char Device Input Processing: Modifying Char Driver input (keyboard, single character) to enable multiple input handling concurrently (keyboard holds, multiple keyboard inputs)

# Shared Material
Project from a previous class (Real-Time Operating System) will be used as a basis for ALSA/ws281x library.

Some re-use of ws281x library from [ECEN 5623 Realtime Microphone Visualizer](https://github.com/AlexRumak/ECEN5623_RealTimeVisualizer), done for ECEN5623 by Hyounjun Chang.

# Source Code Organization
The Buildroot Repository will be hosted in this code repository: [Link](https://github.com/adityaganeshcu2k/finalproject-led-tiles-buildroot)

LED-Tiles Application code will be hosted in this code repository: [Link](https://github.com/mamc3334/final-project-led-tiles-AESD-S26)

Forked version of rpi_ws281x library: [Link](https://github.com/hyounjunchang/ecen5713_rpi_ws281x)

# Group Overview
Team Members: Hyounjun Chang, Aditya Ganesh, Mason McGaffin

**Roles:**  
Hyounjun Chang: **Peripherals**, LED Matrix, Server/Client, Audio Driver, and Peripheral Integration

Aditya Ganesh: **Build System**, Buildroot Configuration, Frame Generation for Core Game (handling LED/game), Performance Analysis

Mason McGaffin: **Core Game Logic:**, Keyboard Input Handling, Game Scoring System, Game Config Parsing, Gameplay Integration

# Schedule Page
[Link to Schedule Page](https://github.com/users/mamc3334/projects/5/views/1)

# Future Work

- Finish integrating 2 player mode.
- Modify submodule to initialize using game config file (rather than simply reading configuration as of right now).
- Containerize and deploy the game using Docker.
- Integrate with AWS ECS to deploy new game images quickly and smoothly.  
- Create game graphics for intro and score display on the LED grid.  
- Develop a tool that allows the user to pass a mp3 song file as an argument and it automatically generates a beatmap file.
- Modify audio player so it play notes/song as the user hits the beats. 