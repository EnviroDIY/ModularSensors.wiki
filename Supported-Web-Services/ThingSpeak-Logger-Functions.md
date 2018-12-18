## Function for a ThingSpeakSender Object


The ThingSpeak sender object can be set up completely with the constructor:

**EnviroDIYSender(Logger& baseLogger, const char \*thingSpeakMQTTKey, const char \*thingSpeakChannelID, const char \*thingSpeakChannelKey, uint8_t sendEveryX = 1, uint8_t sendOffset = 0)**
- NOTE:  The sixth and fifth arguments are currently unused.

Other new functions related to ThingSpeak:

- **setMQTTKey(const char \*thingSpeakMQTTKey)** - Adds the MQTT API Key from Account > MyProfile.  This should be a 16 character alphanumeric string.
- **setSamplingFeatureUUID(const char \*thingSpeakChannelID)** - // Adds the channel ID.  This should be a six number value.
- **setChannelKey(const char \*thingSpeakChannelKey)** - Adds the channel Write API Key.  This should be a 16 character alphanumeric string.
- **setThingSpeakParams(const char \*MQTTKey, const char \*channelID, const char \*channelKey)** - Sets all 3 ThingSpeak parameters at once.
