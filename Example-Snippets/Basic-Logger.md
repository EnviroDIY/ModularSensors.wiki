## Code Snippets for a Simple Logger

To set up logging, you must first include the appropriate logging module and create a new logger instance.  This must happen outside of the setup and loop functions:

```cpp
// Import Logger Module
#include <LoggerBase.h>
// Create a logger instance
#include <LoggerBase.h>
Logger dataLogger;
Logger logger;
```

_Within the setup function_, you must then set the logger time zones and attach informational pins.  For the EnviroDIY logger, you must also set up the communication.:

```cpp
void setup()
{
    // Start the primary serial connection
    Serial.begin(serialBaud);

    // Print a start-up note to the first serial port
    Serial.print(F("Now running "));
    Serial.print(sketchName);
    Serial.print(F(" on Logger "));
    Serial.println(LoggerID);

    // Set the time zone and offset from the RTC
    logger.setLoggerTimeZone(timeZone);
    logger.setTZOffset(offset);

    // OPTIONAL - specify a pin to give an alert when a measurement is taken
    // This should generally be a pin with an LED
    setAlertPin(int ledPin);

    // OPTIONAL - specify a pin for entering testing mode
    setTestingModePin(int buttonPin);
    
    // Begin the variable array[s], logger[s], and publisher[s];
    logger.begin(LoggerID, loggingInterval, &varArray);
}
```

_Within the main loop function_, all logging and sending of data can be done using a single program line.  Because the built-in log functions already handle sleeping and waking the board processor, **there cannot be nothing else within the loop function.**  This is a wonderful helper if you are setting up your logger to do only the "normal" things.  Please keep in mind, _this is not the only option_.

```cpp
void loop()
{
    // Log the data
    logger.logData();
}
```
