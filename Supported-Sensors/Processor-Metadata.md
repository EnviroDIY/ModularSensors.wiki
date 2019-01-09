## Processor On-Board Sensors and MetaData

The processor can return the number of "samples" it has taken, the amount of RAM it has available and, for some boards, the battery voltage (EnviroDIY Mayfly, Sodaq Mbili, Ndogo, Autonomo, and One, Adafruit Feathers).  The version of the board is required as input (ie, for a EnviroDIY Mayfly: "v0.3" or "v0.4" or "v0.5").  Use a blank value (ie, "") for un-versioned boards.  Please note that while you can opt to average more than one sample, it really makes no sense to do so for the processor.  The number of "samples" taken will increase by one for each time another processor "measurement" is taken so averaging multiple measurements from the processor will result in the number of samples increasing by more than one with each loop.

The main constructor for the sensor object is:

```cpp
#include <sensors/ProcessorStats.h>
// Create and return the main processor chip "sensor" - for general metadata
ProcessorStats mcuBoard(mcuBoardVersion);
```

The three available variables are:  (UUID and customVarCode are optional; UUID must always be listed first.)

```cpp
// Create the battery voltage and free RAM variable objects for the processor and return variable-type pointers to them
Variable *mcuBoardBatt = new ProcessorStats_Batt(&mcuBoard, "UUID", "customVarCode");  // Current battery voltage in volts
//  Resolution is 0.005V (10 bit ADC)
//  Range is 0 to 5 V
Variable *mcuBoardAvailableRAM = new ProcessorStats_FreeRam(&mcuBoard, "UUID", "customVarCode");  // Amount of free RAM in bits
//  Resolution is 1 bit
//  Accuracy is 1 bit
//  Range is 0 to full RAM available on processor
Variable *mcuBoardSampNo = new ProcessorStats_SampleNumber(&mcuBoard, "UUID", "customVarCode");  // Number of samples taken
```
