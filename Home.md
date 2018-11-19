# StillPi

**Still Pi** is a feature-rich, low-cost distilling still controller built from Raspberry Pi hardware and JavaScript software.  It's intended for the home distilling community but can be adapted for professional distilling as well.  The system consists of one master controller and one or more sensor modules.  The master and sensor modules connect via WiFi over your local network.  In the image below is the main control screen.  It's served from a webserver on the master controller and available in a browser via the local network by one or more devices simultaneously.  

![StillPi Main Screen](https://github.com/dillonbob/media/raw/master/MainScreenPowerPid.png)

In the image below is a master controller and 2 sensor modules.  

![StillPi Hardware Kit](https://github.com/dillonbob/media/blob/master/HardwareKit1.JPG?raw=true)

The images below shows 2 remote sensor modules connected to a still.  The first one is seen hanging from the top of the column and measuring vapor temperature below the dephlegmator, one measuring vapor temperature above the dephlegmator, one measuring the cold water supply, one measuring the cooling water exiting the dephlegmator and one measuring cooling water exiting the product condenser.  The second is perched on the short ladder and is measuring the temperature of the wort in the still boiler.  

![StillPi Hardware Kit](https://github.com/dillonbob/media/blob/master/Still2.JPG?raw=true)
![StillPi Hardware Kit](https://github.com/dillonbob/media/blob/master/Still1.JPG?raw=true)
![StillPi Hardware Kit](https://github.com/dillonbob/media/blob/master/ColumnSensors.png?raw=true)

The hardware build above includes 2 5,500W heater ports.  To set it up you connect the master controller cords to a suitable power outlet (GFI protected is strongly recommended) and run suitable extension cords from the master controller to the still boiler, hot liquor tank or the mash tun depending on whether you're distilling or making wort.  The temperature sensor modules are powered by battery packs and automatically connect to the configured wifi network.  Once the sensor module connects to the wifi network it automatically finds the master controller on the network, connects with it and makes it's sensors available to the master controller.  The sensors automatically appear in the UI and are available to the software that controls the heating elements.  

The controller software is currently configured to independently control 2 heating elements either using PID temperature target control or by output power regulation.  Any of the temperature sensors from any of the connected sensor modules can be used to set the PID target temperature.  