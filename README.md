**Automatic Fire Detection and Suppression Car**

>  Overview

The Automatic Fire Detection and Suppression Car is an autonomous robotics project designed to detect and extinguish fire automatically using embedded systems and sensor-based automation. The system combines flame detection, servo motor control, water suppression mechanisms, and real-time monitoring to create an intelligent fire response robot.

The project is controlled using an Arduino microcontroller and demonstrates practical applications of robotics, automation, and embedded systems in solving real-world safety challenges.



> Features

* Autonomous fire detection using a flame sensor
* Servo-based scanning mechanism for flame searching
* Automatic water hose targeting system
* Automated fire suppression using a water pump
* OLED display for real-time system information
* Four-wheel drive robotic platform
* Dual motor controller system for stable movement
* Real-time autonomous operation without manual intervention


> System Architecture

>  Flame Detection System

The robot uses a flame sensor mounted on a servo motor. The servo continuously sweeps from left to right while scanning the environment for signs of fire.

When a flame is detected:

1. The flame sensor locks onto the detected position.
2. The detection angle is recorded.
3. The water hose servo rotates toward the same direction.
4. The water pump activates automatically.
5. Water is sprayed toward the fire source.
6. Once the flame is extinguished, the system returns to scanning mode.


>  Motion System

The robot uses a four-wheel-drive platform.

> Motor Controllers

The drive system uses:

* Two self-regulated motor controllers
* Each motor controller controls two DC motors

This setup provides:

* Better movement stability
* Improved power distribution
* Efficient motor control for the four-wheel-drive mechanism



>  Water Suppression System

The suppression mechanism includes:

* Water tank
* Water pump
* Servo-mounted water hose
* 12V relay module

The water pump is powered through a 12V relay system, allowing the Arduino to safely control high-power pump operation.


>  Display System

An OLED display is integrated into the robot to provide real-time information and system feedback.

The OLED screen displays:

* Fire detection alerts
* Current operational status
* Scanning activity
* Suppression status
* System responses



>  Main Components

* Arduino uno microcontroller
* Flame sensor
* 2 Servo motors
* OLED display
* 4 DC motors
* 2 Motor controllers
* Water pump
* Water tank
* 12V relay module
* Four-wheel-drive chassis
* Power supply system



> Working Principle

1. The flame sensor servo continuously scans the environment.
2. If fire is detected, the sensor locks onto the flame position.
3. The water hose servo rotates toward the detected angle.
4. The relay activates the water pump.
5. Water is sprayed to extinguish the fire.
6. After suppression, the robot resumes scanning.
7. The OLED display continuously provides live system updates.



> Applications

* Fire safety research
* Robotics and automation learning
* Smart safety systems
* Embedded systems projects
* Educational robotics demonstrations



>  Technologies Used

* Arduino Programming
* Embedded Systems
* Robotics Automation
* Servo Motor Control
* Sensor Integration
* Relay Switching
* Real-Time Monitoring



>  Future Improvements

* Integration of wireless monitoring systems
* Mobile app control and alerts
* Smoke and gas sensor integration
* Autonomous navigation and obstacle avoidance
* AI-based fire detection
* IoT connectivity for remote monitoring


>  Author

Developed by Joshua Maingi  
Computer Science Student | Robotics Enthusiast | Embedded Systems Developer

> Connect With Me
- LinkedIn: Joshua Maingi
- YouTube: TechwithJoshua
- Instagram: Tech with Joshua
- TikTok: TechwithJoshua
 
