[//]: # ( @page dht_page AOSong DHT Digital-Output Relative Humidity & Temperature %Sensor )
# AOSong DHT Digital-Output Relative Humidity & Temperature Sensor

[//]: # ( @tableofcontents )

This module will work with an AOSong [DHT11/CHT11](http://www.aosong.com/en/products/details.asp?id=109), DHT21/AM2301, and [DHT22/AM2302/CM2302](http://www.aosong.com/en/products/details.asp?id=117).  These sensors use a single-bus single wire digital signaling protocol.  They can be connected to any digital pin.  Please keep in mind that, per manufacturer instructions, these sensors should not be polled more frequently than once every 2 seconds.  These sensors should be attached to a 3.3-6V power source and the power supply to the sensor can be stopped between measurements.  The communication with these sensors is slow and _interrupts are turned off during communication_.  (See the Adafruit DHT library's DHT.cpp for details.)  Keep this in mind if using this sensor in combination with a rain gauge or other interrupt-driven sensor.  Also note that the temperature sensor built into the AOSong DHT is a Maxim DS18 sensor.


[//]: # ( @subsection dht_md_datasheet Sensor Datasheet )
## Datasheet
[Datasheet](https://github.com/EnviroDIY/ModularSensors/wiki/Sensor-Datasheets/AOSong-DHT22-Datasheet.pdf)


[//]: # ( @subsection dht_md_inputs Constructor Inputs )
## Constructor Inputs
- *int8_t powerPin* - The pin on the mcu controlling power to the AOSong DHT.  Use -1 if the sensor is continuously powered.
- *int8_t dataPin* The pin on the mcu receiving data from the AOSong DHT
- *DHTtype type* The type of DHT.  Possible values are DHT11, DHT21, AM2301, DHT22, or AM2302. NOTE:  The DHT type should be entered without quotation marks since the values are members of an enum rather than a string.
- *uint8_t measurementsToAverage* The number of measurements to average; optional with default value of 1.


[//]: # ( @subsection dht_md_timing Sensor Timing )
## Sensor Timing
- warms up in 1.7sec
- stable on completion of warm up
- measurements take 2s to complete


[//]: # ( @subsection dht_md_humidity Relative Humidity Output )
## Relative Humidity Output
- Resolution is 0.1 % RH for DHT22 and 1 % RH for DHT11
- Accuracy is ± 2 % RH for DHT22 and ± 5 % RH for DHT11
- Range is 0 to 100 % RH
- Reported as percent RH
- Result stored in sensorValues[0]
- Default variable code is DHTHumidity


[//]: # ( @subsection dht_md_temperature Temperature Output )
## Temperature Output
- Resolution is 0.1°C
- Accuracy is ±0.5°C for DHT22 and ± ±2°C for DHT11
- Range is -40°C to +80°C
- Reported as degrees Celsius
- Result stored in sensorValues[1]
- Default variable code is DHTTemp


[//]: # ( @subsection dht_md_hi Heat Index Output )
## Heat Index Output
- Heat index is calculated within the Adafruit library from the measured
 * temperature and humidity.
- Reported as degrees celsius
- Result stored in sensorValues[2]
- Default variable code is heatIndex


[//]: # ( @subsection dht_md_examples Example Code )
## Example Code

The dht is used in the [menu a la carte](https://envirodiy.github.io/ModularSensors/menu_walkthrough.html#menu_dht) example.

[//]: # ( @snippet{lineno} menu_a_la_carte.ino dht )