# Application Software Features and Instructions


## Screen Layout

The application is served from the Master Controller and is accessed over the local network.  Once the Master Controller is started and fully booted, the application can be accessed using any browser.  The Master Controller advertises itself as *stillpi.local* via mDNS on the local network.  If your computer, device or network doesn't support mDNS, you will need to determine the IP address of your Master Controller and browse to that IP address on port 3000.  For example *http://192.168.1.249:3000*.  

Below is the main screen of the application.  As seen in the screen grab below, the main screen is divided into 3 panels:
* Sensors Panel
* Heater Control Panel
* Session Recording Panel 

![Main Screen Layout](https://github.com/dillonbob/media/blob/master/MainScreenLayout.png)

Each is described in turn in the following sections.  

## Sensors Panel

The Sensors Panel is where networked sensors appear and where they can be monitored.  As the sensors announce themselves on the network they are added to the Sensors Panel.  There are 2 parts of the Sensors Panel: the main Sensor Panel and the Sidebar Sensor Selector Panel.  

The Sidebar panel, shown below this paragraph, can be pulled out by clicking the hamburger icon in the lower-left corner of the Sensors Panel.  The Sensor Selector Sidebar Panel will pull out to the right and cover the mains Sensors View.  In the Sidebar Panel each networked sensor is shown along with the current temperature and a selector checkbox.  The selector checkbox determines if the corresponding sensor is displayed in the main Sensors Panel.  By checking and unchecking the box the sensor is put in and taken out of the main Sensors Panel.  This feature allows you to de-clutter the main Sensors Panel by only displaying sensors that are used in your current activity.  The Sidebar Sensor Panel can be retracted left by clicking the X box that replaces the hamburger in the lower right corner of the sidebar.  

![Sensor Panel, Sidebar open.  ](https://github.com/dillonbob/media/blob/master/SensorsPanelSidebarOpen.png)

The Main Sensor Panel, shown below the following paragraph, is where the sensors selected in the sidebar panel are displayed. This is the main panel where sensor values are monitored during distilling and mashing.  As sensor temperature values are updated, the color of the value is set to indicate the change in the value.  If the temperature goes up since the last value, then the new value is colored red to indicate hotter.  Similarly, if the temperature goes down, the value is colored blue to indicate colder. If it stays the same, the value is colored black.  This feature allows you to monitor changes in temperature at a glance.  

In the Main Sensors Panel, the initial sensor order is random and is determined by the order that they are announced on the network.  The order can be changed by dragging sensors up or down the list and dropping them where in the list you want them.  This feature allows you to arrange the sensors in a logical way to aid monitoring temperature at a glance during a run.  For example, on my still I like to put the boiler sensors on top with the dephlegmator sensors under those and the cooling water sensors under the dephleg sensors.  Among the dephleg sensors, I like the sensor that is at the top of the column at the top of the stack and the temperature sensor that's under the dephlegmator in the second position.  And so on.  You can arrange the order of the sensors in a way that makes sense to you.  

![Sensor Panel, sidebar closed](https://github.com/dillonbob/media/blob/master/SensorsPanelSidebarClosed.png)

The sensors each have a unique ID that's assigned by the chip manufacturer.  When you first bring up your system the application will use this unique ID as the displayed label for the sensor.  You can change this random label to a descriptive label by clicking on the label and changing it.  Once you change it, the application stores this new label and will always show this user-friendly label from now on.  When first setting up these labels you have to determine which physical sensor corresponds to the random ID.  To do this I hold a single sensor in my palm and watch for the sensor that starts to increase in temperature.  I then assign that sensor with a user-friendly label.  I also number the sensors on the wireless sensor module and include this number in the label to make future setup easier.  



## Heater Control Panel

The Heater Control Panel is shown below.  It's setup to control 2 heating elements.  This is not a hard limit.  If you're so inclined you can fork this repo and create a version with more or fewer heating element controls.  Each heater controller has two modes, PID and constant power.  These are each explained in the following sections.  

![Heater Control Panel](https://github.com/dillonbob/media/blob/master/HeaterControlPanel.png)

## PID mode

The PID mode heater control is shown in the screen grab below.  The label (Boiler 2 in the screen grab) can be changed by clicking on it and changing it.  The application will remember your new label and use it from then on. 

The green box in the middle is where the PID target temperature is set.  Click on it to change the target temperature and type in a new target.  The pull-down menu below the target temperature is where the target sensor is selected.  All sensors on the network will be listed in the menu.  For example, you may choose the temperature sensor under the dephleg, or you may choose the boiler temperature sensor depending on what you're doing (mash, distill) and your technique.  The black box on the bottom is the limit temperature.  This is a secondary control.  The burner is shut off if this limit is exceeded.  This limit over-rides the PID target and serves as a safety if useful.  The pull down menu selects the temperature sensor to use for the limit.  The use-case that this feature was designed for is to prevent puking the column when you set the PID sensor to be the column vapor temperature.  You can set the PID target to monitor the vapor temp below the dephleg to push the column into equilibrium.  At the same time you don't want the boiler to overheat and puke the column.  You can set the PID temperature to monitor the sensor below the dephleg and the limit to monitor the boiler.  Set the limit temp to ~205 so that the column doesn't puke and set the PID temp to heads vapor temp (~168 degrees F).  This is the intended use case, but there may be other uses for this feature.  If you do not want to use this feature, for example, only monitor the boiler temp, simply choose the same sensor for both PID and limit and set the limit temp above the PID temp.  

The heater can be turned on and off using the power button in the lower right corner of this panel.  

![Heater PID Panel](https://github.com/dillonbob/media/blob/master/HeaterPidPanel.png)

## Constant Power Mode

The Constant Power mode heater control is shown in the screen grab below.  The label (Boiler 1 in the screen grab) can be changed by clicking on it and changing it.  The application will remember your new label and use it from then on.

Constant power mode allows you to set the output power of the heater as a percentage of the max power of the heating element.  My heaters are 5,500W each so when the Constant Power mode is selected and set to 50%, the heater is outputting 2,750W of power constantly.  I use this mode when distilling and I've learned which values I need to use as the run progresses from foreshots to shutdown.  There are likely other uses for this mode depending on your particular technique.  

The heater can be turned on and off using the power button in the lower right corner of this panel.  

![Heater Power Panel](https://github.com/dillonbob/media/blob/master/HeaterPowerPanel.png)

## Session Recording Panel

The session recording feature is not implemented yet.  Description to come.  