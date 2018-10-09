### <a name="ES2"></a>[Decagon Devices ES-2](http://www.decagon.com/en/hydrology/water-level-temperature-electrical-conductivity/es-2-electrical-conductivity-temperature/) Electrical Conductivity Sensor

_NOTE:  Decagon Devices has become Meter Environmental and no longer sells this sensor._  If you still have one of these sensors, it follows the same connection and communication protocol as the [Meter Environmental ECH2O 5TM](#5TM).

The main constructor for the sensor object is:

```cpp
#include <sensors/DecagonES2.h>
// Create and return the Decagon ES2 sensor object
DecagonES2 es2(ES2SDI12address, SDI12Power, SDI12Data, measurementsToAverage);
```

The two available variables are:  (UUID and customVarCode are optional; UUID must always be listed first.)

```cpp
// Create the Conductivity and Water Depth variables for the ES2 and return variable-type pointers to them
Variable *es2Cond = new DecagonES2_Cond(&es2, "UUID", "customVarCode");  // Conductivity in µS/cm
//  Resolution is 0.001 mS/cm = 1 µS/cm
//  Accuracy is ±0.01mS/cm or ±10% (whichever is greater)
//  Range is 0 – 120 mS/cm (bulk)
Variable *es2Temp = new DecagonES2_Temp(&es2, "UUID", "customVarCode");  // Temperature in °C
//  Resolution is 0.1°C
//  Accuracy is ±1°C
//  Range is -40°C to +50°C
```