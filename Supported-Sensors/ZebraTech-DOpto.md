[//]: # ( @page dopto_page Zebra-Tech D-Opto Dissolved Oxygen %Sensor )
# Zebra-Tech D-Opto Dissolved Oxygen Sensor

The [Zebra-Tech D-Opto](http://www.zebra-tech.co.nz/d-opto-sensor/) sensor communicates with the board using the [SDI-12 protocol](http://www.sdi-12.org/) (and the [Arduino SDI-12 library](https://github.com/EnviroDIY/Arduino-SDI-12)).  It require an 8-12V power supply, which can be turned off between measurements.  The connection between the logger and the Arduino board is made by way of a white interface module provided by Zebra-Tech. You will need a voltage booster or a separate power supply to give the D-Opto sufficient voltage to run.  We use [Pololu 9V Step-Up Voltage Regulators](https://www.pololu.com/product/2116).

[Datasheet](https://github.com/EnviroDIY/ModularSensors/wiki/Sensor-Datasheets/ZebraTech-D-Opto-Sensor-manual-A4-ver-2.pdf)

The SDI-12 address of the sensor, the Arduino pin controlling power on/off, and the Arduino pin sending and receiving data are required for the sensor constructor.  Optionally, you can include a number of distinct readings to average.  The data pin must be a pin that supports pin-change interrupts.

The SDI-12 protocol specifies that all new devices should come from the manufacturer with a pre-programmed address of "0".  If you are connecting only 1 SDI-12 sensor,  there is no reason to change the address.  If you want to use more than one SDI-12 sensor, you must ensure that each sensor has a different address.  To find or change the SDI-12 address of your sensor, load and run example [b_address_change](https://github.com/EnviroDIY/Arduino-SDI-12/tree/master/examples/b_address_change) within the SDI-12 library.

Keep in mind that SDI12 is a slow communication protocol (only 1200 baud) and _ALL interrupts are turned off during communication_.  This means that if you have any interrupt driven sensors (like a tipping bucket) attached with an SDI12 sensor, no interrupts (or tips) will be registered during SDI12 communication.

The main constructor for the sensor object is:

```cpp
#include <sensors/ZebraTechDOpto.h>
// Create and return the Zebra-Tech D-Optop sensor object
ZebraTechDOpto dopto(*DOptoDI12address, SDI12Power, SDI12Data, measurementsToAverage);
```

The three available variables are:  (UUID and varCode are optional; UUID must always be listed first.)

```cpp
// Create the dissolved oxygen percent, dissolved oxygen concentration, and temperature variable objects for the D-Opto and return variable-type pointers to them
Variable *doptoTemp = new ZebraTechDOpto_Temp(&ctd, "UUID", "varCode");  // Temperature in °C
//  Resolution is 0.01°C
//  Accuracy is ± 0.1°C
Variable *doptoDOpct = new ZebraTechDOpto_DOpct(&ctd, "UUID", "varCode");  // Dissolved oxygen percent saturation
Variable *doptoDOmgl = new ZebraTechDOpto_DOmgL(&ctd, "UUID", "varCode");  // Dissolved oxygen concentration in ppm (mg/L)
//  Resolution is 0.01% / 0.001 PPM
//  Accuracy is 1% of reading or 0.02PPM, whichever is greater
```
