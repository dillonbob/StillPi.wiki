# Master Hardware Build

## Master Controller

![Master Controller Outside.  ](https://github.com/dillonbob/media/blob/master/MasterOutside1.JPG)

![Inside Master Controller.  ](https://github.com/dillonbob/media/blob/master/MasterInside3.JPG)

The Master Controller consists of a metal case, a heatsink (the SSRs generate a lot of heat and require cooling), a Raspberry Pi Zero W, a separate WiFi antenna (the metal case will kill the WiFi signal), a power supply, 2 solid state relays (SSRs), electrical components for the heaters and the wall outlets and finally 2 PG25 glands for the cables.  These components are visible in the images above.  

![Master Raspberry Pi.  ](https://github.com/dillonbob/media/blob/master/MasterInsideRaspberryPi.JPG)

The Raspberry Pi Zero W was selected because it's the lowest cost Raspberry Pi (RPi) and it has all required interfaces.  Another Raspberry Pi (e.g. RPi 3 b+) can be used as well.  The RPi is mounted in the box with hot melt glue.  Standoffs would work as well.  There wasn't a lot of room for the RPi, power connector and the SSRs.  It's best to connect the power cable before mounting the RPi. In my build I put a temperature sensor inside the Master Controller to monitor SSR temperature.  This was eventually disabled in software due to performance issues that made the system sluggish.  If a lower resource 1-Wire driver Node.JS package is found this feature may be added back in the future.  

The WiFi signals will not penetrate the metal case and so an external antenna is required.  Fortunately the Raspberry Pi Zero W was designed to support external antenna.  [Click here for an article that explains how to modify the RPi to use an external antenna.](https://www.briandorey.com/post/raspberry-pi-zero-w-external-antenna-mod)  Note that this modification requires soldering tools and experience soldering small components.   

![Master Controller power supply.  ](https://github.com/dillonbob/media/blob/master/MasterInsidePowerSupply.JPG)

The power supply is a 5V, 1.2A power supply that can take up to 240VAC input.  The power supply is mounted to the case with hot melt glue.  Standoffs would work as well.  The input is wired to one of the 240 inputs (neutral and one of the hots for 120V).  A micro USB cable is used to connect the power supply to the RPi.  Most of us have one or more spare micro USB cables that came with a device.  If you have one use it.  Otherwise buy the least expensive cable you can find.  Cut off the large end and strip the casing back about 1"-2" to expose the wires.  Typically the power wires are red (+5) and block (GND) but you should use a continuity tester to find the power wires.  

![Master Controller SSRs.  ](https://github.com/dillonbob/media/blob/master/MasterInside4.JPG)

## Master Controller Wiring

The wiring of the Master Controller is based on [CraftBeerPi.](http://web.craftbeerpi.com/hardware/)  Below is the wiring diagram for the Master Controller.  

![Master wiring.  ](https://github.com/dillonbob/media/blob/master/MasterWiring.png)


## Bill of Materials