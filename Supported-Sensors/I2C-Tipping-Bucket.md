## [External I2C Rain Tipping Bucket Counter](https://github.com/EnviroDIY/TippingBucketRainCounter)
This module is for use with a simple external I2C tipping bucket counter.  This is *NOT* for direct counting of tips using an interrupt on the main processor.  The construction and programming of the tipping bucket counter is documented in the GitHub link above.  It is assumed that the processor of the tip counter takes care of its own power management.

All constructor arguments are optional, but the first argument is for the I2C address of the tip counter (if not 0x08) and the second is for the depth of rain (in mm) per tip event (if not 0.2mm).  Most metric tipping buckets are calibrated to have 1 tip per 0.2mm of rain.  Most English tipping buckets are calibrated to have 1 tip per 0.01" of rain, which is 0.254mm.  Note that you cannot input a number of measurements to average because averaging does not make sense with this kind of counted variable.

```cpp
#include <sensors/RainCounterI2C.h>
// Create and return the rain counter sensor object
RainCounterI2C tip(RainCounterI2CAddress, depthPerTipEvent);
```

The two available variables are:  (UUID and customVarCode are optional; UUID must always be listed first.)

```cpp
// Create the tips and rain depth variable objects for the rain counter and return variable-type pointers to them
Variable *rainTips = new RainCounterI2C_Tips(&tip, "UUID", "customVarCode");  // raw count of tips
Variable *rainDepth = new RainCounterI2C_Depth(&tip, "UUID", "customVarCode");  // rain depth in mm
// Range, accuracy, and resolution depend on the actual tipping bucket module
```



### Pastable Code

Copy and paste this into your program above the setup function:

```cpp

// ==========================================================================
//    External I2C Rain Tipping Bucket Counter
// ==========================================================================
#include <sensors/RainCounterI2C.h>
const uint8_t RainCounterI2CAddress = 0x08;  // I2C Address for external tip counter
const float depthPerTipEvent = 0.2;  // rain depth in mm per tip event
// Create and return the Rain Counter sensor object
RainCounterI2C tbi2c(RainCounterI2CAddress, depthPerTipEvent);

```
