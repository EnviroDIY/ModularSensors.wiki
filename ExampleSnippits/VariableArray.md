

### <a name="ArrayExamples"></a>VariableArray Examples:

To use the VariableArray module, you must first create the array of pointers.  This should be done outside of the setup() or loop() functions.  Remember that for measured variables you must first create a new sensor instance and then one or more new variable instances for that sensor (depending on how many values it can return.)  The sensor functions for sensors within a variable array take advantage of all of the timestamps and status bits within the sensor object to minimize the amount of time that all sensors are powered and the processor is awake.  That is, the first sensor to be warmed up will be set up or activated first; the first sensor to stabilize will be asked for values first.  All calculations for any calculated variables happen after all the sensor updating has finished.  The order of the variables within the array should not matter, though for code readability, I strongly suggest putting all the variables attached to a single sensor next to each other in the array.  When creating a logger, the order of variables in the array determines the order the values will be written to the data file.

The asterisk must be put in front of the variable name to indicate that it is a pointer to your variable object.  With many variables, it is easier to create the object and the pointer to it all at once in the variable array.  This can be done using the "new" keyword like so:

```cpp
// Create new variable objects in an array named "variableList" using the "new" keyword
// UUID's and customVarCodes are optional
Variable \*variableList[] = {
    new Sensor1_Variable1(&parentSensor1, "UUID", "customVarCode1"),
    new Sensor1_Variable2(&parentSensor1, "UUID", "customVarCode2"),
    ...
    new SensorX_VariableX(&parentSensorX, "UUID", "customVarCodeX")
};
// Count the number of variables in the array (you can count them manually, too)
int variableCount = sizeof(variableList) / sizeof(variableList[0]);
// Create the VariableArray object
#include <VariableArray.h>
VariableArray myVarArray(variableCount, variableList);
```

You can also create and name variable pointer objects outside of the array and then reference those pointers inside of the array like so:

```cpp
// Create measured variable objects and return pointers to them
// NOTE:  We are actually creating subclasses of variables here (tied to particular
// sensors) but returning pointers to the variable superclass as required for
// the variable array.
Variable *var1 = new sensor1_var1(&parentSensor1, "UUID", "customVarCode1");
Variable *var2 = new sensor1_var2(&parentSensor1, "UUID", "customVarCode1");
Variable *var3 = new sensor2_var1(&parentSensor2, "UUID", "customVarCode1");

// Create a calculated measured variable object and return a pointer to it
float calculationFunction(void)
{
    return var1->getValue() + 10;
}
Variable *calcVar4 = new Variable(calculationFunction, "varName",
                                  "varUnit", varResolution,
                                  "UUID", "varCode");

// Continue creating variables..
Variable *varX = new sensorX_varX(&parentSensorX, "UUID", "customVarCodeX");

// Put the already created variable type pointers into an array
Variable \*variableList[] = {
    var1,
    var2,
    var3,
    var4,
    ...
    varX
};
// Count the number of variables in the array (you can count them manually, too)
int variableCount = sizeof(variableList) / sizeof(variableList[0]);
// Create the VariableArray object
#include <VariableArray.h>
VariableArray myVarArray(variableCount, variableList);
```

Creating the variable pointers outside of the array is particularly helpful when you want to reference the same variables in multiple arrays or you want to do any post measurement calculations on the variables.

Once you have created the array of pointers, you can initialize the VariableArray module and setup all of the variables and their parent sensors at once in the setup function:

```cpp
// Set up all the sensors
myVarArray.setupSensors();
```

You can then get values or variable names for all of the sensors within the loop with calls like:

```cpp
// Update all sensor values
myVarArray.completeUpdate();
// Print the data to the screen
myVarArray.printSensorData();
```