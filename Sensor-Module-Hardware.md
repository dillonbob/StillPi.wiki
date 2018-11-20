# Sensor Module Hardware

The Master Controller can support one or more remote Sensor Modules.  The sensor modules connect wirelessly via WiFi to the Master and send a continuous stream of temperature readings around the distillery.  They are designed to run on rechargeable batteries although they can run just as well on a permanent power supply as well. 
 The Sensor Modules find the Master Controller on the network and announce themselves and the sensors they have attached.  This all happens automatically.  

The module has a USB cable coming out of it that is connected to a standard smartphone battery pack which is attached with Velcro.  The pack can be removed and charged when not in use.  The Raspberry Pi is very power efficient.  I tested my unit and it ran 48 straight hours on a single charge.  More than enough for multiple days of mashing and distilling.  

Below are pictures of the outside of the Sensor module.  I use 2 such units, on with 2 sensors for the boiler(s) and another with 5 sensors for the column.  The column module monitors vapor temperature above and below the dephleg so that I can drive the column into equilibrium as I start a run and then control reflux as I proceed through the run.  The column module also monitors cooling water temperature at the outputs of the Dephleg and product condenser as well as the cooling water supply. On the column Sensor Module I attach a 2" pipe hanger so that I can hang the module from the top of the column nearby to the points that I want to measure.  The boiler module just sits on the ground near the boilers.  

![Sensor module outside.  ](https://github.com/dillonbob/media/blob/master/SensorModuleOutside3.JPG)

![Sensor module outside.  ](https://github.com/dillonbob/media/blob/master/SensorModuleOutside4.JPG)

![Sensor module outside.  ](https://github.com/dillonbob/media/blob/master/SensorModuleOutside1.JPG)

The hardware itself is simply a Raspberry Pi, sensors and a battery.  Below is a picture of the inside of the Sensor Module.  

![Sensor Module inside.  ](https://github.com/dillonbob/media/blob/master/SensorModuleInside1.JPG)

Care must be taken when wiring the sensors.  The 1-Wire bus is sensitive to wiring topology.  If sensors don't work, work intermittently or produce erroneous data it's very likely caused by the sensor wiring topology.  As can be seen in the image above, I run a short wire from the Raspberry Pi to a crimp connector where all sensor wires connect.  This works well.  The wiring of the Sensor Module is based on [CraftBeerPi.](http://web.craftbeerpi.com/hardware/)  Below is the wiring diagram for the Sensor Module.   

![Sensor module wiring diagram.  ](https://github.com/dillonbob/media/blob/master/SensorModuleWiring.png)

## Sensor Module Bill of Materials

| Item                                         | Quantity |  Unit Cost  | Extended Cost |                                                                                                                                                                   |
|----------------------------------------------|----------|-------------|---------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Case                                         | 1        |  $12.74     |  $12.74       | [Source](https://www.amazon.com/gp/product/B01F3TTDTQ/ref=oh_aui_search_detailpage?ie=UTF8&psc=1)                                                                                  |
| RPi Zero W                                   | 1        |  $10.00     |  $10.00       | [Source](https://www.canakit.com/raspberry-pi-zero-wireless.html?src=raspberrypi)                                                                                                  |
| SD Card - 8GB                                | 1        |  $4.99      |  $4.99        | [Source](https://www.amazon.com/Kingston-microSDHC-Memory-SDC4-8GBET/dp/B00200K1TS/ref=sr_1_3?ie=UTF8&qid=1542641459&sr=8-3&keywords=8GB+micro+sd+card)                            |
| USB cable                                    | 1        |  $3.99      |  $3.99        | [Source](https://www.amazon.com/Android-KUXIYAN-Charging-Compatible-External/dp/B07JMX4XLH/ref=sr_1_25?s=electronics&ie=UTF8&qid=1542640842&sr=1-25&keywords=1%27+micro+usb+cable) |
| Cable glands for sensors - PG7               | 1        |  $6.99      |  $6.99        | [Source](https://www.amazon.com/gp/product/B005FIWYX8/ref=oh_aui_search_detailpage?ie=UTF8&psc=1)                                                                                  |
| Sensors                                      | 1        |  $10.99     |  $10.99       | [Source](https://www.amazon.com/gp/product/B01DQQPR2A/ref=oh_aui_search_detailpage?ie=UTF8&psc=1)                                                                                  |
| 4.7k Ohm resistors                           | 1        |  $5.81      |  $5.81        | [Source](https://www.amazon.com/gp/product/B0185FC5OK/ref=oh_aui_search_detailpage?ie=UTF8&psc=1)                                                                                  |
| Power Bank 4000mAh USB External Battery Pack | 1        |  $10.69     |  $10.69       | [Source](https://www.amazon.com/gp/product/B01ERCKWUY/ref=oh_aui_search_detailpage?ie=UTF8&psc=1)                                                                                  |
| Velcro pads for battery                      | 1        |  $2.97      |  $2.97        | [Source](https://www.amazon.com/Scotch-Multi-Purpose-Fasteners-Black-RF7021/dp/B000GAZ7H0/ref=sr_1_11?s=electronics&ie=UTF8&qid=1542640725&sr=1-11&keywords=velcro)                |
| Module hanger                                | 1        |  $14.95     |  $14.95       | [Source](https://www.ebay.com/itm/252973818971)                |
| **Total**                                        |          |             |  **$84.12**       |