[//]: # ( @page am2315_page AOSong AM2315 Encased I2C Temperature/Humidity Sensor )
# [AOSong AM2315](www.aosong.com/asp_bin/Products/en/AM2315.pdf) Encased I2C Temperature/Humidity Sensor

The AOSong AM2315 and [CM2311](http://www.aosong.com/en/products/details.asp?id=193) communicate with the board via I2C.  Because this sensor can have only one I2C address (0xB8), it is only possible to connect one of these sensors to your system.  This sensor should be attached to a 3.3-5.5V power source and the power supply to the sensor can be stopped between measurements.

[Datasheet](https://github.com/EnviroDIY/ModularSensors/wiki/Sensor-Datasheets/AOSong-AM2315-Product-Manual.pdf)

The only input needed for the sensor constructor is the Arduino pin controlling power on/off and optionally the number of readings to average:

```cpp
#include <sensors/AOSongAM2315.h>
// Create and return the AM2315 sensor object
AOSongAM2315 am2315(I2CPower, measurementsToAverage);
```

The two available variables are:  (UUID and varCode are optional; UUID must always be listed first.)

```cpp
// Create the temperature and humidity variable objects for the AM2315 and return variable-type pointers to them
Variable *am2315Humid = new AOSongAM2315_Humidity(&am2315, "UUID", "varCode");  // Percent relative humidity
//  Resolution is 0.1 % RH (16 bit)
//  Accuracy is ± 2 % RH
//  Range is 0 - 100 % RH
Variable *am2315Temp= new AOSongAM2315_Temp(&am2315, "UUID", "varCode");  // Temperature in °C
// Resolution is 0.1°C (16 bit)
// Accuracy is ±0.1°C
// Range is -40°C to +125°C
```
