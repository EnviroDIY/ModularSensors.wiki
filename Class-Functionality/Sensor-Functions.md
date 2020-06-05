## Basic Sensor and Variable Functions

### Functions Available for Each Sensor
Generally useful functions:
- **Constructor** - Each sensor has a unique constructor, the exact format of which depends on the individual sensor.  See the individual sensor pages in this wiki for the exact syntax for that sensor.
- **getSensorName()** - This gets the name of the sensor and returns it as a string.
- **getSensorLocation()** - This returns the Arduino pin sending and receiving data or other sensor installation information as a string.  This is the location where the sensor is connected to the data logger, NOT the position of the sensor in the environment.  Generally this value is set in the constructor for the sensor.
- **setNumberMeasurementsToAverage(int nReadings)** - Sets the number of readings for the sensor to take.  This value can also be set by the constructor.  NOTE:  This will become the number of readings actually taken by a sensor prior to data averaging.  Any "bad" (-9999) values returned by the sensor will not be included in the final averaging.  This the actual number of "good" values that are averaged may be less than what is set by setNumberMeasurementsToAverage or in the sensor constructor.
- **getNumberMeasurementsToAverage()** - Returns an unsigned 8-bit integer with the number of readings the sensor will be taking before averaging and giving a final result.
- **getStatus()** - This returns the 8-bit code for the current status of the sensor:
    - Bit 0 - 0=Has NOT been successfully set up, 1=Has been setup
    - Bit 1 - 0=No attempt made to power sensor, 1=Attempt made to power sensor
    - Bit 2 - 0=Power up attampt failed, 1=Power up attempt succeeded
        - Use the isWarmedUp() function to check if enough time has passed to be ready for sensor communication.
    - Bit 3 - 0=Activation/wake attempt made, 1=No activation/wake attempt made
    - Bit 4 - 0=Wake/Activate failed, 1=Is awake/actively measuring
        - Use the isStable() function to check if enough time has passed to begin a measurement.
    - Bit 5 - 0=Start measurement requested attempt made, 1=No measurements have been requested
    - Bit 6 - 0=Measurement start failed, 1=Measurement attempt succeeded
        - Use the isMeasurementComplete() to check if enough time has passed for a measurement to have been completed.
    - Bit 7 - 0=No known errors, 1=Some sort of error has occurred
- **setup()** - This "sets up" the sensor - setting up serial ports, etc required for the given sensor.  This must always be called for each sensor within the "setup" loop of your Arduino program _before_ calling the corresponding variable setup.
- **update()** - This updates the sensor values and returns true when finished.  For digital sensors with a single information return, this only needs to be called once for each sensor, even if there are multiple variable subclasses for the sensor.  In general, the update function clears the value results array, powers the sensor, wakes or activates it, tells it one or more times to a start measurement and get the result, averages all the values, notifies the attached variables that new values are available, puts the sensor back to sleep (if it had been asleep) and powers the sensor down (if it had been unpowered).   All possible waits are included in this function.  To get new results from a single sensor, this is the function that should be used.  To work with many sensors together, use the VariableArray class which optimizes the timing and waits for many sensors working together.

These functions are also available for each sensor, but should be used with caution.  These functions do not have any built in waits or checks to ensure they are executed in the correct order.  _**For most purposes, you should use the update function!**_  All of these functions are intended to maximize efficiency when using many variables from many sensors together in a [VariableArray](https://github.com/EnviroDIY/ModularSensors/wiki/Variable-Array).
- **powerUp()** - This sends power to the sensor.  No return.
- **powerDown()** - This cuts the sensor power.  No return.
- **wake()** - This wakes up/activates the sensor up so it is in the state it needs to be to begin taking measurements.  Returns true if successful.  You must remember to first powerUp() the sensor if necessary and allow enough time between the powerUp() and the wake() for the sensor to be ready to respond or call the waitForWarmUp() function.
- **sleep()** - This puts the sensor to sleep/de-activates it, but does NOT power it down.  Returns true if successful.
- **startSingleMeasurement()** - This tells the sensor to start a single measurement.  Returns true if successful.  Before calling this function, ensure that the sensor has power, has been activated, and you have waited long enough for the readings to be stable.  (Use the waitForStability() function as necessary.)
- **addSingleMeasurementResult()** - This gets the results from a single measurement that has already been started.  Returns true if successful.  This function is the heart of what every sensor object does.  When creating a new sensor object type, this function and the constructor are the only functions that must be uniquely implemented.
- **clearValues()** - Clears the result values array for a sensor
- **verifyAndAddMeasurementResult()** - This verifies that a measurement is OK (ie, not -9999) before adding it to the sensor's result array.  This is used to prevent real values from being averaged with -9999 returns.
- **averageMeasurements()** - Averages the values in the sensor's result array.
- **notifyVariables()** - Notifies attached variables of new values.  It is the sensor's job to notify variables!
- **registerVariable()** - The compliment to a variable's "attachSensor(Sensor \*parentSense)" function.  These functions tie the variable and sensor together.  This is generally called by the variable, not by the sensor.
- **checkPowerOn()** - Returns true if a sensors assigned power pin is currently "`HIGH`."
- **isWarmedUp()** - Checks whether or not enough time has passed between the sensor receiving power and being ready to respond to logger commands.
- **waitForWarmUp()** - Delays until time is passed for sensor warm-up.
- **isStable()** - Checks whether or not enough time has passed between the sensor being awoken/activated and being ready to output stable values.
- **waitForStability()** - Delays until time is passed for sensor stability.
- **isMeasurementComplete()** - Checks whether or not enough time has passed between when the sensor was asked to take a single measurement and when that measurement should be complete.
- **waitForMeasurementCompletion()** - Delays until time is passed for measurement completion.
