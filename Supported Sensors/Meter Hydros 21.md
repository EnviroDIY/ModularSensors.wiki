### <a name="CTD"></a>[Meter Environmental Hydros 21](https://www.metergroup.com/environment/products/hydros-21-water-level-monitoring/) 3-in-1 Water Level Sensor (Electrical Conductivity, Temperature, and Depth Sensor)

The Meter Environmental Hydros 21 has the same type of connections and communication protocol as the [Meter Environmental ECH2O 5TM](#5TM).  Meter Environmental was formerly known as Decagon Devices and sold this sensor as the CTD-5 or  CTD-10.

The main constructor for the sensor object is:

```cpp
#include <sensors/DecagonCTD.h>
// Create and return the Decagon CTD sensor object
DecagonCTD ctd(CTDSDI12address, SDI12Power, SDI12Data, measurementsToAverage);
```

The three available variables are:  (UUID and customVarCode are optional; UUID must always be listed first.)

```cpp
// Create the Conductivity, Temperature, and Water Depth variables for the CTD and return variable-type pointers to them
Variable *ctdCond = new DecagonCTD_Cond(&ctd, "UUID", "customVarCode");  // Conductivity in µS/cm
//  Resolution is 0.001 mS/cm = 1 µS/cm
//  Accuracy is ±0.01mS/cm or ±10% (whichever is greater)
//  Range is 0 – 120 mS/cm (bulk)
Variable *ctdTemp = new DecagonCTD_Temp(&ctd, "UUID", "customVarCode");  // Temperature in °C
//  Resolution is 0.1°C
//  Accuracy is ±1°C
//  Range is -11°C to +49°C
Variable *ctdDepth = new DecagonCTD_Depth(&ctd, "UUID", "customVarCode");  // Water depth in mm
//  Resolution is 2 mm
//  Accuracy is ±0.05% of full scale
//  Range is 0 to 5 m or 0 to 10 m, depending on model
```