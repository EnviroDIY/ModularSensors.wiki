## Getting Started

Note: These instructions pertain almost entirely to using this specific library. There is an [extensive manual](https://www.envirodiy.org/mayfly-sensor-station-manual/) , set of [appendices](https://www.envirodiy.org/mayfly-sensor-station-manual/appendices/), and [video tutorials](https://www.envirodiy.org/videos/) for planning, installing, and maintaining a stream-side sensor station on the EnviroDIY website. 

### Library Installation 

Before you can use this library, you'll need to install it and all of its [dependencies](https://github.com/EnviroDIY/ModularSensors/wiki/Library-Dependencies).  Because this library has a large number of dependencies, I _very, **very** strongly_ suggest using [PlatformIO](https://platformio.org/) on either [VSCode](https://code.visualstudio.com/) or [Atom](https://atom.io/) in place of the Arduino IDE. If you use PlatformIO, the library will automatically be installed when you list it in you dependencies in your platformio.ini file. If you must use the Arduino IDE, this library and all is dependencies can be downloaded in one large zip file [here](https://github.com/EnviroDIY/Libraries/blob/master/libraries.zip?raw=true). 


### Setting your logger clock:

Most of this library's functionality depends on having a working DS3231 real time clock attached to your Arduino, so the first thing you need to do is get the time right.  For the rank beginners out there; I feel your pain.  When I first started with an Arduino, the step of setting the clock took me _**three days**_ to figure out.  (Yes, three days.  Yes, I was that lost!  My background is *not* in programming or engineering.)  After that experience, nearly the first program I decided was needed was an easier way to synchronize the clock. In fact, almost all of the example programs in this library that use a modern to connect to the internet will attempt to check the clock at start up. But, for safety, I suggest you set the clock separately. 

NOTE:  These steps are only for AVR boards, for those of you using a SAMD board, the on-board processor RTC is used instead of the DS3231.

- Attach the DS3231 to your main board - they'll talk over I2C.  If you're using a Mayfly, the DS3231 is built into the board and you don't need to do anything.
- Put a coin battery in the supplemental power slot for the Ds3231 (or you'll lose the time as soon as you unplug). The Mayfly has this battery shot right next to the clock chip. Every other DS3231 breakout I've seen has a similar way to power the chip.
- Create a new PlatformIO project from the PlatformIO menu or home page.  Pick whatever board you'll be working with from the drop down.  For a new project, it's easiest to let PlatformIO set everything up in a new folder.
- Once PlatformIO sets up the new project, find and open the newly created platformio.ini file.  It should be a short file with one ```[platformio]``` section and one ```[env]``` section for the board you selected earlier.
    - In the ```[platformio]``` section add this line:  ```src_dir = .piolibdeps/EnviroDIY_DS3231_ID2079/examples/PCsync```
    - In the ```[env]``` section add this line:  ```lib_deps = EnviroDIY_DS3231```
- Upload to your board.  You shouldn't have to open or modify the program at all.
- Download and run this tiny clock-sync program:  https://github.com/EnviroDIY/Sodaq_DS3231/blob/master/examples/PCsync/PCsync.exe?raw=true
- Your clock should be set!


### Setting Up Your Logger Program:

The set-up in for your logger program PlatformIO is pretty simple:

- Create another new PlatformIO project from the PlatformIO menu or home page.  Pick whatever board you'll be working with.  Again, it's easiest to let PlatformIO set everything up in a new folder.
- Again, find and open the newly created platformio.ini file.  In the ```[env]``` section add these lines:
    - It is important that your configuration has the lib_ldf_mode and build flags set as show below.  Without this, the library won't compile.

```ini
lib_deps = EnviroDIY_ModularSensors
lib_ldf_mode = deep+
build_flags = -DSDI12_EXTERNAL_PCINT
```

- Download the "ino" file for whatever example you think will be most similar to what you'll be doing.  Put the ino into the src directory of your project.  Delete main.cpp in that folder.  Do a test build before changing the example just to make sure it compiles.  Note: before compiling the first time, PlatformIO has to download the library and is dependencies so be patient.  The download only happens once. If the build succeeds, you're ready to move on.


### Modifying the examples:

There are a number of examples in the [examples](https://github.com/EnviroDIY/ModularSensors/tree/master/examples) folder for different logger functionalities.  Most of the examples are set up with only a few sensors, but there are example chunks of code in the documentation for each sensor that you can copy and paste into your program to include that sensor.  You can add as many sensor chunks as you need for your sensor station. The setup for the modem is generally much more complicated than for any of the other sensors, but again, there are chunks out code to copy and modify on the wiki for each supported modem.  The pin numbers in all of the example code are simply the ones I've used as I've attached sensors to the Mayfly on my desk for testing.  There's no reason you need to use the same set up. Do make sure you create or reference all of the variables for your sensors in your variable array.

The examples currently available are:
- [single_sensor](https://github.com/EnviroDIY/ModularSensors/tree/master/examples/single_sensor)
    - This shows making use of the unified set of commands to print data from a MaxBotix ultrasonic range finder to the serial port.  It also shows creating a calculated variable which is the water depth.  Because the Maxbotix communicates abet a serial port, this example shows how to set up extra serial ports on both an AVR and SAMD board. 
- [multisensor_print](https://github.com/EnviroDIY/ModularSensors/tree/master/examples/multisensor_print)
    - This shows using an array of sensors to easily update all of them and print all results to the serial port.
- [simple_logging](https://github.com/EnviroDIY/ModularSensors/tree/master/examples/simple_logging)
    - This calls the same group of sensors as in multisensor_print but now records the data to a SD card instead of simply printing it to the serial port.
- [logging_to_EnviroDIY](https://github.com/EnviroDIY/ModularSensors/tree/master/examples/logging_to_EnviroDIY)
    - This uses a Digi XBee to send data to the EnviroDIY/WikiWatershed Data Portal in addition to logging it to an SD card.
- [logging_to_EnviroDIY_Zero](https://github.com/EnviroDIY/ModularSensors/tree/master/examples/logging_to_EnviroDIY_Zero)
    - Identical to logging_to_EnviroDIY, but written for an Samd21 processor such as the Sodaq Autonomo or Adafruit Feather M0.
- [logging_to_ThingSpeak](https://github.com/EnviroDIY/ModularSensors/tree/master/examples/logging_to_ThingSpeak)
    This uses an ESP8266 to send data to ThingSpeak. It includes a Meter Hydros 21 (formerly know as a Decagon CTD) and a Campbell OBS3+.
- [DWRI_CitSci](https://github.com/EnviroDIY/ModularSensors/tree/master/examples/)
    - This example uses the sensors and equipment standard groups participating in the DWRI Citizen Science project with the Stroud Water Research Center. It includes a Meter Hydros 21 (formerly know as a Decagon CTD), a Campbell OBS3+, and a Sodaq GPRSBee for communication. 
- [DWRI_NoCellular](https://github.com/EnviroDIY/ModularSensors/tree/master/examples/DWRI_NoCellular)
    - This also uses the sensors and equipment standard to the DWRI Citizen Science grant but omits the modem for circumstances where there is no cellular signal.
- [baro_rho_correction](https://github.com/EnviroDIY/ModularSensors/tree/master/examples/baro_rho_correction)
    - This example demonstrates how to work with calculated variables and calculates water depth by correcting the total pressure measured by a Measurement Specialties MS5803 with the atmospheric pressure measured by a Bosch BME280 environmental sensor and the temperature measured by a Maxim DS18 temperature probe.
- [double_logger](https://github.com/EnviroDIY/ModularSensors/tree/master/examples/double_logger)
    - This is a more complicated example using two different logger instances to log data at two different intervals, in this case, an AM3215 logging every minute, while checking the battery voltage only every 5 minutes.  This showcases both how to use two different logging instances and how to use some of the functions to set up your own logging loop rather than using the logData() function.
- [data_saving](https://github.com/EnviroDIY/ModularSensors/tree/master/examples/)
    - This is another double logger example, but in this case, both loggers are going at the same interval and the only difference between the loggers is the list of variables.  There are two sets of variables, all coming from Yosemitech sensors.  Because each sensor outputs temperature and we don't want to waste cellular data sending out multiple nearly identical temperature values, we have one logger that logs every possible variable result to the SD card and another logger that sends only unique results to the EnviroDIY data portal.  This example also shows how to stop power draw from an RS485 adapter with automatic flow detection.


### Deploying your station:

To start getting data from the wild, you'll need some [stuff](https://github.com/EnviroDIY/ModularSensors/wiki/Physical-Dependencies) to power your logger and keep it safe from the elements.  There are [video instructions](https://www.envirodiy.org/videos/) on the EnviroDIY website showing how to prepare and install a typical steam-side logger box and seniors. 
