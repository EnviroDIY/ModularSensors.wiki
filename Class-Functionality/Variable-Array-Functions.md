## Grouped Sensor Functions

Having a unified set of functions to access many sensors allows us to quickly poll through a list of sensors to get all results quickly.  To this end, "VariableArray.h" adds the class "VariableArray" with functions to use on an array of pointers to variable objects.

In general, the order of the variables in the variable list or array should not matter.  The library attempts to minimize sensor on time as much as possible by requesting data from the each sensor as soon as it is able to report a result, regardless of its position in the array.  The only place the order of the variables will be reflected is in the order of the data columns in data saved by a logger or when sending data to ThingSpeak. 

### Functions Available for a VariableArray Object:
- **VariableArray(int variableCount, Variable variableList[])** - This is the constructor; it creates the variable array object.  Note that the objects in the variable list must be pointers, not the variable objects themselves.  The pointers may be to calculated or measured variable objects.
- **getVariableCount()** - Simply returns the number of variables.
- **getSensorCount()** - Returns the number of independent sensors.  This will often be different from the number of variables because many sensors can return multiple variables.
- **setupSensors()** - This sets up all of the variables in the array and their respective sensors by running all of their setup() functions.  If a sensor doesn't respond to its setup command, the command is called 5 times in attempt to make a connection.  If all sensors are set up successfully, returns true.
- **sensorsPowerUp()** - This gives power to all sensors, skipping repeated sensors.  No return.
- **sensorsWake()** - This wakes all sensors, skipping repeated sensors.  Returns true.
- **sensorsSleep()** - This puts all sensors to sleep, skipping repeated sensors.  Returns true.
- **sensorsPowerDown()** - This cuts power to all sensors, skipping repeated sensors.  No return.
- **updateAllSensors()** - This updates all sensor values, skipping repeated sensors.  Does not power or wake/sleep sensors.  Returns true.  Does NOT return any values.
- **completeUpdate()** - This updates all sensor values, including power up, wake, sleep and power down.  Repeated sensors are skipped.  Returns true.  Does NOT return any values.
- **printSensorData(Stream \*stream)** - This prints current sensor values along with meta-data to a stream (either hardware or software serial).  By default, it will print to the first Serial port.  Note that the input is a pointer to a stream instance - to use a hardware serial instance you must use an ampersand before the serial name (ie, &Serial1).
