[//]: # ( @page am2315_page AOSong AM2315 Encased I2C Temperature/Humidity %Sensor )
# AOSong AM2315 and CM2311 Encased I2C Temperature/Humidity Sensors

[//]: # ( Start GitHub Only )
- [AOSong AM2315 and CM2311 Encased I2C Temperature/Humidity Sensors](#aosong-am2315-and-cm2311-encased-i2c-temperaturehumidity-sensors)
  - [Quick Notes](#quick-notes)
  - [Datasheet](#datasheet)
  - [Sensor Timing](#sensor-timing)
  - [Temperature Output](#temperature-output)
  - [Relative Humidity Output](#relative-humidity-output)
  - [Classes and Constructors](#classes-and-constructors)
  - [Example Code](#example-code)

[//]: # ( End GitHub Only )

[//]: # ( @tableofcontents )

[//]: # ( @section am2315_md_notes Quick Notes )
## Quick Notes
- Applies to both the AOSong AM2315 and CM2311 capacitive relative humidity and temperature sensors
- Communicate via I2C
  - only one address possible, 0xB8
- **Only 1 can be connected to a system at a time**
- Requires a 3.3 - 5.5V power source

[//]: # ( @section am2315_md_datasheet Sensor Datasheet )
## Datasheet
[Datasheet](https://github.com/EnviroDIY/ModularSensors/wiki/Sensor-Datasheets/AOSong-AM2315-Product-Manual.pdf)


[//]: # ( @section am2315_md_sensor Sensor Timing )
## Sensor Timing
- warm up estimated at 500ms
- stabilization estimated at 500ms
- measurements take 2s to complete


[//]: # ( @section am2315_md_temperature Temperature Output )
## Temperature Output
- Range is -40°C to +125°C
- Accuracy is ±0.1°C
- Result stored in sensorValues[1]
- Resolution is 0.1°C (16 bit)
- Reported as degrees Celsius
- Default variable code is AM2315Temp


[//]: # ( @section am2315_md_humidity Relative Humidity Output )
## Relative Humidity Output
- Range is 0 to 100% RH
- Accuracy is ± 2 % RH at 25°C
- Result stored in sensorValues[0]
- Resolution is 0.1 % RH (16 bit)
- Reported as percent relative humidity
- Default variable code is AM2315Humidity


[//]: # ( @section am2315_md_inputs Classes and Constructors )
## Classes and Constructors
AOSongAM2315(int8_t powerPin, uint8_t measurementsToAverage)

[//]: # ( @copydetails AOSongAM2315::AOSongAM2315 )

___

AOSongAM2315_Humidity(AOSongAM2315* parentSense, const char* uuid, const char* varCode)

[//]: # ( @copydetails AOSongAM2315_Humidity::AOSongAM2315_Humidity )

___

AOSongAM2315_Temp(AOSongAM2315* parentSense, const char* uuid, const char* varCode)

[//]: # ( @copydetails AOSongAM2315_Temp::AOSongAM2315_Temp )

___


[//]: # ( @section am2315_md_examples Example Code )
## Example Code

The AM2315 is used in the [double logger](https://envirodiy.github.io/ModularSensors/double_log_walkthrough.html#double_log_am2315) and [menu a la carte](https://envirodiy.github.io/ModularSensors/menu_walkthrough.html#menu_am2315) example.

[//]: # ( @menusnip{am2315} )
