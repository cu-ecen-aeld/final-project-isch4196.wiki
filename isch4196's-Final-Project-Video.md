# Overview
This page provide's an overview of isch4196's contribution to the AESD Final Project 

# Video Outline
Video Link: TODO

The video demonstrates:
* Setup of balbot
* The robot balancing
* Being able to control the robot from a tcp connection
* Being able to see a udp video stream from a host computer

# Challenges
* Implementing a real project in Yocto
* Integrating different libraries into Yocto
* Balancing the robot through tuning PID values

# Lessons Learned
* How to integrate a testing framework into a project
* How to integrate different libraries into Yocto
* How to use and tune a PID controller

# Future Considerations (for students wanting to continue this project)
* Add a velocity PID controller in tandem to angle PID controller for proper balancing
* Replace libcamera-vid with gstreamer for greater control
* Replace pigpio library with own device drivers for MPU-6050 and A4988 (for learning)