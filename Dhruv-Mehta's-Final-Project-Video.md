# Overview

This page provide's an overview of Dhruv Mehta's contribution to the AESD Final Project - Health Monitoring System

# Video Outline
See [Video Link](https://drive.google.com/file/d/1IdYsWeQYEXWdadrZoDtOeMx-LhhMsmoG/view?usp=sharing)

The video demonstrates:
* Interfacing the ultrasonic sensor using libgpiod library.
* Integrated sensor code which samples the distance and temperature of an object and passes it to the server using a message queue.
* Communication between the server and client to pass the sensor data.

## Challenges
My most difficult challenges when implementing this project were:
* Figuring out and using the GPIO interface. Documentation and examples for the libgpiod library were not as easy to find as the sysfs method.
Compiling the code on the VM, followed by making the recipe for the application was a bit challenging.
* Using the event-based GPIO read APIs in libgpiod proved to be a challenge. I ended up polling the pins for reading.
* The system integration to pass data between the sensor and server code and then to the client. I experimented between using fifos and message queues to pass the data.

## Lessons Learned
The most important topics I learned from this project were:
* I have a better idea about Yocto & its terminologies and have learnt to build an image for a target hardware platform (Raspberry Pi).
* How to use open-source projects, read the Yocto reference manual.
* The importance of documenting progress, efforts and an issue tracking system.
