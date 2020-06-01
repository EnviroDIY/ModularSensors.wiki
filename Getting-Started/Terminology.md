[//]: # ( @page library_terminology Library Terminology )
# Library Terminology

[//]: # ( @section library_terminology_terms The variable array )
## Terms

Within this library, a sensor, a variable, and a logger mean very specific things:

[//]: # ( @tableofcontents )

[//]: # ( Start GitHub Only )
- [Library Terminology](#library-terminology)
  - [Terms](#terms)
    - [Sensor](#sensor)
    - [Variable](#variable)
    - [Logger](#logger)
    - [Modem](#modem)
    - [DataPublisher](#datapublisher)
  - [Library Structure](#library-structure)
[//]: # ( End GitHub Only )

[//]: # ( @subsection library_terminology_sensor Sensor )
### Sensor
A Sensor is some sort of device that is capable of taking one or more measurements using some sort of method.
Most often we can think of these as probes or other instruments that can give back information about the world around them.
Sensors can usually be given power or have that power cut.
They may be awoken or activated and then returned to a sleeping/low power use state.
The may need to be asked to begin a single reading or they may continuously return data.
They _**must**_ be capable of returning the value of their readings to a logger of some type.

The list of functions available to each Sensor is here:  https://github.com/EnviroDIY/ModularSensors/wiki/Sensor-Functions

[//]: # ( @subsection library_terminology_variable Variable )
### Variable

A Variable is a result value taken by a Sensor _or_ calculated from the results of one or more sensors.
It is characterized by a name (what it is a measurement of), a unit of measurement, and a resolution.
The [names](http://vocabulary.odm2.org/variablename/) and [units](http://vocabulary.odm2.org/units/) of measurements for all variables come from the controlled vocabularies developed for the ODM2 data system.
(http://vocabulary.odm2.org/)  The resolution is determined by the method used to take the measurement by the sensor.
A variable may also be assigned a universally unique identifier (UUID) and a unique variable code.
Many sensors are capable of measuring multiple variables at a single time.
For example, a Meter Hydros 21 is a _sensor_.
It is able to measure 3 _variables_: specific conductance, temperature, and water depth.
The variable named "specificConductance" has _units_ of microsiemens per centimeter (µS/cm) and a _resolution_ of 1 µS/cm.
Each measured variable is explicitly tied to the "parent" sensor that "notifies" the variable when a new value has been measured.
Each calculated variable has a parent function returning a float which is the value for that variable.

The list of functions available for each Variable is here:  https://github.com/EnviroDIY/ModularSensors/wiki/Variable-Functions.

Variables are grouped together into VariableArrays.
The list of functions available to a VariableArray is available here:  https://github.com/EnviroDIY/ModularSensors/wiki/Variable-Array-Functions

[//]: # ( @subsection library_terminology_logger Logger )
### Logger

A logger is a circuit boad with a processor or microcontroller unit (MCU) that can control all functions of the modem and sensors that are attached to it and save the values of all variables measured by those sensors to an attached SD card.
In this library, all loggers are Arduino-style small processor circuit boards.

The list of functions available for a logger is here:  https://github.com/EnviroDIY/ModularSensors/wiki/Logger-Functions

[//]: # ( @subsection library_terminology_modem Modem )
### Modem

![](https://en.wikipedia.org/wiki/Modem#/media/File:Analogue_modem_-_acoustic_coupler.jpg)

A modem is a [system on a chip](https://en.wikipedia.org/wiki/System_on_a_chip) or [system on a module](https://en.wikipedia.org/wiki/System_on_module) a that can communicate with the logger's MCU and with the world wide web.
This doesn't mean something that makes [beeps and bloops](https://en.wikipedia.org/wiki/Modem#/media/File:Analogue_modem_-_acoustic_coupler.jpg) on the phone line.
The modem SoC or SOM handles all the intricacies and [lower layers](https://www.softwaretestinghelp.com/osi-model-layers/) of internet communication allowing the logger to operate at the top application layer.
A cellular SoC may actually have a much more powerful processor than the logger MCU.
The two communcicate via serial lines.
Within this library, the modem is represented as a loggerModem object.
All loggerModem functions are heavily dependent on the [TinyGSM](https://github.com/EnviroDIY/TinyGSM) library.

The list of functions available to a loggerModem object is available here:  https://github.com/EnviroDIY/ModularSensors/wiki/Modem-Functions


[//]: # ( @subsection library_terminology_publiser DataPublisher )
### DataPublisher

Unlike the other components, a dataPublisher object doesn't represent any physical device.
It's an object only in the sense of object oriented programming - not something you could hold.
Within the functioning of the library, the dataPublisher "watches" the logger for new data and correctly formats and sends that data to some online web service.

The list of functions available to a dataPublisher is available here:  https://github.com/EnviroDIY/ModularSensors/wiki/Data-Publishers


[//]: # ( @section library_terminology_structure Library Structure )
## Library Structure

This library is built to fully take advantage of Objecting Oriented Programing (OOP) approaches.
This means there are a number of base abstract classes with virtual functions and then many more daughter classes which inherit the functions of their parents and implement others themselves.

The main classes are implemented in the src directory of the library.
They exactly match the terms defined above.

Each sensor is implemented as a subclass of the "Sensor" class contained in "SensorBase.h".

Each variable is separately implemented as a subclass of the "Variable" class contained in "VariableBase.h".
The variables are tied to the sensor using an "[Observer](https://en.wikipedia.org/wiki/Observer_pattern)" software pattern.

The "VariableArray" class contained in "VariableArray.h" defines the logic for iterating through many variable objects.
The VariableArray class takes advantage of various time stamps within the Sensor class to optimize the timing of communications with many sensors.

The "Logger" class defines functions for sleeping the processor and writing to an SD card.

The dataPublisher again act as observers of the logger.
