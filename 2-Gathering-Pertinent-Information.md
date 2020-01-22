# SELF BALANCING PLATFORM

## Need Statement

Tony automation is an automation based company which is engaged in designing machines that balance a platform for various purposes like carrying objects from one place to another and holding mobile phones. It is now looking to expand it for other application.

## Introduction

* Nowadays Self-stabilizing platform finds its use in various applications from as simple as camera stabilization to surgery platforms. It can also be used in ships or vehicles to develop self-leveling anti motion sickness seats, or making Earthquake proof buildings this same mechanism is also used inself balancing scooter also known as hoverboard . The applications can be unlimited and depends upon your imagination.
* Basically, the self-balancing platform consists of a platform which is balanced by the movement of three motors in opposite direction to the movement of the platform. Arduino Mega process the tilt angles obtained from IMU and give instruction to the respective servo motors to rotate by certain angle depending on its previous position to balance or control the platform.
*  IMU consists of ADXL345 Accelerometer and ITG3200 Gyroscope whose outputs are calibrated properly by using FILTER to give the precise angle. This angle is sent to PID or DCM algorithm which measures the error i.e. how far the current position of the platform is from the desired set point (balancing point).

## Theory Of Self Balancing Platform

The platform inclination is sensed by accelerometer and gyroscope sensors and streamed to the microcontroller. Microcontroller filters the input stream using complementary filter and implement a control loop for driving servo motors connected to the same platform through PWM. Thus a closed-loop is established which compensates for the disturbances from the environment.

![http://shukra.cedt.iisc.ernet.in/wiki/images/1/1f/BlockDiagram.jpg](http://shukra.cedt.iisc.ernet.in/wiki/images/1/1f/BlockDiagram.jpg)


4 wheelers..........
## DIY Projects.
* Page link

[https://electricdiylab.com/diy-self-balancing-robot/](https://electricdiylab.com/diy-self-balancing-robot/)

[https://www.instructables.com/id/Arduino-Self-Balancing-Robot-1/](https://www.instructables.com/id/Arduino-Self-Balancing-Robot-1/)


* Video link

[https://youtu.be/9W5S5nqRegU](https://youtu.be/9W5S5nqRegU)

[https://youtu.be/wxJkYuq5Jdw](https://youtu.be/wxJkYuq5Jdw)

## Components And Sub Components

## REFERENCE LINKS:


1. [https://www.youtube.com/watch?v=2kD8k4qUK1Y](https://www.youtube.com/watch?v=2kD8k4qUK1Y)

2. [https://www.youtube.com/watch?v=FOzuSi3w5Jg](https://www.youtube.com/watch?v=FOzuSi3w5Jg)

3. [http://shukra.cedt.iisc.ernet.in/edwiki/Self_balancing_platform](http://shukra.cedt.iisc.ernet.in/edwiki/Self_balancing_platform)

4. [https://hackaday.io/project/162871-self-balancing-platform](https://hackaday.io/project/162871-self-balancing-platform)

5. [https://www.g9toengineering.com/MechatronicsStudio/SelfBalancingPlatform.htm](https://www.g9toengineering.com/MechatronicsStudio/SelfBalancingPlatform.htm)

6. [http://www.diva-portal.org/smash/get/diva2:916229/FULLTEXT01.pdf](http://www.diva-portal.org/smash/get/diva2:916229/FULLTEXT01.pdf)

7. [https://www.dnatechindia.com/arduino-self-stabilizing-platform.html](https://www.dnatechindia.com/arduino-self-stabilizing-platform.html)

8. [https://hackster.imgix.net/uploads/cover_image/file/133603/FullSizeRender%206.jpg?auto=compress%2Cformat&w=900&h=675&fit=min](https://hackster.imgix.net/uploads/cover_image/file/133603/FullSizeRender%206.jpg?auto=compress%2Cformat&w=900&h=675&fit=min)

9. [https://www.amazon.in/VIVE-Balance-Board-Skateboard-Gymnastics/dp/B075Y27ZFK](https://www.amazon.in/VIVE-Balance-Board-Skateboard-Gymnastics/dp/B075Y27ZFK)

10. [https://www.slideshare.net/adeelaaslam1/ppt-two-wheel-self-balancing-robot](https://www.slideshare.net/adeelaaslam1/ppt-two-wheel-self-balancing-robot)

11. [https://link.springer.com/chapter/10.1007/11536444_29](https://link.springer.com/chapter/10.1007/11536444_29)