## [Sodaq UBee](https://support.sodaq.com/sodaq-one/ubee/)

There are several variants of the UBee available.  This library supports 2G, 3G and LTE M1, but not NB IoT only.

For the 3G Global (u-blox SARA U201) or 2G ( u-blox SARA G3) variants, use this constructor:

```cpp
// For the Sodaq UBee based on the 3G u-blox SARA U201
#include <modems/SodaqUBeeU201.h>
const long modemBaud = 9600;  //  SARA U2xx module does auto-bauding by default
SodaqUBeeU201 modemU201(&modemSerial,
                        modemVccPin, modemStatusPin,
                        modemResetPin, modemSleepRqPin,
                        apn);
// Create an extra reference to the modem by a generic name (not necessary)
SodaqUBeeU201 modem = modemU201;
```

For the LTE Cat M1 UBee (u-blox SARA R410M), use this constructor:

```cpp
// For the Sodaq UBee based on the 4G LTE-M u-blox SARA R410M
// #include <modems/SodaqUBeeR410M.h>
const long modemBaud = 115200;  // Default baud rate of the SARA R410M is 115200
// NOTE:  The SARA R410N DOES NOT save baud rate to non-volatile memory.  After
// every power loss, the module will return to the default baud rate of 115200.
// NOTE:  115200 is TOO FAST for an 8MHz Arduino.  This library attempts to
// compensate by sending a baud rate change command in the wake function.
// Because of this, 8MHz boards, LIKE THE MAYFLY, *MUST* use a HardwareSerial
// instance as modemSerial.
SodaqUBeeR410M modemR410(&modemSerial,
                         modemVccPin, modemStatusPin,
                         modemResetPin, modemSleepRqPin,
                         apn);
// Create an extra reference to the modem by a generic name (not necessary)
SodaqUBeeR410M modem = modemR410;
```


Again, the NB IoT only board - based on the u-blox SARA N211 - is not supported.
