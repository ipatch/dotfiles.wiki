## Arduino
* [forum thread about iPhone charging](https://forum.arduino.cc/index.php/topic,55246.0.html)
* [Control an Arduino with an iPhone](http://www.instructables.com/id/Control-anything-with-your-smartphone-and-a-Arduin/)
* [Arduino - AC adapter](https://playground.arduino.cc/Learning/WhatAdapter)
  * Specs
    * 9 - 12 VDC, 500mA - 1A, 2.1mm, center positive

### Arduino Notes
* The total current _amperage_ than can be drawn from an Arduino is 200mA, and it is best not to have more than 20mA going across each pin to power a device.  [see 🙈](http://forum.arduino.cc/index.php/topic,18769.0.html)

## General Notes
* Arduino source files / programs are referred to as sketches
_sketches_ are generally saved in the below location
```
$HOME/$USER/Documents/Arduino
```
## General Electronics

### Definitions
* Logic level - is a set voltages at which a device communicates.  A common logic level is 5V, and newer logic levels work at 3.3V and 1.8V
* PWM _Pulse Width Modulation_ - is used for Digital to Analog signal
  * PWM - Examples
    * the brightness of an LED
    * to vary the speed of the fan

#### Understanding digital resolution of an analog signal
![digital resolution](https://raw.githubusercontent.com/wiki/ipatch/KegCop/lib/digital-resolution.svg?sanitize=true)

#### Analog to Digital Converters
* [YouTube - Analog & Digital Signals](https://www.youtube.com/watch?v=Z3rsO912e3I)

## LED's
* LED’s are _directional_ the shorter pin goes to GND.