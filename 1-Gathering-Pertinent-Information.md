# SELF BALANCING ROBOT
## Need Statement
Tony automation is an automation based company which is engaged in designing machines that balance a platform for various purposes like carrying objects from one place to another and holding mobile phones. It is now looking to expand it for other applicatio
## Introduction
* The field of robotics has dominated the minds of people around the world. It was actually the dream of humans to create such a machine that replicates them in every aspect of daily life. Such a machine that reflects their thoughts, gestures, postures and perform the daily life activities. 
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

## Aurdino Based Self Balancing Platform
* Nowadays Self-stabilizing platform finds its use in various applications from as simple as camera stabilization to surgery platforms. It can also be used in ships or vehicles to develop self-leveling anti motion sickness seats, or making Earthquake proof buildings this same mechanism is also used inself balancing scooter also known as hoverboard . The applications can be unlimited and depends upon your imagination.
Over here we will show you how to make your own one axis Self-stabilizing platform. You can modify the project and you two motors to make a two axis Self-stabilizing platform.

![http://www.dnatechindia.com/image/catalog/arduino-self-stabaiizing-platform.jpg](http://www.dnatechindia.com/image/catalog/arduino-self-stabaiizing-platform.jpg)

[https://youtu.be/2kD8k4qUK1Y](https://youtu.be/2kD8k4qUK1Y) 

[view page](https://www.dnatechindia.com/arduino-self-stabilizing-platform.html)

                              

## DIY Projects.
* Page link

[https://electricdiylab.com/diy-self-balancing-robot/](https://electricdiylab.com/diy-self-balancing-robot/)

[https://www.instructables.com/id/Arduino-Self-Balancing-Robot-1/](https://www.instructables.com/id/Arduino-Self-Balancing-Robot-1/)

* Video link

[https://youtu.be/9W5S5nqRegU](https://youtu.be/9W5S5nqRegU)

[https://youtu.be/wxJkYuq5Jdw](https://youtu.be/wxJkYuq5Jdw)

#components required 

|S.No.|components|source|
|----|-----|-----|
|1.|Arduino Nano|
|2.|MPU605 Gyro sensor|
|3.|Nema 17 Stepper motors|
|4.|100mm Wheels|
|5.|A4988 Stepper driver IC|
|6.|HC-05 Bluetooth module|
|7.|4mm MDF board|
|8.|150mm M5 threaded rods|
|9.|some nuts and bolts|