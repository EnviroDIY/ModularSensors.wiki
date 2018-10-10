## Code Suggestions for Special Cases

If you would like to do other things within the loop function, you should access the component logging functions individually instead of using the short-cut functions.  In this case, here are some guidelines for writing a loop function:

- If you want to log on an even interval, use ```if (checkInterval())``` or ```if (checkMarkedInterval())``` to verify that the current or marked time is an even interval of the logging interval..
- Call the ```markTime()``` function before printing/sending/saving any data that you want associate with a timestamp.
- Power up all of your sensors with ```sensorsPowerUp()```.
- Wake up all your sensors with ```sensorsWake()```.
- Update the values all the sensors in your VariableArray together with ```updateAllSensors()```.
- Immediately after running ```updateAllSensors()```, put sensors to sleep to save power with ```sensorsSleep()```.
- Power down all of your sensors with ```sensorsPowerDown()```.
- Do a full update loop of all sensors, including powering them with ```completeUpdate()```.  (This combines the previous 5 functions.)
- After updating the sensors, then call any functions you want to send/print/save data.
- Finish by putting the logger back to sleep, if desired, with ```systemSleep()```.

The [double_logger example program](https://github.com/EnviroDIY/ModularSensors/tree/master/examples/double_logger) demonstrates using a custom loop function in order to log two different groups of sensors at different logging intervals.  The [data_saving example program](https://github.com/EnviroDIY/ModularSensors/tree/master/examples/data_saving) shows using a custom loop in order to save cellular data by saving data from many variables on the SD card, but only sending a portion of the data to the EnviroDIY data portal.
