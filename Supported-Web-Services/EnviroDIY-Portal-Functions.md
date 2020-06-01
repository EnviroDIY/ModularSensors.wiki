## Function for a EnviroDIYPublisher Object

Data is sent to the Monitor My Watershed data portal via a POST request to the HTTP/REST endpoint.


The EnviroDIY publisher object can be set up completely with the constructor:

**EnviroDIYPublisher(Logger& baseLogger, const char \*registrationToken, const char \*samplingFeatureUUID, uint8_t sendEveryX = 1, uint8_t sendOffset = 0)**
- NOTE:  The fourth and fifth arguments are currently unused.

Other new functions related to the Monitor My Watershed/EnviroDIY Portal:

- **setToken(const char \*registrationToken)** - Sets the registration token to access the EnviroDIY streaming data loader API.  Note that the input is a pointer to the registrationToken.
- **printSensorDataJSON(Stream \*stream)** - Prints a properly formatted EnviroDIY data portal JSON string to the selected Arduino stream.
- **printSensorDataJSON(Stream \*stream)** - Prints a properly formatted EnviroDIY data portal JSON string to the selected Arduino stream.

The order of variables in the variable array fed to the logger is not important.
