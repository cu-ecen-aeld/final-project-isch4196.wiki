# Overview
This project is a self-balancing robot with a camera stream to a host. The motivation behind this project stems from wanting to create something that involved physical moving parts, as all of my previous projects been static, with the most being able to interact with some sort of screen. Looking over projects that have been created on the raspberry pi, I thought that this would be something approachable, since it is something that already has been done. Besides this, I also wanted to learn and implement control theory, and most important of all how to integrate things such as GPIO and sensors from a driver and application standpoint. 

This project will utilize a raspberry pi as the embedded linux system to implement the algorithms to control the self-balancing robot. There will be a user application in which the user can look at the camera stream, and also control the robot with the arrow keys. 

![diagram](https://github.com/cu-ecen-aeld/final-project-isch4196/blob/main/images/5307_diagram.png)

# Target Build System
The target build system for this project will be Yocto. From my limited knowledge, Yocto seems to be used more in the workplace, and personally is easier to use.

# Hardware Platform
The hardware platform that will be used for this project is a single raspberry pi 3b. The hardware has been sourced by myself and support for the build platform is provided by the [course wiki](https://github.com/cu-ecen-aeld/yocto-assignments-base/wiki).

# Open Source Projects Used
Here are a list of open source projects that will be used:
* [meta-raspberrypi](https://github.com/agherzan/meta-raspberrypi)
* [pigpio](https://github.com/joan2937/pigpio)
* [libcamera](https://github.com/raspberrypi/libcamera)

# Previously Discussed Content
Previous course content that will be used in the project will primarily be socket programming. This will be used to control the balance bot over wifi, doing this such as moving the bot forward, backward, left, right, etc., for enabling/disabling the camera stream, and adjusting the PID values to make sure the bot actually balances.

Additionally, some previous content that will be used in the project include:
* Signals
* Timers
* Daemons
* Writing yocto recipes
* Device trees

# New Content
TBD: Mention the new content you plan to cover with your assignment, separating between items we've discussed in class already but not included in previous assignments and items we have not yet discussed in class.

New content that may or may not have been discussed extensively in class include:
* Manipulation of GPIO in Linux (in my case I use the pigpio library)
* Integration of a testing framework (ceedling)

# Shared Material
TBD: Detail any portion of the project leveraged from other coursework or using [components from previous semesters](https://github.com/cu-ecen-5013/buildroot-assignments-base/wiki) by yourself or others.

# Source Code Organization
Yocto Repository will be hosted at [link](https://github.com/cu-ecen-aeld/final-project-isch4196)

Application code will be hosted in in a repository at [link](https://github.com/isch4196/balbot)

## Team project members:
isch: mechanical, electrical, firmware

# Schedule Page
[link](https://github.com/users/isch4196/projects/1/views/1)