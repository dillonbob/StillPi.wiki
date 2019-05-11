# Master Software Installation & Description

The Master Controller is built using the following technologies:
- Raspberry Pi and Raspbian OS - Hardware and Operating System
- Node.JS - Application execution environment.  
- MQTT - Telemetry messaging system.  Used for all communication between the Master Controller and Sensor modules.  
- mDNS - Network discovery protocol.  The Master Controller announces its MQTT broker services for Sensor Modules to discover.  The Master Module also announces it's HTTP server that serves the user interface application.  
- WebSocket - The WebSocket protocol is used for real-time communication between the web client UI and the Master Controller application to relay temperature values, to the UI and for user input on heater modes, labels, etc.  
- AJAX - the combination of HTML5, CSS and JavaScript is used to create a smooth and user-friendly interface over the local network.  
- 1-Wire Bus - 1-Wire bus temperature sensors and corresponding Node.JS software enables inexpensive temperature sensors that are easy to support in software.  


The Master Controller software is an Node.JS application.  It uses multiple Node.JS packages for various purposes; they are:
- [MQTT](https://www.npmjs.com/package/mqtt) - this is the client MQTT library used by both the Master Controller as well as the Sensor Module.  
- [Mosca](https://www.npmjs.com/package/mosca) - MQTT Broker used by the Master Controller for all MQTT communications.  
- [mDNS](https://www.npmjs.com/package/mdns) - mDNS protocol used by the Master Controller to announce MQTT and HTTP services on the local network.  
- [liquid-pid](https://www.npmjs.com/package/liquid-pid) - PID control software for the PID heater control mode.  
- [express](https://www.npmjs.com/package/express) - HTTP server used to serve the control UI application.  
- [socket-io](https://www.npmjs.com/package/socket.io) - Client and server implementation of WebSocket protocol used for communication between the Master Controller server application and the client UI application.  
- [jQuery](https://www.npmjs.com/package/jquery) - JavaScript cross-browser compatibility and helper library.  
- [w1temp](https://www.npmjs.com/package/w1temp) - Library for 1-Wire Bus I/O.  
- [jsonfile](https://www.npmjs.com/package/jsonfile) - Simple JSON file I/O library to handle permanent user settings like modes and labels. 
- [dragula](https://www.npmjs.com/package/dragula) - Used for sensor drag-and-drop functionality in the UI.  

## Master Controller Setup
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
     - npm i -save liquid-pid
     - npm i -save mqtt
     - npm i -save mosca
     - npm i -save jsonfile
     - npm i -save mdns
     - npm i -save express
     - npm i -save socket.io
     - npm i --save onoff
     - npm i --save jquery
     - npm i --save w1temp
     - npm i --save dragula
6. Create a directory for StillPi - md ~/StillPi
7. Change directory to the new StillPi directory - cd ~/StillPi
8. Download the StillPi code - git clone https://github.com/dillonbob/StillPi.git
9. Setup automatic start for the StillPi app
     - sudo nano /etc/rc.local
     - Add to the end of the file: 
          - *cd /home/pi/StillPi/*  
          - *node /home/pi/StillPi/master.js*

Exit the ssh connection and reboot Raspberry Pi.  
