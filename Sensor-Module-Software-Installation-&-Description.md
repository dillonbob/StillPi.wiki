# Sensor Module Software Installation & Description

The Sensor Module is built using the following technologies:
- Raspberry Pi and Raspbian OS - Hardware and Operating System
- Node.JS - Application execution environment.  
- MQTT - Telemetry messaging system.  Used for all communication between the Master Controller and Sensor modules.  
- mDNS - Network discovery protocol.  The Master Controller announces its MQTT broker services for Sensor Modules to discover.  The Master Module also announces it's HTTP server that serves the user interface application.  
- WebSocket - The WebSocket protocol is used for real-time communication between the web client UI and the Master Controller application to relay temperature values, to the UI and for user input on heater modes, labels, etc.  
- AJAX - the combination of HTML5, CSS and JavaScript is used to create a smooth and user-friendly interface over the local network.  
- 1-Wire Bus - 1-Wire bus temperature sensors and corresponding Node.JS software enables inexpensive temperature sensors that are easy to support in software.  


The Sensor Module software is an Node.JS application.  It uses multiple Node.JS packages for various purposes; they are:
- [MQTT](https://www.npmjs.com/package/mqtt) - this is the client MQTT library used by both the Master Controller as well as the Sensor Module.  
- [mDNS](https://www.npmjs.com/package/mdns) - mDNS protocol used by the Master Controller to announce MQTT and HTTP services on the local network.  
- [w1temp](https://www.npmjs.com/package/w1temp) - Library for 1-Wire Bus I/O.  

## Sensor Module Setup
1. [Download](https://www.raspberrypi.org/downloads/) and [install](https://www.raspberrypi.org/documentation/installation/installing-images/) Raspian OS to the SD card.  The headless version is what I used but the desktop version should work fine as well (untested).  Leave the SD Card in you machine and do not unmount it after burning the OS image.  
2. Enable SSH and setup WiFi connection - [Follow steps 6 through 11 of the following tutorial.](https://desertbot.io/blog/setup-pi-zero-w-headless-wifi).  Stay connected via SSH after this step.  
3. Install SD Card in Raspberry Pi and boot.  
4. Install Node.JS:
     - Get URL of latest node for ARM v6 (Raspberry Pi Zero W) [here](https://nodejs.org/en/download/current/)
     - Download latest version of Node.JS using the URL found in the previous step: *curl URL > filename*.  (for example *curl https://nodejs.org/dist/v10.10.0/node-v10.10.0-linux-armv6l.tar.xz > node-v10.10.0-linux-armv6l.tar.xz*)
     - Install to /usr/local using file downloaded in previous step - *tar --strip-components 1 -xf filename* (for example  *tar --strip-components 1 -xf ~/node-v10.10.0-linux-armv6l.tar.xz*)
     - Go back to home – 'cd ~'
     - Verify install: 
         - node –v
         - npm version
5. Install all required Node.JS packages (in a future version of this application I will include an NPM package dependency file for easier installation).  Note that this process will take a long time.  Many of the packages have to be built from source.  It can take an hour or more per package to build.  :
     - npm install w1temp --save
     - npm install mqtt --save
     - npm install mdns –save
6. Setup 1-Wire bus
     - Per [https://pinout.xyz/pinout/1_wire]([https://pinout.xyz/pinout/1_wire)
          - Add the following line to /boot/config.txt
               - dtoverlay=w1-gpio
7. Setup ability to use mDNS for service discovery
     - sudo apt-get install libavahi-compat-libdnssd-dev
8. Create a directory for StillPi - md ~/StillPi
9. Change directory to the new StillPi directory - cd ~/StillPi
10. Download the StillPi code - git clone https://github.com/dillonbob/StillPi.git
11. Setup automatic start for the StillPi app
     - sudo nano /etc/rc.local
     - Add: *node /home/pi/StillPi/master.js* to the end of the file.  

Exit the ssh connection and reboot Raspberry Pi.  
