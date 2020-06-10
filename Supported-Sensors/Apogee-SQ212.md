[//]: # ( @page sq212_page Apogee SQ-212 Quantum Light %Sensor )
# [Apogee SQ-212 Quantum Light Sensor](https://www.apogeeinstruments.com/sq-212-amplified-0-2-5-volt-sun-calibration-quantum-sensor/) Photosynthetically Active Radiation (PAR)
This library will work with the Apogee SQ-212 and SQ-212 analog quantum light sensors, and could be readily adapted to work with similar sensors (e.g. SQ-215 or SQ225) with by simply changing the calibration factors.  These sensors send out a simple analog signal.  To convert that to a high resolution digital signal, the sensor must be attached to a TI ADS1115 ADD converter.  The TI ADS1115 ADD communicates with the main processor via I2C.  In the majority of break-out boards, and on the Mayfly, the I2C address of the ADS1x15 is set as 0x48 by tying the address pin to ground.  Up to four of these ADD's be used by changing the address value by changing the connection of the address pin on the ADS1x15.  The ADS1x15 requires an input voltage of 2.0-5.5V, but this library assumes the ADS is powered with 3.3V.  The PAR sensors should be attached to a 5-24V power source and the power supply to the sensor can be stopped between measurements.

[Datasheet](https://github.com/EnviroDIY/ModularSensors/wiki/Sensor-Datasheets/Apogee SQ-212-215 Manual.pdf)

The Arduino pin controlling power on/off and the analog data channel _on the TI ADS1115_ are required for the sensor constructor.  If your ADD converter is not at the standard address of 0x48, you can enter its actual address as the third argument.

The TI ADS1115 (also ADS1113 or ADS1114) is supported by default, but if you wish to use a 12 bit TI ADS1015 (also ADS1013 or ADS1014) you can compile with the build flag ```-DMS_USE_ADS1015```.

```cpp
#include <sensors/ApogeeSQ212.h>
// Create and return the Apogee SQ-212 sensor object
ApogeeSQ212 SQ212(SQ212Power, SQ212ADSChannel, ADSi2c_addr, measurementsToAverage);
```

The one available variable is:  (UUID and varCode are optional; UUID must always be listed first.)

```cpp
// Create the PAR variable object for the Apogee SQ-212 and return a variable-type pointer to it
Variable *sq212PAR = new ApogeeSQ212_PAR(&SQ212, "UUID", "varCode");  // Photosynthetically Active Radiation (PAR), in units of μmol m-2 s-1, or microeinsteins per square meter per second
//  Accuracy is ± 0.5%
//  Range is 0 to 2500 µmol m-2 s-1
//  Resolution:
//    16-bit ADC: 0.3125 µmol m-2 s-1
//    12-bit ADC: 5 µmol m-2 s-1
```
