## Code Snippets for a Logger Sending Data to Monitor My Watershed

```cpp
// Import Logger Module
#include <publishers/EnviroDIYPublisher.h>
// Create a logger instance
#include <LoggerBase.h>
Logger dataLogger;

// Create a data publisher for the Monitor My Watershed/EnviroDIY POST endpoint
#include <publishers/DreamHostPublisher.h>
EnviroDIYPublisher EnviroDIYPOST(dataLogger);
```

_Within the setup function_, you must then set the logger time zones and attach informational pins.  For the EnviroDIY logger, you must also set up the communication.:

```cpp
// Set the time zone and offset from the RTC
EnviroDIYLogger.setLoggerTimeZone(timeZone);
EnviroDIYLogger.setTZOffset(offset);
// OPTIONAL - specify a pin to give an alert when a measurement is taken
// This should generally be a pin with an LED
setAlertPin(ledPin);
// OPTIONAL - specify a pin for entering testing mode
setTestingModePin(int buttonPin);
// Set up the communication with EnviroDIY
EnviroDIYLogger.setSamplingFeature(samplingFeature);
EnviroDIYPOST.setToken(registrationToken);

// Attach the modem to the logger
dataLogger.attachModem(modem);

// Begin the variable array[s], logger[s], and publisher[s];
dataLogger.begin(LoggerID, loggingInterval, &varArray);
```

_Within the main loop function_, all logging and sending of data can be done using a single program line.  Because the built-in log functions already handle sleeping and waking the board processor, **there cannot be nothing else within the loop function.**  This is a wonderful helper if you are setting up your logger to do only the "normal" things.  Please keep in mind, _this is not the only option_.


```cpp
void loop()
{
    dataLogger.logData();
}
```
