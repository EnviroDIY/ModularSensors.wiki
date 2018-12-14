## Function for a LoggerThingSpeak Object

These functions attach a modem and set up the required API keys for ThingSpeak.

- **attachModem(loggerModem &modem)** - Attaches a loggerModem to the logger, which the logger then can use to send data to the internet.  See [Modem and Internet Functions](https://github.com/EnviroDIY/ModularSensors/wiki/Modem-Functions) for more information on how the modem must be set up before it is attached to the logger.  You must include an ampersand to tie in the already created modem!  If you do not attach a modem, you cannot send data to The EnviroDIY data portal!
- **syncRTC()** - Takes advantage of the modem to synchronize the clock.  Returns true if successful.
- **setMQTTKey(const char \*thingSpeakMQTTKey)** - Adds the MQTT API Key from Account > MyProfile.  This should be a 16 character alphanumeric string.
- **setSamplingFeatureUUID(const char \*thingSpeakChannelID)** - // Adds the channel ID.  This should be a six number value.
- **setChannelKey(const char \*thingSpeakChannelKey)** - Adds the channel Write API Key.  This should be a 16 character alphanumeric string.
- **setThingSpeakParams(const char \*MQTTKey, const char \*channelID, const char \*channelKey)** - Sets all 3 ThingSpeak parameters at once.

Within the loop, this functions can then format and send out data:

- **mqttThingSpeak()** - Publishes data to ThingSpeak.  Returns true if successful.

This new convenience functions also appears:

- **logDataAndSend()** - Logs data and sends results to the EnviroDIY/WikiWatershed data portal.  This must be the entire content of the loop function.
