Installation
============
All files need to make Motee work on every platform are in separate directories (avr/, rpi/, etc).

* AVR
  Just copy `motee.h` and `motee.c` to your project's source code directory. The first one is header file, whereas the second one contains functions' bodies. See samples' `Makefile` for more help.

* Arduino
  First create a folder `Motee` inside your arduino libraries' directory (for example ~/Arduino/libraries/), then copy everything to it. Now library can be added to project form `Sketch->Import Library->Motee` menu.

* Raspberry Pi
  To use library on Raspberry Pi you need libi2c-dev library. Its in Raspbarrian's repository, or if you are using Arch can be found for exmaple on [lm-sensors](http://www.lm-sensors.org/wiki/I2CTools) page, as it's used in i2c-tools project (you need to manually install header, or copy it to any directory you want and adjust `#include` path in motee.c file). Then simple copy `motee.h` and `motee.c` file to your appropriate directories in your project's path. Check samples' `Makefile` for more help.
