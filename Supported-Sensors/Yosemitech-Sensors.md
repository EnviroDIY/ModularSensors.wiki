## [Yosemitech Brand Environmental Sensors ](http://www.yosemitech.com/en/)

This library currently supports the following Yosemitech sensors:

- [Y502-A or Y504-A Optical Dissolved Oxygen Sensors](http://www.yosemitech.com/en/product-10.html)
- [Y510-B Optical Turbidity Sensor](http://www.yosemitech.com/en/product-17.html)
- [Y511-A Optical Turbidity Sensor with Wiper](http://www.yosemitech.com/en/product-16.html)
- [Y514-A Chlorophyll Sensor with Wiper](http://www.yosemitech.com/en/product-14.html)
- [Y520-A 4-Electrode Conductivity Sensor](http://www.yosemitech.com/en/product-18.html)
- Y532-A Digital pH Sensor
- Y533 ORP Sensor
- [Y550-B UV254/COD Sensor with Wiper](http://www.yosemitech.com/en/product-21.html)
- [Y4000 Multiparameter Sonde](http://www.yosemitech.com/en/product-20.html)

All of these sensors require a 5-12V power supply and the power supply can be stopped between measurements.  (_Note that any user settings (such as brushing frequency) will be lost if the sensor loses power._)  They communicate via [Modbus RTU](https://en.wikipedia.org/wiki/Modbus) over [RS-485](https://en.wikipedia.org/wiki/RS-485).  To interface with them, you will need an RS485-to-TTL adapter.  The white wire of the Yosemitech sensor will connect to the "B" pin of the adapter and the green wire will connect to "A".  The red wire from the sensor should connect to the 5-12V power supply and the black to ground.  The Vcc pin on the adapter should be connected to another power supply (voltage depends on the specific adapter) and the ground to the same ground.  The red wire from the sensor _does not_ connect to the Vcc of the adapter.  The R/RO/RXD pin from the adapter connects to the TXD on the Arduino board and the D/DI/TXD pin from the adapter connects to the RXD.  If applicable, tie the RE and DE (receive/data enable) pins together and connect them to another pin on your board.  While this library supports an external enable pin, we have had very bad luck with most of them.  Adapters with automatic direction control tend to use very slightly more power, but have more stable communication.  There are a number of RS485-to-TTL adapters available.  When shopping for one, be mindful of the logic level of the TTL output by the adapter.  The MAX485, one of the most popular adapters, has a 5V logic level in the TTL signal.  This will _fry_ any board like the Mayfly that uses 3.3V logic.  You would need a voltage shifter in between the Mayfly and the MAX485 to make it work.

The sensor constructor requires as input: the sensor modbus address,  a stream instance for data (ie, ```Serial```), and one or two power pins.  The Arduino pin controlling the receive and data enable on your RS485-to-TTL adapter and the number of readings to average are optional.  (Use -1 for the second power pin and -1 for the enable pin if these don't apply and you want to average more than one reading.)  For all of these sensors except pH, Yosemitech strongly recommends averaging 10 readings for each measurement.  Please see the section "[Notes on Arduino Streams and Software Serial](https://github.com/EnviroDIY/ModularSensors/wiki/Arduino-Streams)" for more information about what streams can be used along with this library.  In tests on these sensors, SoftwareSerial_ExtInts _did not work_ to communicate with these sensors, because it isn't stable enough.  AltSoftSerial and HardwareSerial work fine.  Up to two power pins are provided so that the RS485 adapter, the sensor and/or an external power relay can be controlled separately.  If the power to everything is controlled by the same pin, use -1 for the second power pin or omit the argument.  If they are controlled by different pins _and no other sensors are dependent on power from either pin_ then the order of the pins doesn't matter.  If the RS485 adapter, sensor, or relay are controlled by different pins _and any other sensors are controlled by the same pins_ you should put the shared pin first and the un-shared pin second.  Both pins _cannot_ be shared pins.

By default, this library cuts power to the sensors between readings, causing them to lose track of their brushing interval.  The library manually activates the brushes as part of the "wake" command.  There are currently no other ways to set the brushing interval in this library.

The various sensor and variable constructors are:  (UUID and customVarCode are optional; UUID must always be listed first.)

### Y502-A or Y504-A Optical Dissolved Oxygen Sensor

```cpp
// Dissolved Oxygen Sensor
#include <sensors/YosemitechY504.h> // Use this for both the Y502-A and Y504-A
// Create and return the Y504 DO sensor object
YosemitechY504 y504(y504ModbusAddress, modbusSerial, powerPin1, powerPin2, max485EnablePin, measurementsToAverage);
// Create the dissolved oxygen percent, dissolved oxygen concentration, and temperature variable objects for the Y504 and return variable-type pointers to them
Variable *y504DOpct = new YosemitechY504_DOpct(&y504, "UUID", "customVarCode");  // DO percent saturation
//  Resolution is 0.00000005 %
//  Accuracy is ± 1 %
//  Range is 0-200% Saturation
Variable *y504DOmgL = new YosemitechY504_DOmgL(&y504, "UUID", "customVarCode");  // DO concentration in mg/L, calculated from percent saturation
//  Resolution is 0.000000005 mg/L
//  Accuracy is 1%
//  Range is 0-20mg/L or 0-200% Air Saturation
Variable *y504Temp = new YosemitechY504_Temp(&y504, "UUID", "customVarCode");  // Temperature in °C
//  Resolution is 0.1 °C
//  Accuracy is ± 0.2°C
//  Range is 0°C to + 50°C
```

### Y510-B Optical Turbidity Sensor

```cpp
// Turbidity Sensor without wiper
#include <sensors/YosemitechY510.h> // Use this for the Y510-B
// Create and return the Y510-B turbidity sensor object
YosemitechY510 y510(y510ModbusAddress, modbusSerial, powerPin1, powerPin2, max485EnablePin, measurementsToAverage);
// Create the turbidity and temperature variable objects for the Y510 and return variable-type pointers to them
Variable *y510Turb = new YosemitechY510_Turbidity(&y510, "UUID", "customVarCode");  // Turbidity in NTU
//  Resolution is 0.0000002 NTU
//  Accuracy is ± 5 % or 0.3 NTU
//  Range is 0.1 to 1000 NTU
Variable *y510Temp = new YosemitechY510_Temp(&y510, "UUID", "customVarCode");  // Temperature in °C
//  Resolution is 0.1 °C
//  Accuracy is ± 0.2°C
//  Range is 0°C to + 50°C
```

### Y511-A Optical Turbidity Sensor with Wiper

```cpp
// Turbidity Sensor with wiper
#include <sensors/YosemitechY511.h> // Use this for the Y511-A
// Create and return the Y511-A turbidity sensor object
YosemitechY511 y511(y511ModbusAddress, modbusSerial, powerPin1, powerPin2, max485EnablePin, measurementsToAverage);
// Create the turbidity and temperature variable objects for the Y511 and return variable-type pointers to them
Variable *y511Turb = new YosemitechY511_Turbidity(&y511, "UUID", "customVarCode");  // Turbidity in NTU
//  Resolution is 0.0000002 NTU
//  Accuracy is ± 5 % or 0.3 NTU
//  Range is 0.1 to 1000 NTU
Variable *y511Temp = new YosemitechY511_Temp(&y511, "UUID", "customVarCode");  // Temperature in °C
//  Resolution is 0.1 °C
//  Accuracy is ± 0.2°C
//  Range is 0°C to + 50°C
```

### Y514-A Chlorophyll Sensor with Wiper

```cpp
// Chlorophyll Sensor
#include <sensors/YosemitechY514.h>
// Create and return the Y514 chlorophyll sensor object
YosemitechY514 y514(y514ModbusAddress, modbusSerial, powerPin1, powerPin2, max485EnablePin, measurementsToAverage);
// Create the chlorophyll concentration and temperature variable objects for the Y514 and return variable-type pointers to them
Variable *y514Chloro = new YosemitechY514_Chlorophyll(&y514, "UUID", "customVarCode");  // Chlorophyll concentration in µg/L
//  Resolution is 0.1 µg/L / 0.1 RFU
//  Accuracy is ± 1 %
//  Range is 0 to 400 µg/L or 0 to 100 RFU
Variable *y514Temp = new YosemitechY514_Temp(&y514, "UUID", "customVarCode");  // Temperature in °C
//  Resolution is 0.1 °C
//  Accuracy is ± 0.2°C
//  Range is 0°C to + 50°C
```

### Y520-A 4-Electrode Conductivity Sensor

```cpp
// Conductivity Sensor
#include <sensors/YosemitechY520.h>
// Create and return the Y520 conductivity sensor object
YosemitechY520 y520(y520ModbusAddress, modbusSerial, powerPin1, powerPin2, max485EnablePin, measurementsToAverage);
// Create the specific conductance and temperature variable objects for the Y520 and return variable-type pointers to them
Variable *y520Cond = new YosemitechY520_Cond(&y520, "UUID", "customVarCode");  // Conductivity in µS/cm
//  Resolution is 0.1 µS/cm
//  Accuracy is ± 1 % Full Scale
//  Range is 1 µS/cm to 200 mS/cm
Variable *y520Temp = new YosemitechY520_Temp(&y520, "UUID", "customVarCode");  // Temperature in °C
//  Resolution is 0.1 °C
//  Accuracy is ± 0.2°C
//  Range is 0°C to + 50°C
```

### Y532-A Digital pH Sensor

```cpp
// pH Sensor
#include <sensors/YosemitechY532.h>
// Create and return the Y532 pH sensor object
YosemitechY532 y532(y532ModbusAddress, modbusSerial, powerPin1, powerPin2, max485EnablePin, measurementsToAverage);
// Create the pH, voltage, and temperature variable objects for the Y532 and return variable-type pointers to them
Variable *y532pH = new YosemitechY532_pH(&y532, "UUID", "customVarCode");  // pH
//  Resolution is 0.01 pH units
//  Accuracy is ± 0.1 pH units
//  Range is 2 to 12 pH units
Variable *y532Volt = new YosemitechY532_Voltage(&y532, "UUID", "customVarCode");  // Electrode electrical potential in mV
// Resolution is 1 mV
// Accuracy is ± 20 mV
// Range is -999 ~ 999 mV
Variable *y532Temp = new YosemitechY532_Temp(&y532, "UUID", "customVarCode");  // Temperature in °C
//  Resolution is 0.1 °C
//  Accuracy is ± 0.2°C
//  Range is 0°C to + 50°C
```

### Y533 ORP Sensor

```cpp
// ORP Sensor
#include <sensors/YosemitechY533.h>
// Create and return the Y533 ORP sensor object
YosemitechY533 y533(y533ModbusAddress, modbusSerial, powerPin1, powerPin2, max485EnablePin, measurementsToAverage);
// Create the pH, voltage, and temperature variable objects for the Y533 and return variable-type pointers to them
Variable *y533pH = new YosemitechY533_pH(&y533, "UUID", "customVarCode");  // pH
//  Resolution is 0.01 pH units
//  Accuracy is ± 0.1 pH units
//  Range is 2 to 12 pH units
Variable *y533Volt = new YosemitechY533_Voltage(&y533, "UUID", "customVarCode");  // Electrode electrical potential in mV
// Resolution is 1 mV
// Accuracy is ± 20 mV
// Range is -999 ~ 999 mV
Variable *y533Temp = new YosemitechY533_Temp(&y533, "UUID", "customVarCode");  // Temperature in °C
//  Resolution is 0.1 °C
//  Accuracy is ± 0.2°C
//  Range is 0°C to + 50°C
```

### Y550-B UV254/COD Sensor with Wiper

```cpp
// COD/UV254 Sensor
#include <sensors/YosemitechY550.h>
// Create and return the Y5550 COD/UV254 sensor object
YosemitechY550 y550(y550ModbusAddress, modbusSerial, powerPin1, powerPin2, max485EnablePin, measurementsToAverage);
// Create the COD, turbidity, and temperature variable objects for the Y550 and return variable-type pointers to them
Variable *y550COD = new YosemitechY550_COD(&y550, "UUID", "customVarCode");  // COD in mg/L equiv. KHP
//  Resolution is 0.01 mg/L COD
//  Accuracy is ??
//  Range is 0.75 to 370 mg/L COD (equiv. KHP) 0.2 - 150 mg/L TOC (equiv. KHP)
Variable *y550Turb = new YosemitechY550_Turbidity(&y550, "UUID", "customVarCode");  // Turbidity in NTU
//  Resolution is 0.0000002 NTU
//  Accuracy is ± 5 % or 0.3 NTU
//  Range is 0.1 to 1000 NTU
Variable *y550Temp = new YosemitechY550_Temp(&y550, "UUID", "customVarCode");  // Temperature in °C
//  Resolution is 0.00000001 °C
//  Accuracy is ± 0.2°C
//  Range is 5°C to + 45°C
```

### Y4000 Multiparameter Sonde

```cpp
// Multiparameter Sonde
#include <sensors/YosemitechY4000.h>
// Create and return the Y4000 multiparameter sonde sensor object
YosemitechY4000 y4000(YosemitechY4000, modbusSerial, modbusPower, max485EnablePin, measurementsToAverage);
// Create all of the variable objects for the Y4000 and return variable-type pointers to them
Variable *y4000DOmgl = new YosemitechY4000_DOmgL(&y4000, "UUID", "customVarCode");  // DO concentration in mg/L, calculated from percent saturation
//  Resolution is 0.01 mg/L
//  Accuracy is ± 0.3 mg/L
//  Range is 0-20mg/L or 0-200% Air Saturation
Variable *y4000Turb = new YosemitechY4000_Turbidity(&y4000, "UUID", "customVarCode");  // Turbidity in NTU
//  Resolution is 0.0000002 NTU
//  Accuracy is ± 5 % or 0.3 NTU
//  Range is 0.1 to 1000 NTU
Variable *y4000Cond = new YosemitechY4000_Cond(&y4000, "UUID", "customVarCode");  // Conductivity in µS/cm
//  Resolution is 0.1 µS/cm
//  Accuracy is ± 1 % Full Scale
//  Range is 1 µS/cm to 200 mS/cm
Variable *y4000pH = new YosemitechY4000_pH(&y4000, "UUID", "customVarCode");  // pH
//  Resolution is 0.01 pH units
//  Accuracy is ± 0.1 pH units
//  Range is 2 to 12 pH units
Variable *y4000Temp = new YosemitechY4000_Temp(&y4000, "UUID", "customVarCode");  // Temperature in °C
//  Resolution is 0.1 °C
//  Accuracy is ± 0.2°C
//  Range is 0°C to + 50°C
Variable *y4000ORP = new YosemitechY4000_ORP(&y4000, "UUID", "customVarCode");  // Electrode electrical potential in mV
// Resolution is 1 mV
// Accuracy is ± 20 mV
// Range is -999 ~ 999 mV
Variable *y4000Chloro = new YosemitechY4000_Chlorophyll(&y4000, "UUID", "customVarCode");  // Chlorophyll concentration in µg/L
//  Resolution is 0.1 µg/L / 0.1 RFU
//  Accuracy is ± 1 %
//  Range is 0 to 400 µg/L or 0 to 100 RFU
Variable *y4000BGA = new YosemitechY4000_BGA(&y4000, "UUID", "customVarCode");  // blue-green algae concentration in µg/L
//  Resolution is 0.01 µg/L / 0.01 RFU
//  Accuracy is ±  0.04ug/L PC
//  Range is 0 to 100 µg/L or 0 to 100 RFU
```

In addition to the constructors for the sensor and variable, you must remember to "begin" your stream instance within the main setup function.  The baud rate must be set to 9600 for all Yosemitech sensors.

```cpp
modbusSerial.begin(9600);
```



### Pastable Code

Copy and paste this into your program above the setup function:

```cpp

// Set up a serial port for modbus communication - in this case, using AltSoftSerial
#include <AltSoftSerial.h>
AltSoftSerial modbusSerial;

// ==========================================================================
//    Yosemitech Y504 Dissolved Oxygen Sensor
// ==========================================================================
#include <sensors/YosemitechY504.h>
byte y504ModbusAddress = 0x04;  // The modbus address of the Y504
const int8_t rs485AdapterPower = 22;  // Pin to switch RS485 adapter power on and off (-1 if unconnected)
const int8_t modbusSensorPower = A3;  // Pin to switch sensor power on and off (-1 if unconnected)
const int8_t max485EnablePin = -1;  // Pin connected to the RE/DE on the 485 chip (-1 if unconnected)
const uint8_t y504NumberReadings = 5;  // The manufacturer recommends averaging 10 readings, but we take 5 to minimize power consumption
// Create and return the Yosemitech Y504 dissolved oxygen sensor object
YosemitechY504 y504(y504ModbusAddress, modbusSerial, rs485AdapterPower, modbusSensorPower, max485EnablePin, y504NumberReadings);


// ==========================================================================
//    Yosemitech Y510 Turbidity Sensor
// ==========================================================================
#include <sensors/YosemitechY510.h>
byte y510ModbusAddress = 0x0B;  // The modbus address of the Y510
const int8_t rs485AdapterPower = 22;  // Pin to switch RS485 adapter power on and off (-1 if unconnected)
const int8_t modbusSensorPower = A3;  // Pin to switch sensor power on and off (-1 if unconnected)
const int8_t max485EnablePin = -1;  // Pin connected to the RE/DE on the 485 chip (-1 if unconnected)
const uint8_t y510NumberReadings = 5;  // The manufacturer recommends averaging 10 readings, but we take 5 to minimize power consumption
// Create and return the Y510-B Turbidity sensor object
YosemitechY510 y510(y510ModbusAddress, modbusSerial, rs485AdapterPower, modbusSensorPower, max485EnablePin, y510NumberReadings);


// ==========================================================================
//    Yosemitech Y511 Turbidity Sensor with Wiper
// ==========================================================================
#include <sensors/YosemitechY511.h>
byte y511ModbusAddress = 0x1A;  // The modbus address of the Y511
const int8_t rs485AdapterPower = 22;  // Pin to switch RS485 adapter power on and off (-1 if unconnected)
const int8_t modbusSensorPower = A3;  // Pin to switch sensor power on and off (-1 if unconnected)
const int8_t max485EnablePin = -1;  // Pin connected to the RE/DE on the 485 chip (-1 if unconnected)
const uint8_t y511NumberReadings = 5;  // The manufacturer recommends averaging 10 readings, but we take 5 to minimize power consumption
// Create and return the Y511-A Turbidity sensor object
YosemitechY511 y511(y511ModbusAddress, modbusSerial, rs485AdapterPower, modbusSensorPower, max485EnablePin, y511NumberReadings);


// ==========================================================================
//    Yosemitech Y514 Chlorophyll Sensor
// ==========================================================================
#include <sensors/YosemitechY514.h>
byte y514ModbusAddress = 0x14;  // The modbus address of the Y514
const int8_t rs485AdapterPower = 22;  // Pin to switch RS485 adapter power on and off (-1 if unconnected)
const int8_t modbusSensorPower = A3;  // Pin to switch sensor power on and off (-1 if unconnected)
const int8_t max485EnablePin = -1;  // Pin connected to the RE/DE on the 485 chip (-1 if unconnected)
const uint8_t y514NumberReadings = 5;  // The manufacturer recommends averaging 10 readings, but we take 5 to minimize power consumption
// Create and return the Y514 chlorophyll sensor object
YosemitechY514 y514(y514ModbusAddress, modbusSerial, rs485AdapterPower, modbusSensorPower, max485EnablePin, y514NumberReadings);


// ==========================================================================
//    Yosemitech Y520 Conductivity Sensor
// ==========================================================================
#include <sensors/YosemitechY520.h>
byte y520ModbusAddress = 0x20;  // The modbus address of the Y520
const int8_t rs485AdapterPower = 22;  // Pin to switch RS485 adapter power on and off (-1 if unconnected)
const int8_t modbusSensorPower = A3;  // Pin to switch sensor power on and off (-1 if unconnected)
const int8_t max485EnablePin = -1;  // Pin connected to the RE/DE on the 485 chip (-1 if unconnected)
const uint8_t y520NumberReadings = 5;  // The manufacturer recommends averaging 10 readings, but we take 5 to minimize power consumption
// Create and return the Y520 conductivity sensor object
YosemitechY520 y520(y520ModbusAddress, modbusSerial, rs485AdapterPower, modbusSensorPower, max485EnablePin, y520NumberReadings);


// ==========================================================================
//    Yosemitech Y532 pH
// ==========================================================================
#include <sensors/YosemitechY532.h>
byte y532ModbusAddress = 0x32;  // The modbus address of the Y532
const int8_t rs485AdapterPower = 22;  // Pin to switch RS485 adapter power on and off (-1 if unconnected)
const int8_t modbusSensorPower = A3;  // Pin to switch sensor power on and off (-1 if unconnected)
const int8_t max485EnablePin = -1;  // Pin connected to the RE/DE on the 485 chip (-1 if unconnected)
const uint8_t y532NumberReadings = 1;  // The manufacturer actually doesn't mention averaging for this one
// Create and return the Yosemitech Y532 pH sensor object
YosemitechY532 y532(y532ModbusAddress, modbusSerial, rs485AdapterPower, modbusSensorPower, max485EnablePin, y532NumberReadings);


// ==========================================================================
//    Yosemitech Y550 COD Sensor with Wiper
// ==========================================================================
#include <sensors/YosemitechY550.h>
byte y550ModbusAddress = 0x50;  // The modbus address of the Y550
const int8_t rs485AdapterPower = 22;  // Pin to switch RS485 adapter power on and off (-1 if unconnected)
const int8_t modbusSensorPower = A3;  // Pin to switch sensor power on and off (-1 if unconnected)
const int8_t max485EnablePin = -1;  // Pin connected to the RE/DE on the 485 chip (-1 if unconnected)
const uint8_t y550NumberReadings = 5;  // The manufacturer recommends averaging 10 readings, but we take 5 to minimize power consumption
// Create and return the Y550 conductivity sensor object
YosemitechY550 y550(y550ModbusAddress, modbusSerial, rs485AdapterPower, modbusSensorPower, max485EnablePin, y550NumberReadings);


// ==========================================================================
//    Yosemitech Y4000 Multiparameter Sonde (DOmgL, Turbidity, Cond, pH, Temp, ORP, Chlorophyll, BGA)
// ==========================================================================
#include <sensors/YosemitechY4000.h>
byte y4000ModbusAddress = 0x05;  // The modbus address of the Y4000
const int8_t rs485AdapterPower = 22;  // Pin to switch RS485 adapter power on and off (-1 if unconnected)
const int8_t modbusSensorPower = A3;  // Pin to switch sensor power on and off (-1 if unconnected)
const int8_t max485EnablePin = -1;  // Pin connected to the RE/DE on the 485 chip (-1 if unconnected)
const uint8_t y4000NumberReadings = 5;  // The manufacturer recommends averaging 10 readings, but we take 5 to minimize power consumption
// Create and return the Yosemitech Y4000 multi-parameter sensor object
YosemitechY4000 y4000(y4000ModbusAddress, modbusSerial, rs485AdapterPower, modbusSensorPower, max485EnablePin, y4000NumberReadings);

```
