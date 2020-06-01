## Data Sending Services

While data on an SD card is very nice, being able to see live data is much better.  The "dataPublisher" objects add the functionality to send data to remote web services.  The currently supported services are the [Monitor My Watershed data portal](http://data.envirodiy.org/) and [ThingSpeak](https://thingspeak.com/).

### Functions Available for a dataPublisher Object:

- **dataPublisher(Logger& baseLogger, uint8_t sendEveryX = 1, uint8_t sendOffset = 0)** - The constructor; creates the dataPublisher object.  The dataPublisher must be tied to a logger.  The second and third arguments are currently unused.
    - NOTE:  Each type of dataPublisher also has overload constructors which set the various web service parameters.
- **dataPublisher()** - An argument free constructor.  Creates the object with all internal values set null.
- **getEndpoint()** - Returns a string with the host of the data receiver.
- **setClient(Client \*inClient)** - Sets the client to something other than the modem client of the logger.
- **attachToLogger(Logger& baseLogger)** - Attaches to a logger.
- **setSendFrequency(uint8_t sendEveryX, uint8_t sendOffset)** - Sets the parameters for frequency of sending and any offset, if needed.  NOTE:  These parameters are not currently used in any way!!
- **begin(Logger& baseLogger, Client \*inClient)** - Sets the client and the logger.
- **begin(Logger& baseLogger)** - Sets the logger.
- **publishData(Client \*_outClient)** - Sends properly formatted data out on the input Arduino Client instance.
