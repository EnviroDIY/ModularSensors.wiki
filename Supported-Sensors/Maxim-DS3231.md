[//]: # ( @page ds3231_page Maxim DS3231 Real Time Clock )
# [Maxim DS3231](https://www.maximintegrated.com/en/products/digital/real-time-clocks/DS3231.html) Real Time Clock

[//]: # ( @tableofcontents )

The I2C [Maxim DS3231](https://www.maximintegrated.com/en/products/digital/real-time-clocks/DS3231.html) real time clock (RTC) is absolutely required for time-keeping on all AVR boards.
The DS3231 requires a 3.3V power supply and most breakouts or boards that integrate the DS3231 (including the Mayfly) use a coin battery to supply the clock.
Using separate power supply for the clock prevents the time from resetting if the main board loses power.

This library also makes use of of the DS3231 for its on-board temperature sensor.
This temperature is _not_ equivalent to an environmental temperature measurement and should only be used to as a diagnostic.
Internally, the DS3231 uses the temperature it measures to compensate for temperature variation in the crystal speed.
This improves the timekeeping accuracy and reduces time drift.

The only argument for the constructor is the number of readings to average, as the RTC requires constant power and is connected via I2C:

[//]: # ( @subsection ds3231_md_datasheet Sensor Datasheet )
## Datasheet
[Datasheet](https://github.com/EnviroDIY/ModularSensors/wiki/Sensor-Datasheets/Maxim-DS3231-Real-Time-Clock.pdf)


[//]: # ( @subsection ds3231_md_inputs Constructor Inputs )
## Constructor Inputs
- *uint8_t measurementsToAverage* The number of measurements to average; optional with default value of 1.


[//]: # ( @subsection ds3231_md_timing Sensor Timing )
## Sensor Timing
- Wake and sleep variables do not apply to the RTC as it needs to be continuously active
- The temperature conversion typically takes 125 ms, with a max time of 200 ms.


[//]: # ( @subsection ds3231_md_temperature Temperature Output )
## Temperature Output
- Range is 0°C to +70°C
- Accuracy is ±3°C
- Result stored in sensorValues[0]
- Resolution is 0.25°C
- Reported as degrees Celsius
- Default variable code is BoardTemp


[//]: # ( @subsection ds3231_md_examples Example Code )
## Example Code

The ds3231 is used as a sensor in almost all of the examples including the [menu a la carte](https://envirodiy.github.io/ModularSensors/double_log_walkthrough.html#menu_ds3231) example.

[//]: # ( @snippet{lineno} menu_a_la_carte.ino ds3231 )
