## Adafruit Fona
- The 2G Fona is based on a SIM800 and uses a 2 second low pulse to turn on and off.
- The 3G Fona is not currently supported.




### Pastable Code

Copy and paste this into your program above the setup function:

```cpp
// ==========================================================================
//    Modem/Internet connection options
// ==========================================================================

// Select your modem chip
#define TINY_GSM_MODEM_SIM800  // Select for a SIM800, SIM900, or variant thereof

// Include TinyGSM for the modem
// This include must be included below the define of the modem name!
#include <TinyGsmClient.h>

 // Set the serial port for the modem - software serial can also be used.
HardwareSerial &ModemSerial = Serial1;

// Create a new TinyGSM modem to run on that serial port and return a pointer to it
TinyGsm *tinyModem = new TinyGsm(ModemSerial);

// Use this to create a modem if you want to spy on modem communication through
// a secondary Arduino stream.  Make sure you install the StreamDebugger library!
// https://github.com/vshymanskyy/StreamDebugger
// #include <StreamDebugger.h>
// StreamDebugger modemDebugger(Serial1, Serial);
// TinyGsm *tinyModem = new TinyGsm(modemDebugger);

// Create a new TCP client on that modem and return a pointer to it
TinyGsmClient *tinyClient = new TinyGsmClient(*tinyModem);

// Describe the physical pin connection of your modem to your board
const long ModemBaud = 9600;        // Communication speed of the modem
const int8_t modemVccPin = -2;      // MCU pin controlling modem power (-1 if not applicable)
const int8_t modemSleepRqPin = 23;  // MCU pin used for modem sleep/wake request (-1 if not applicable)
const int8_t modemStatusPin = 19;   // MCU pin used to read modem status (-1 if not applicable)
const bool modemStatusLevel = LOW;  // The level of the status pin when the module is active (HIGH or LOW)

// And create the wake and sleep methods for the modem
// These can be functions of any type and must return a boolean
bool wakeSleepFxn(void)
{
    digitalWrite(modemSleepRqPin, LOW);
    delay(1100);  // >1s
    digitalWrite(modemSleepRqPin, HIGH);
    return true;
}

// Create the loggerModem instance
#include <LoggerModem.h>
// A "loggerModem" is a combination of a TinyGSM Modem, a Client, and functions for wake and sleep
loggerModem modem(modemVccPin, modemStatusPin, modemStatusLevel, wakeSleepFxn, wakeSleepFxn, tinyModem, tinyClient, apn);
```
