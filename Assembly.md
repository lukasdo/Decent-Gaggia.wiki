# Initial setup
**Attention**

You are changing or extending the factory 230V wiring of the machine with the installation. This means that you always run the risk of a life-threatening electric shock, be it due to errors during installation, insufficiently insulated contacts, brittle insulation on older cables, etc. You must be aware of this, you do the installation at your own risk! 

If you are not able to do it professionally or if you are not sure, please look for a professional! For someone with basic knowledge in electrical engineering the installation is no problem. We are happy to help with specific questions, but we can not and do not want to take the responsibility for your conversion from you!

A possibly still existing warranty on newer machines is of course voided by the installation, you must also be aware of this.


If you installed the software successfully on your Arduino you can proceed with the assembly.
Try out the basic setup before placing the parts inside of the machine to test if all the parts are working and the wiring is correct.

## Basic PID setup

First step would be to connect the thermocouple with the Arduino using the following pins.  
| Arduino | MAX6675     |
| ----------- | ----------- |
| 5v           | VCC       |
| GND           | GND       |
| 19           | DO       |
| 23          | CS        |
| 5          | CLK        |

Second step is to connect the SSR Relay with the Arduino using the following pins.
| Arduino | SSR Relay     |
| ----------- | ----------- |
| 4           | GND       |
| 3           | 14        |

That's it for now. Connect the Arduino to a power source and visit the webpage under http://YOUR_ARDUINO_IP:8080. 
If you hit the connect button you should be able to see the temperature and the red light of the SSR Relay should be flicking.

## Basic PID setup modifying the Gaggia

1. Take off the lid so that you can access the internals of the Gaggia.
2. Prepare two cables with and screw them in the SSR Relay. The ends of the cable should have male adapters.
3. Depending on you version of the Gaggia find a place to mount the SSR Relay on a wall inside the Gaggia.
4. The following part will be the trickiest. 
* Gaggia 9303: Unscrew the stock steam thermostat ( Nr. 5 in the [schematic](https://github.com/lukasdo/Decent-Gaggia/wiki/Schematics#gaggia-classic-9303) )
Screw in the new thermocouple m4 screw. Make sure to apply some thermal paste.
* Gaggia 9403: Unplug the stock steam thermostat which is located on the left side of the boiler when looking from above ![Group 1](https://user-images.githubusercontent.com/44913260/160447801-84a68678-d16b-41b7-abbc-0f4eb562268e.png)
5. Now you can connect the blue wire with pin 1 of the relay and the grey wire with pin 2 using spade connectors.
