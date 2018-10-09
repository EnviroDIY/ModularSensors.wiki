### <a name="Onboard"></a> Processor On-Board Sensors and MetaData

The processor can return the amount of RAM it has available and, for some boards, the battery voltage (EnviroDIY Mayfly, Sodaq Mbili, Ndogo, Autonomo, and One, Adafruit Feathers).  The version of the board is required as input (ie, for a EnviroDIY Mayfly: "v0.3" or "v0.4" or "v0.5").  Use a blank value (ie, "") for un-versioned boards.

The main constructor for the sensor object is:

```cpp
#include <sensors/ProcessorStats.h>
// Create and return the processor "sensor"
ProcessorStats mayfly(MFVersion, measurementsToAverage);
```

The two available variables are:  (UUID and customVarCode are optional; UUID must always be listed first.)

```cpp
// Create the battery voltage and free RAM variable objects for the Y504 and return variable-type pointers to them
Variable *mayflyBatt = new ProcessorStats_Batt(&mayfly, "UUID", "customVarCode");  // Current battery voltage in volts
//  Resolution is 0.005V (10 bit ADC)
//  Range is 0 to 5 V
Variable *mayflyRAM = new ProcessorStats_FreeRam(&mayfly, "UUID", "customVarCode");  // Amount of free RAM in bits
//  Resolution is 1 bit
//  Accuracy is 1 bit
//  Range is 0 to full RAM available on processor
```