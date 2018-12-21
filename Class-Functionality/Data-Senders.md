## Data Sending Services

While data on an SD card is very nice, being able to see live data is much better.  The "dataPublisher" objects add the functionality to send data to remote web services.  The currently supported services are the [WikiWatershed Data Portal](http://data.envirodiy.org/) and [ThingSpeak](https://thingspeak.com/).

### Functions Available for a dataPublisher Object:

- **dataPublisher(Logger& baseLogger, uint8_t sendEveryX = 1, uint8_t sendOffset = 0)** - The constructor; creates the dataPublisher object.  The dataPublisher must be tied to a logger.  The second and third arguments are currently unused.
    - NOTE:  Each type of dataPublisher also has overload constructors which set the various web service parameters.
- **getEndpoint()** - Returns a string with the host of the data receiver.
- **sendData(Client \*_outClient)** - Sends properly formatted data out on the input Arduino Client instance.
