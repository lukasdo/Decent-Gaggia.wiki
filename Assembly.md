# Initial setup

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



