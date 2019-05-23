## Functions for a LoggerModem Object:

A loggerModem serves two functions:  First, it communicates with the internet via WiFi or cellular service and sends data to remote services.  Second, it acts as a sensor which can return the strength of the WiFi or cellular connection and in some cases battery information and chip temperature.

A loggerModem object has power and status pins, and communicates on an Arduino stream with a combination of a [TinyGsm](https://github.com/EnviroDIY/TinyGSM) modem instance and a TCP Client (generally through TinyGSM).

### Functions Available for a Logger Object:

#### Setup and initialization functions:

The exact constructor is unique to each modem, but they generally take these arguments:
- The **vcc33Pin** is the pin that controls whether or not the modem itself is powered.  Use -1 if your modem is always receiving power or if you want to control modem power independently.  (And make sure that you really do power your modem!)
    - NOTE:  _Many_ modem chips require more power than the 0.5A that most Arduino-style boards can provide!  The power draw is particularly high during network connection and sending.  Some chips require up to 2.5A.  _Know your modem chip's specs!_  If it requires more power than your main control board can provide, ensure that the modem has an alternate battery connection or power source!
    - ALSO NOTE:  Generally speaking, do **NOT** use the same power pin for your modem as your sensors.  In nearly all cases, you will want your modem to be powered when your other sensors are not.
- The **modemStatusPin** is the pin that indicates whether the modem is turned on and it is clear to send data.  If you use -1, the modem is assumed to be ready as soon as the wake function finishes and stay ready until modemSleepPowerDown is run.
- The **modemResetPin** is the pin that will hard-reset the modem.  This is only used if the modem fails to communicate at all.  Use -1 if not connected.
- The **modemSleepRqPin** is the pin that can be set or pulsed to wake and sleep the modem.  Use -1 if not connected.


Once the modem has been set up, _it inherits all the functions of sensor object_.  These additional functions are available:

- **setModemLED(int8_t modemLEDPin)** - Sets a pin to use to show when the modem is on.  Generally this should be something attached to an LED and not the same LED that is being used to indicate logger status.
- **modemPowerUp()** - Turns the modem on.  No return.
- **modemSleepPowerDown()** - Runs the sleep function, waits for the status indicator to go off, then powers the modem down.  Returns true if successful.
- **connectInternet(uint32_t waitTime_ms = 50000L)** - Connects to the internet via WiFi or cellular network.  Returns true if connection is successful.  Decrease the wait time to save power.
- **disconnectInternet()** - Disconnects from the network, if applicable.
- **getNISTTime()** - Returns the current Unix time stamp (_in UTC_) from NIST via the TIME protocol (rfc868).
- **getModemSignalQuality(int16_t &rssi, int16_t &percent)** - Populates the values and returns true
- **getModemBatteryStats(uint8_t &chargeState, int8_t &percent, uint16_t &milliVolts)** - Populates the values and returns true
- **getModemTemperature(void)** - Returns the modem chip temperature, if applicable

The internal TinyGSM modem and Client objects are also accessible within the loggerModem as gsmModem and gsmClient and retain all the functions of a TinyGSM modem and Arduino Client, respectively.

As mentioned above, the cellular modems themselves are also sensors with the following variables:  (Temperature may be added at some point in the future.)

```cpp
// Create the RSSI and signal strength variable objects for the modem and return
// variable-type pointers to them
Variable *modemRSSI = Modem_RSSI(&modem, "UUID", "varCode");  // Received Signal Strength Indication, in dB
Variable *modemSignalPct = Modem_SignalPercent(&modem, "UUID", "varCode");  // "Percent" signal strength
Variable *modemBattCS = Modem_BatteryState(&modem, "UUID", "varCode");  // Battery charge status - a categorical variable, the exact meaning depends on the modem
Variable *modemBattPct = Modem_BatteryPercent(&modem, "UUID", "varCode");  // Battery "percent"
Variable *modemBattVolt = Modem_BatteryVoltage(&modem, "UUID", "varCode");  // Battery voltage in millivolts
Variable *modemTemp = Modem_Temp(&modem, "UUID", "varCode");  // Temperature in °C
```

The major difference between a "modem" sensor and any other sensor is the power-up method.  The normal ```powerUp()``` and ```powerDown()``` functions used by every other sensor do not work, the modem will only go on with the ```modemPowerUp()``` function and off with the ```modemSleepPowerDown()``` function.  This special functionality is in place because it is assumed that you will want the modem to be on to connect to the internet and send out data, even after the power has been cut to other sensors.
