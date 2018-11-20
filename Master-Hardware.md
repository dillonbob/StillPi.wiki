# Master Hardware Build

## Master Controller

![Master Controller Outside.  ](https://github.com/dillonbob/media/blob/master/MasterOutside1.JPG)

![Inside Master Controller.  ](https://github.com/dillonbob/media/blob/master/MasterInside3.JPG)

The Master Controller consists of a metal case, a heatsink (the SSRs generate a lot of heat and require cooling), a Raspberry Pi Zero W, a separate WiFi antenna (the metal case will kill the WiFi signal), a power supply, 2 solid state relays (SSRs), electrical components for the heaters and the wall outlets and finally 2 PG25 glands for the cables.  These components are visible in the images above.  

![Master Raspberry Pi.  ](https://github.com/dillonbob/media/blob/master/MasterInsideRaspberryPi.JPG)

The Raspberry Pi Zero W was selected because it's the lowest cost Raspberry Pi (RPi) and it has all required interfaces.  Another Raspberry Pi (e.g. RPi 3 b+) can be used as well.  The RPi is mounted in the box with hot melt glue.  Standoffs would work as well.  There wasn't a lot of room for the RPi, power connector and the SSRs.  It's best to connect the power cable before mounting the RPi. In my build I put a temperature sensor inside the Master Controller to monitor SSR temperature.  It's epoxied in a corner of the case nearby to the SSRs.  Make sure the metal of the sensor is in contact with the case.  This sensor was eventually disabled in software due to performance issues that made the system sluggish.  If a lower resource 1-Wire driver Node.JS package is found this feature may be added back in the future.  It's up to you whether you include the SSR temperature sensor in your build in hope that the performance issues can be resolved.  

The WiFi signals will not penetrate the metal case and so an external antenna is required.  Fortunately the Raspberry Pi Zero W was designed to support external antenna.  [Click here for an article that explains how to modify the RPi to use an external antenna.](https://www.briandorey.com/post/raspberry-pi-zero-w-external-antenna-mod)  Note that this modification requires soldering tools and experience soldering small components.   

![Master Controller power supply.  ](https://github.com/dillonbob/media/blob/master/MasterInsidePowerSupply.JPG)

The power supply is a 5V, 1.2A power supply that can take up to 240VAC input.  The power supply is mounted to the case with hot melt glue.  Standoffs would work as well.  The input is wired to one of the 240 inputs (neutral and one of the hots for 120V).  A micro USB cable is used to connect the power supply to the RPi.  Most of us have one or more spare micro USB cables that came with a device.  If you have one use it.  Otherwise buy the least expensive cable you can find.  Cut off the large end and strip the casing back about 1"-2" to expose the wires.  Typically the power wires are red (+5) and block (GND) but you should use a continuity tester to find the power wires.  

![Master Controller SSRs.  ](https://github.com/dillonbob/media/blob/master/MasterInside4.JPG)

## Master Controller Wiring

The wiring of the Master Controller is based on [CraftBeerPi.](http://web.craftbeerpi.com/hardware/)  Below is the wiring diagram for the Master Controller.  

![Master wiring.  ](https://github.com/dillonbob/media/blob/master/MasterWiring.png)


## Bill of Materials

| Item                                       | Qualtity |  Unit Cost  | Extended Cost |                                                                                                                                              |
|--------------------------------------------|----------|-------------|---------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|
| Case                                       | 1        |  $23.00     |  $23.00       | [Source](https://www.amazon.com/gp/product/B005T7RPFC/ref=oh_aui_search_detailpage?ie=UTF8&psc=1)                                                             |
| Heatsink                                   | 1        |  $22.99     |  $22.99       | [Source](https://www.amazon.com/gp/product/B01HMCYV80/ref=oh_aui_search_detailpage?ie=UTF8&psc=1)                                                             |
| Thermal paste                              | 1        |  $6.60      |  $6.60        | [Source](https://www.amazon.com/gp/product/B01D0S7H8Q/ref=oh_aui_search_detailpage?ie=UTF8&th=1)                                                              |
| Cable glands for input power cables - PG25 | 1        |  $4.99      |  $4.99        | [Source](https://www.amazon.com/YXQ-Waterproof-Adjustable-Connector-16-21mm/dp/B071LFT68P/ref=sr_1_9?s=hi&ie=UTF8&qid=1542573167&sr=1-9&keywords=PG25++Gland) |
| L6-30R 240V, 30A Panel-Mount Recepticle    | 2        |  $9.99      |  $19.98       | [Source](https://www.amazon.com/gp/product/B01CXEB6BM/ref=oh_aui_search_detailpage?ie=UTF8&psc=1)                                                             |
| 10/4 300V cable - by-the-foot              | 12       |  $1.52      |  $18.24       | [Source](https://www.homedepot.com/p/Southwire-By-the-Foot-10-4-300-Volt-CU-Black-Flexible-Portable-Power-SJOOW-Cord-55812699/204725136)                      |
| L14-30P 125/250V Plug                      | 2        |  $15.61     |  $31.22       | [Source](https://www.homedepot.com/p/Reliance-Controls-Twist-Lock-30-Amp-125-250-Volt-Plug-L1430P/202216504)                                                  |
| RPi Zero W                                 | 1        |  $10.00     |  $10.00       | [Source](https://www.canakit.com/raspberry-pi-zero-wireless.html?src=raspberrypi)                                                                             |
| SD Card - 8GB                              | 1        |  $5.99      |  $5.99        | [Source](https://www.amazon.com/Kingston-microSDHC-Memory-SDC4-8GBET/dp/B00200K1TS/ref=sr_1_3?ie=UTF8&qid=1542641459&sr=8-3&keywords=8GB+micro+sd+card)       |
| Rpi antenna                                | 1        |  $5.65      |  $5.65        | [Source](https://www.amazon.com/gp/product/B07B8N3TK7/ref=oh_aui_search_detailpage?ie=UTF8&psc=1)                                                             |
| IPX.UFL Male antenna Connector             | 1        |  $4.99      |  $4.99        | [Source](https://www.amazon.com/gp/product/B071JNGHWQ/ref=oh_aui_search_detailpage?ie=UTF8&psc=1)                                                             |
| Power Supply - 1.2A, 5V                    | 1        |  $7.88      |  $7.88        | [Source](https://www.amazon.com/gp/product/B01FA0KJFA/ref=oh_aui_search_detailpage?ie=UTF8&psc=1)                                                             |
| 40A Solid State Relay                      | 2        |  $11.99     |  $23.98       | [Source](https://www.amazon.com/INKBIRD-Solid-State-SSR-40DA-24-380V/dp/B00HV974KC/ref=sr_1_3?ie=UTF8&qid=1542641676&sr=8-3&keywords=40A+ssr)                 |
| **Total**                                      |          |             |  **$185.51**      |