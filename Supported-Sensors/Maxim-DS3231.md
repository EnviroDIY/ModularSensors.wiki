## [Maxim DS3231](https://www.maximintegrated.com/en/products/digital/real-time-clocks/DS3231.html) Real Time Clock

The I2C [Maxim DS3231](https://www.maximintegrated.com/en/products/digital/real-time-clocks/DS3231.html) real time clock (RTC) is absolutely required for time-keeping on all AVR boards.  This library also makes use of it for its on-board temperature sensor.  The DS3231 requires a 3.3V power supply.

The only argument for the constructor is the number of readings to average, as the RTC requires constant power and is connected via I2C:

```cpp
#include <sensors/MaximDS3231.h>
// Create and return the DS3231 sensor object
MaximDS3231 ds3231(measurementsToAverage);
```

The only available variables is:  (UUID and customVarCode are optional; UUID must always be listed first.)

```cpp
// Create the temperature variable object for the DS3231 and return a variable-type pointer to it
MaximDS3231_Temp(&ds3231, "UUID", "customVarCode");  // Temperature in °C
//  Resolution is 0.25°C
//  Accuracy is ±3°C
//  Range is 0°C to +70°C
```



### Pastable Code

Copy and paste this into your program above the setup function:

```cpp
// ==========================================================================
//    Maxim DS3231 RTC (Real Time Clock)
// ==========================================================================
#include <sensors/MaximDS3231.h>
// Create and return the DS3231 sensor object
MaximDS3231 ds3231(1);

```
