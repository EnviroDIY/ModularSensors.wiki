## Digi XBee's

- This library does _NOT_ directly support the ZigBee, 900mHZ, or any other radio-based XBee's.  It is for the cellular and WiFi Bee's only.
- You must set up your XBee to utilize sleep mode.  This set-up can be done either in the program setup function or by connecting the XBee to a computer via a UART dock and using Digi's free [XCTU](https://www.digi.com/products/xbee-rf-solutions/xctu-software/xctu) program.
    - To set up sleep in XCTU:
        - In "I/O Settings" -> "D8" select "Sleep Request [1]"  (This is the default.)
        - In "Sleep Commands" -> "Sleep Mode" select "Pin Sleep [1]"
        - For further power savings on cellular boards, in "Network" -> "Device Options" unset bit 1 to disable remote manager.  Set bit 3 to enable LTE PSM (Power Saving Mode) for LTE-M boards.  Note that for the purposes of this library, enabling LTE PSM will only save power if the modem is not put into deep sleep (that is, pin sleep is not used).
        - For further power savings on WiFi boards, in "Sleep Commands" -> "Sleep Options" unset bit 6 and set bit 9 for disconnected deep sleep.  (That is, put in a value of 200.)
    - To set up sleep in the program set-up function:
        ```cpp
        if (tinyModem->commandMode())
        {
            tinyModem->sendAT(GF("SM"),1);  // Pin sleep
            tinyModem->waitResponse();
            tinyModem->sendAT(GF("DO"),0);  // Disable remote manager
            tinyModem->waitResponse();
            tinyModem->sendAT(GF("SO"),0);  // For Cellular - disconnected sleep
            tinyModem->waitResponse();
            tinyModem->sendAT(GF("SO"),200);  // For WiFi - Disassociate from AP for Deep Sleep
            tinyModem->waitResponse();
            tinyModem->writeChanges();
            tinyModem->exitCommand();
        }
        ```
- Once they have been set up, on all Digi XBee's, the sleep_rq pin must be held LOW to keep the module on.  When that pin goes high, the module will turn off.  ie:
    ```cpp
    bool wakeFxn(void)
    {
        digitalWrite(modemSleepRqPin, LOW);
        return true;
    }
    bool sleepFxn(void)
    {
        digitalWrite(modemSleepRqPin, HIGH);
        return true;
    }
    ```
- The Digi 3G XBee and the LTE-M XBee3 are based on u-blox chips (SARA U201 and SARA R410M) and can be used as such in bypass mode.  There's no particular advantage to this, though.



### Pastable Code

Copy and paste this into your program above the setup function:

```cpp
// ==========================================================================
//    Modem/Internet connection options
// ==========================================================================

// Select your modem chip
#define TINY_GSM_MODEM_XBEE  // Select for Digi brand WiFi or Cellular XBee's
#define TINY_GSM_YIELD() { delay(1); }  // Because of the XBee's slow communication speed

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
// After enabling pin sleep, the sleep request pin is held LOW to keep the XBee on
// Enable pin sleep in the setup function or using XCTU prior to connecting the XBee
bool sleepFxn(void)
{
    if (modemSleepRqPin >= 0)  // Don't go to sleep if there's not a wake pin!
    {
        digitalWrite(modemSleepRqPin, HIGH);
        digitalWrite(redLED, LOW);
        return true;
    }
    else return true;
}
bool wakeFxn(void)
{
    if (modemVccPin >= 0)  // Turns on when power is applied
        return true;
    else if (modemSleepRqPin >= 0)
    {
        digitalWrite(modemSleepRqPin, LOW);
        digitalWrite(redLED, HIGH);  // Because the XBee doesn't have any lights
        return true;
    }
    else return true;
}

// And we still need the connection information for the network
const char *apn = "xxxxx";  // The APN for the gprs connection, unnecessary for WiFi
const char *wifiId = "xxxxx";  // The WiFi access point, unnecessary for gprs
const char *wifiPwd = "xxxxx";  // The password for connecting to WiFi, unnecessary for gprs

// Create the loggerModem instance
#include <LoggerModem.h>
// A "loggerModem" is a combination of a TinyGSM Modem, a Client, and functions for wake and sleep
loggerModem modem(modemVccPin, modemStatusPin, modemStatusLevel, wakeFxn, sleepFxn, tinyModem, tinyClient, wifiId, wifiPwd);
// loggerModem modem(modemVccPin, modemStatusPin, modemStatusLevel, wakeFxn, sleepFxn, tinyModem, tinyClient, apn);
```
