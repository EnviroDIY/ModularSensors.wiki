[//]: # ( @page sq212_page Apogee SQ-212 Quantum Light %Sensor )
# Apogee SQ-212 Quantum Light Sensor

[//]: # ( @tableofcontents )

The [Apogee SQ-212 quantum light sensor](https://www.apogeeinstruments.com/sq-212-amplified-0-2-5-volt-sun-calibration-quantum-sensor/) measures photosynthetically active radiation (PAR) - typically defined as total radiation across a range of 400 to 700 nm.
PAR is often expressed as photosynthetic photon flux density (PPFD): photon flux in units of micromoles per square meter per second (μmol m-2 s-1, equal to microEinsteins per square meter per second) summed from 400 to 700 nm.
The raw output from the sensor is a simple analog signal which must be converted to a digital signal and then multiplied by a calibration factor to get the final PAR value.
The PAR sensor requires a 5-24 V DC power source with a nominal current draw of 300 μA.
The power supply to the sensor can be stopped between measurements.

To convert the sensor's analog signal to a high resolution digital signal, the sensor must be attached to an analog-to-digital converter.
Within ModularSensors, the ADD of choice is the 16-bit TI ADS1115 ADD converter or the very similar ADS1113 or ADS1114.
The TI ADS1115 ADD communicates with the main processor via I2C.
In the majority of break-out boards, and on the Mayfly, the I2C address of the ADS1x15 is set as 0x48 by tying the address pin to ground.
Up to four of these ADD's be used by changing the address value by changing the connection of the address pin on the ADS1x15.
The ADS1x15 requires an input voltage of 2.0-5.5V, but this library assumes the ADS is powered with 3.3V - powering it at any other level may negatively affect the ADS measurement range settings.
The 12 bit TI ADS1015 (also ADS1013 or ADS1014) converter can also be used, if necessary.
To use the ADS1015, you must compile with the build flag ```-D MS_USE_ADS1015```.
Note that changing the ADS for the SQ-212 will affect _all_ sensors using the ADS.

The calibration factor this library uses to convert from raw voltage to PAR is that specified by Apogee for the SQ-212: 1 µmol mˉ² sˉ¹ per mV (reciprocal of sensitivity).
If needed, this calibration factor can be modified by compiling with the build flag ```-D SQ212_CALIBRATION_FACTOR=x``` where x is the calibration factor.
This allows you to adjust the calibration or change to another Apogee sensor (e.g. SQ-215 or SQ225) as needed.

[//]: # ( @section sq212_md_datasheet Sensor Datasheet )
## Datasheet
[Datasheet](https://github.com/EnviroDIY/ModularSensors/wiki/Sensor-Datasheets/Apogee SQ-212-215 Manual.pdf)


[//]: # ( @section sq212_md_inputs Classes and Constructors )
## Classes and Constructors
- *int8_t powerPin* - The pin on the mcu controlling power to the SQ-212.  Use -1 if the sensor is continuously powered.
  - NOTE:  The ADS is expected to be either continuously powered or have its power controlled by the same pins as the SQ-212.  This library does not support any other configuration.
  - The SQ-212 requires 3.3 to 24 V DC; current draw 10 µA
  - The ADS1115 requires 2.0-5.5V but is assumed to be powered at 3.3V
- *uint8_t adsChannel* The analog data channel the Apogee SQ-212 is connected to _on the TI ADS1x15_ (0-3).
- *uint8_t i2cAddress* The I2C address of the ADS 1x15, default is 0x48 (ADDR = GND)
- *uint8_t measurementsToAverage* The number of measurements to average; optional with default value of 1.


[//]: # ( @section sq212_md_sensor Sensor Timing )
## Sensor Timing
- Response time (of the ADC): < 1ms
- Resample time: max of ADC (860/sec)


[//]: # ( @section sq212_md_humidity PAR Output )
## PAR Output
- Range is 0 to 2500 µmol m-2 s-1
- Accuracy is ± 0.5%
- Resolution:
  - 16-bit ADC: 0.3125 µmol m-2 s-1 (ADS1115)
  - 12-bit ADC: 5 µmol m-2 s-1 (ADS1015)
- Reported as microeinsteins per square meter per second (µE m-2 s-1 or µmol m-2 s-1)
- Result stored in sensorValues[0]
- Default variable code is radiationIncomingPAR


[//]: # ( @section sq212_md_voltage Raw Voltage Output )
## Raw Voltage Output
- Range is 0 to 3.6V [when ADC is powered at 3.3V]
- Accuracy is ± 0.5%
  - 16-bit ADC: < 0.25% (gain error), <0.25 LSB (offset error)
  - 12-bit ADC: < 0.15% (gain error), <3 LSB (offset error)
- Resolution [assuming the ADC is powered at 3.3V with inbuilt gain set to
  1 (0-4.096V)]:
  - 16-bit ADC: 0.125 mV (ADS1115)
  - 12-bit ADC: 2 mV (ADS1015)
- Reported as volts (V)
- Result stored in sensorValues[1]
- Default variable code is SQ212Voltage


[//]: # ( @section sq212_md_examples Example Code )
## Example Code

The SQ-212 is used in the [menu a la carte](https://envirodiy.github.io/ModularSensors/menu_walkthrough.html#menu_sq212) example.

[//]: # ( @menusnip{dht} )