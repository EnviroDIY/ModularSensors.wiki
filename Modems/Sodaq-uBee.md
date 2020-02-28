## [Sodaq UBee](https://support.sodaq.com/sodaq-one/ubee/)

There are several variants of the UBee available.  This library supports 2G [SARA G3xx], 3G [SARA Uxx] and LTE M1 [SARA R4xx], but _not_ NB IoT only [SARA N2xx].

For the 3G Global (u-blox SARA U201) or 2G (u-blox SARA G3) variants, use this constructor:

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
____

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

- It is also good practice to select which network you'll be connecting to based on your SIM card and signal availability.  This should be added to the setup function of your program:

```cpp
    // Extra modem set-up
    Serial.println(F("Waking modem and setting Cellular Carrier Options..."));
    modem.modemWake(); // NOTE:  This will also set up the modem
    // Turn off the cellular radio while making network changes
    modem.gsmModem.sendAT(GF("+CFUN"), 0);
    modem.waitResponse();
    // Mobile Network Operator Profile - 0 = SW default
    //                                 - 1 = SIM ICCID selected
    //                                 - 2: ATT
    //                                 - 6: China Telecom
    //                                 - 100: Standard Europe
    //                                 - 4: Telstra
    //                                 - 5: T-Mobile US
    //                                 - 19: Vodafone
    //                                 - 3: Verizon
    //                                 - 31: Deutsche Telekom
    modem.gsmModem.sendAT(GF("+UMNOPROF="), 1);
    modem.gsmModem.waitResponse();
    // Selected network technology - 7: LTE Cat.M1
    //                             - 8: LTE Cat.NB1
    // Fallback network technology - 7: LTE Cat.M1
    //                              - 8: LTE Cat.NB1
    // NOTE:  As of 2020 in the USA, AT&T and Verizon only use LTE-M
    // T-Mobile uses NB-IOT
    modem.gsmModem.sendAT(GF("+URAT="), 7, ',', 8);
    modem.gsmModem.waitResponse();
    // Restart the module to apply changes
    modem.gsmModem.sendAT(GF("+CFUN=1,1"));
    modem.gsmModem.waitResponse(10000L);
```

NOTE:  This library doesn't currently support turning off the power supply to the R410M by setting UBee pin 1 low.  The library only supports controlling the power via the power-supply enable switch connected to UBee pin 9.  If you can control UBee pin 1 with your mcu, you should set it to be continuously HIGH.
____


Again, the NB IoT only board - based on the u-blox SARA N211 - is not supported.
____

### Pin Numbers for connecting Sodaq UBees to a Mayfly

This applies to _all_ Sodaq UBee's

```cpp
const int8_t modemVccPin = 23;      // MCU pin controlling modem power
const int8_t modemStatusPin = 19;   // MCU pin used to read modem status
const int8_t modemResetPin = -1;    // MCU pin connected to modem reset pin
const int8_t modemSleepRqPin = 20;  // MCU pin used for modem sleep/wake request
const int8_t modemLEDPin = redLED;  // MCU pin connected an LED to show modem status
```

- Power to the u-blox module is controlled by a switch connected to bee socket pin 9, which is Mayfly pin 23
    NOTE:  The power for the u-blox module is supplied by either a battery for 2/3G (U201/G3) modules or by bee socket pin 1 for LTE-M modules.  In the case of the LTE-M module where power comes from pin 1, it could also be cut by setting pin 1 low, but neither the Mayfly nor this library support it.
- The u-blox V_INT pin is connected to UBEE pin 12 which is connected to Mayfly pin 19.
- The UBee pin 5 is connected to the u-blox RESET_N, but this is not connected to any pin on the Mayfly.
- The u-blox PWR_ON pin (which controls deep sleep) is connected to UBee pin 16 which is connected to Mayfly pin 20.
- I like to use the red LED to show the bee wake/sleep in addition to the LED on the UBee itself.
