[//]: # ( @page digi_xbees Digi XBee's )
# Digi XBee's

All of the various cellular XBee's and XBee3's are supported by this library.
The wifi S6B is also supported.

Full documentation of the XBee parent class is available here:  https://envirodiy.github.io/ModularSensors/class_digi_x_bee.html

**NOTE:**  This library does _NOT_ directly support the ZigBee, 900mHZ, or any other radio-based XBee's.  It is for the cellular and WiFi Bee's only.

[//]: # ( @tableofcontents )

[//]: # ( Start GitHub Only )
- [Digi XBee's](#digi-xbees)
  - [XBee Cellular](#xbee-cellular)
  - [Digi XBee3® Cellular LTE-M/NB-IoT](#digi-xbee3-cellular-lte-mnb-iot)
  - [Digi XBee® Cellular 3G](#digi-xbee-cellular-3g)
  - [XBee Wifi S6B](#xbee-wifi-s6b)
  - [Mayfly and Digi XBee Connections](#mayfly-and-digi-xbee-connections)
    - [Pin Numbers for connecting Digi XBee's Directly to a Mayfly](#pin-numbers-for-connecting-digi-xbees-directly-to-a-mayfly)
    - [Pin Numbers for connecting Digi LTE XBee3's to a Mayfly via the LTE adapter board](#pin-numbers-for-connecting-digi-lte-xbee3s-to-a-mayfly-via-the-lte-adapter-board)

[//]: # ( End GitHub Only )

[//]: # ( @section xbees_xbee_cellular_transparent XBee Cellular )
## [XBee Cellular](https://www.digi.com/products/embedded-systems/cellular-modems)

**_All_** Digi _cellular_ modems can be implented as a DigiXBeeCellularTransparent object - a subclass of DigiXBee and loggerModem.
The "transparent" refers to the Digi name for the operating mode of the module.
It is transparent in that data received by the module on the serial interface is output directly the connected client - the module becomes transparent allowing data to pass right through.

The power requirements for the cellular XBee's depend on the specific module.
The 3G module *must* have **2 amps** of power available.
Most of the others can get by with ~1amp (which is still 2x what a standard USB port of Arduino board can provide.)
The LTE-M module can just about almost get by on 500mA, but it definitely not ideal.

Example code for a transparent cellular XBee or XBee3 can be found in the [menu a la carte example](https://envirodiy.github.io/ModularSensors/menu_walkthrough.html#menu_xbee_cell_trans).

Full class documentation can be found here:  https://envirodiy.github.io/ModularSensors/class_digi_x_bee_l_t_e_bypass.html

**NOTE:**  The u-blox based Digi XBee's (3G global and LTE-M global) may be more stable used in bypass mode.  The Telit based Digi XBees (LTE Cat1 both Verizon and AT&T) can only use this mode.
____

[//]: # ( @section xbees_lte_bypass Digi XBee3 Cellular LTE-M/NB-IoT )
## [Digi XBee3® Cellular LTE-M/NB-IoT](https://www.digi.com/products/embedded-systems/cellular-modems/xbee3-cellular-lte-m-nb-iot)

**WARNING:**  Digi strongly recommends against this, but it actually seems to be more stable in our tests.
Your milage may vary.

When operated in Digi's "bypass" mode, the u-blox SARA R410M based XBee3 can be implented as a DigiXBeeLTEBypass object - a subclass of DigiXBee and loggerModem.
Bypass refers to the fact that XBee3's main processor is bypassed - acting only as a pass-through to the u-blox cellular component.

This LTE-M module can just about almost get by with only 500mA power supplied, but it definitely not ideal.

Example code for a bypass LTE-M XBee3 can be found in the [menu a la carte example](https://envirodiy.github.io/ModularSensors/menu_walkthrough.html#menu_xbee_ltem_by).

Full class documentation can be found here:  https://envirodiy.github.io/ModularSensors/class_digi_x_bee_l_t_e_bypass.html

____

[//]: # ( @section xbees_3g_bypass Digi XBee Cellular 3G )
## [Digi XBee® Cellular 3G](https://www.digi.com/products/embedded-systems/cellular-modems/digi-xbee-cellular-3g)

**WARNING:**  Digi strongly recommends against this, but it actually seems to be more stable in our tests.
Your milage may vary.

When operated in Digi's "bypass" mode, the u-blox SARA U201 based 3G XBee with 2G fallback can be implented as a DigiXBee3GBypass object - a subclass of DigiXBee and loggerModem.
Bypass refers to the fact that XBee3's main processor is bypassed - acting only as a pass-through to the u-blox cellular component.

The 3G module *must* have **2 amps** of power available.


Example code for a bypass 3G XBee can be found in the [menu a la carte example](https://envirodiy.github.io/ModularSensors/menu_walkthrough.html#menu_digi_3gby).

Full class documentation can be found here:  https://envirodiy.github.io/ModularSensors/class_digi_x_bee3_g_bypass.html
____

[//]: # ( @section xbees_s6b XBee Wifi S6B )
## [XBee Wifi S6B](https://www.digi.com/products/embedded-systems/rf-modules/2-4-ghz-modules/xbee-wi-fi)

Digi's wifi XBee is implemented as a DigiXBeeWifi object - a subclass of DigiXBee and loggerModem.  The S6B is run in Digi's "transparent" mode.  The maxiumum power draw is ~300mA.

Example code for a wifi XBee can be found in the [menu a la carte example](https://envirodiy.github.io/ModularSensors/menu_walkthrough.html#menu_xbee_wifi).

Full class documentation can be found here: https://envirodiy.github.io/ModularSensors/class_digi_x_bee_wifi.html
____

[//]: # ( @section xbees_mayfly-and-digi-xbee-connections Mayfly and Digi XBee Connections )
## Mayfly and Digi XBee Connections

[//]: # ( @subsection xbees_raw_pins Pin Numbers for connecting Digi XBee's Directly to a Mayfly )
### Pin Numbers for connecting Digi XBee's Directly to a Mayfly

This applies to _all_ Digi XBees and XBee3's when attached directly to the Mayfly's bee slot.

```cpp
const int8_t modemVccPin = -1;      // MCU pin controlling modem power
const bool useCTSforStatus = true;  // Flag to use the XBee `CTS` pin for status
const int8_t modemStatusPin = 19;   // MCU pin used to read modem status
const int8_t modemResetPin = -1;    // MCU pin connected to modem reset pin
const int8_t modemSleepRqPin = 23;  // MCU pin used for modem sleep/wake request
const int8_t modemLEDPin = redLED;  // MCU pin connected an LED to show modem status
```

- The Digi XBee gets power from pin 1; on a Mayfly this pin is always powered - the XBee cannot be powered down.
    - NOTE:  If using a cellular XBee or XBee3 directly with the Mayfly your Mayfly must be at least v0.5b, you must use SJ13 to connect the Bee directly to the LiPo, and you must always have a battery connected to provide enough power for the XBee to make a cellular connection.
    - NOTE 2:  If you turn off the Mayfly via its switch but leave the XBee connected as above, it will drain your battery very quickly.  Disconnect the battery if you turn off the Mayfly.
- The Digi XBee reports ON/SLEEP_N on pin 13, but this is not connected to a Mayfly pin.  Instead, use the XBee's `CTS` pin (pin 12) which is connected to Mayfly pin 19.
- XBee pin 5 is `RESET_N` but this is not connected to any pin on the Mayfly.
- XBee pin 9 is SLEEP_RQ which is connected to Mayfly pin 23.
- I like to use the red LED to show the bee wake/sleep since the Digi XBee's have no LEDs of their own.
____

[//]: # ( @subsection xbees_adapter_pins Pin Numbers for connecting Digi LTE XBee3's to a Mayfly via the LTE adapter board )
### Pin Numbers for connecting Digi LTE XBee3's to a Mayfly via the LTE adapter board

```cpp
const int8_t modemVccPin = -1;       // MCU pin controlling modem power
const bool useCTSforStatus = false;  // Flag to use the XBee `CTS` pin for status
const int8_t modemStatusPin = 19;    // MCU pin used to read modem status
const int8_t modemResetPin = 20;     // MCU pin connected to modem reset pin
const int8_t modemSleepRqPin = 23;   // MCU pin used for modem sleep/wake request
const int8_t modemLEDPin = redLED;   // MCU pin connected an LED to show modem status
```

- The power is still not controllable unless you use both SJ7 on the Mayfly and SJ1 on the adapter.  Doing so, you could use pin A5 for modem Vcc.
- The LTE adapter connects ON/SLEEP_N on bee pin 13 to Mayfly pin 19 (unless you change this with adapter SJ2).
- XBee pin 5 is `RESET_N` which the adapter connects to Mayfly pin 20.
- XBee pin 9 is SLEEP_RQ which is connected still to Mayfly pin 23.
- I still like to use the red LED to show the bee wake/sleep in addition to the lights on the adapter.
