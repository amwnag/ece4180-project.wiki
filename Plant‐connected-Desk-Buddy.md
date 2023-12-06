## Authors

Amanda Wang <br> 
Devaughn Menezes <br> 
Eileen Liu <br> 
Sophia Griffith <br> 

## Overview

This project aims to create an interactive desk toy that remotely monitors soil conditions of a plant nearby. The LCD screen displays information about soil moisture, connectivity, and audio levels. An alarm will sound every [] minutes if the moisture levels are below a specific threshold. The volume of this alarm is controlled through an input dial on the desk buddy.
<br> <br>
![Overview of Plant Desk Buddy Project](https://github.com/amwnag/ece4180-project/blob/desk/PlantBuddyOverview1.drawio.png)
<br> <br>
Three microcontrollers were used along with peripheral hardware elements to implement the desk buddy. One Raspberry Pi Zero W (Plant Pi) reads in moisture data from the sensor and a connected ADC. The plant pi communicates this data to another Raspberry Pi Zero W (Desk Pi) over bluetooth. An mbed microcontroller receives the same data from the Desk Pi over a serial connection, and then updates the user interface display.

## Parts List

**Hardware Components**
* 2x [Raspberry Pi Zero W](https://www.raspberrypi.com/products/raspberry-pi-zero-w/)
* 1x [mbed LPC 1768](https://os.mbed.com/platforms/mbed-LPC1768/)
* 1x [Potentiometer](https://www.sparkfun.com/products/9806)
* 1x [ADS1115](https://github.com/ControlEverythingCommunity/ADS1115/tree/master)
* 1x [Soil moisture sensor](https://github.com/sparkfun/Soil_Moisture_Sensor)
* 1x [uLCD display](https://os.mbed.com/users/4180_1/notebook/ulcd-144-g2-128-by-128-color-lcd/)
* 1x [Speaker](https://www.sparkfun.com/products/11089)
* 1x [2N3904 Driver Transistor](https://www.digikey.com/en/products/detail/nte-electronics-inc/2N3904/11648305)

