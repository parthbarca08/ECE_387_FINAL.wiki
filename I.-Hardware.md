# Hardware Explination

There are 3 parts to this project.
1. ARDUINO UNO
2. IMU BREAKOUT - MPU-9250
3. 16x32 RGB LED MATRIX

### Arduino Uno
![](https://www.arduino.cc/en/uploads/Products/Uno.jpg)

The Arduino Uno is one of Arduino's most standard microcontrollers. It is used by many for board prototyping. It uses the ATMega 328p as it's processor and it has 64Kb of memory. You can buy one at [Arduino's website](https://store.arduino.cc/usa/arduino-uno-rev3) for $24.95 + s&h.

I used the Arduino Uno, due to its versatility and ease of use, also because i already owned one. Being familiar with the Uno, I was able to debug the system more easily than i could if i was using a microcontroller I was not comfortable using.   

### IMU BREAKOUT - MPU-9250
![](https://cdn.sparkfun.com//assets/parts/1/1/3/0/6/13762-01a.jpg)

The Sparkfun MPU-9250 IMU Breakout features the latest 9-axis MEMS sensor from InvenSense. This chip contains a 3-axis gyroscope as well as a 3-axis accelerometer (which is what I utilized in my project), as well as a 3-axis magnetometer. 
You can buy on at [SparkFun's website](https://www.sparkfun.com/products/13762) for $14.95 + s&h.

I used the Sparkfun MPU-9250 because it was a well advertised product and it met my needs. In hindsight I would have bought the same IMU(inertial mass unit), however I would have bought it from a different source to potentially reduce the cost. Overall this chip was trouble free and i was able to learn a lot of exciting new things about how i can integrate this with other projects in the future!

### 16x32 RGB LED MATRIX
![](http://www.robotics4geeks.com/2350-large_default/medium-16x32-rgb-led-matrix-panel.jpg)

This is an RGB LED Matrix panel that has various features and is capable of displaying a multitude of different characters and objects. These panels require 12 digital pins (6 bit data, 6 bit control) and a good 5V supply, up to 2A per panel. 
The wiring diagrams and set up can be found at adafruit's website: [Matrix Set-up](https://learn.adafruit.com/32x16-32x32-rgb-led-matrix/) , also you can purchase one at [Adafruit's website](https://www.adafruit.com/product/420) for $24.95 + s&h.

The reason behind using the adafruit RGB LED MATRIX was because it looks cool. I could have gone with using a small single color matrix for my purposes, however I choose to venture out and utilize a Multi-color matrix! This Matrix is a beast! The set up was long and somewhat confusing, and the sample code that they provide to start you with does not even work, however if you know what you are doing it is a great investment and will guarantee to make your project look its best! 