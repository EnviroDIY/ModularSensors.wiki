[//]: # ( @page atlas_page Atlas Scientific EZO Environmental %Sensors )
# [Atlas Scientific EZO Environmental Sensors](https://www.atlas-scientific.com/)

[//]: # ( @tableofcontents )

This library currently supports the following Atlas Scientific sensors:

- [EZO-CO2 Embedded NDIR CO2 Sensor](https://www.atlas-scientific.com/product_pages/probes/ezo-co2.html)
    - [Circuit Datasheet](https://github.com/EnviroDIY/ModularSensors/wiki/Sensor-Datasheets/AtlasScientific_EZO_CO2_Datasheet.pdf)
- [EZO-DO Dissolved Oxygen Circuit and Probe](https://www.atlas-scientific.com/dissolved-oxygen.html)
    - [Circuit Datasheet](https://github.com/EnviroDIY/ModularSensors/wiki/Sensor-Datasheets/AtlasScientific_DO_EZO_Datasheet.pdf)
    - [Probe Datasheet](https://github.com/EnviroDIY/ModularSensors/wiki/Sensor-Datasheets/AtlasScientific_DO_probe.pdf)
- [EZO-EC Conductivity Circuit and Probes](https://www.atlas-scientific.com/conductivity.html)
    - [Circuit Datasheet](https://github.com/EnviroDIY/ModularSensors/wiki/Sensor-Datasheets/AtlasScientific_EC_EZO_Datasheet.pdf)
    - [K0.1 Probe Datasheet](https://github.com/EnviroDIY/ModularSensors/wiki/Sensor-Datasheets/AtlasScientific_EC_K_0.1_probe.pdf)
    - [K1.0 Probe Datasheet](https://github.com/EnviroDIY/ModularSensors/wiki/Sensor-Datasheets/AtlasScientific_EC_K_1.0_probe.pdf)
    - [K10 Probe Datasheet](https://github.com/EnviroDIY/ModularSensors/wiki/Sensor-Datasheets/AtlasScientific_EC_K_10_probe.pdf)
- [EZO-ORP Oxidation/Reduction Potential Circuit and Probes](https://www.atlas-scientific.com/orp.html)
    - [Circuit Datasheet](https://github.com/EnviroDIY/ModularSensors/wiki/Sensor-Datasheets/AtlasScientific_ORP_EZO_datasheet.pdf)
- [EZO-pH Circuit and Probe](https://www.atlas-scientific.com/ph.html)
    - [Circuit Datasheet](https://github.com/EnviroDIY/ModularSensors/wiki/Sensor-Datasheets/AtlasScientific_pH_EZO_Datasheet.pdf)
- [EZO-RTD Temperature Circuit and Probes](https://www.atlas-scientific.com/temperature.html)
    - [Circuit Datasheet](https://github.com/EnviroDIY/ModularSensors/wiki/Sensor-Datasheets/AtlasScientific_EZO_RTD_Datasheet.pdf)
    - [Probe Datasheet](https://github.com/EnviroDIY/ModularSensors/wiki/Sensor-Datasheets/AtlasScientific_PT-1000-probe.pdf)

The chips have operating voltages between 3.3V and 5V; power can be stopped between measurements.
The probes and sensors can (and should) be calibrated using sketches provided by Atlas Scientific on their website.
Atlas Scientific recommends that you integrate their sensor chips into a board, so you can buy one from them or make your own (example: https://github.com/acgold/Atlas-Scientific-Carrier-Board).

The code in ModularSensors _**requires the Atlas Sensors to communicate over I2C**_.
Atlas scientific sensors are shipped with probes and sensor chips that communicate using UART by default.
Data sheets, found on the Atlas Scientific website, show how to manually switch the chips to I2C.
Before deploying your Atlas chip chip and sensor, I recommend locking the protocol (plock) to I2C so the sensors do not accidentally switch back to UART mode.
Legacy chips and EZO chips that do not support I2C are not supported.

The only required input for the sensor constructor is a power pin.
You can also provide an I2C address if you wish to use anything other than the default and a number of readings to average.


[//]: # ( @subsection atlas_md_inputs Classes and Constructors )
## Classes and Constructors
- *int8_t powerPin* - The pin on the mcu controlling power to the Atlas EZO circuit _and_ sensor.  Use -1 if the circuit is continuously powered.
- *iuint8_t i2cAddressHex* - The I2C address of the EZO circuit; optional with default of the default I2C address provided by Atlas.
- *uint8_t measurementsToAverage* The number of measurements to average; optional with default value of 1.

## EZO-CO2

```cpp
// EZO-CO2 Embedded NDIR CO2 Sensor
#include <sensors/AtlasScientificCO2.h> // Use this for both the Y502-A and Y504-A
// Create and return the Atlas Scientific CO2 sensor object
AtlasScientificCO2 atlasCO2(I2CPower, i2c_addr, measurementsToAverage);
// Create the concentration and temperature variable objects
Variable *atlasCO2 = new AtlasScientificCO2_CO2(&atlasCO2, "12345678-abcd-1234-ef00-1234567890ab");
Variable *atlasCO2Temp = new AtlasScientificCO2_Temp(&atlasCO2, "12345678-abcd-1234-ef00-1234567890ab");
//  Resolution is 1 ppm
//  Accuracy is ± 3% or ± 30 ppm
//  Range is 0 − 10000 ppm
```


### EZO-DO

```cpp
// EZO-DO Dissolved Oxygen Sensor
#include <sensors/AtlasScientificDO.h> // Use this for both the Y502-A and Y504-A
// Create and return the Atlas Scientific DO sensor object
AtlasScientificDO atlasDO(I2CPower, i2c_addr, measurementsToAverage);
// Create the concentration and percent saturation variable objects
Variable *atlasDOconc = new AtlasScientificDO_DOmgL(&atlasDO, "12345678-abcd-1234-ef00-1234567890ab");
Variable *atlasDOpct = new AtlasScientificDO_DOpct(&atlasDO, "12345678-abcd-1234-ef00-1234567890ab");
//  Resolution is 0.01 mg/L or 0.1 % saturation
//  Accuracy is ± 0.05 mg/L
//  Range is 0.01 − 100+ mg/L (0.1 − 400+ % saturation)
```


### EZO-EC

```cpp
// EZO-EC Conductivity Sensor
#include <sensors/AtlasScientificEC.h> // Use this for both the Y502-A and Y504-A
// Create and return the Atlas Scientific EC sensor object
AtlasScientificEC atlasEC(I2CPower, i2c_addr, measurementsToAverage);
// Create the four variable objects
Variable *atlasCond = new AtlasScientificEC_Cond(&atlasEC, "12345678-abcd-1234-ef00-1234567890ab");
Variable *atlasTDS = new AtlasScientificEC_TDS(&atlasEC, "12345678-abcd-1234-ef00-1234567890ab");
Variable *atlasSal = new AtlasScientificEC_Salinity(&atlasEC, "12345678-abcd-1234-ef00-1234567890ab");
Variable *atlasGrav = new AtlasScientificEC_SpecificGravity(&atlasEC, "12345678-abcd-1234-ef00-1234567890ab");
//  Resolution is 3 decimal places
//  Accuracy is ± 2 %
//  Range is 0.07 − 500,000+ μS/cm
```


### EZO-ORP

```cpp
// EZO-ORP Oxidation/Reduction Potential Sensor
#include <sensors/AtlasScientificORP.h> // Use this for both the Y502-A and Y504-A
// Create and return the Atlas Scientific ORP sensor object
AtlasScientificORP atlasORP(I2CPower, i2c_addr, measurementsToAverage);
// Create the ORP variable object
Variable *atlasORPot = new AtlasScientificORP_Potential(&atlasORP, "12345678-abcd-1234-ef00-1234567890ab");
//  Resolution is 0.1 mV
//  Accuracy is ± 1 mV
//  Range is -1019.9mV − 1019.9mV
```


### EZO-pH

```cpp
// EZO-pH Sensor
#include <sensors/AtlasScientificpH.h> // Use this for both the Y502-A and Y504-A
// Create and return the Atlas Scientific pH sensor object
AtlasScientificpH atlaspH(I2CPower, i2c_addr, measurementsToAverage);
// Create the pH variable object
Variable *atlaspHpH = new AtlasScientificpH_pH(&atlaspH, "12345678-abcd-1234-ef00-1234567890ab");
//  Resolution is 0.001
//  Accuracy is ± 0.002
//  Range is 0.001 − 14.000
```


### EZO-RTD

```cpp
// EZO-RTD Temperature Sensor
#include <sensors/AtlasScientificRTD.h> // Use this for both the Y502-A and Y504-A
// Create and return the Atlas Scientific RTD sensor object
AtlasScientificRTD atlasRTD(I2CPower, i2c_addr, measurementsToAverage);
// Create the pH variable object
Variable *atlasTemp = new AtlasScientificRTD_Temp(&atlasRTD, "12345678-abcd-1234-ef00-1234567890ab");
//  Resolution is 0.001 °C
//  Accuracy is ± (0.10°C + 0.0017 x °C)
//  Range is -126.000 °C − 1254 °C
```
