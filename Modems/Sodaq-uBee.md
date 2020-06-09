[//]: # ( @page ubee_page Sodaq UBee )
# Sodaq UBee

There are several variants of the [Sodaq UBee](https://support.sodaq.com/sodaq-one/ubee/) available.
This library supports 2G [SARA G3xx], 3G [SARA Uxx] and LTE M1 [SARA R4xx], but _not_ NB IoT only [SARA N2xx].

[//]: # ( @section ubee_2g 3G and 2G UBee's )
## 3G and 2G UBee's

The default baud rate for the SARA U201 is 9600.

Power draw is up to 2A.
The Sodaq UBee's provide extra battery sockets to supply the additional power.
These _MUST_ be used.

Example code for the 3G Global (u-blox SARA U201) or 2G (u-blox SARA G3) variants can be found in the [menu a la carte example](https://envirodiy.github.io/ModularSensors/menu_walkthrough.html#menu_ubeeu201).

Full class documentation can be found here:  https://envirodiy.github.io/ModularSensors/class_sodaq_u_bee_u201.html

[//]: # ( @section ubee_ltem LTE-M UBee's )
## LTE-M UBee's

The default baud rate for the SARA R410M is 115200.
It _DOES NOT_ save baud rate to non-volatile memory.
After every power loss, the module will return to the default baud rate of 115200.
This library attempts to compensate by sending a baud rate change command in the wake function.
Because of this, 8MHz boards, _LIKE THE MAYFLY_, *MUST* use a HardwareSerial instance as modemSerial.
This requirement does not exist for 16MHz (and faster) boards.
For those, any Stream instance may be used.

Power draw is just about 500mA.
A larger supply is preferred.

Example code for the LTE Cat M1 UBee (u-blox SARA R410M) variants can be found in the [menu a la carte example](https://envirodiy.github.io/ModularSensors/menu_walkthrough.html#menu_ubeer410).

Full class documentation can be found here:  https://envirodiy.github.io/ModularSensors/class_sodaq_u_bee_r410_m.html

It is also good practice to select which network you'll be connecting to based on your SIM card and signal availability.
Example code for this can also be found in the [menu a la carte example](https://envirodiy.github.io/ModularSensors/menu_walkthrough.html#setup_r4_carrrier).

NOTE:  This library doesn't currently support turning off the power supply to the R410M by setting UBee pin 1 low.
The library only supports controlling the power via the power-supply enable switch connected to UBee pin 9.
If you can control UBee pin 1 with your mcu, you should set it to be continuously `HIGH`.
____


Again, the NB IoT only board - based on the u-blox SARA N211 - is not supported.
____

[//]: # ( @section ubee_pins Pin Numbers for connecting Sodaq UBees to a Mayfly )
## Pin Numbers for connecting Sodaq UBees to a Mayfly

This applies to _all_ Sodaq UBee's

```cpp
const int8_t modemVccPin = 23;      // MCU pin controlling modem power
const int8_t modemStatusPin = 19;   // MCU pin used to read modem status
const int8_t modemResetPin = -1;    // MCU pin connected to modem reset pin
const int8_t modemSleepRqPin = 20;  // MCU pin used for modem sleep/wake request
const int8_t modemLEDPin = redLED;  // MCU pin connected an LED to show modem status
```

- Power to the u-blox module is controlled by a switch connected to bee socket pin 9, which is Mayfly pin 23
    NOTE:  The power for the u-blox module is supplied by either a battery for 2/3G (U201/G3) modules or by bee socket pin 1 for LTE-M modules.
In the case of the LTE-M module where power comes from pin 1, it could also be cut by setting pin 1 low, but neither the Mayfly nor this library support it.
- The u-blox `V_INT` pin is connected to UBEE pin 12 which is connected to Mayfly pin 19.
- The UBee pin 5 is connected to the u-blox `RESET_N`, but this is not connected to any pin on the Mayfly.
- The u-blox `PWR_ON` pin (which controls deep sleep) is connected to UBee pin 16 which is connected to Mayfly pin 20.
- I like to use the red LED to show the bee wake/sleep in addition to the LED on the UBee itself.
