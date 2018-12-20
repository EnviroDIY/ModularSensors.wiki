## [Freescale Semiconductor MPL115A2](https://www.nxp.com/docs/en/data-sheet/MPL115A2.pdf) Miniature I2C Digital Barometer

The MPL115A2 communicates with the board via I2C.  Because this sensor can have only one I2C address (0x60), it is only possible to connect one of these sensors to your system.  This sensor should be attached to a 2.375-5.5V power source and the power supply to the sensor can be stopped between measurements.

The only input needed for the sensor constructor is the Arduino pin controlling power on/off and optionally the number of readings to average:

```cpp
#include <sensors/FreescaleMPL115A2.h>
// Create and return the Freescale MPL115A2 sensor object
MPL115A2 mpl115a2(I2CPower, measurementsToAverage);
```

The two available variables are:  (UUID and customVarCode are optional; UUID must always be listed first.)

```cpp
// Create the pressure and temperature variable objects for the MPL115A2 and return variable-type pointers to them
Variable *mpl115a2Press = new MPL115A2_Pressure(&mpl115a2, "UUID", "customVarCode");  // Baraometric pressure in kPa
//  Resolution is 0.15 kPa
//  Accuracy is ±1 kPa
//  Range is 50 to 115 kPa
Variable *mpl115a2Temp = new MPL115A2_Temp(&mpl115a2, "UUID", "customVarCode");  // Temperature in °C
```



### Pastable Code

Copy and paste this into your program above the setup function:

```cpp

// ==========================================================================
//    Freescale Semiconductor MPL115A2 Barometer
// ==========================================================================
#include <sensors/FreescaleMPL115A2.h>
const int8_t I2CPower = 22;  // Pin to switch power on and off (-1 if unconnected)
const uint8_t MPL115A2ReadingsToAvg = 1;
// Create and return the MPL115A2 barometer sensor object
MPL115A2 mpl115a2(I2CPower, MPL115A2ReadingsToAvg);

```
