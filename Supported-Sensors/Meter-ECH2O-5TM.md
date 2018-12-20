## [Meter Environmental ECH2O 5TM](https://www.metergroup.com/environment/products/ech2o-5tm-soil-moisture/) Soil Moisture and Temperature Sensor

The 5TM soil moisture sensor communicates with the board using the [SDI-12 protocol](http://www.sdi-12.org/) (and the [Arduino SDI-12 library](https://github.com/EnviroDIY/Arduino-SDI-12)).  It requires a 3.5-12V power supply, which can be turned off between measurements.  While contrary to the manual, they will run with power as low as 3.3V.  On the 5TM with a stereo cable, the power is connected to the tip, data to the ring, and ground to the sleeve.  On the bare-wire version, the power is connected to the _white_ cable, data to _red_, and ground to the unshielded cable.

NOTE:  Meter Environmental was formerly known as Decagon Devices and sold this sensor as the 5TM.

The SDI-12 address of the sensor, the Arduino pin controlling power on/off, and the Arduino pin sending and receiving data are required for the sensor constructor.  Optionally, you can include a number of distinct readings to average.  The data pin must be a pin that supports pin-change interrupts.  To find or change the SDI-12 address of your sensor, load and run example [b_address_change](https://github.com/EnviroDIY/Arduino-SDI-12/tree/master/examples/b_address_change) within the SDI-12 library.

Keep in mind that SDI12 is a slow communication protocol (only 1200 baud) and _ALL interrupts are turned off during communication_.  This means that if you have any interrupt driven sensors (like a tipping bucket) attached with an SDI12 sensor, no interrupts (or tips) will be registered during SDI12 communication.

The main constructor for the sensor object is:

```cpp
#include <sensors/Decagon5TM.h>
// Create and return the Decagon 5TM sensor object
Decagon5TM fivetm(TMSDI12address, SDI12Power, SDI12Data, measurementsToAverage);
```

The three available variables are:  (UUID and customVarCode are optional; UUID must always be listed first.)

```cpp
// Create the Ea, Temperature, and Volumetric Water Content variables for the 5TM  and return variable-type pointers to them
Variable *fivetmEA = new Decagon5TM_Ea(&fivetm, "UUID", "customVarCode");  // Ea/Matric Potential Variable in farads per meter
Variable *fivetmTemp = new Decagon5TM_VWC(&fivetm, "UUID", "customVarCode");  // Volumetric water content as percent, calculated from Ea via TOPP equation
//  Resolution is 0.0008 m3/m3 (0.08% VWC) from 0 – 50% VW
//  Accuracy for Generic calibration equation: ± 0.03 m3/m3 (± 3% VWC) typical
//  Accuracy for Medium Specific Calibration: ± 0.02 m3/m3 (± 2% VWC)
//  Range is 0 – 1 m3/m3 (0 – 100% VWC)
Variable *fivetmVWC = new Decagon5TM_Temp(&fivetm, "UUID", "customVarCode");  // Temperature in °C
//  Resolution is 0.1°C
//  Accuracy is ± 1°C
//  Range is - 40°C to + 50°C
```



### Pastable Code

Copy and paste this into your program above the setup function:

```cpp

// ==========================================================================
//    Decagon 5TM Soil Moisture Sensor
// ==========================================================================
#include <sensors/Decagon5TM.h>
const char *TMSDI12address = "2";  // The SDI-12 Address of the 5-TM
const int8_t SDI12Data = 7;  // The pin the 5TM is attached to
const int8_t SDI12Power = 22;  // Pin to switch power on and off (-1 if unconnected)
// Create and return the Decagon 5TM sensor object
Decagon5TM fivetm(*TMSDI12address, SDI12Power, SDI12Data);

```
