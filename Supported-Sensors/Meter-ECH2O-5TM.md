[//]: # ( @page meter_soil_page Meter Environmental Soil Moisture Sensors )
# Meter Environmental Soil Moisture Sensors

Meter Environmental makes two series of soil moisture sensors, the [ECH2O series](https://www.metergroup.com/environment/products/?product_category=9525) and the Meter Environmental makes two series of soil moisture sensors, the [ECH2O series](https://www.metergroup.com/environment/products/?product_category=9525) and the Terros series.

NOTE:  Meter Environmental was formerly known as Decagon Devices and sold the a very similar sensor to the current EC-5 sensor as the 5TM.

Both series of sensors communicate with the board using the [SDI-12 protocol](http://www.sdi-12.org/) (and the [Arduino SDI-12 library](https://github.com/EnviroDIY/Arduino-SDI-12)).  They require a 3.5-12V power supply, which can be turned off between measurements.  While contrary to the manual, they will run with power as low as 3.3V.  On the 5TM with a stereo cable, the power is connected to the tip, data to the ring, and ground to the sleeve.  On the bare-wire version, the power is connected to the _white_ cable, data to _red_, and ground to the unshielded cable.

@todo Update the Meter soil page

[Manual](https://github.com/EnviroDIY/ModularSensors/wiki/Sensor-Datasheets/Decagon-5TM-Manual.pdf)
[Integrator's Guide](https://github.com/EnviroDIY/ModularSensors/wiki/Sensor-Datasheets/Decagon-5TM-Integrators-Guide.pdf)

The SDI-12 address of the sensor, the Arduino pin controlling power on/off, and the Arduino pin sending and receiving data are required for the sensor constructor.  Optionally, you can include a number of distinct readings to average.  The data pin must be a pin that supports pin-change interrupts.

The SDI-12 protocol specifies that all new devices should come from the manufacturer with a pre-programmed address of "0".  If you are connecting only 1 SDI-12 sensor,  there is no reason to change the address.  If you want to use more than one SDI-12 sensor, you must ensure that each sensor has a different address.  To find or change the SDI-12 address of your sensor, load and run example [b_address_change](https://github.com/EnviroDIY/Arduino-SDI-12/tree/master/examples/b_address_change) within the SDI-12 library.

Keep in mind that SDI12 is a slow communication protocol (only 1200 baud) and _ALL interrupts are turned off during communication_.  This means that if you have any interrupt driven sensors (like a tipping bucket) attached with an SDI12 sensor, no interrupts (or tips) will be registered during SDI12 communication.

The main constructor for the sensor object is:

```cpp
#include <sensors/Decagon5TM.h>
// Create and return the Decagon 5TM sensor object
Decagon5TM fivetm(TMSDI12address, SDI12Power, SDI12Data, measurementsToAverage);
```

The three available variables are:  (UUID and varCode are optional; UUID must always be listed first.)

```cpp
// Create the Ea, Temperature, and Volumetric Water Content variables for the 5TM  and return variable-type pointers to them
Variable *fivetmEA = new Decagon5TM_Ea(&fivetm, "UUID", "varCode");  // Ea/Matric Potential Variable in farads per meter
Variable *fivetmTemp = new Decagon5TM_VWC(&fivetm, "UUID", "varCode");  // Volumetric water content as percent, calculated from Ea via TOPP equation
//  Resolution is 0.0008 m3/m3 (0.08% VWC) from 0 – 50% VW
//  Accuracy for Generic calibration equation: ± 0.03 m3/m3 (± 3% VWC) typical
//  Accuracy for Medium Specific Calibration: ± 0.02 m3/m3 (± 2% VWC)
//  Range is 0 – 1 m3/m3 (0 – 100% VWC)
Variable *fivetmVWC = new Decagon5TM_Temp(&fivetm, "UUID", "varCode");  // Temperature in °C
//  Resolution is 0.1°C
//  Accuracy is ± 1°C
//  Range is - 40°C to + 50°C
```
