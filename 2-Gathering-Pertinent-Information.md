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

## Existing Solutions 

###  Arduino Based Self Balancing Platform

![http://www.dnatechindia.com/image/catalog/arduino-self-stabaiizing-platform.jpg](http://www.dnatechindia.com/image/catalog/arduino-self-stabaiizing-platform.jpg)

[view page](www.dnatechindia.com/arduino-self-stabilizing-platform.html)

### Self Balancing Platform

![https://i.ytimg.com/vi/REePuWXmjSY/maxresdefault.jpg](https://i.ytimg.com/vi/REePuWXmjSY/maxresdefault.jpg)

[view video](https://www.youtube.com/watch?v=REePuWXmjSY)

### Four Wheeled Self Balancing Platform

![https://i.ytimg.com/vi/fw1NtF192tA/maxresdefault.jpg](https://i.ytimg.com/vi/fw1NtF192tA/maxresdefault.jpg)



## DIY Projects.
* Page link

[http://shukra.cedt.iisc.ernet.in/edwiki/Self_balancing_platform](http://shukra.cedt.iisc.ernet.in/edwiki/Self_balancing_platform)

[http://www.diva-portal.org/smash/get/diva2:916229/FULLTEXT01.pdf](http://www.diva-portal.org/smash/get/diva2:916229/FULLTEXT01.pdf)


* Video link

[https://www.youtube.com/watch?v=fw1NtF192tA](https://www.youtube.com/watch?v=fw1NtF192tA)

[https://www.youtube.com/watch?v=2kD8k4qUK1Y](https://www.youtube.com/watch?v=2kD8k4qUK1Y)

[https://www.youtube.com/watch?v=REePuWXmjSY](https://www.youtube.com/watch?v=REePuWXmjSY)



## Components And Sub Components
* Arduino UNO
* GY521 Module: MPU6050 MEMS accelerometer and a MEMS gyro
* MG-90 Servo Motor
* Bread Board
* Various Jumper wires
* 40 watt Glue Gun
* Glue stick

### MPU6050 MEMS Sensor
MPU6050 is a MEMS Sensor with an accelerometer and gyro sensor in a single chip. It is very accurate and has an internal 16-bit ADC for each channel. And the sensors interface easily to Arduino using I2C protocol. 
MPU6050 Sensor IC requires 3.3 volts. So we are using GY521 Module which contains MPU6050 IC and a 3.3 volt voltage regulator so you can directly provide 5 volt for operation. This module also has internal pull up resistor for I2C communication so you do not need to provide external pull-up resistors.
### Arduino UNO
The processing unit or the micro-controller unit takes reading from the sensor and according calculates the angle and accordingly controls the platform with servo motor. 
Over here we have used Arduino UNO. Instead you can even use Arduino Nano or if you want to reduce cost you can use Arduino Pro Mini.
### Servo Motor
For Motors we have decided to use Servo motor as it is very easy to operate and has internal feedback mechanism so no external feedback is required for the platform. Over here we have used MG90 Metal gear Servo Motor. Depending on the weight of the stabilizing platform you can change the motor that you require. Higher torque servo motors like MG995, MG996 can also be used.

### Chassis:  
Another place where you should not compromise is with your bots chassis. You can use cardboard, wood, plastic anything that you are good with. But, just make sure the chassis is sturdy and should not wiggle when the bot is trying to balance. I have designed by own chassis on Solidworks inferring from the other bots and 3D printed it. If you have a printer then you can also print the design, the design files will be attached in the upcoming heading.

### Battery: 
 We need a battery that is as light as possible and the operating voltage should be more than 5V so that we can power our Arduino directly without a boost module. So the ideal choice will be a 7.4V Li-polymer battery. Here, since I had a 7.4V Li-ion battery readily available I have used it. But remember a Li-po is advantageous than Li-ion.


## componets
|S no.|Components|Discreption|Image|
|--|----|-----|----|
|1|Arduino UNO|Arduino Uno is a microcontroller board based on the ATmega328P (datasheet). It has 14 digital input/output pins (of which 6 can be used as PWM outputs), 6 analog inputs, a 16 MHz quartz crystal, a USB connection, a power jack, an ICSP header and a reset button.|![https://images-na.ssl-images-amazon.com/images/I/81A621O1eoL._SL1500_.jpg](https://images-na.ssl-images-amazon.com/images/I/81A621O1eoL._SL1500_.jpg)|
|2|GY521 Module: MPU6050 MEMS accelerometer and a MEMS gyro|MEMS gyroscopes, or strictly speaking MEMS angular rate sensors, are used whenever rate of turn (°/s) sensing is required without a fixed point of reference. ... Silicon Sensing’s MEMS gyros all use the same unique patented VSG resonating ring technology to sense rotation rate|![https://pic-microcontroller.com/wp-content/uploads/2013/09/ST-has-MEMS-gyro-for-more-than.jpg](https://pic-microcontroller.com/wp-content/uploads/2013/09/ST-has-MEMS-gyro-for-more-than.jpg)|
|3|MG-90 Servo Motor|A servo motor is an electrical device which can push or rotate an object with great precision. If you want to rotate and object at some specific angles or distance, then you use servo motor.|![https://robokits.co.in/bmz_cache/2/2668bda6d32cf9b5ed58409e7a292c6b.image.1066x800.jpg](https://robokits.co.in/bmz_cache/2/2668bda6d32cf9b5ed58409e7a292c6b.image.1066x800.jpg)|
|4|Bread Board|A breadboard is a solderless device for temporary prototype with electronics and test circuit designs. Most electronic components in electronic circuits can be interconnected by inserting their leads or terminals into the holes and then making connections through wires where appropriate.|![https://images-na.ssl-images-amazon.com/images/I/61v36VyBgVL._SX425_.jpg](https://images-na.ssl-images-amazon.com/images/I/61v36VyBgVL._SX425_.jpg)|
|5|jumper wires| Jumper wires are simply wires that have connector pins at each end, allowing them to be used to connect two points to each other without soldering. Jumper wires are typically used with breadboards and other prototyping tools in order to make it easy to change a circuit as needed. |![https://images-na.ssl-images-amazon.com/images/I/816-FhWxCnL._SL1500_.jpg](https://images-na.ssl-images-amazon.com/images/I/816-FhWxCnL._SL1500_.jpg)|


## Direct Solution Available For Need Statement
![https://i.ytimg.com/vi/REePuWXmjSY/maxresdefault.jpg](https://i.ytimg.com/vi/REePuWXmjSY/maxresdefault.jpg)

## List Of Online-Market, Various Labs And Companies Which Givies Ideas Which Can Be Helpull For Our Project

[https://howtomechatronics.com/projects/diy-arduino-gimbal-self-stabilizing-platform/](https://howtomechatronics.com/projects/diy-arduino-gimbal-self-stabilizing-platform/)

[https://www.youtube.com/watch?v=Y4LAA6hSUyA](https://www.youtube.com/watch?v=Y4LAA6hSUyA)

[https://www.youtube.com/watch?v=2kD8k4qUK1Y](https://www.youtube.com/watch?v=2kD8k4qUK1Y)

[https://www.youtube.com/watch?v=cjV-yDNdeOI](https://www.youtube.com/watch?v=cjV-yDNdeOI)

## Estemated Cost For Components
|s no.|components|cost in rupees|
|----|----|----|
|1|Arduino uno|900|
|2|MEMS Gyro|350|
|3|Servo Motor|490|
|4|100mm wheels|80|
|5|Bread Board|50|
|6|Jumper Wires|90-120|




## REFERENCE LINKS:

1.[https://www.youtube.com/watch?v=fw1NtF192tA](https://www.youtube.com/watch?v=fw1NtF192tA)

2.[https://www.youtube.com/watch?v=2kD8k4qUK1Y](https://www.youtube.com/watch?v=2kD8k4qUK1Y)

3..[http://www.diva-portal.org/smash/get/diva2:916229/FULLTEXT01.pdf](http://www.diva-portal.org/smash/get/diva2:916229/FULLTEXT01.pdf)

4.[http://ijareeie.com/upload/2018/june/12_Multifunctional.pdf](http://ijareeie.com/upload/2018/june/12_Multifunctional.pdf)

5.[http://shukra.cedt.iisc.ernet.in/edwiki/Self_balancing_platform](http://shukra.cedt.iisc.ernet.in/edwiki/Self_balancing_platform)

6[https://www.youtube.com/watch?v=REePuWXmjSY](https://www.youtube.com/watch?v=REePuWXmjSY)