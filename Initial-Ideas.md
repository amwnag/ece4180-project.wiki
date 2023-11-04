## Alarm Clock
Alright here's something I can see us doing. We can use a sunrise alarm clock (https://github.com/aaronscode/SolarClock) as a base. Alongside the clock, there could be a separate screen or section of the screen that shows weather at a glance (https://www.instructables.com/Simple-Raspberry-Pi-Weather-Station/) or a slightly more complicated view for weather beyond LEDs (https://www.reddit.com/r/raspberry_pi/comments/13jy8mi/i_built_an_eink_dashboard_for_displaying_the_map/). 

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

## Status Display
If we want to move away from an alarm clock and more into a status display, there's a product that we can build except make it open source (https://www.kickstarter.com/projects/tidbyt/gen2). We could use the project previously linked (https://www.reddit.com/r/raspberry_pi/comments/13jy8mi/i_built_an_eink_dashboard_for_displaying_the_map/) as a template or starting point. 

Input/sensors

* Wireless connectivity (internet and/or bluetooth)
* Probably both: wireless for API calls and bluetooth for phone communications


Outputs 

* Draw onto screen. That's about it



---

## Productivity Timer
Another existing product we can give a more open source spin on is a productivity timer (https://www.kickstarter.com/projects/focush/stay-productive-with-focush).

Inputs/sensors

* Wireless, bluetooth + internet
* Time keeping, could use RPi for ease but can be implemented at a lower level
* Buttons, dials


Outputs

* Screen
* Indicator light + servo for the pop-up when a timer's done
* Tbh I need to look at it again to see what it does


---

## iDog :pleading_face: 

* Tamagotchi-like pal: https://www.reddit.com/r/raspberry_pi/comments/10ce6lo/tiro_the_fun_little_desk_bot/
* Device that tracks status of gardening plant -- plant needs water? In a way it's connected
    * https://store.ncd.io/product/wireless-soil-moisture-sensor-greenhouse-iot/