## Getting Started

Get started by reading this section, collecting the [Physical Dependencies](https://github.com/EnviroDIY/ModularSensors/wiki/Physical-Dependencies), and installing the [Library Dependencies](https://github.com/EnviroDIY/ModularSensors/wiki/Physical-Dependencies).  Then try out one of our sketches in the [Examples](https://github.com/EnviroDIY/ModularSensors/tree/master/examples) folder.

Regardless of how many sensors you intend to use, you must install all of the [dependent libraries](https://github.com/EnviroDIY/ModularSensors/wiki/Library-Dependencies) on your computer for the Arduino software, PlatformIO or any other Integrated Development Environment (IDE) software to be able to compile the library.  Because this library has a large number of dependencies, I _very, **very** strongly_ suggest using PlatformIO on either VSCode or Atom in place of the Arduino IDE.

Each sensor is implemented as a subclass of the "Sensor" class contained in "SensorBase.h".  Each variable is separately implemented as a subclass of the "Variable" class contained in "VariableBase.h".  The variables are tied to the sensor using an "[Observer](https://en.wikipedia.org/wiki/Observer_pattern)" software pattern.

The "VariableArray" class contained in "VariableArray.h" defines the logic for iterating through many variable objects.  The VariableArray class takes advantage of various time stamps within the Sensor class to optimize the timing of communcations with many sensors.

The "Logger" class defines functions for sleeping the processor and writing to an SD card.  The logger subclasses add functionality for communicating with the internet and sending data to particular data receivers.
