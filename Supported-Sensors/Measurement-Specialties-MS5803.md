# [Measurement Specialties MS5803](http://www.te.com/usa-en/product-CAT-BLPS0013.html) Digital Pressure Sensor

These sensors come in several different pressure ranges.  The maximum measurable pressure is assumed to be 14bar (the most common model), but this can be changed in the constructor.  Although this sensor has the option of either I2C or SPI communication, this library only supports I2C.  _The I2C sensor address is assumed to be 0x76_, though it can be changed to 0x77 in the constructor if necessary. The Sparkfun default is 0x76 (14 BA currently available). Northern Widget supplies MS5803 sensors with 2 BA maximum pressure and their default is usually 0x77, but varies by model as outlined in their library (github.com/NorthernWidget/TP-Downhole_Library). The sensor address is determined by how the sensor is soldered onto its breakout board.  To connect two of these sensors to your system, you must ensure they are soldered so as to have different I2C addresses.  No more than two can be attached.  These sensors should be attached to a 1.7-3.6V power source and the power supply to the sensor can be stopped between measurements.  NOTE:  These I2C addresses are the same as those available for the Bosch BME280 Barometric Pressure Sensor!  If you are also using one of those sensors, make sure that the address for that sensor does not conflict with the address of this sensor.

The only input needed is the Arduino pin controlling power on/off; the i2cAddressHex and maximum pressure are optional as is the number of readings to average:

```cpp
#include <sensors/MeaSpecMS5803.h>
// Create and return the MeaSpec MS5803 sensor object
MeaSpecMS5803 ms5803(I2CPower, i2cAddressHex, maxPressure, measurementsToAverage);
```

The two available variables are:  (UUID and customVarCode are optional; UUID must always be listed first.)

```cpp
// Create the pressure and temperature variable objects for the MS5803 and return variable-type pointers to them
Variable *ms5803Press = new MeaSpecMS5803_Pressure(&ms5803, "UUID", "customVarCode");  // pressure in millibar
// For Pressure (sensor designed for water pressure):
//   Resolution is 1 / 0.6 / 0.4 / 0.3 / 0.2 mbar (where 1 mbar = 100 pascals)
//      at oversampling ratios: 256 / 512 / 1024 / 2048 / 4096, respectively.
//   Accuracy 0 to +40°C is ±20mbar
//   Accuracy -40°C to +85°C is ±40mbar
//   Range is 0 to 14 bar
//   Long term stability is -20 mbar/yr
Variable *ms5803Temp = new MeaSpecMS5803_Temp(&ms5803, "UUID", "customVarCode");  // temperature in °C
// For Temperature:
//   Resolution is <0.01°C
//   Accuracy is ±0.8°C
//   Range is -40°C to +85°C
```



### Pastable Code

Copy and paste this into your program above the setup function:

```cpp

// ==========================================================================
//    MeaSpecMS5803 (Pressure, Temperature)
// ==========================================================================
#include <sensors/MeaSpecMS5803.h>
const int8_t I2CPower = 22;  // Pin to switch power on and off (-1 if unconnected)
const uint8_t MS5803i2c_addr = 0x76;  // The MS5803 can be addressed either as 0x76 or 0x77
const int16_t MS5803maxPressure = 14;  // The maximum pressure measurable by the specific MS5803 model
const uint8_t MS5803ReadingsToAvg = 1;
// Create and return the MeaSpec MS5803 pressure and temperature sensor object
MeaSpecMS5803 ms5803(I2CPower, MS5803i2c_addr, MS5803maxPressure, MS5803ReadingsToAvg);

```
