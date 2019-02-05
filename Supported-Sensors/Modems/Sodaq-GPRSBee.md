## Sodaq GPRSBee's
- These are SIM900 or SIM800 based boards, depending on the revision.
- The Sodaq GPRSBee rev4 acts like a "standard" SIM800 and is woken and put to sleep with a 1 second low pulse. ie:
```cpp
bool wakeSleepFxn(void)
{
    digitalWrite(modemSleepRqPin, LOW);
    delay(1100);  // >1s
    digitalWrite(modemSleepRqPin, HIGH);
    return true;
}
```
- The Sodaq GPRSBee rev6 breaks the pins out differently.  The DTR/sleep_rq pin must be held high to keep the module on.  ie:
    ```cpp
    bool modemWakeFxn(void)
    {
        digitalWrite(modemSleepRqPin, HIGH);
        return true;
    }
    bool modemSleepFxn(void)
    {
        digitalWrite(modemSleepRqPin, LOW);
        return true;
    }
    ```
- To start the modem you will need to power the logger board off, connect the battery to the logger board, and finally attach the modem to the logger board.  Then you may power the board and run your sketch. We have found that attaching a GPRSBee modem to power in a different sequence results in the modem reporting zero signal strength.
