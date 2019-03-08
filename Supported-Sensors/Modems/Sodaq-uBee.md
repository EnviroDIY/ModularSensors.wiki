## Sodaq uBee's
- These are u-blox based boards.
- The power to the cellular chip can be controlled by the DTR pin (Bee pin 9).  The chip turns on as soon as power is applied.  If powered continuously, the chip can also be turned on with a low pulse on the PWR_ON pin (Bee pin 16/RTS).
- The cellular chip can be put to sleep by either a low pulse on the PWR_ON pin (Bee pin 16/RTS) or by using the TinyGSM poweroff function (```tinyModem->poweroff()```).
- The CTS pin (Bee pin 12) indicates current modem status (on/off).

Example wake/sleep functions:

```cpp
bool modemWakeFxn(void)
{
    if (modemVccPin >= 0)  // Turns on when power is applied
        return true;
    else if (modemSleepRqPin >= 0)
    {
        digitalWrite(modemSleepRqPin, LOW);
        digitalWrite(redLED, HIGH);
        delay(200);  // 0.15-3.2s pulse for wake on SARA R4/N4
        // delayMicroseconds(65);  // 50-80µs pulse for wake on SARA/LISA U2/G2
        digitalWrite(modemSleepRqPin, HIGH);
        digitalWrite(redLED, LOW);
        return true;
    }
    else return true;
}
bool modemSleepFxn(void)
{
    if (modemVccPin < 0  && modemSleepRqPin < 0)
        return true;  // Don't turn it off if we can't turn it back on!
    else if (modemSleepRqPin < 0) return tinyModem->poweroff();
    else
    {
        digitalWrite(modemSleepRqPin, LOW);
        digitalWrite(redLED, HIGH);
        delay(1100);  // >1s pulse for power down
        digitalWrite(modemSleepRqPin, HIGH);
        digitalWrite(redLED, LOW);
        return true;
    }
}
```

In the setup() function:

```cpp
pinMode(modemSleepRqPin, OUTPUT);
digitalWrite(modemSleepRqPin, HIGH);
```
