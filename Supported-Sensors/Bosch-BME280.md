## [Bosch BME280](https://www.bosch-sensortec.com/bst/products/all_products/bme280) Integrated Environmental Sensor

Although this sensor has the option of either I2C or SPI communication, this library only supports I2C.  The default I2C address varies by manufacturer and is either 0x77 or 0x76. The Adafruit and Sparkfun defaults are both 0x77 and Seeed/Grove default is 0x76, though all can be changed by physical modification of the sensor, if necessary (by cutting the board connection for the manufacturer default and soldering the optional address jumpers).  To connect two of these sensors to your system, you must ensure they are soldered so as to have different I2C addresses.  No more than two can be attached (unless you use a multiplexer).  This module is likely to also work with the [Bosch BMP280 Barometric Pressure Sensor](https://www.bosch-sensortec.com/bst/products/all_products/bmp280), though it has not been tested on it.  These sensors should be attached to a 1.7-3.6V power source and the power supply to the sensor can be stopped between measurements.

The only input needed is the Arduino pin controlling power on/off; the i2cAddressHex is optional as is the number of readings to average:

```cpp
#include <sensors/BoschBME280.h>
// Create and return the Bosch BME280 sensor object
BoschBME280 bme280(I2CPower, i2cAddressHex, measurementsToAverage);
```

The four available variables are:  (UUID and customVarCode are optional; UUID must always be listed first.)

```cpp
// Create the four variable objects for the BME280 and return variable-type pointers to them
Variable *bme280Temp = new BoschBME280_Temp(&bme280, "UUID", "customVarCode");  // Temperature in °C
//  Resolution is 0.01°C
//  Accuracy is ±0.5°C
//  Range is -40°C to +85°C
Variable *bme280Humid = new BoschBME280_Humidity(&bme280, "UUID", "customVarCode");  // Percent relative humidity
//  Resolution is 0.008 % RH (16 bit)
//  Accuracy is ± 3 % RH
//  Range is 0-100 % RH
Variable *bme280Press = new BoschBME280_Pressure(&bme280, "UUID", "customVarCode");  // Barometric pressure in pascals
//  Resolution is 0.18Pa
//  Absolute Accuracy is ±1hPa
//  Relative Accuracy is ±0.12hPa
//  Range is 300 to 1100 hPa
Variable *bme280Alt = new BoschBME280_Altitude(&bme280, "UUID", "customVarCode");  // Altitude in meters, calculated from barometric pressure
//  Resolution is 1m
//  Accuracy depends on geographic location
```



### Pastable Code

Copy and paste this into your program above the setup function:

```cpp

// ==========================================================================
//    Bosch BME280 Environmental Sensor (Temperature, Humidity, Pressure)
// ==========================================================================
#include <sensors/BoschBME280.h>
uint8_t BMEi2c_addr = 0x76;
// The BME280 can be addressed either as 0x77 (Adafruit default) or 0x76 (Grove default)
// Either can be physically mofidied for the other address
// const int8_t I2CPower = 22;  // Pin to switch power on and off (-1 if unconnected)
// Create and return the Bosch BME280 sensor object
BoschBME280 bme280(I2CPower, BMEi2c_addr);

```
