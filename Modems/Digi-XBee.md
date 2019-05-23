## Digi XBee's

- NOTE:  This library does _NOT_ directly support the ZigBee, 900mHZ, or any other radio-based XBee's.  It is for the cellular and WiFi Bee's only.

The constructor follows the typical modem pattern:

### [XBee Wifi S6B](https://www.digi.com/products/embedded-systems/rf-modules/2-4-ghz-modules/xbee-wi-fi)


```cpp
#include <modems/DigiXBeeWifi.h>
const long modemBaud = 9600;  // All XBee's use 9600 by default
DigiXBeeWifi modemXBWF(&modemSerial,
                       modemVccPin, modemStatusPin, useCTSforStatus,
                       modemResetPin, modemSleepRqPin,
                       wifiId, wifiPwd);
// Create an extra reference to the modem by a generic name (not necessary)
DigiXBeeWifi modem = modemXBWF;
```

### [XBee Cellular](https://www.digi.com/products/embedded-systems/cellular-modems)

- This can be used for _all_ cellular modems!
- NOTE:  The u-blox based Digi XBee's (3G global and LTE-M global) may be more stable used in bypass mode (below).  The Telit based Digi XBees (LTE Cat1) can only use this mode.

```cpp
#include <modems/DigiXBeeCellularTransparent.h>
const long modemBaud = 9600;  // All XBee's use 9600 by default
DigiXBeeCellularTransparent modemXBCT(&modemSerial,
                                      modemVccPin, modemStatusPin, useCTSforStatus,
                                      modemResetPin, modemSleepRqPin,
                                      apn);
// Create an extra reference to the modem by a generic name (not necessary)
DigiXBeeCellularTransparent modem = modemXBCT;
```


### [Digi XBee3® Cellular LTE-M/NB-IoT](https://www.digi.com/products/embedded-systems/cellular-modems/xbee3-cellular-lte-m-nb-iot)

- NOTE:  Digi strongly recommends against this, but it actually seems to be more stable in our tests.  YMMV.

```cpp
#include <modems/DigiXBeeLTEBypass.h>
const long modemBaud = 9600;  // All XBee's use 9600 by default
DigiXBeeLTEBypass modemXBLTEB(&modemSerial,
                              modemVccPin, modemStatusPin, useCTSforStatus,
                              modemResetPin, modemSleepRqPin,
                              apn);
// Create an extra reference to the modem by a generic name (not necessary)
DigiXBeeLTEBypass modem = modemXBLTEB;
```



### [Digi XBee® Cellular 3G ](https://www.digi.com/products/embedded-systems/cellular-modems/digi-xbee-cellular-3g)

- NOTE:  Digi strongly recommends against this, but it actually seems to be more stable in our tests.  YMMV.

```cpp
#include <modems/DigiXBee3GBypass.h>
const long modemBaud = 9600;  // All XBee's use 9600 by default
DigiXBeeLTEBypass modemXB3GB(&modemSerial,
                             modemVccPin, modemStatusPin, useCTSforStatus,
                             modemResetPin, modemSleepRqPin,
                             apn);
// Create an extra reference to the modem by a generic name (not necessary)
DigiXBee3GBypass modem = modemXB3GB;
```
