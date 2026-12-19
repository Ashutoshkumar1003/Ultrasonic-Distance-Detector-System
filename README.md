# Ultrasonic-Distance-Detector-System
Ultrasonic Distance Detector System using Arduino and Ultrasonic sensor.
## Introduction
The Ultrasonic Distance Detector System measures the distance of an object without touching it. It uses an ultrasonic sensor to send out sound waves and measure how long the echo takes to return. The distance is calculated from this time and shown to the user, and a buzzer warns when an object is too close. The system is low-cost, simple to build and easy to use in many automation projects.

## Objective
- To design and build a system that measures distance using an ultrasonic sensor.
- To display the measured distance in real time.
- To give a warning (buzzer) when an object comes closer than a set distance.
- To learn how sensors, microcontrollers and output devices work together.

## Components Used
- Arduino Uno
- HC-SR04 Ultrasonic Sensor
- Buzzer
- 16x2 LCD display (with I2C module)
- Breadboard
- Jumper wires
- 5V power supply or USB cable

## Working Principle
The system works on the principle of echo ranging.
1. The Arduino sends a 10 µs pulse to the Trig pin of the HC-SR04.
2. The sensor sends out ultrasonic sound waves.
3. The waves hit an object and bounce back to the sensor.
4. The Echo pin stays HIGH for the time the waves take to go and return.
5. The Arduino calculates the distance using:

   Distance = (Time × Speed of sound) / 2 = (Time × 0.0343) / 2 cm

6. The distance is displayed, and the buzzer turns on if it is below the set limit.

## Applications
- Parking assistance and obstacle detection in vehicles
- Obstacle-avoiding robots
- Liquid and water-tank level measurement
- Smart dustbins
- Security and automation systems
- Blind-assist devices

## Author
**Ashutosh Kumar**
B.Tech, Electronics and Instrumentation Engineering
NIT Agartala



My Ultrasonic Distance Detector System project demonstrates real-time distance measurement using an ultrasonic sensor.

Project Photograph

The photograph of my working project is uploaded in this repository.

Project Video

The demonstration video is uploaded in this repository.

Arduino Source Code

The Arduino source code is available in this repository.
