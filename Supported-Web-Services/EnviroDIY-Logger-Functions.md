## Function for a LoggerEnviroDIY Object

These functions attach a modem and set up the required registration token and sampling feature UUID for the EnviroDIY web streaming data loader API.  **All three** functions must be called before calling any of the other EnviroDIYLogger functions.  You *must* also add the correct variable UUID's to the constructors for each variable you are using.  All of the UUID and token values can be obtained after registering at http://data.envirodiy.org/.

- **attachModem(loggerModem &modem)** - Attaches a loggerModem to the logger, which the logger then can use to send data to the internet.  See [Modem and Internet Functions](https://github.com/EnviroDIY/ModularSensors/wiki/Modem-Functions) for more information on how the modem must be set up before it is attached to the logger.  You must include an ampersand to tie in the already created modem!  If you do not attach a modem, you cannot send data to The EnviroDIY data portal!
- **syncRTC()** - Takes advantage of the modem to synchronize the clock.  Returns true if successful.
- **setToken(const char \*registrationToken)** - Sets the registration token to access the EnviroDIY streaming data loader API.  Note that the input is a pointer to the registrationToken.
- **setSamplingFeatureUUID(const char \*samplingFeatureUUID)** - Sets the universally unique identifier (UUID or GUID) of the sampling feature.  Note that the input is a pointer to the samplingFeatureUUID.

Within the loop, these functions can then format and send out data:

- **printSensorDataJSON(Stream \*stream)** - Prints a properly formatted EnviroDIY data portal JSON string to the selected Arduino stream.
- **postDataEnviroDIY()** - Sends data to the EnviroDIY data portal.  Depends on the having a modem attached.  Returns an HTML response code or 504 if the send fails.

These new convenience functions also appear:

- **beginAndSync()** -  Prepares the processor and all the sensors for action and attempts to connect to NIST to synchronize the real time clock.
- **logDataAndSend()** - Logs data and sends results to the EnviroDIY/WikiWatershed data portal.  This must be the entire content of the loop function.
