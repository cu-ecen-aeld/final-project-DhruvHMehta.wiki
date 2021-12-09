# Overview

## Project Overview
This project aims to build a non contact temperature-based health monitoring system which uses an ultrasonic sensor to detect the presence of a hand and sample its temperature.
The application is to be able to use this system at entry points, such as malls, office complexes or restaurants and indicate the possiblity of an infected person entering the
area. A client will handle the temperature sampling and send this data to a server which uses this data to indicate the health of the person by means of an LED.
The Yocto build environment will be used for the client and server, both of which use the Raspberry Pi.

## Project Goals
* Build a custom Linux system using Yocto.
* Automatically sample the temperature of a body using an I2C temperature sensor and an ultrasonic sensor.
* Establish a client-server communication to share the temperature data and indicate the health of the user.
* Configuring the Yocto build for GPIO and I2C drivers.
 
## Project Motivation
The main motivation for this project is to learn the Yocto build environment and how we can use it to build our health monitoring system. The challenges associated with this 
are configuring the I2C and GPIO drivers, as this is not documented in the yocto-assignments-base/wiki page.

## Block Diagram
![block diagram](https://github.com/cu-ecen-aeld/final-project-DhruvHMehta/blob/master/block%20diagram.png)

# Target Build System
Yocto will be used as the build system for both devices.

# Hardware Platform
Raspberry Pi 3B+ will be used.  
Two such boards will be required, one is checked-out by Dhruv, the other one is checked-out by Rishab.

# Open Source Projects Used
[Yocto](https://www.yoctoproject.org/) will be used for the build environment. Dunfell release is chosen as it is a LTS.  
[libgpiod](https://git.kernel.org/pub/scm/libs/libgpiod/libgpiod.git/) Library used to interface with the gpiochip0 character device driver.

# Previously Discussed Content
* Yocto build system from Assignment 6 will be referenced to understand and implement the same for the Raspberry Pi.
* The aesdsocket application will be reused to receive data from the client.

# New Content
* Yocto build system for Raspberry Pi
* GPIO, I2C Configuration in Yocto
* Client application

# Shared Material
The wiki page for the [basic Yocto image build](https://github.com/cu-ecen-aeld/yocto-assignments-base/wiki/Build-basic-YOCTO-image-for-RaspberryPi)

# Source Code Organization
Yocto Repository will be hosted at [Yocto Repository](https://github.com/cu-ecen-aeld/final-project-Rishab-Shah)

Application code will be hosted at [Application Repository](https://github.com/cu-ecen-aeld/final-project-DhruvHMehta)

# Group Overview

## Team project members:
Dhruv Mehta:
* GPIO Configuration in Yocto
* Ultrasonic sensor integration
* Server code to send temperature and ultrasonic data
* IPC mechanism to send data from sensor program to server program

Rishab Shah:
* Yocto build
* I2C Configuration in Yocto
* Temperature sensor integration
* Client application and data processing

# Student Video Demos
[Dhruv Mehta's Demo Page](https://github.com/cu-ecen-aeld/final-project-DhruvHMehta/wiki/Dhruv-Mehta's-Final-Project-Video)  
[Rishab Shah's Demo Page](https://github.com/cu-ecen-aeld/final-project-Rishab-Shah/wiki/Rishab's-final-Project-video)

# Schedule Page
[Link to Schedule Page](https://github.com/cu-ecen-aeld/final-project-DhruvHMehta/wiki/Final-Project-Schedule-Page)
