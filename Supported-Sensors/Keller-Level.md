[//]: # ( @page keller_page Keller Submersible Water Level Transmitters )
# [Keller Submersible Water Level Transmitters](https://www.kelleramerica.com/submersible-level-transmitters) Pressure Sensor

This library currently supports the following Keller pressure and water level sensors:
- [Acculevel](https://www.kelleramerica.com/submersible-level-transmitters/acculevel-high-accuracy-submersible-level-transmitter.html)
- [Nanolevel](https://www.kelleramerica.com/submersible-level-transmitters/nanolevel-ceramic-capacitive-level-transmitter.html)
- Any Keller Series 30, Class 5, Group 20 sensors that are Software version 5.20-12.28 and later (i.e. made after the 2012 in the 28th week)

These sensors communicate via Modbus RTU over RS485 at 9600 baud.
More documentation for our implementation of the Keller Modbus communication commands and responses, along with information about the various variables, can be found in the [EnviroDIY KellerModbus library](https://github.com/EnviroDIY/KellerModbus).

Sensors ship with default Slave addresses set to 0x01, which can be set by the user.

The Keller sensors expect an input voltage of 9-28 VDC, so they also require a voltage booster and an RS485 to TTL Serial converter with logic level shifting from the higher output voltage to the 3.3V or 5V of the Arduino data logging board.

Digital communication with Keller sensors configured for SDI12 communication protocols are not supported by this library.

The sensor constructors require as input: the sensor modbus address,  a stream instance for data (ie, ```Serial```), and one or two power pins.
The Arduino pin controlling the receive and data enable on your RS485-to-TTL adapter and the number of readings to average are optional.
(Use -1 for the second power pin and -1 for the enable pin if these don't apply and you want to average more than one reading.)  Please see the section "[Notes on Arduino Streams and Software Serial](https://github.com/EnviroDIY/ModularSensors/wiki/Arduino-Streams)" for more information about what streams can be used along with this library.
In tests on these sensors, SoftwareSerial_ExtInts _did not work_ to communicate with these sensors, because it isn't stable enough.
AltSoftSerial and HardwareSerial work fine.
Up to two power pins are provided so that the RS485 adapter, the sensor and/or an external power relay can be controlled separately.
If the power to everything is controlled by the same pin, use -1 for the second power pin or omit the argument.
If they are controlled by different pins _and no other sensors are dependent on power from either pin_ then the order of the pins doesn't matter.
If the RS485 adapter, sensor, or relay are controlled by different pins _and any other sensors are controlled by the same pins_ you should put the shared pin first and the un-shared pin second.
Both pins _cannot_ be shared pins.

[//]: # ( @section acculevel_section Keller Acculevel High Accuracy Submersible Level Transmitter )
### Keller Acculevel High Accuracy Submersible Level Transmitter

```cpp
#include <sensors/KellerAcculevel.h>
// Create and return the Keller AccuLevel sensor object
KellerAcculevel acculevel(acculevelModbusAddress, modbusSerial, powerPin1, powerPin2, max485EnablePin, acculevelNumberReadings);
```

The two available variables are:  (UUID and varCode are optional; UUID must always be listed first.)

```cpp
// Create the pressure, temperature, and water height variable objects for the AccuLevel and return variable-type pointers to them
Variable *acculevelPress = new KellerAcculevel_Pressure(&acculevel, "UUID", "varCode");  // vented & barometric pressure corrected water pressure in millibar
//  Resolution is 0.002%
//  Accuracy is ±0.25% basic range (Standard) or ±0.1% basic range (Optional)
//  Range is 0-11 bar
Variable *acculevelTemp = new KellerAcculevel_Temp(&acculevel, "UUID", "varCode");  // water temperature in °C
//  Resolution is 0.01°C
//  Range is -10 to 60°C
Variable *acculevelHeight = new KellerAcculevel_Height(&acculevel, "UUID", "varCode");  // water height above the sensor in meters
//  Resolution is 0.002%
//  Accuracy is ±0.25% basic range (Standard) or ±0.1% basic range (Optional)
//  Range is 0-275 meter
```

[//]: # ( @section nanolevel_section Nanolevel Ceramic Capacitive Level Transmitter )
### Nanolevel Ceramic Capacitive Level Transmitter

```cpp
#include <sensors/KellerNanolevel.h>
// Create and return the Keller NanoLevel sensor object
KellerNanolevel nanolevel(nanolevelModbusAddress, nanolevelSerial, AdapterPower, modbusSensorPower, max485EnablePin, nanolevelNumberReadings);
```

The two available variables are:  (UUID and varCode are optional; UUID must always be listed first.)

```cpp
// Create the pressure, temperature, and water height variable objects for the AccuLevel and return variable-type pointers to them
Variable *nanolevelPress = new KellerNanolevel_Pressure(&acculevel, "UUID", "varCode");  // vented & barometric pressure corrected water pressure in millibar
//  Resolution is 0.002%
//  Accuracy is ±0.25% basic range (Standard) or ±0.1% basic range (Optional)
//  Range is 0-300 mbar
Variable *nanolevelTemp = new KellerNanolevel_Temp(&acculevel, "UUID", "varCode");  // water temperature in °C
//  Resolution is 0.01°C
//  Range is 10 to 50°C
Variable *nanolevelHeight = new KellerNanolevel_Height(&acculevel, "UUID", "varCode");  // water height above the sensor in meters
//  Resolution is 0.002%
//  Accuracy is ±0.25% basic range (Standard) or ±0.1% basic range (Optional)
//  Range is 0-3 meter
```

In addition to the constructors for the sensor and variable, you must remember to "begin" your stream instance within the main setup function.
The baud rate must be set to 9600 for all Keller sensors.

```cpp
modbusSerial.begin(9600);
```
