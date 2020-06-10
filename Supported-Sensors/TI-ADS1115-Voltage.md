[//]: # ( @page ads1115_page TI ADS1115 I2C Voltage %Sensor )
# [TI ADS1115](http://www.ti.com/product/ADS1115) I2C Voltage Sensor

The TI ADS1115 ADD is a high resolution ADS that communicates with the board via I2C.  In the majority of break-out boards, and on the Mayfly, the I2C address of the ADS1x15 is set as 0x48 by tying the address pin to ground.  Up to four of these ADD's be used by changing the address value by changing the connection of the address pin on the ADS1x15.  The ADS1x15 requires an input voltage of 2.0-5.5V, but this library assumes the ADS is powered with 3.3V.  For measuring raw external voltages, this library also allows you to give a gain factor/multiplier to account for use of a voltage divider, such as the [Seeed Grove Voltage Divider](http://wiki.seeedstudio.com/Grove-Voltage_Divider/).

[ADS1115 Datasheet](https://github.com/EnviroDIY/ModularSensors/wiki/Sensor-Datasheets/TI-ADS101x-Analog-to-Digital-Converter.pdf)
[ADS1015 Datasheet](https://github.com/EnviroDIY/ModularSensors/wiki/Sensor-Datasheets/TI-ADS111x-Analog-to-Digital-Converter.pdf)

The Arduino pin controlling power on/off and the analog data channel _on the TI ADS1115_ are required for the sensor constructor.  If using a voltage divider to increase the measurable voltage range, enter the gain multiplier as the third argument.  If your ADD converter is not at the standard address of 0x48, you can enter its actual address as the fourth argument.  The number of measurements to average, if more than one is desired, goes as the fifth argument.

The TI ADS1115 (also ADS1113 or ADS1114) is supported by default, but if you wish to use a 12 bit TI ADS1015 (also ADS1013 or ADS1014) you can compile with the build flag ```-DMS_USE_ADS1015```.

```cpp
#include <sensors/ExternalVoltage.h>
// Create and return the voltage sensor
ExternalVoltage extvolt(ADSPower, ADSChannel, dividerGain, ADSi2c_addr, measurementsToAverage);
```

The one available variable is:  (UUID and varCode are optional; UUID must always be listed first.)

```cpp
// Create the voltage variable and return a variable-type pointer to it
Variable *extVoltage = new ExternalVoltage_Volt(&extvolt, "UUID", "varCode");  // raw voltage in volts
// Range:
//   NOTE:  Range is determined by supply voltage - No more than VDD + 0.3 V or
//          5.5 V (whichever is smaller) must be applied to this device.
//   without voltage divider:  0 - 3.6V [when ADC is powered at 3.3V]
//   1/gain = 3x: 0.3 ~ 12.9V
//   1/gain = 10x: 1 ~ 43V
// Accuracy:
//   16-bit ADC: < 0.25% (gain error), <0.25 LSB (offset errror)
//   12-bit ADC: < 0.15% (gain error), <3 LSB (offset errror)
// Resolution: 16-bit ADC:
//   NOTE:  1 bit of resolution is lost in single-ended reading.  The maximum
//          possible resolution is over the differential range from
//          negative to positive full scale, a single ended reading is only over
//          the range from 0 to positive full scale)
//   NOTE:  Assuming the ADC is powered at 3.3V, this program sets the the ACD's
//          inbuilt gain to 1, which divides the bit resolution over range of
//          0-4.096V
//   16-bit ADC:
//     without voltage divider:  0.125 mV
//     1/gain = 3x: 0.375 mV
//     1/gain = 10x: 1.25 mV
//   12-bit ADC:
//     without voltage divider:  2 mV
//     1/gain = 3x: 6 mV
//     1/gain = 10x: 20 mV
```
