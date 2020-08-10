[//]: # ( @page dht_page AOSong DHT Digital-Output Relative Humidity & Temperature %Sensor )
# AOSong DHT Digital-Output Relative Humidity & Temperature Sensor

[//]: # ( Start GitHub Only )
- [AOSong DHT Digital-Output Relative Humidity & Temperature Sensor](#aosong-dht-digital-output-relative-humidity--temperature-sensor)
  - [Quick Notes](#quick-notes)
  - [Datasheet](#datasheet)
  - [Sensor Timing](#sensor-timing)
  - [Relative Humidity Output](#relative-humidity-output)
  - [Temperature Output](#temperature-output)
  - [Heat Index Output](#heat-index-output)
  - [Classes and Constructors](#classes-and-constructors)
  - [Example Code](#example-code)

[//]: # ( End GitHub Only )

[//]: # ( @tableofcontents )

[//]: # ( @section dht_md_notes Quick Notes )
## Quick Notes
- Applies to the AOSong [DHT11/CHT11](http://www.aosong.com/en/products/details.asp?id=109), DHT21/AM2301, and [DHT22/AM2302/CM2302](http://www.aosong.com/en/products/details.asp?id=117)
- Depends on the Adafruit DHT library
- Communicate with a single-bus single wire digital signaling protocol
  - Can be connected to any digital pin on a Arduino
  - The communication with these sensors is slow and _interrupts are turned off during communication_.
  - See the Adafruit DHT library's DHT.cpp for details.
  - Could possibly cause issues if used in combination with other interrupt-driven sensors.
- Only 1 can be connected to a system at a time
- Requires a 3.3 - 6V power source
- Sensors should not be polled more frequently than once every 2 seconds
- Uses a Maxim DS18 sensor internally


[//]: # ( @section dht_md_datasheet Sensor Datasheet )
## Datasheet
[Datasheet](https://github.com/EnviroDIY/ModularSensors/wiki/Sensor-Datasheets/AOSong-DHT22-Datasheet.pdf)


[//]: # ( @section dht_md_sensor Sensor Timing )
## Sensor Timing
- warms up in 1.7sec
- stable on completion of warm up
- measurements take 2s to complete


[//]: # ( @section dht_md_humidity Relative Humidity Output )
## Relative Humidity Output
- Resolution is 0.1 % RH for DHT22 and 1 % RH for DHT11
- Accuracy is ± 2 % RH for DHT22 and ± 5 % RH for DHT11
- Range is 0 to 100 % RH
- Reported as percent relative humidity (% RH)
- Result stored in sensorValues[0]
- Default variable code is DHTHumidity


[//]: # ( @section dht_md_temperature Temperature Output )
## Temperature Output
- Resolution is 0.1°C
- Accuracy is ±0.5°C for DHT22 and ± ±2°C for DHT11
- Range is -40°C to +80°C
- Reported as degrees Celsius (°C)
- Result stored in sensorValues[1]
- Default variable code is DHTTemp


[//]: # ( @section dht_md_hi Heat Index Output )
## Heat Index Output
- Heat index is calculated within the Adafruit library from the measured temperature and humidity.
- Reported as degrees Celsius (°C)
- Result stored in sensorValues[2]
- Default variable code is heatIndex


[//]: # ( @section dht_md_inputs Classes and Constructors )
## Classes and Constructors
AOSongDHT(int8_t powerPin, int8_t dataPin, DHTtype type, uint8_t measurementsToAverage)

[//]: # ( @copydetails AOSongDHT::AOSongDHT )

___

AOSongDHT_Humidity(AOSongDHT* parentSense, const char* uuid, const char* varCode)

[//]: # ( @copydetails AOSongDHT_Humidity::AOSongDHT_Humidity )

___

AOSongDHT_Temp(AOSongDHT* parentSense, const char* uuid, const char* varCode)

[//]: # ( @copydetails AOSongDHT_Temp::AOSongDHT_Temp )

___

AOSongDHT_HI(AOSongDHT* parentSense, const char* uuid, const char* varCode)

[//]: # ( @copydetails AOSongDHT_HI::AOSongDHT_HI )

___


[//]: # ( @section dht_md_examples Example Code )
## Example Code

The dht is used in the [menu a la carte](https://envirodiy.github.io/ModularSensors/menu_walkthrough.html#menu_dht) example.

[//]: # ( @menusnip{dht} )