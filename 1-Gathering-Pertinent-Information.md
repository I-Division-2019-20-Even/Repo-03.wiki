# SELF BALANCING ROBOT
## Need Statement
Tony automation is an automation based company which is engaged in designing machines that balance a platform for various purposes like carrying objects from one place to another and holding mobile phones. It is now looking to expand it for other applications.
## Introduction
* The fields of robotics has dominated the minds of people around the world. It was actually the dream of humans to create such a machine that replicates them in every aspect of daily life. Such a machine that reflects their thoughts, gestures, postures and perform the daily life activities. 
* Development in this field for a last couple of decades has transformed dreams into reality. With the use of efficient microcontrollers and sensitive sensors has helped a lot in achieving this milestone. Now robots can be seen in our daily life. 
* Robotics has been advancing in the recent years with the development of systems bearing more and more complicated designs and handling complicated tasks.
*  Self Balancing Robot is one such step which promotes that a robot should be able to have locomotion using the balancing capabilities just as the humans also possess.
## Mechanism Involved In Balancing
To keep the robot balanced, the motors must counteract the robot falling. This action requires feedback and correcting elements. The feedback element is the MPU6050 gyroscope + accelerometer, which gives both acceleration and rotation in all three axes. The Arduino uses this to know the current orientation of the robot. The correcting element is the motor and wheel combination.
![mechanism](https://maker.pro/storage/a73ee39/a73ee39c4a077e861250ba7cdd6935db.jpeg)

## Existing Solution
### Aurdino Self Balancing Robot
* The self-balancing robot is similar to an upside down pendulum. Unlike a normal pendulum which keeps on swinging once given a nudge, this inverted pendulum cannot stay balanced on its own. It will simply fall over. Then how do we balance it? Consider balancing a broomstick on our index finger which is a classic example of balancing an inverted pendulum. We move our finger in the direction in which the stick is falling. Similar is the case with a self-balancing robot, only that the robot will fall either forward or backward. Just like how we balance a stick on our finger, we balance the robot by driving its wheels in the direction in which it is falling. What we are trying to do here is to keep the center of gravity of the robot exactly above the pivot point.
![1 image](https://cdn.instructables.com/FP1/I58F/J20PI3IE/FP1I58FJ20PI3IE.LARGE.jpg?auto=webp&frame=1&crop=3:2&width=414&fit=bounds)

[view page](https://www.instructables.com/id/Arduino-Self-Balancing-Robot-1/)

### Balancing Robot With Ultrasonic Sensor
Normally balancing bots use motors and gyros,but my minimal bot uses just servos and an untrasonic distance sensor.   Used an old boe-bot platform: 2x continuous rotation servos Aluminium base The boe-bot came with a a basic stamp MCU, so I replaced that with an Arduino Uno Boe-bot's are normally rover type bots, but I moved the servo/wheel mountings to the edge and stood it up on its end to make a balancing robot.


![ultrasonic sensor bot](https://www.robotshop.com/community/uploads/robots/m/i/mikerr/imported/c3c322172fb74c58b003f51996b3ac96/full.jpg?v=20180913173633)

[view page](https://www.robotshop.com/community/robots/show/balancing-bot-with-ultrasonic-sensor-no-gyros)

### Arduino Self Balancing Robot
Self balancing robot is the bot balance itself on two wheels, by constantly correcting its position.
A Gyro sensor is used in self balancing robot, which continuously sends the robot orientation data to the controller.
on the basis of this data controller command the motor to run forward or reverse to maintain the position of robot up straight.

![https://secureservercdn.net/198.71.233.106/k8u.855.myftpupload.com/wp-content/uploads/2019/09/THUMNNNNNN-1024x576.png](https://secureservercdn.net/198.71.233.106/k8u.855.myftpupload.com/wp-content/uploads/2019/09/THUMNNNNNN-1024x576.png)

[view page](https://electricdiylab.com/diy-self-balancing-robot/)


## DIY Projects.
* Page link

[https://electricdiylab.com/diy-self-balancing-robot/](https://electricdiylab.com/diy-self-balancing-robot/)

[https://www.instructables.com/id/Arduino-Self-Balancing-Robot-1/](https://www.instructables.com/id/Arduino-Self-Balancing-Robot-1/)


* Video link

[https://youtu.be/9W5S5nqRegU](https://youtu.be/9W5S5nqRegU)

[https://youtu.be/wxJkYuq5Jdw](https://youtu.be/wxJkYuq5Jdw)

## Components And Sub Components

* Arduino UNO
* Geared DC motors (Yellow coloured) – 2Nos
* L298N Motor Driver Module
* MPU6050
* A pair of wheels
* 7.4V Li-ion Battery
* Connecting wires

Controller:  The controller that I have used here is Arduino UNO, why because it is simply easy to use. You can also use a Arduino Nano or Arduino mini but I would recommend you to stick with UNO since we can program it directly without any external hardware.

Motors:  The best choice of motor that you can use for a self balancing robot, without a doubt will be Stepper motor. But To keep things simple I have used a DC gear motor. Yes it is not mandatory to have a stepper; the bot works fine with these cheap commonly available yellow coloured DC gear motors as well.


Motor Driver: If you have selected the DC gear motors like mine then you can either use the L298N driver module like me, or even a L293D should work just fine. Learn more about controlling DC motor using L293D and Arduino.

Wheels: Do not under estimate these guys; I had a tough time figuring out that the problem was with my wheels. So make sure your wheels have good grip over the floor you are using. Watch closely, your grip should never allow your wheels to skit on the floor. 

Accelerometer and Gyroscope: The best choice of Accelerometer and Gyroscope for your bot will be the MPU6050. So do not attempt to build one with a normal Accelerometer like ADXL345 or something like that, it just won’t work. You will know why at the end of this article. You can also check our dedicated article on using MPU6050 with Arduino.

Battery:  We need a battery that is as light as possible and the operating voltage should be more than 5V so that we can power our Arduino directly without a boost module. So the ideal choice will be a 7.4V Li-polymer battery. Here, since I had a 7.4V Li-ion battery readily available I have used it. But remember a Li-po is advantageous than Li-ion.

Chassis:  Another place where you should not compromise is with your bots chassis. You can use cardboard, wood, plastic anything that you are good with. But, just make sure the chassis is sturdy and should not wiggle when the bot is trying to balance. I have designed by own chassis on Solidworks inferring from the other bots and 3D printed it. If you have a printer then you can also print the design, the design files will be attached in the upcoming heading.

|S.No.|components|Discreption|Figure|
|----|-----|-----|-----|
|1.|Arduino Nano|Arduino is an open-source hardware and software company, project and user community that ... brace matching, and syntax highlighting, and provides simple one-click mechanisms to compile and upload programs to an Arduino board.|![https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTo3HmbOtDGsMFGE_y8NyeAbTqbfXAJuhcHPe8c7jJKiRQKZOAAgw&s](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTo3HmbOtDGsMFGE_y8NyeAbTqbfXAJuhcHPe8c7jJKiRQKZOAAgw&s)
|2.|MPU605 Gyro sensor|The MPU 6050 is a 6 DOF (degrees of freedom) or a six-axis IMU sensor, which means that it gives six values as output: three values from the accelerometer and three from the gyroscope. The MPU 6050 is a sensor based on MEMS (micro electro mechanical systems) technology|![https://www.electronicwings.com/public/images/user_images/images/Sensor%20%26%20Modules/MPU6050/MPU6050%20Module.jpg](https://www.electronicwings.com/public/images/user_images/images/Sensor%20%26%20Modules/MPU6050/MPU6050%20Module.jpg)
|3.|Nema 17 Stepper motors|The stepper motor driver receives step and direction signals from the indexer or control system and converts them into electrical signals to run the step motor. One pulse is required for every step of the motor shaft.|![https://robu.in/wp-content/uploads/2017/12/ROBU-5.jpg](https://robu.in/wp-content/uploads/2017/12/ROBU-5.jpg)
|4.|100mm Wheels|Wheels reduce friction. Instead of simply sliding over the ground, the wheels dig in and rotate, turning around sturdy rods called axles|![https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTu4asgjBU_CB_rUjiUl0lfrE8fx0tA74vMALm8lgwtvw6g3aAn2g&s](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTu4asgjBU_CB_rUjiUl0lfrE8fx0tA74vMALm8lgwtvw6g3aAn2g&s)
|5.|A4988 Stepper driver IC|The device has two H-bridge drivers and a microstepping indexer, and is intended to drive a bipolar stepper motor. The output driver block consists of N-channel power MOSFET's configured as full H-bridges to drive the motor windings|![https://5.imimg.com/data5/GZ/LX/HA/SELLER-3139576/stepper-motor-driver-module-a4988-500x500.jpg](https://5.imimg.com/data5/GZ/LX/HA/SELLER-3139576/stepper-motor-driver-module-a4988-500x500.jpg)
|6.|HC-05 Bluetooth module|HC-05 Bluetooth module provides switching mode between master and slave mode which means it able to use neither receiving nor transmitting data.|![https://gloimg.gbtcdn.com/soa/gb/2015/201507/goods_img_big-v1/1438017193082-P-2853447.jpg](https://gloimg.gbtcdn.com/soa/gb/2015/201507/goods_img_big-v1/1438017193082-P-2853447.jpg)
|7.|4mm MDF board|Medium density fiberboard (MDF) is a composite product used in many home and professional projects|![https://images-na.ssl-images-amazon.com/images/I/414fl9Q9P8L._SX466_.jpg](https://images-na.ssl-images-amazon.com/images/I/414fl9Q9P8L._SX466_.jpg)
|8.|150mm M5 threaded rods|A threaded rod, also known as a stud, is a relatively long rod that is threaded on both ends; the thread may extend along the complete length of the rod.|![https://images-na.ssl-images-amazon.com/images/I/6161UqN3yIL._AC_SL1190_.jpg](https://images-na.ssl-images-amazon.com/images/I/6161UqN3yIL._AC_SL1190_.jpg)|
|9.|some nuts and bolts|A nut is a type of fastener with a threaded hole. Nuts are almost always used in conjunction with a mating bolt to fasten multiple parts together. |![https://5.imimg.com/data5/KN/HE/MY-6906151/fan-shafts-250x250.jpg](https://5.imimg.com/data5/KN/HE/MY-6906151/fan-shafts-250x250.jpg)|
|10|jumper wires| Jumper wires are simply wires that have connector pins at each end, allowing them to be used to connect two points to each other without soldering. Jumper wires are typically used with breadboards and other prototyping tools in order to make it easy to change a circuit as needed. |![https://images-na.ssl-images-amazon.com/images/I/816-FhWxCnL._SL1500_.jpg](https://images-na.ssl-images-amazon.com/images/I/816-FhWxCnL._SL1500_.jpg)|


## Direct Solution Available For The Need Statement

![https://maker.pro/storage/d1d3c0e/d1d3c0e19bf7ee3f06511ee60e4f378b.jpeg](https://maker.pro/storage/d1d3c0e/d1d3c0e19bf7ee3f06511ee60e4f378b.jpeg)

[view page](https://maker.pro/arduino/projects/build-arduino-self-balancing-robot)

## Links Of Online-market,Various labs And Companies Which Gives Ideas or Hint  Which Can Be Helpfull For Our Project

[https://www.amazon.in/MakeBlock-Project-Self-balancing-Robot/dp/B071HY4TBV/ref=sr_1_2?crid=1QYY94A53FCH1&keywords=self+balancing+robot&qid=1579674678&sprefix=self+ba%2Caps%2C491&sr=8-2](https://www.amazon.in/MakeBlock-Project-Self-balancing-Robot/dp/B071HY4TBV/ref=sr_1_2?crid=1QYY94A53FCH1&keywords=self+balancing+robot&qid=1579674678&sprefix=self+ba%2Caps%2C491&sr=8-2)

[https://www.instructables.com/id/Arduino-Self-Balancing-Robot-1/](https://www.instructables.com/id/Arduino-Self-Balancing-Robot-1/)

[https://www.dezeen.com/2016/01/08/ninebot-robot-segway-hoverboard-ces-2016/](https://www.dezeen.com/2016/01/08/ninebot-robot-segway-hoverboard-ces-2016/)

[https://www.amazon.in/Electrobot-Self-Balancing-Accelerometer-Gyroscope-Tutorial/dp/B07MXZYWVP/ref=sr_1_10?crid=1QYY94A53FCH1&keywords=self+balancing+robot&qid=1579674678&sprefix=self+ba%2Caps%2C491&sr=8-1](https://www.amazon.in/Electrobot-Self-Balancing-Accelerometer-Gyroscope-Tutorial/dp/B07MXZYWVP/ref=sr_1_10?crid=1QYY94A53FCH1&keywords=self+balancing+robot&qid=1579674678&sprefix=self+ba%2Caps%2C491&sr=8-1)


## Estemated Cost For Components
|s no.|components|cost in rupees|
|----|----|----|
|1|Arduino Nano|900|
|2|MPU605|150|
|3|Nema 17 Stepper Motor|490|
|4|100mm wheels|80|
|5|A4988 Stepper Driver|95|
|6|HC-5 Bluetooth Module|230|
|7|Jumper Wires|90-120|


## REFERENCE LINKS:
1. [https://circuitdigest.com/microcontroller-projects/arduino-floor-cleaning-robot](https://circuitdigest.com/microcontroller-projects/arduino-floor-cleaning-robot)

2. [https://youtu.be/9W5S5nqRegU](https://youtu.be/9W5S5nqRegU)

3. [https://youtu.be/wxJkYuq5Jdw](https://youtu.be/wxJkYuq5Jdw)


4. [https://electricdiylab.com/diy-self-balancing-robot/](https://electricdiylab.com/diy-self-balancing-robot/)


5. [https://create.arduino.cc/projecthub/twob/self-balancing-robot-using-blubug-8894c6?ref=similar&ref_id=143354&offset=3](https://create.arduino.cc/projecthub/twob/self-balancing-robot-using-blubug-8894c6?ref=similar&ref_id=143354&offset=3)

6. [https://www.instructables.com/id/Arduino-Self-Balancing-Robot-1/](https://www.instructables.com/id/Arduino-Self-Balancing-Robot-1/)

7. [https://www.youtube.com/watch?v=fw1NtF192tA](https://www.youtube.com/watch?v=fw1NtF192tA)



8. [https://maker.pro/arduino/projects/build-arduino-self-balancing-robot](https://maker.pro/arduino/projects/build-arduino-self-balancing-robot)

9. [https://electronicsforu.com/electronics-projects/arduino-self-balancing-robot-segway](https://electronicsforu.com/electronics-projects/arduino-self-balancing-robot-segway)

10. [https://www.hackster.io/mircemk/arduino-self-balancing-robot-with-mpu6050-and-l293-5f9a05](https://www.hackster.io/mircemk/arduino-self-balancing-robot-with-mpu6050-and-l293-5f9a05)


11. [http://www.brokking.net/yabr_main.html](http://www.brokking.net/yabr_main.html)

12. [https://engineering.eckovation.com/self-balancing-robot/](https://engineering.eckovation.com/self-balancing-robot/)


13. [https://circuitdigest.com/sites/default/files/projectimage_mic/DIY-Self-Balancing-Robot-using-Arduino.jpg](https://circuitdigest.com/sites/default/files/projectimage_mic/DIY-Self-Balancing-Robot-using-Arduino.jpg)

  14. [https://wiki.aalto.fi/display/MEX/Self-balancing+robot](https://wiki.aalto.fi/display/MEX/Self-balancing+robot)
   
15. [https://en.wikipedia.org/wiki/Category:Two-wheeled_balancing_robots](https://en.wikipedia.org/wiki/Category:Two-wheeled_balancing_robots)
