## Authors

Amanda Wang <br> 
Devaughn Menezes <br> 
Eileen Liu <br> 
Sophia Griffith <br> 

## Overview

This project aims to create an interactive desk toy that remotely monitors soil conditions of a plant nearby. The LCD screen displays information about soil moisture, connectivity, and audio levels. An alarm will sound every [] minutes if the moisture levels are below a specific threshold. The volume of this alarm is controlled through an input dial on the desk buddy.

![Overview of Plant Desk Buddy Project](https://github.com/amwnag/ece4180-project/blob/desk/PlantBuddyOverview1.drawio.png)

Three microcontrollers were used along with peripheral hardware elements to implement the desk buddy. One Raspberry Pi Zero W (Plant Pi) reads in moisture data from the sensor and a connected ADC. The plant pi communicates this data to another Raspberry Pi Zero W (Desk Pi) over bluetooth. An mbed microcontroller receives the same data from the Desk Pi over a serial connection, and then updates the user interface display.


