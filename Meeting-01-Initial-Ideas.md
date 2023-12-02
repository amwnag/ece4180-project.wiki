## Project Proposal Questions
1. Brief Description of Design Project

2. List any closely related projects (URLs) and describe how your project will be different or improved.

3. If you need any parts or software not available in the lab or in your parts kit, what is your plan to obtain the parts quickly (within 10 days)? – With the current virus issues, I would recommend using only what is already available in the lab this term, since ordering and shipping may be disrupted.


## Productivity Timer
Another existing product we can give a more open source spin on is a productivity timer (https://www.kickstarter.com/projects/focush/stay-productive-with-focush).

Inputs/sensors

* Wireless, bluetooth + internet, phone connection to input tasks
* Time keeping, could use RPi for ease but can be implemented at a lower level
* Buttons, dials, toggles
* Touch screen

Outputs

* Screen (large, possibly e-ink)
* Indicator light + servo for the pop-up when a timer's done

Components
* GUI to manage tasks
* Most software intensive
* Internal power supply, rechargeable?

---

## Plant-connected Desk Buddy 


Device that tracks status of gardening plant. Can start off with the base of this Tamagotchi-like desk toy (https://www.reddit.com/r/raspberry_pi/comments/10ce6lo/tiro_the_fun_little_desk_bot/) and potentially can be bottom-weighted if we want fun factor (fun is unfortunately low priority) (https://tigertribe.com.au/products/roly-poly-koala)
* If the plant needs water, the screen will reflect that (display sad face) and make a quick notification sound
* Humidity sensor setups
    * https://store.ncd.io/product/wireless-soil-moisture-sensor-greenhouse-iot/
    * https://learn.sparkfun.com/tutorials/blynk-board-project-guide/project-12-botanitweeting

Inputs/sensors
* Humidity/moisture sensor (on hand, https://www.sparkfun.com/products/13637) 
* Buttons input
* Motion sensor? Desk friend can respond to being picked up
* Wireless capability to link the two parts of the system (sensor and tamagotchi)

Outputs
* Display, could use uLCD
* Possibly speakers or a beeper

More components
* Internal power supply, batteries or rechargeable?
* USB port for microcontroller connection
* Design chasis (CAD design required)

---

## Alarm Clock
We can use a sunrise alarm clock (https://github.com/aaronscode/SolarClock) as a base. Alongside the clock, there could be a separate screen or section of the screen that shows weather at a glance (https://www.instructables.com/Simple-Raspberry-Pi-Weather-Station/) or a slightly more complicated view for weather beyond LEDs (https://github.com/chrisjtwomey/inkplate10-weather-cal). 

Inputs/sensors

* Wireless connectivity – possibly use for timekeeping, though it could be optional since the RPi operating system has a clock that can be manually set
* Wireless connectivity for weather – requires user to input an API key somehow, maybe bluetooth? Would use the Adafruit app to pass in one
* Light sensor if we want to detect ambient light
* Buttons


Outputs

* Sunrise light – would need to purchase
* LED indicators for weather
* 7-segment display for time or a backlit e-ink display is also quite nice. An additional feature can be detecting ambient light and adjusting backlight as needed.


---

## iDog
* iDog :pleading_face: (https://en.wikipedia.org/wiki/IDog)
* We can extend our focus into music playback and visualization
* Music playback

Inputs
* Audio, via 3.5mm jack and bluetooth
* Buttons and on/off switch

Outputs
* Dog movements
* Barking
* Audio
* Music visualization lights