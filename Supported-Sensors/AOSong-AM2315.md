[//]: # ( @page am2315_page AOSong AM2315 Encased I2C Temperature/Humidity %Sensor )
# AOSong AM2315 Encased I2C Temperature/Humidity Sensor

[//]: # ( @tableofcontents )

The AOSong [AM2315](www.aosong.com/asp_bin/Products/en/AM2315.pdf) and [CM2311](http://www.aosong.com/en/products/details.asp?id=193) communicate with the board via I2C.  Because this sensor can have only one I2C address (0xB8), it is only possible to connect one of these sensors to your system.  This sensor should be attached to a 3.3-5.5V power source and the power supply to the sensor can be stopped between measurements.

[//]: # ( @subsection am2315_md_datasheet Sensor Datasheet )
## Datasheet
[Datasheet](https://github.com/EnviroDIY/ModularSensors/wiki/Sensor-Datasheets/AOSong-AM2315-Product-Manual.pdf)


[//]: # ( @subsection am2315_md_inputs Constructor Inputs )
## Constructor Inputs
- *int8_t powerPin* - The pin on the mcu controlling power to the AOSong AM2315.  Use -1 if the sensor is continuously powered.
- *uint8_t measurementsToAverage* The number of measurements to average; optional with default value of 1.


[//]: # ( @subsection am2315_md_timing Sensor Timing )
## Sensor Timing
- warm up estimated at 500ms
- stablization estimated at 500ms
- measurements take 2s to complete


[//]: # ( @subsection am2315_md_temperature Temperature Output )
## Temperature Output
- Range is -40°C to +125°C
- Accuracy is ±0.1°C
- Result stored in sensorValues[1]
- Resolution is 0.1°C (16 bit)
- Reported as degrees Celsius
- Default variable code is AM2315Temp


[//]: # ( @subsection am2315_md_humidity Relative Humidity Output )
## Relative Humidity Output
- Range is 0 to 100% RH
- Accuracy is ± 2 % RH at 25°C
- Result stored in sensorValues[0]
- Resolution is 0.1 % RH (16 bit)
- Reported as percent relative humidity
- Default variable code is AM2315Humidity


[//]: # ( @subsection am2315_md_examples Example Code )
## Example Code

The AM2315 is used in the [double logger](https://envirodiy.github.io/ModularSensors/double_log_walkthrough.html#double_log_am2315) and [menu a la carte](https://envirodiy.github.io/ModularSensors/menu_walkthrough.html#menu_am2315) example.

[//]: # ( @snippet{lineno} menu_a_la_carte.ino am2315 )
