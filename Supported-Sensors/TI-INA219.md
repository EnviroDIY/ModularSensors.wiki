[//]: # ( @page ina219_page TI INA219 Power and Current Monitor )
# TI INA219 Power and Current Monitor

The [TI INA219](http://www.ti.com/product/INA219) is a bi-directional, high-side, current/power monitor that communicates with the board via I2C.  The default I2C address of INA219 is 0x40 but see the datasheet for the 15 other options.  The INA219 requires an input voltage of 3.0-5.5V.  The gain of this sensor can be increased to increase sensitivity (at the expense of range) but this library assumes the maximum range.

[Datasheet](https://github.com/EnviroDIY/ModularSensors/wiki/Sensor-Datasheets/TI-INA219-High-Side-Power-Monitor.pdf)

The Arduino pin controlling power on/off is all that is required for the constructor.  If your INA219 is not at the standard address of 0x40, you can enter its actual address as the fourth argument.  The number of measurements to average, if more than one is desired, goes as the fifth argument.

```cpp
#include <sensors/TIINA219.h>
// Create and return the voltage sensor
TIINA219 ina219(I2CPower, INA219i2c_addr, measurementsToAverage);
```

The one available variable is:  (UUID and varCode are optional; UUID must always be listed first.)

```cpp
// Create the current, voltage, and power variable objects for the Nanolevel and return variable-type pointers to them
Variable *inaCurrent = new TIINA219_Current(&ina219, "UUID", "varCode");  // current in milliamps
Variable *inaVolt = new TIINA219_Volt(&ina219, "UUID", "varCode");  // bus voltage in volts
Variable *inaPower = new TIINA219_Power(&ina219, "UUID", "varCode");  // power draw in milliwatts
// Range:  0±26V, ±3.2amps
// Accuracy is < ± 1%
// Resolution: 0.8mA (12-bit), 0.001V
// Absolute Accuracy is range dependent, and approx 2LSB
```
