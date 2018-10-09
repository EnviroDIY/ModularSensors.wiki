### <a name="ExtVolt"></a>External Voltage, via [TI ADS1115](http://www.ti.com/product/ADS1115)
The TI ADS1115 ADD is a high resolution ADS that communicates with the board via I2C.  In the majority of break-out boards, and on the Mayfly, the I2C address of the ADS1x15 is set as 0x48 by tying the address pin to ground.  Up to four of these ADD's be used by changing the address value by changing the connection of the address pin on the ADS1x15.  The ADS1x15 requires an input voltage of 2.0-5.5V, but this library assumes the ADS is powered with 3.3V.  For measuring raw external voltages, this library also allows you to give a gain factor/multiplier to account for use of a voltage divider, such as the [Seeed Grove Voltage Divider](http://wiki.seeedstudio.com/Grove-Voltage_Divider/).

The Arduino pin controlling power on/off and the analog data pin _on the TI ADS1115_ are required for the sensor constructor.  If using a voltage divider to increase the measurable voltage range, enter the gain multiplier as the third argument.  If your ADD converter is not at the standard address of 0x48, you can enter its actual address as the fourth argument.  The number of measurements to average, if more than one is desired, goes as the fifth argument.

```cpp
#include <sensors/ExternalVoltage.h>
// Create and return the voltage sensor
ExternalVoltage extvolt(VoltPower, VoltData, VoltGain, ADS1x15_i2cAddress, measurementsToAverage);
```

The one available variable is:  (UUID and customVarCode are optional; UUID must always be listed first.)

```cpp
// Create the voltage variable and return a variable-type pointer to it
Variable *extVoltage = new ExternalVoltage_Volt(&extvolt, "UUID", "customVarCode");  // raw voltage in volts
// Range:
//   without voltage divider:  0 - 3.6V
//   1/gain = 3x: 0.3 ~ 12.9v
//   1/gain = 10x: 1 ~ 43v
// Accuracy is < ± 1%
// Resolution: 16-bit ADC:
//   without voltage divider:  0.05mV
//   1/gain = 3x: 0.2mV
//   1/gain = 10x: 0.65 mV
```