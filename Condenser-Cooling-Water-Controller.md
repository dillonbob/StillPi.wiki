Dependencies
* All dependencies of temperature sensor module plus:
* [raspi-pwm](https://www.npmjs.com/package/raspi-pwm)
* raspi-pwm depends on [raspi](https://github.com/nebrius/raspi)
* [rangeslider.js](https://rangeslider.js.org/) for UI input slider
* [jsonfile](https://www.npmjs.com/package/jsonfile)
* [node-pid-controller](https://www.npmjs.com/package/node-pid-controller)

NOTE: raspi, the raspi-pwm dependency requires that node run as super user so the application has to be started as "sudo node condenser.js" 
