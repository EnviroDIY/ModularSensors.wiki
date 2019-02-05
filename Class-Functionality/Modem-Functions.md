## Functions for a LoggerModem

A loggerModem serves two functions:  First, it communicates with the internet via WiFi or cellular service and sends data to remote services.  Second, it acts as a sensor which can return the strength of the WiFi or cellular connection.

A loggerModem object has power and status pins, and communicates on an Arduiono stream with a combination of a [TinyGsm](https://github.com/EnviroDIY/TinyGSM) modem instance and a TCP Client (generally through TinyGSM).  For modems that support it, functions can be created and used to put the board into deep sleep/powered down mode and to wake it back up.  The TinyGSM library supports quite a number of different modem chips.  See [TinyGSM's documentation](https://github.com/vshymanskyy/TinyGSM/blob/master/README.md) for a more details about of all of the chip variants and modules that are supported.

Before setting up the TinyGSM modem, use a pre-processor define statement to select your modem chip type.  _This define statement must be above the include statement for the TinyGSM modem library._
- ```#define TINY_GSM_MODEM_SIM900``` - for a SIMCom SIM900 Quad-band GSM/GPRS module, or variant thereof (including older rev4 [Sodaq GPRSBees](https://shop.sodaq.com/en/gprsbee.html))
- ```#define TINY_GSM_MODEM_SIM800``` - for a SIMCom SIM800 Quad-band GSM/GPRS module or variant thereof (including current rev6 [Sodaq GPRSBees](https://shop.sodaq.com/en/gprsbee.html))
- ```#define TINY_GSM_MODEM_SIM808``` - for a SIMCom SIM808 Quad-band GSM/GPRS/GPS module
- ```#define TINY_GSM_MODEM_SIM868``` - for a SIMCom SIM868 Quad-Band GSM/GPRS/GNSS module
- ```#define TINY_GSM_MODEM_UBLOX``` - for most u-blox cellular modems (LEON-G100, LISA-U2xx, SARA-G3xx, SARA-U2xx, TOBY-L2xx, LARA-R2xx, MPCI-L2xx, or a Digi 3G or LTE-M XBee running in bypass mode)
- ```#define TINY_GSM_MODEM_M95``` - for an [Quectel M95](https://www.quectel.com/product/m95.htm) Quad-band GSM/GPRS module
- ```#define TINY_GSM_MODEM_BG96``` - for an [Quectel BG96](https://www.quectel.com/product/bg96.htm) LTE Cat M1/Cat NB1/EGPRS module
- ```#define TINY_GSM_MODEM_A6``` - for an [AI-Thinker A6](http://wiki.ai-thinker.com/gprs) GSM/GPRS module
- ```#define TINY_GSM_MODEM_A7``` - for an AI-Thinker A7 GSM/GPRS module
- ```#define TINY_GSM_MODEM_M590``` - for a [Neoway](http://www.neoway.com/) M590 GSM/GPRS module
- ```#define TINY_GSM_MODEM_MC60``` - for a [Quectel MC60](https://www.quectel.com/product/mc60.htm) quad-band full-featured GSM/GPRS module
- ```#define TINY_GSM_MODEM_MC60E``` - for a [Quectel MC60E](https://www.quectel.com/product/mc60E.htm) quad-band full-featured GSM/GPRS/GNSS module with Bluetooth
- ```#define TINY_GSM_MODEM_ESP8266``` - for an [Espressif ESP8266](https://www.espressif.com/en/products/hardware/esp8266ex/overview) WiFi module using the _default AT command firmware_
- ```#define TINY_GSM_MODEM_XBEE``` - for Digi brand WiFi or Cellular [XBee](https://www.digi.com/products/tag/xbee)'s running in transparent (default) mode

_Below_ the modem definition, include TinyGSM.  Then set up a serial port and create a TinyGSM modem and client.  Please see the section "[Notes on Arduino Streams and Software Serial](https://github.com/EnviroDIY/ModularSensors/wiki/Arduino-Streams)" for more information about what streams can be used along with this library.  _Remember to begin the serial port in the "setup" function._
```cpp
// Include TinyGSM for the modem
// This include must be included below the define of the modem name!
#include <TinyGsmClient.h>

// Create a reference to the serial port for the modem
HardwareSerial &modemSerial = Serial1;  // Use hardware serial if possible

// Create a variable for the modem baud rate - this will be used in the begin function for the port
const long ModemBaud = 9600;

// Create a new TinyGSM modem to run on that serial port and return a pointer to it
TinyGsm *tinyModem = new TinyGsm(modemSerial);

// Create a new TCP client on that modem and return a pointer to it
TinyGsmClient *tinyClient = new TinyGsmClient(*tinyModem);

```

You must create the functions that will be used to wake the modem from deep sleep/powered down mode and to put it back to sleep.  Most cellular and wifi chips have a pin that can be held either high or low or an AT command that can be used to put them into deep sleep and then wake them.  The exact commands and timing vary by both chip and completed board, so you need to provide exactly what function should be used for your modem.  The function can have any content, including setting and reading pins or sending AT commands, but it must take no arguments and return a boolean indicating its success (or simply return "true").  The wake/sleep function should NOT include turning the power pin on and off and should also not included any waiting for the status pin to come on.  The library already handles both of those functions.  Remember, if you use any pins in the wake or sleep functions, those pins must have the proper pin mode and initial pin state set in the setup() function (ie ```pinMode(#, OUTPUT);```).

For a standard SIM800, the PWRKEY pin must be pulled LOW for > 1 sec to turn the chip on and pull LOW again for between 1 and 3.3 seconds to turn it off.  A single function then could be written for both wake and sleep:  (NOTE:  Sodaq's GPRSBee rev6 does NOT use this method.)
```cpp
bool wakeSleepFxn(void)
{
    digitalWrite(modemSleepRqPin, LOW);
    delay(1100);  // >1s
    digitalWrite(modemSleepRqPin, HIGH);
    return true;
}
```

If your modem doesn't support sleep or you don't want to use it, you can create a function that only returns true:
```cpp
bool wakeSleepFxn(void){ return true; }
```

The programs in the examples folder show wake and sleep methods for XBee's, u-blox break-outs, and ESP8266 break-outs.

With the wake and sleep functions set, you can create the loggerModem instance with one of two constructors, depending on whether the modem is cellular or WiFi:
```cpp
// Create the loggerModem instance
#include <LoggerModem.h>
// A "loggerModem" is a combination of a TinyGSM Modem, a Client, and functions for wake and sleep
loggerModem modem(modemVccPin, modemStatusPin, modemStatusLevel, modemWakeFxn, modemSleepFxn, tinyModem, tinyClient, apn);  // for cellular modems
// loggerModem modem(modemVccPin, modemStatusPin, modemStatusLevel, modemWakeFxn, modemSleepFxn, tinyModem, tinyClient, wifiId, wifiPwd);  // for WiFi modems
```

- The **vcc33Pin** is the pin that controls whether or not the modem itself is powered.  Use -1 if your modem is always receiving power or if you want to control modem power independently.  (And make sure that you really do power your modem!)
    - NOTE:  _Many_ modem chips require more power than the 0.5A that most Arduino-style boards can provide!  The power draw is particularly high during network connection and sending.  Some chips require up to 2.5A.  _Know your modem chip's specs!_  If it requires more power than your main control board can provide, ensure that the modem has an alternate battery connection or power source!
    - ALSO NOTE:  Generally speaking, do **NOT** use the same power pin for your modem as your sensors.  In nearly all cases, you will want your modem to be powered when your other sensors are not.
- The **modemStatusPin** is the pin that indicates whether the modem is turned on and it is clear to send data.  If you use -1, the modem is assumed to be ready as soon as the wake function finishes and stay ready until modemSleepPowerDown is run.
- The **modemStatusLevel** is the level (HIGH or LOW) which the status pin will be at when the modem is _awake_.
- The wake and sleep functions are the ones created for the modem.
- The passwords and APN's are those needed for your cellular network.  NOTE:  Only WPA wifi security is supported.

Once the modem has been set up, it has all the functions of sensor object.  These additional functions are available:

- **modemPowerUp()** - Turns the modem on.  No return.
- **modemSleepPowerDown()** - Runs the sleep function, waits for the status indicator to go off, then powers the modem down.  Returns true if successful.
- **connectInternet(uint32_t waitTime_ms = 50000L)** - Connects to the internet via WiFi or cellular network.  Returns true if connection is successful.  Decrease the wait time to save power.
- **disconnectInternet()** - Disconnects from the network, if applicable.
- **getNISTTime()** - Returns the current Unix time stamp (_in UTC_) from NIST via the TIME protocol (rfc868).

The internal TinyGSM modem and Client objects are also accessible within the loggerModem as \_tinyModem and \_tinyClient and retain all the functions of a TinyGSM modem and Arduino Client, respectively.

As mentioned above, the cellular modems themselves are also sensors with the following variables:  (Temperature may be added at some point in the future.)

```cpp
// Create the RSSI and signal strength variable objects for the modem and return
// variable-type pointers to them
Variable *modemRSSI = Modem_RSSI(&modem, "UUID", "customVarCode");  // Received Signal Strength Indication, in dB
Variable *modemSinalPct = Modem_SignalPercent(&modem, "UUID", "customVarCode");  // "Percent" signal strength
```

The major difference between a "modem" sensor and any other sensor is the power-up method.  The normal ```powerUp()``` and ```powerDown()``` functions used by every other sensor do not work, the modem will only go on with the ```modemPowerUp()``` function and off with the ```modemSleepPowerDown()``` function.  This special functionality is in place because it is assumed that you will want the modem to be on to connect to the internet and send out data, even after the power has been cut to other sensors.
