***
# About
Darklamp is a short project for MEAM516 - Advanced Mechatronics in Reactive Spaces - taught by Professor Mark Yim. The lamp is powered by a USB cable and uses a light sensor to detect changes in ambient light. The darker it is, the more intense the light hence darklamp. Interesting things happen when you mix light in the dark and vice versa!

### Team Members:
* [Alfredo Muniz](https://github.com/muniza)
* [Sade Oba](http://www.sadeoba.com/)
* [Nicholas LaBarbera](https://github.com/nlab)
 
***
# Gallery

Video in the Dark (Click Image):

<a href="http://www.youtube.com/watch?feature=player_embedded&v=JBu5zk73yVA
" target="_blank"><img src="http://img.youtube.com/vi/JBu5zk73yVA/0.jpg" 
alt="Click for Video" width="720" height="540" border="10" /></a>

Video in the Light (Click Image):

<a href="http://www.youtube.com/watch?feature=player_embedded&v=mBCDM-dVmt8
" target="_blank"><img src="http://img.youtube.com/vi/mBCDM-dVmt8/0.jpg" 
alt="Click for Video" width="720" height="540" border="10" /></a>

Rendering Side:![Side](https://github.com/muniza/darklamp/blob/master/renderings/Lamp_SideView.JPG)

Rendering Top:![Top](https://github.com/muniza/darklamp/blob/master/renderings/Lamp_TopView.JPG)

Rendering Isometric:![Iso](https://github.com/muniza/darklamp/blob/master/renderings/Lamp_IsometricView.JPG)

In the Dark:![Dark](https://github.com/muniza/darklamp/blob/master/lamp_dark.jpg)

In the Light:![Light](https://github.com/muniza/darklamp/blob/master/lamp_light.jpg)

***
# Technical Details

The system is rather simple as it consists of a microcontroller, neopixels, light sensor, acrylic rods, and a 3d printed shell
![System Overview](https://github.com/muniza/darklamp/blob/master/darklamp.png)

When the light is darker, the lights get brighter. This is done using the atmega32u4 with the [Adafruit Neopixel Library](https://github.com/adafruit/Adafruit_NeoPixel) for Arduino. When the darkness reaches a specific threshold for a time it will make a rainbow pattern. It is USB powered therefore can be used in a variety of places. 

Details below:
* [BOM](https://github.com/muniza/darklamp/blob/master/bom_lamp.csv)
* [Code](https://github.com/muniza/darklamp/blob/master/code/lamp.ino)
* [Mechanical Design Files](https://github.com/muniza/darklamp/blob/master/mechanical/Lamp_Total.zip?raw=true)
* [Board in Eagle](https://github.com/muniza/darklamp/blob/master/renderings/lamp_brd.brd)
* [Schematic in Eagle](https://github.com/muniza/darklamp/blob/master/darklamp.sch)

Schematic is below:

![Schematic](https://github.com/muniza/darklamp/blob/master/darklamp_schematic.png)

Board is below:

![Board](https://github.com/muniza/darklamp/blob/master/renderings/board.png)

### Programming the Microcontrollers
The atmega32u4 can be programmed by flashing hex files to it. We first need to install a few packages: `sudo apt-get install gcc-avr avrdude avr-libc dfu-programmer`. We are running the arduino ide which can be installed by `sudo apt-get install arduino-core`. Then we can get the adafruit neopixel library `git clone https://github.com/adafruit/Adafruit_NeoPixel` and add the library to our arduino library path. Then we can setup the arduino program to show us where the hex file is being produced by checking the `file->preferences->show verbose output during compilation`. We can then open the lamp.ino file and compile it. We should see a location `/tmp/build8192839214***/lamp.cpp.hex`. We can cd to that directory and run `sudo dfu-programmer atmega32u4 erase` and then `sudo dfu-programmer atmega32u4 flash lamp.cpp.hex`.