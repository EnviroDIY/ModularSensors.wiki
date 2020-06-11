[//]: # ( @page processor_sensor_page Processor On-Board Sensors and MetaData )
# Processor On-Board Sensors and MetaData

[//]: # ( @tableofcontents )

The processor can return the number of "samples" it has taken, the amount of RAM it has available and, for some boards, the battery voltage (EnviroDIY Mayfly, Sodaq Mbili, Ndogo, Autonomo, and One, Adafruit Feathers).  The version of the board is required as input (ie, for a EnviroDIY Mayfly: "v0.3" or "v0.4" or "v0.5").  Use a blank value (ie, "") for un-versioned boards.  Please note that while you can opt to average more than one sample, it really makes no sense to do so for the processor.  The number of "samples" taken will increase by one for each time another processor "measurement" is taken so averaging multiple measurements from the processor will result in the number of samples increasing by more than one with each loop.

[//]: # ( @subsection processor_md_datasheet Sensor Datasheet )
## Datasheet
- [Atmel ATmega1284P Datasheet Summary](https://github.com/EnviroDIY/ModularSensors/wiki/Processor-Datasheets/Atmel-ATmega1284P-Datasheet-Summary.pdf)
- [Atmel ATmega1284P Datasheet](https://github.com/EnviroDIY/ModularSensors/wiki/Processor-Datasheets/Atmel-ATmega1284P-Datasheet.pdf)
- [Atmel SAMD21 Datasheet Summary](https://github.com/EnviroDIY/ModularSensors/wiki/Processor-Datasheets/Atmel-SAMD21-Datasheet-Summary.pdf)
- [Atmel SAMD21 Datasheet](https://github.com/EnviroDIY/ModularSensors/wiki/Processor-Datasheets/Atmel-SAMD21-Datasheet.pdf)
- [Atmel ATmega16U4 32U4 Datasheet Summary](https://github.com/EnviroDIY/ModularSensors/wiki/Processor-Datasheets/Atmel-ATmega16U4-32U4-Datasheet-Summary.pdf)
- [Atmel ATmega16U4 32U4 Datasheet](https://github.com/EnviroDIY/ModularSensors/wiki/Processor-Datasheets/Atmel-ATmega16U4-32U4-Datasheet.pdf)


[//]: # ( @subsection processor_md_inputs Constructor Inputs )
## Constructor Inputs
- _const char\* version_ The version of the MCU, if applicable.  For a Mayfly this should be a string like `v0.5b`.


[//]: # ( @subsection processor_md_timing Sensor Timing )
## Sensor Timing
- timing values don't apply to the main processor
- wake and sleep for the main processor is controlled by the logger class, not by the ProcessorStats class


[//]: # ( @subsection processor_md_temperature Battery Voltage )
## Battery Voltage
This is the voltage as measured on the battery attached to the MCU using the inbuilt ADC, if applicable.
- Range is assumed to be 0 to 5V
- Accuracy is processor dependent
- Result stored in sensorValues[0]
- Resolution is 0.005V
  - 0-5V with a 10bit ADC
- Reported as volts
- Default variable code is batteryVoltage


[//]: # ( @subsection processor_md_humidity Free RAM )
## Free RAM
This is the amount of free space on the processor when running the program.
This is just a diagnostic value.
This number *should not change* after compiling.
If this number is not constant over time, there is a memory leak and something wrong with your logging program.
- Result stored in sensorValues[1]
- Resolution is 1 bit
- Range is 0 to full RAM available on processor
- Reported in bits
- Default variable code is freeSRAM


[//]: # ( @subsection processor_md_humidity Sample Number )
## Sample Number
This is _**roughly**_ the number of samples measured since the processor was last restarted.
This value simply increments up by one every time the addSingleMeasurementResult() function is called for the processor sensor.
It is intended only as a rough diagnostic to show when the processor restarts.
- Result stored in sensorValues[2]
- Reported as a dimensionless sequence number
- Default variable code is SampNum


[//]: # ( @subsection processor_md_examples Example Code )
## Example Code

The processor is used as a sensor in almost all of the examples including the [menu a la carte](https://envirodiy.github.io/ModularSensors/double_log_walkthrough.html#processor_sensor_page) example.

[//]: # ( @snippet{lineno} menu_a_la_carte.ino processor_sensor )