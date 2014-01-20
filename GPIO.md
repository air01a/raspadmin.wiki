## Description

This module allow you to manage the GPIO pins of your raspberry pi.

## Requirement
This module does not have special requirement. 

## Configuration

You can configure the gpio module through the file /etc/raspadmin/gpio.conf. 
```
[GPIO]
portavailable=4,17,18,21,22,23,24,25
gpio4comment=Comment
```
The first parameter is "portavailable". Please do not modify it, as it could lead to broke your raspberry...
If you want to display comments for some pin in the interface, you can do it by adding vars in the configuration file :
```
gpio_number_=comment to show
```

## Usage
Before using this module, you have to start it via the button "Start"

![GPIO1](http://www.parlonssecurite.com/raspadmin/gpio1.PNG)

When the module is started, you should see an array with all available pins and theirs status :
![GPIO2](http://www.parlonssecurite.com/raspadmin/gpio2.PNG)

By default, all pins are in "INPUT" mode. That means that you cannot set a value to the pins, but you can see their states (state low means 0v applied to the pin, High means 5V). 

![GPIO4](http://www.parlonssecurite.com/raspadmin/gpio4.PNG)

If you click on the button "Set to OUTPUT", you will be able to set a value to the pin:

![GPIO3](http://www.parlonssecurite.com/raspadmin/gpio3.PNG)

When you have finished to play with the GPIO, please stop this module, this will reset all the pins. 
![GPIO5](http://www.parlonssecurite.com/raspadmin/gpio5.PNG)