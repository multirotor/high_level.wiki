Compiling the code:
g++ -Wall -g main.cpp 360lazer/360lazer.cpp lidarLite/lidarLite.cpp -I sdk/include/ -I 360lazer/ -I lidarLite/ -o main rplidar_package.a -lpthread -lstdc++ -lwiringPi -lwiringPiDev -lrt

In order to do this you should have installed wiringPi, which you can find here:
https://github.com/WiringPi/WiringPi

And how to install:
https://github.com/WiringPi/WiringPi/blob/master/INSTALL

It is assumed that the 360 lazer scanner is connected through UART and LidarLite through i2c, and that i2c is enabled in Pi as well as a working g++ compiler/linker.