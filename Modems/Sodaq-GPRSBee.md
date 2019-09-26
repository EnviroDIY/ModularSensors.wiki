## [Sodaq GPRSBee](https://support.sodaq.com/sodaq-one/gprsbee-5/)

This constructor is for the Sodaq GPRSBee **R6 and higher**.  This board is based on the [SIMCom SIM800H](https://simcom.ee/modules/gsm-gprs/sim800/), but adds an extra transistor to the PWR_KEY so it is turned on and off in a different way.  For earlier Sodaq GPRSBee's, use the standard SIM800 [constructor](https://github.com/EnviroDIY/ModularSensors/wiki/SIM800).

The modem constructor follows the typical modem pattern, except that the Sodaq GPRSBee's do not expose the SIM800's reset pin or its sleep request pin.

**IMPORTANT NOTE:  The power pin of the GPRSBee R6 and R7 is wired to the XBee socket pin usually used as the sleep request pin!!**  *The XBee socket pin usually used for Vin (pin 1) is used for communication reference voltage only on the GPRSBee!*

If you are capable of controlling the voltage reference pin (Bee socket pin 1) of the GPRSBee, you must set that pin using the function ```setVRefPin(int8_t vRefPin)```.

```cpp
#include <modems/Sodaq2GBeeR6.h>
const long modemBaud = 9600;  //  SIM800 does auto-bauding by default
Sodaq2GBeeR6 modem2GB(&modemSerial,
                      modemVccPin, modemStatusPin,
                      apn);
// Create an extra reference to the modem by a generic name (not necessary)
Sodaq2GBeeR6 modem = modem2GB;
```
