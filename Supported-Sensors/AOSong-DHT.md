## [AOSong DHT](http://www.aosong.com/en/products/index.asp) Digital-Output Relative Humidity & Temperature Sensor

This module will work with an AOSong [DHT11/CHT11](http://www.aosong.com/en/products/details.asp?id=109), DHT21/AM2301, and [DHT22/AM2302/CM2302](http://www.aosong.com/en/products/details.asp?id=117).  These sensors use a single-bus single wire digital signaling protocol.  They can be connected to any digital pin.  Please keep in mind that, per manufacturer instructions, these sensors should not be polled more frequently than once every 2 seconds.  These sensors should be attached to a 3.3-6V power source and the power supply to the sensor can be stopped between measurements.  The communication with these sensors is slow and _interrupts are turned off during communication_.  (See the Adafruit DHT library's DHT.cpp for details.)  Keep this in mind if using this sensor in combination with a rain gauge or other interrupt-driven sensor.  Also note that the temperature sensor built into the AOSong DHT is a Maxim DS18 sensor.

The Arduino pin controlling power on/off, the Arduino pin receiving data, and the sensor type are required for the sensor constructor.  The number of readings to average is optional:

```cpp
#include <sensors/AOSongDHT.h>/
// Create and return the DHT sensor object
AOSongDHT dht(DHTPower, DHTPin, dhtType, measurementsToAverage);
```

The three available variables are:  (UUID and customVarCode are optional; UUID must always be listed first.)

```cpp
// Create the temperature, humidity, and heat index variable objects for the DHT and return variable-type pointers to them
Variable *dhtHumid = new AOSongDHT_Humidity(&dht, "UUID", "customVarCode");  // Percent relative humidity
//  Resolution is 0.1 % RH for DHT22 and 1 % RH for DHT11
//  Accuracy is ± 2 % RH for DHT22 and ± 5 % RH for DHT11
//  Range is 0 to 100 % RH
Variable *dhtTemp = new AOSongDHT_Temp(&dht, "UUID", "customVarCode");  // Temperature in °C
//  Resolution is 0.1°C
//  Accuracy is ±0.5°C for DHT22 and ± ±2°C for DHT11
//  Range is -40°C to +80°C
Variable *dhtHI = new AOSongDHT_HI(&dht, "UUID", "customVarCode");  // Calculated Heat Index
//  Resolution is 0.1°C
//  Accuracy is ±0.5°C for DHT22 and ± ±2°C for DHT11
//  Range is -40°C to +80°C
```



### Pastable Code

Copy and paste this into your program above the setup function:

```cpp

// ==========================================================================
//    AOSong DHT 11/21 (AM2301)/22 (AM2302) Digital Humidity and Temperature
// ==========================================================================
#include <sensors/AOSongDHT.h>
const int8_t DHTPower = 22;  // Pin to switch power on and off (-1 if unconnected)
const int8_t DHTPin = 10;  // DHT data pin
DHTtype dhtType = DHT11;  // DHT type, either DHT11, DHT21, or DHT22
// Create and return the AOSong DHT sensor object
AOSongDHT dht(DHTPower, DHTPin, dhtType);

```
