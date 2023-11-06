ECE 4180 Team Design Project

Work in Teams of 2 to 4, 3 seems to work best (I expect more work from more people)
* Duration: From now until end of semester
* Expected time spent on project: average of around 10 hours a week after Test II
* Other team members will be asked to evaluate your effort at the end.

Idea: Build and interesting embedded device or embedded software driver or tool. The majority of the software effort should be in the C family of languages and it should be based on the equipment and software we have used and have available already in the lab. A project proposal and final exam period oral presentations are required along with a pre-final demo and complete web page documentation, See ECE 4180 Design Project examples at http://users.ece.gatech.edu/~hamblen/489X/projects/ and http://developer.mbed.org/cookbook/Student-Projects for older mbed projects

## Some 4180 Design Project Ideas/Options:

Build a new mbed hardware I/O interface and develop a simple Windows, Windows IoT, or Linux GUI application that uses the hardware
-	Pi or mbed could be a slave USB device (or networked) for PC
-	Must run an application demo program with a GUI display
-	Report and web page required posted on ~hamblen/489X/projects required.

Develop a new embedded device that uses mbed and/or Pi and/or PC. 
-	It must use several I/O features and be reasonably complex
-	must setup a web page with documentation and source code
-	Could use  Touch Screen, USB Web Cameras, Cell Phone Modem, GPS, or Robot kits in lab (Create, Stinger, Traxster) that can handle the ATOM PC on board.
-	Must be developed to the point where others would want to use it - near commercial quality, if software only type project!
-	Standalone Pi projects using a breadboard and Pi I/O cable setup or mbed are allowed


Make a new mbed controlled I/O embedded device that is reasonably complex 
-	Develop application code running on prototype to demo device 
-	Most will involve several I/O devices added to mbed and networking. 
-	Report and web page posted on GiTHub. It is easy to setup an mbed notebook “style” page like we used in the labs using the documentation features of GitHub
-	
Design and Build a new breakout board and develop an mbed/Pi driver for a new device
-	Design your own interface, schematic, and breakout board PCB.
-	Make an mbed component wiki page and post PCB layout to make it open source hardware.
-	Must be a reasonably complex device.
-	Don’t have an easy way to solder large surface mount ICs, but smaller ones are possible.
-	Only those with some prior PCB experience should probably try this option.

**It would be safer this term to only use parts that are currently available**
Note: If you need to buy hardware, you have very little time. Only DigiKey, Adafruit. or Sparkfun tends to ship parts quickly if they cannot be found in town, a typical electronics distributor can take months – also Micro Center in town might be an option but they only have a few things! Typically, a limited amount of funds are available for small parts purchase for a project. GT must order them over a website (no reimbursement for purchases you make!). If GT purchases parts for a project, they must be returned at the end of the project. No GT purchases can be made until a project is approved and keep in mind that any GT purchase and shipping will likely take 1-2 weeks!

## Some other ideas based on new hardware

A new or improved or fixed Pi Zero W IoT project to make an interesting embedded device with a quality tutorial posted at an appropriate site like RaspberryPi.org or GITHUB.

Mbed style C++ Class I/O API library with operator overloads for Pi using existing C style calls (i.e. led=1; would work). More than one team could work on this idea and split APIs. Would need to agree on pin name setup with a quality tutorial and documentation posted at an appropriate site like RaspberryPi.org or GITHUB. Add more APIs to this project that started Fall 2017 and already has several APIs working.

Use the new brushless motor in a project, perhaps add support for DSHOT and RPM output from ESC. One project last Spring was able to send DSHOT signals, but did not get telemetry features working.

Several options using Pi’s Wi-Fi, camera, audio, and microphone to build interesting embedded devices

Bluetooth setup and demo or other embedded devices for Pi Zero W– might not have info available yet.

IMU filter setup for mbed IMU with driver using the standard Mahoney/Magwick approach.

Write a simplified LIDAR driver and demo for mbed. Existing one used in lab supports every possible feature and has a lot of code.

Build a Pi Zero W  and/or mbed robot using parts from the 4180 kit.

Write a driver for parts from the 4180 kit for the Pi Zero W, if they do not exist. A port of the mbed uLCD class driver for example would be one of the more useful ones.

A project can also use the BeagleBone Boards, Pi 3/4s or the new mbed boards with more RAM. These are all available for checkout in the lab.

A Pi Zero W media player with a WiFi GUI interface to a phone using the Pi speaker bonnet

A Pi or mbed driver for Sparkfun’s new low cost long range LIDAR. Perhaps mounted on a servo.

There are some new very low cost MP3 player breakout boards with an on-board uSD card slot available at https://www.resistorpark.com/arduino-compatible-mp3-player/ . It is controlled over a serial port. There are also tiny MP3 player boards at Alibaba for $1.50 that might be the same IC.

Here is another new lost cost option for RF links with longer range and more bandwidth than the ones used in the Lab 2 extra credit option
https://www.resistorpark.com/nrf24l01-2-4ghz-antenna-wireless-transceiver-module-2-pack/ 

There are also some new very low cost RPG breakout boards at:
https://www.resistorpark.com/rotary-encoder-module-for-arduino/ 
Might make a driver and a 1-D on-screen menu system for the uLCD – there is an older mbed project that did this for the old 2 line BW LCD.

Sparkfun has a new 10M range low cost LIDAR module at
https://www.sparkfun.com/products/15777
Perhaps a robot that maps a room?

Sparkfun has a new Lightning sensor breakout at
https://www.sparkfun.com/products/15441
Perhaps a WiFi weather display on the uLCD with a lightning sensor alarm and severe weather alerts from the weather service

Port the mbed uLCD driver to the Pi board so that it has the same function calls as on mbed. There is a serial port on the Pi I/O connector and OS file APIs should be able to talk to it without running as “sudo”.

Use one of the new low-cost 16 output PWM boards for servo or LED lighting effects
https://www.aliexpress.com/item/4000027772799.html and write a C++ class driver for it with operator overloads and indexing overloads for the 16 outputs. 

Use a new low cost GPS module to write a driver and build an embedded device. There are new GPS breakout boards used in drones that are under $4 for Alibaba.

---

Additional Details on Project Proposal: Fill out the short 1-page project proposal form and have it approved by one of the GTAs. The GTA will provide feedback on the complexity of your project (i.e., too easy, about right, too hard) and may have some helpful suggestions. They also may know which additional parts may already be available in the lab which could be used on your project. Failure to disclose any prior knowledge of a similar project on the project approval form will be considered plagiarism. Also be sure to reference any similar projects in the final project documentation.

Additional Details on Documentation: Documentation on the project web page must include team member names, a parts list, schematic, source code, photos, and videos. Many students use this as an example of their work when interviewing, so it is worth additional effort to do a good job! Avoid posting web pages at random free web hosting sites. These can often disappear in a couple months. Use GITHUB for your documentation. GITHUB can have a documentation page.

Additional Details on Demos: Time is very limited in larger classes for presentations and questions, so demo your project to the instructor. This can done be before or after presentations. Demos during the presentation can be dangerous as many things can go wrong when a complex project is moved and setup might take a few minutes. Short videos work better for presentations. Might have longer videos on web pages.

Additional Details on Oral Presentations: Use PowerPoint slides for your presentations. Put the slides on a USB key this will allow you to setup faster. Logging into some strange hosting side and downloading takes too long! Time is very limited during the final exam period (perhaps 5 min or less) so avoid too many slides and demos that might not work when moved. Video demos usually work better. Only make around six slides max!

## Complete Details on Demos, Presentations, and Web sites

**Demos**: – Each team should demo their project in addition to the presentation (since time is so limited for presentations). Setup in the lab or the tables outside my office (Klaus 3308). I will be around the office (or lab) most weekdays until the final from 10-3 for demos and early presentations. Call 4-3027 or email when your demo is setup and ready. All team members do not need to be present for the demo, although that is probably is good idea when possible. Demos later than one day after the final (except on last day of regular finals!) will be considered late and points will be deducted from the project grade. 

**Oral Presentations**: - During final exam period. Limit your talk to 5 minutes and six PowerPoint slides. PowerPoint slides must be on a USB key, so that we can switch teams fast (it takes too long to logon and download stuff every time we switch teams!). Short live demos during this limited time period are OK, but a short video is a great backup or substitute. If something goes wrong with a live demo after moving to the podium, there is not time to fix it! I would suggest slides something like:  project name (same as web page title) with team member names, a short description of the project idea perhaps with a block diagram and parts list. Another slide on software used and developed for the project (perhaps using a Gantt chart). A demo video or photo, and a summary of results and ideas for further work. Each team member must present a portion of the presentation. Teams with members in both sections can pick one of the final exam periods or setup another time with me.

**Web Page Documentation**: - Due the day of the final exam. The TAs are working on a web page that each team will use to submit the web page URL. Explain and document your project in a style similar to the mbed notebook pages used in labs with text, code, wiring, photos, and videos. ARM no longer allows students to create new mbed notebook pages, so we now use Github.

GitHub should be used for web pages and videos posted on YouTube. See https://help.github.com  for help. The web page should explain the project idea, provide instructions, code, and hardware setups so that anyone could recreate your project along with photos and videos along with all team member names. It might make sense to have a longer video on the web page (since presentation time is so short). Documentation somewhat like a notebook page can be added in GitHub. Be sure to setup GitHub so that a special password logon is not needed or special permission to view the site so that I can grade it (a regular GT logon is OK). I will no longer be able to host project web sites here, since OIT is demanding I use a lot less space on web pages. Other strange web hosting sites are not allowed. Web pages submitted later than one day after the final will be considered late and points will be deducted from the project grade.
These rules may seem harsh, but one term we did not get through all of the talks during the final exam period and more and more teams have started mailing in web pages and coming by with demos just a few minutes before the computer shuts down final grade entry (and I do need time to grade things!) Points can be taken off for team’s that do not follow these instructions.
