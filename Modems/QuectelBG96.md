## [Quectel BG96](https://www.quectel.com/product/bg96.htm)

The Quectel BG96 is another LTE CatM1/NB1 chip.  This same constructor should work for most boards based on this chip, including the [Dragino](https://www.dragino.com/products/nb-iot/item/132-nb-iot-bee.html) and [Nimbelink](https://nimbelink.com/products/4g-lte-m-global-quectel/) boards.

The modem constructor follows the typical modem pattern:

```cpp
// For the Dragino, Nimbelink or other boards based on the Quectel BG96
#include <modems/QuectelBG96.h>
const long modemBaud = 115200;  // Communication speed of the modem
QuectelBG96 modemBG96(&modemSerial,
                      modemVccPin, modemStatusPin,
                      modemResetPin, modemSleepRqPin,
                      apn);
// Create an extra reference to the modem by a generic name (not necessary)
QuectelBG96 modem = modemBG96;
```
