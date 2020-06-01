## Basic Logger Functions

Our main reason to unify the output from many sensors and variables is to easily log the data to an SD card and to send it to a live streaming data receiver, like the [Monitor My Watershed/EnviroDIY data portal](http://data.envirodiy.org/).  There are several modules available to use with the sensors to log data and stream data:  LoggerBase, EnviroDIYPublisher, and LoggerModem.  The classes Logger (in LoggerBase) is a parent class for EnviroDIYPublisher (in EnviroDIYPublisher).  Both also contain an internal VariableArray object.  The Logger class has the abilities to communicate with a real time clock, to put the board into deep sleep between readings to conserver power, and to write the data from the sensors to a csv file on a connected SD card.  The EnviroDIYPublisher class can also have a LoggerModem attached, synchronize the time to NIST, and format and send data to the [EnviroDIY data portal](http://data.envirodiy.org/).  The LoggerModem module is essentially a wrapper for [TinyGSM](https://github.com/EnviroDIY/TinyGSM) which adds quick functions for turning modem on and off to save power and to synchronize the real-time clock with the [NIST Internet time service](https://www.nist.gov/pml/time-and-frequency-division/services/internet-time-service-its).

### Functions Available for a Logger Object:

#### Setup and initialization functions:

- **Logger(const char *loggerID, uint16_t loggingIntervalMinutes, int8_t SDCardSSPin, int8_t mcuWakePin, VariableArray *inputArray)** - The constructor; creates the logger object.  Note that the variableList[], and loggerID are pointers.  The SDCardSSPin is the pin of the chip select/slave select for the SPI connection to the SD card.
- **getLoggerID()** - Returns a pointer to the loggerID.  This is the same value that is entered in the constructor.
- **setSamplingFeatureUUID(const char \*samplingFeatureUUID)** - Sets the universally unique identifier (UUID or GUID) of the sampling feature.  Note that the input is a pointer to the samplingFeatureUUID.
- **getSamplingFeatureUUID()** - Returns a pointer to the universally unique identifier (UUID or GUID) of the sampling feature.
- **setAlertPin(int ledPin)** - Optionally sets a pin to put out an alert that a measurement is being logged.  This is intended to be a pin with a LED on it so you can see the light come on when a measurement is being taken.
- **setTestingModePin(int buttonPin)** - Optionally sets a pin that is attached to a button or some other interrupt source to force the logger to enter sensor testing mode.

#### Variable array information functions:

These return information about the VariableArray attached to the logger

- **getArrayVarCount()** - Returns the number of variables in the internal array.
- **getParentSensorNameAtI(uint8_t position_i)** - Returns the name of the parent sensor, if applicable.
- **getParentSensorNameAndLocationAtI(uint8_t position_i)** - Returns the name and location of the parent sensor, if applicable.
- **getVarNameAtI(uint8_t position_i)** - Returns the variable's name using http://vocabulary.odm2.org/variablename/.
- **getVarUnitAtI(uint8_t position_i)** - Returns the variable's unit using http://vocabulary.odm2.org/units/
- **getVarCodeAtI(uint8_t position_i)** - Returns the custom code for the variable, if one is given, and a default if not.
- **getVarUUIDAtI(uint8_t position_i)** - Returns the variable UUID, if one has been assigned.
- **getValueStringAtI(uint8_t position_i)** - Returns the current value of the variable as a string with the correct number of significant figures.


#### Modem related functions functions:

- **attachModem(loggerModem &modem)** - Attaches a loggerModem to the logger, which the logger then can use to send data to the internet.  See [Modem and Internet Functions](https://github.com/EnviroDIY/ModularSensors/wiki/Modem-Functions) for more information on how the modem must be set up before it is attached to the logger.  You must include an ampersand to tie in the already created modem!  If you do not attach a modem, you cannot send data to The EnviroDIY data portal!
- **syncRTC()** - Takes advantage of the modem to synchronize the clock.  Returns true if successful.
- **publishDataToRemotes()** - Calls all attached data publishers to send out the data.


#### Timezone functions:

- **setLoggerTimeZone(int timeZone)** - Sets the timezone that you wish data to be logged in (in +/- hours from UTC).  _This must always be set!_
- **getLoggerTimeZone()** - Returns the setlogger timezone.
- **setRTCTimeZone(int timeZone)** - Sets the timezone that your RTC is set in.  _I VERY STRONGLY recommend setting this to 0 - UTC!_
- **getRTCTimeZone()** - Returns the set RTC timezone.
- **setTZOffset(int offset)** - This sets the offset between the built-in clock and the timezone the data should be logged in.  If your clock is set in UTC, then the TZOffset should be the same as the TimeZone.  For example, if you would like your clock to be set in UTC but your data should be output in Eastern Standard Time, both setTimeZone and setTZOffset should be called with -5.  On the other hand, if your clock is already set EST, you do not need to call the setTZOffset function (or can call it with 0).
A note about timezones:  It is possible to create multiple logger objects in your code if you want to log different sensors at different intervals, _but every logger object will always have the same timezone and timezone offset_.  If you attempt to call these functions more than once for different loggers, whatever value was called last will apply to every logger.
- **getTZOffset()** - Returns the set timezone offset.

#### Functions to access the clock in proper format and time zone:

- **setRTClock(uint32_t UTCEpochSeconds)** - This synchronizes the real time clock with the provided timestamp, which should be a unix timestamp _in UTC_.
- **getNowEpoch()** - This gets the current epoch time (unix timestamp - number of seconds since Jan 1, 1970) and corrects it for the specified logger time zone offset.
- **formatDateTime_ISO8601(DateTime dt)** - Formats a DateTime object into an ISO8601 formatted Arduino String.  This function assumes the provided timestamp is in the LOGGER's timezone and adds the offset string accordingly.
- **formatDateTime_ISO8601(uint32_t unixTime)** - Formats a unix timestamp into an ISO8601 formatted Arduino String.  This function assumes the provided timestamp is in the LOGGER's timezone and adds the offset string accordingly.
- **checkInterval()** - This returns true if the _current_ time is an even interval of the logging interval, otherwise false.  This uses getNowEpoch() to get the current time.  NOTE:  when using this function, be aware that if your mcu takes more than 1ms to wake up, the checkInterval() function will not return a correctly.
- **markTime()** - This sets static variables for the date/time - this is needed so that all data outputs (SD, EnviroDIY, serial printing, etc) print the same time for updating the sensors - even though the routines to update the sensors and to output the data may take several seconds.  It is not currently possible to output the instantaneous time an individual sensor was updated, just a single marked time.  By custom, this should be called before updating the sensors, not after.  If you do not call this function before saving or sending data, there will be no timestamps associated with your data.  This is called for you every time the checkInterval() function is run.
- **checkMarkedInterval()** - This returns true if the _marked_ time is an even interval of the logging interval, otherwise false.  This uses the static time value set by markTime() to get the time.  It does not check the current time.


#### Functions for the processor sleep modes:

- **systemSleep()** - Puts the system into deep sleep mode.  This should be called at the very end of the loop function.  Please keep in mind that this does NOT call the wake and sleep functions of the sensors themselves; you must call those separately.  (This separation is for timing reasons.)

#### Functions for logging data:

- **setFileName(fileName)** - This sets a specified file name for data to be saved as, if you want to decide on it in advance.  Note that you must include the file extension (ie., '.txt') in the file name.  If you do not call the setFileName function with a specific name, a csv file name will automatically be generated from the logger id and the current date.
- **getFileName()** - This returns the current filename as an Arduino String.
- **createLogFile(String filename, bool writeDefaultHeader = false)** or **createLogFile(bool writeDefaultHeader = false)** - These functions create a file on an SD card and set the created/modified/accessed timestamps in that file.  The filename may either be the one automatically generated by the logger id and the date, the one set by setFileName(String), or can be specified in the function.  If asked to, these functions will also write a header to the file based on the variable information from the variable array.  This can be used to force a logger to create a file with a secondary file name.
- **logToSD(String filename, String rec)** or **logToSD(String rec)** or **logToSD(void)** - These functions create a file on an SD card and set the modified/accessed timestamps in that file.  The filename may either be the one automatically generated by the logger id and the date, the one set by setFileName(String), or can be specified in the function.  If the file does not already exist, the file will be created.  The line to be written to the file can either be specified or will be a comma separated list of the current values of all variables in the variable array.
- **printFileHeader(Stream \*stream)** - This prints a header for a csv out to an Arduino stream.  The header will be ordered based on the order variables are listed in the VariableArray.
- **printSensorDataCSV(Stream \*stream)**  - This returns an Arduino String containing the time and a comma separated list of sensor values.  The data will be ordered based on the order variables are listed in the VariableArray.
    - If you would like the manipulate or add to the csv data, **generateSensorDataCSV()** returns an Arduino String containing the same information as is printed printSensorDataCSV(Stream \*stream).  Before using this function, take into account the size of the string this is likely to return.  _If the string is too long, it may cause your entire program to crash!_.

#### Functions for sensor testing and communication debugging:

By default, some status and set-up information will be sent to the Serial (for AVR processors) or SerialUSB (for SAMD processors).  To stop all print out or to change the port the print out goes to, open ModSensorDebugger.h and change or remove lines 15-21 that define the STANDARD_SERIAL_OUTPUT.

There is also a built-in function for "testing" sensors within sensor arrays - that is, continuously displaying current sensor values to test that the sensors are working properly:
- **testingMode()** - Enters a "testing" mode for the sensors.  It prints out all of the sensor results for 25 records worth of data with a 5-second delay between readings.  The printouts go to whichever serial port is given in the ```#define STANDARD_SERIAL_OUTPUT``` statement.  Testing mode can be entered directly in a set-up or loop function by calling the ```testingMode()``` function.  If you have set a pin for testing mode via an interrupt with the setTestingModePin(buttonPin) function, you can also enter testing mode any time except when the logger is already taking a data point by creating an interrupt on that pin (ie, by pushing a button).

####  Convenience functions to do it all:

- **begin(bool skipSensorSetup = false)** - Prepares the processor and all the sensors for action.  Must be in the setup function.  If desired to save power, the sensor set-up portion can be skipped.
- **logData()** - Logs data, must be the entire content of the loop function.
