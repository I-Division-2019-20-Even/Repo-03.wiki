# SELF BALANCING ROBOT
## Need Statement
Tony automation is an automation based company which is engaged in designing machines that balance a platform for various purposes like carrying objects from one place to another and holding mobile phones. It is now looking to expand it for other applicatio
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

|S.No.|components|Figure|
|----|-----|-----|
|1.|Arduino Nano|![https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTo3HmbOtDGsMFGE_y8NyeAbTqbfXAJuhcHPe8c7jJKiRQKZOAAgw&s](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTo3HmbOtDGsMFGE_y8NyeAbTqbfXAJuhcHPe8c7jJKiRQKZOAAgw&s)
|2.|MPU605 Gyro sensor|![https://www.electronicwings.com/public/images/user_images/images/Sensor%20%26%20Modules/MPU6050/MPU6050%20Module.jpg](https://www.electronicwings.com/public/images/user_images/images/Sensor%20%26%20Modules/MPU6050/MPU6050%20Module.jpg)
|3.|Nema 17 Stepper motors|![https://robu.in/wp-content/uploads/2017/12/ROBU-5.jpg](https://robu.in/wp-content/uploads/2017/12/ROBU-5.jpg)
|4.|100mm Wheels|![https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTu4asgjBU_CB_rUjiUl0lfrE8fx0tA74vMALm8lgwtvw6g3aAn2g&s](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTu4asgjBU_CB_rUjiUl0lfrE8fx0tA74vMALm8lgwtvw6g3aAn2g&s)
|5.|A4988 Stepper driver IC|![https://5.imimg.com/data5/GZ/LX/HA/SELLER-3139576/stepper-motor-driver-module-a4988-500x500.jpg](https://5.imimg.com/data5/GZ/LX/HA/SELLER-3139576/stepper-motor-driver-module-a4988-500x500.jpg)
|6.|HC-05 Bluetooth module|![https://gloimg.gbtcdn.com/soa/gb/2015/201507/goods_img_big-v1/1438017193082-P-2853447.jpg](https://gloimg.gbtcdn.com/soa/gb/2015/201507/goods_img_big-v1/1438017193082-P-2853447.jpg)
|7.|4mm MDF board|![https://images-na.ssl-images-amazon.com/images/I/414fl9Q9P8L._SX466_.jpg](https://images-na.ssl-images-amazon.com/images/I/414fl9Q9P8L._SX466_.jpg)
|8.|150mm M5 threaded rods|![http://www.zeppy.io/l.php?u=EQsfZWYkYor1G2pem4pTaSMcU6HP_SLASH_O0tygR8jqVF7R8imrUYsLBOljrm3Msj6vKtehEoHOJzbwSnPbMTLLQQLFqiyjDMdA69dgM4skNaQ9Ud1AJB0SE0UfWGjepSg71MMVrgA_PLUS_FfKSbSDzWDvayBnQzGqMcCG0MfGkjakMbvGYmyjWJsBtVyDY_PLUS_tgBkBbYu2](http://www.zeppy.io/l.php?u=EQsfZWYkYor1G2pem4pTaSMcU6HP_SLASH_O0tygR8jqVF7R8imrUYsLBOljrm3Msj6vKtehEoHOJzbwSnPbMTLLQQLFqiyjDMdA69dgM4skNaQ9Ud1AJB0SE0UfWGjepSg71MMVrgA_PLUS_FfKSbSDzWDvayBnQzGqMcCG0MfGkjakMbvGYmyjWJsBtVyDY_PLUS_tgBkBbYu2)
|9.|some nuts and bolts|![https://5.imimg.com/data5/KN/HE/MY-6906151/fan-shafts-250x250.jpg](https://5.imimg.com/data5/KN/HE/MY-6906151/fan-shafts-250x250.jpg)
|10|jumper wires|![https://images-na.ssl-images-amazon.com/images/I/816-FhWxCnL._SL1500_.jpg](https://images-na.ssl-images-amazon.com/images/I/816-FhWxCnL._SL1500_.jpg)|


## Direct Solution Available For The Need Statement

![https://maker.pro/storage/d1d3c0e/d1d3c0e19bf7ee3f06511ee60e4f378b.jpeg](https://maker.pro/storage/d1d3c0e/d1d3c0e19bf7ee3f06511ee60e4f378b.jpeg)

[view page](https://maker.pro/arduino/projects/build-arduino-self-balancing-robot)

## Links Of Online-market,Various labs And Companies Which Gives Ideas or Hint  Which Can Be Helpfull For Our Project

[https://www.amazon.in/MakeBlock-Project-Self-balancing-Robot/dp/B071HY4TBV/ref=sr_1_2?crid=1QYY94A53FCH1&keywords=self+balancing+robot&qid=1579674678&sprefix=self+ba%2Caps%2C491&sr=8-2](https://www.amazon.in/MakeBlock-Project-Self-balancing-Robot/dp/B071HY4TBV/ref=sr_1_2?crid=1QYY94A53FCH1&keywords=self+balancing+robot&qid=1579674678&sprefix=self+ba%2Caps%2C491&sr=8-2)

[https://www.instructables.com/id/Arduino-Self-Balancing-Robot-1/](https://www.instructables.com/id/Arduino-Self-Balancing-Robot-1/)

[https://www.dezeen.com/2016/01/08/ninebot-robot-segway-hoverboard-ces-2016/](https://www.dezeen.com/2016/01/08/ninebot-robot-segway-hoverboard-ces-2016/)

[https://www.amazon.in/Electrobot-Self-Balancing-Accelerometer-Gyroscope-Tutorial/dp/B07MXZYWVP/ref=sr_1_10?crid=1QYY94A53FCH1&keywords=self+balancing+robot&qid=1579674678&sprefix=self+ba%2Caps%2C491&sr=8-1](https://www.amazon.in/Electrobot-Self-Balancing-Accelerometer-Gyroscope-Tutorial/dp/B07MXZYWVP/ref=sr_1_10?crid=1QYY94A53FCH1&keywords=self+balancing+robot&qid=1579674678&sprefix=self+ba%2Caps%2C491&sr=8-1)

