## External Voltage, via [TI INA219](http://www.ti.com/product/INA219)
The TI INA219 is a bi-directional, high-side, current/power monitor that communicates with the board via I2C.  The default I2C address of INA219 is 0x40 but see the datasheet for the 15 other options.  The ADS1x15 requires an input voltage of 2.0-5.5V.  The gain of this sensor can be increased to increase sensitivity (at the expense of range) but this library assumes the maximum range.

The Arduino pin controlling power on/off is all that is required for the constructor.  If your INA219 is not at the standard address of 0x40, you can enter its actual address as the fourth argument.  The number of measurements to average, if more than one is desired, goes as the fifth argument.

```cpp
#include <sensors/TIINA219.h>
// Create and return the voltage sensor
ExternalVoltage extvolt(VoltPower, VoltData, VoltGain, ADS1x15_i2cAddress, measurementsToAverage);
```

The one available variable is:  (UUID and customVarCode are optional; UUID must always be listed first.)

```cpp
// Create the current, voltage, and power variable objects for the Nanolevel and return variable-type pointers to them
Variable *inaCurrent = new TIINA219_Current(&ina219, "UUID", "customVarCode");  // current in milliamps
Variable *inaVolt = new TIINA219_Volt(&ina219, "UUID", "customVarCode");  // bus voltage in volts
Variable *inaPower = new TIINA219_Power(&ina219, "UUID", "customVarCode");  // power draw in milliwatts
// Range:  0±26V, ±3.2amps
// Accuracy is < ± 1%
// Resolution: 0.8mA (12-bit), 0.001V
// Absolute Accuracy is range dependent, and approx 2LSB
```



### Pastable Code

Copy and paste this into your program above the setup function:

```cpp

// ==========================================================================
//    TI INA219 High Side Current/Voltage Sensor (Current mA, Voltage, Power)
// ==========================================================================
#include <sensors/TIINA219.h>
// uint8_t INA219i2c_addr = 0x40; // 1000000 (Board A0+A1=GND)
// The INA219 can be addressed either as 0x40 (Adafruit default) or 0x41 44 45
// Either can be physically mofidied for the other address
// const int8_t I2CPower = 22;  // Pin to switch power on and off (-1 if unconnected)
const uint8_t INA219ReadingsToAvg = 1;
// Create and return the INA219 sensor object
TIINA219 ina219(I2CPower, INA219i2c_addr, INA219ReadingsToAvg);

```
