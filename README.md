# Line-Following-Robot-without-arduino
Line Following Robot using IR sensors and L293D motor driver without Arduino

## Overview
This project demonstrates the design and implementation of a **line following robot without using any microcontroller**.  
The robot follows a predefined path using **IR sensors and analog comparator logic**, making it a low-cost and efficient hardware-based solution.

## Components Used
- IR Transmitter & Receiver
- Comparator IC (LM358)
- DC Motors
- Motor Driver (L293D)
- Resistors, LEDs
- Power Supply (Battery)

## Working Principle
IR sensors detect the reflected infrared light from the surface.  
- White surface → high reflection  
- Black line → low reflection  

The comparator processes the sensor output and controls the motor driver accordingly:
- Both sensors on white → move forward
- Left sensor on black → turn left
- Right sensor on black → turn right
- Both sensors on black → stop

## Circuit Diagram
The complete circuit diagram used in this project is shown below.
![Circuit Diagram](cir-dia.png)

## Hardware Implementation
 The hardware image of this project is shown below.
 ![Hardware Setup](assembled_robot.jpg)

## Documentation
 [Click here to view the complete project report (PDF)](Line%20following%20Robot-report.pdf)

## Applications
- Autonomous navigation systems
- Industrial material handling
- Educational robotics

## Skills Gained
- Analog electronics
- Sensor interfacing
- Comparator-based logic design
- Hardware debugging

## Contributors
Roshinee P
Nivetha N
Faziya B

