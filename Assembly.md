# Initial setup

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
If you hit the connect button you should be able to see the room temperature and the light of the SSR Relay should be flicking.

