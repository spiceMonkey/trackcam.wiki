# Welcome to the trackcam wiki!
I am providing step-by-step guidelines on building a smart camera that can tracks objects. The camera is mounted on a mini pan-tilt base to support the mechanical tracking. A computing module streams in video from the camera and implements some computer vision algorithms to identify and track moving objects through the servos on the pan-tilt base. A motor driver board is probably also needed between the computing module and the servos.

## Hardware Requirement
* Computing Module: Raspberry Pi 3 Model B
* Camera Module: Raspberry Pi 5MP Camera Board Module
* Adafruit Mini Pan-Tilt Kit (https://www.adafruit.com/product/1967)
* Adafruit 16-Channel PWM/Servo HAT for Raspberry Pi (https://www.adafruit.com/product/2327)

## Software Setup
* Operating System: Raspbian Jessie (Kernel Version 4.4) is used in this project
* Programming Language: Python 3.4.2 (the default python3 that comes along with the Raspbian version I use)

## Software Configurations
1. Install virtual environment:
I strongly recommend setting up an individual virtual python environment for each project. With separate virtual environment, you can independently manage project libraries and dependencies and thus avoid a lot of potential issues. To setup virtual environment, you need to first install the virtualenv tool using pip.\

     `sudo pip3 install virtualenv virtualenvwrapper`





