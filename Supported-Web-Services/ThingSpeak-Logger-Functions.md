## Function for a ThingSpeakPublisher Object

Data is sent to ThingSpeak via their MQTT endpoint.

The ThingSpeak publisher object can be set up completely with the constructor:

**EnviroDIYPublisher(Logger& baseLogger, const char \*thingSpeakMQTTKey, const char \*thingSpeakChannelID, const char \*thingSpeakChannelKey, uint8_t sendEveryX = 1, uint8_t sendOffset = 0)**
- NOTE:  The sixth and fifth arguments are currently unused.

Other new functions related to ThingSpeak:

- **setMQTTKey(const char \*thingSpeakMQTTKey)** - Adds the MQTT API Key from Account > MyProfile.  This should be a 16 character alphanumeric string.
- **setSamplingFeatureUUID(const char \*thingSpeakChannelID)** - // Adds the channel ID.  This should be a six number value.
- **setChannelKey(const char \*thingSpeakChannelKey)** - Adds the channel Write API Key.  This should be a 16 character alphanumeric string.
- **setThingSpeakParams(const char \*MQTTKey, const char \*channelID, const char \*channelKey)** - Sets all 3 ThingSpeak parameters at once.

When sending data to ThingSpeak the order of the variables in the variable array attached to your logger is __crucial__.  The results from the variables in the VariableArray will be sent to ThingSpeak in the order they are in the array; that is, the first variable in the array will be sent as Field1, the second as Field2, etc.  Any UUID's or custom variable codes are ignored for ThingSpeak.  They will only appear in the header of your file on the SD card.  Giving a variable a custom variable code like "Field3" will **NOT** make that variable field 3 on ThingSpeak.  The third variable in the array will always be "Field3".  Any text names you have given to your fields in ThingSpeak are also irrelevant.
