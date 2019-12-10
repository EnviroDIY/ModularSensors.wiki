## [Sodaq GPRSBee](https://support.sodaq.com/sodaq-one/gprsbee-5/)

This constructor is for the Sodaq GPRSBee **R6 and higher**.  This board is based on the [SIMCom SIM800H](https://simcom.ee/modules/gsm-gprs/sim800/), but adds an extra transistor to the PWR_KEY so it is turned on and off in a different way.  For earlier Sodaq GPRSBee's, use the standard SIM800 [constructor](https://github.com/EnviroDIY/ModularSensors/wiki/SIM800).

The modem constructor follows the typical modem pattern, except that the Sodaq GPRSBee's do not expose the SIM800's reset pin or its sleep request (PWRKEY) pin.  The SIM800H's PWRKEY is always held at the inverse of the main power.  It cannot be controlled.  Thus the GPRSBeeR6 can only be "put to sleep" by cutting the power to the SIM800H.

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
____

### Pin Numbers for connecting a Sodaq GPRSBee **R6 and higher** to a Mayfly

This only applies to a GPRSBeeR4 or lower, which is based on a SIM900.

```cpp
const int8_t modemVccPin = -1;      // MCU pin controlling modem power
const int8_t vRefPin = -1           // MCU pin controlling voltage reference for modem communication
const int8_t modemStatusPin = 19;   // MCU pin used to read modem status
const int8_t modemLEDPin = redLED;  // MCU pin connected an LED to show modem status
```

- Power (Vcc) to the SIM800H in the GPRSBee is controlled by bee pin 9 which is connected to Mayfly pin 23.  Note: SJ1 on the GPRSBee must be set to "pin 9" (the default).
- The reference voltage for modem communcation is set by bee pin 1.  On the Mayfly this is always set to 3.3V and cannot be controlled.
- The SIM800H's STATUS pin is connected to Bee socket pin 12 which is connected to Mayfly pin 19.
- I like to use the red LED to show the bee wake/sleep in addition to the GPRSBee's LED (which is connected to the SIM800H's NETLIGHT).
