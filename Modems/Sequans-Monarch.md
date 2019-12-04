## [Sequans Monarch VZM20Q](https://www.sequans.com/products-solutions/streamlitelte/monarch-lte-platform/ezlinklte-vzm20q/)

The Sequans Monarch [VZM20Q](https://www.sequans.com/products-solutions/streamlitelte/monarch-lte-platform/ezlinklte-vzm20q/) is another LTE CatM1 chip.  It's available in "bee" format from  [Nimbelink](https://nimbelink.com/products/4g-lte-m-verizon-sequans/).

The modem constructor follows the typical modem pattern:

```cpp
// For the Nimbelink LTE-M Verizon/Sequans or other boards based on the Sequans Monarch series
#include <modems/SequansMonarch.h>
const long modemBaud = 921600;  // Default baud rate of SVZM20 is 921600
// NOTE:  This baud rate is much too fast for many Arduinos!  The module should
// be programmed to a slower baud rate or set to auto-baud using the AT+IPR command.
SequansMonarch modemSVZM(&modemSerial,
                         modemVccPin, modemStatusPin,
                         modemResetPin, modemSleepRqPin,
                         apn);
// Create an extra reference to the modem by a generic name (not necessary)
SequansMonarch modem = modemSVZM;
```
____


### Connecting a BG96 to a Mayfly

To my knowledge, there are not any Sequans modules available that can directly connect to a Mayfly.  Although the Nimbelink board linked above would fit the pyhsical XBee footprint on the Mayfly, it will _not_ work without some additional interface or other modifications.  The power supply on the Mayfly is insufficient, the voltage reference is not implemented on the Mayfly, and the Nimbelink board requires 3 extra ground pins that aren't available on the Mayfly.
