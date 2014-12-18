***
# About
Darklamp is a short project for MEAM516 - Advanced Mechatronics in Reactive Spaces - taught by Professor Mark Yim. The lamp is powered by a USB cable and uses a light sensor to detect changes in ambient light. The darker it is, the more intense the light hence darklamp.

### Team Members:
* [Alfredo Muniz](https://github.com/muniza)
* [Sade Oba](http://www.sadeoba.com/)
* [Nicholas LaBarbera](https://github.com/nlab)
 
***
# Gallery

Video Demonstration:

## Design Renderings


***
# Technical Details

The system is rather simple as it consists of a microcontroller, neopixels, light sensor, acrylic rods, and a 3d printed shell
![System Overview](https://github.com/muniza/darklamp/blob/master/darklamp.png)

When the light is darker, the lights get brighter. This is done using the atmega32u4 with the [Adafruit Neopixel Library](https://github.com/adafruit/Adafruit_NeoPixel) for Arduino. When the darkness reaches a specific threshold it will make a rainbow pattern. It is USB powered therefore can be used in a variety of places. 

Details below:
* [BOM](https://github.com/muniza/darklamp/blob/master/bom_lamp.csv)
* [Code](https://github.com/muniza/darklamp/blob/master/code/lamp.ino)
* Mechanical Design Files
* [Schematic in Eagle](https://github.com/muniza/darklamp/blob/master/darklamp.sch)

Schematic is below:

![Schematic](https://github.com/muniza/darklamp/blob/master/darklamp_schematic.png)

### Programming the Microcontrollers
The atmega32u4 can be programmed by flashing hex files to it. We first need to install a few packages: `sudo apt-get install gcc-avr avrdude avr-libc dfu-programmer`. We are running the arduino ide which can be installed by `sudo apt-get install arduino-core`. Then we can get the adafruit neopixel library `git clone https://github.com/adafruit/Adafruit_NeoPixel` and add the library to our arduino library path. Then we can setup the arduino program to show us where the hex file is being produced by checking the `file->preferences->show verbose output during compilation`. We can then open the lamp.ino file and compile it. We should see a location `/tmp/build8192839214***/lamp.cpp.hex`. We can cd to that directory and run `sudo dfu-programmer atmega32u4 erase` and then `sudo dfu-programmer atmega32u4 flash lamp.cpp.hex`.