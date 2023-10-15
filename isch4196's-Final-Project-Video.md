# Overview
This page provide's an overview of isch4196's contribution to the AESD Final Project 

# Video Outline
Video Link: https://drive.google.com/file/d/1oYYqF0V4EGQxiAoT9bWJxnTSIB3yDjXn/view?usp=sharing

The video:
* Explains the project goals
* Discusses the challenges
* Demonstrates setup of balbot
* Demonstrates the robot balancing
* Demonstrates controlling robot from a tcp connection
* Demonstrates viewing udp video stream on a host computer
* Discusses future considerations

# Challenges
* Implementing a real project in Yocto
* Integrating different libraries into Yocto
* Balancing the robot through tuning PID values

# Lessons Learned
* How to integrate a testing framework into a project
* How to integrate different libraries into Yocto
* How to use and tune a PID controller

# Future Considerations
* Add a velocity PID controller in tandem to angle PID controller for proper balancing
* Replace libcamera-vid with gstreamer for greater control
* Replace pigpio library with own device drivers for MPU-6050 and A4988 (for learning)