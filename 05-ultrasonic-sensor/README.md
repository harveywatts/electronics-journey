# 05 - Ultrasonic Sensor

I decided to test out the ultrasonic sensor found in my Arduino kit and started by connecting it to the Arduino and then programmed it to measure distances. The sensor works by sending out a high frequency sound pulse through its transmitter. When the sound wave encounters an object, it reflects back towards the sensor and gets detected by its receiver. The Arduino measures the time it took the sound wave to travel to the object and return. Using this time and the speed of sound, the distance is calculated. At first, it was only possible to see the data output on the IDE serial monitor, which is why I decided to add my 16x2 LCD to display the distance.

## Components Used:

- Arduino UNO R3
- HC-SR04 Ultrasonic Ranging Module
- 16x2 LCD
- Breadboard
- Jumper Wires

## What I Learned:

- How an ultrasonic sensor uses sound waves to measure distances.
- How to display live sensor readings on an LCD screen.
- How to make use of the breadboard power rails to connect multiple jumper wires to Arduino 5V.

## Photos:

<img width="4229" height="3270" alt="IMG_3498" src="https://github.com/user-attachments/assets/8c689a68-3a1a-4e2b-a364-b06d2426293a" />
