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
____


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
____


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
____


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
____

### Pin Numbers for connecting Digi XBee's Directly to a Mayfly

This applies to _all_ Digi XBees and XBee3's when attached directly to the Mayfly's bee slot.

```cpp
const int8_t modemVccPin = -1;      // MCU pin controlling modem power
const bool useCTSforStatus = true;  // Flag to use the XBee CTS pin for status
const int8_t modemStatusPin = 19;   // MCU pin used to read modem status
const int8_t modemResetPin = -1;    // MCU pin connected to modem reset pin
const int8_t modemSleepRqPin = 23;  // MCU pin used for modem sleep/wake request
const int8_t modemLEDPin = redLED;  // MCU pin connected an LED to show modem status
```

- The Digi XBee gets power from pin 1; on a Mayfly this pin is always powered - the XBee cannot be powered down.
    - NOTE:  If using a cellular XBee or XBee3 directly with the Mayfly your Mayfly must be at least v0.5b, you must use SJ13 to connect the Bee directly to the LiPo, and you must always have a battery connected to provide enough power for the XBee to make a cellular connection.
    - NOTE 2:  If you turn off the Mayfly via its switch but leave the XBee connected as above, it will drain your battery very quickly.  Disconnect the battery if you turn off the Mayfly.
- The Digi XBee reports ON/SLEEP_N on pin 13, but this is not connected to a Mayfly pin.  Instead, use the XBee's CTS pin (pin 12) which is connected to Mayfly pin 19.
- XBee pin 5 is RESET_N but this is not connected to any pin on the Mayfly.
- XBee pin 9 is SLEEP_RQ which is connected to Mayfly pin 23.
- I like to use the red LED to show the bee wake/sleep since the Digi XBee's have no LEDs of their own.
____


### Pin Numbers for connecting Digi LTE XBee3's to a Mayfly via the LTE adapter board

```cpp
const int8_t modemVccPin = -1;       // MCU pin controlling modem power
const bool useCTSforStatus = false;  // Flag to use the XBee CTS pin for status
const int8_t modemStatusPin = 19;    // MCU pin used to read modem status
const int8_t modemResetPin = 20;     // MCU pin connected to modem reset pin
const int8_t modemSleepRqPin = 23;   // MCU pin used for modem sleep/wake request
const int8_t modemLEDPin = redLED;   // MCU pin connected an LED to show modem status
```

- The power is still not controllable unless you use both SJ7 on the Mayfly and SJ1 on the adapter.  Doing so, you could use pin A5 for modem Vcc.
- The LTE adapter connects ON/SLEEP_N on bee pin 13 to Mayfly pin 19 (unless you change this with adapter SJ2).
- XBee pin 5 is RESET_N which the adapter connects to Mayfly pin 20.
- XBee pin 9 is SLEEP_RQ which is connected still to Mayfly pin 23.
- I still like to use the red LED to show the bee wake/sleep in addition to the lights on the adapter.
