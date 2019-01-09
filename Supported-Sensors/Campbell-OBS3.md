## [Campbell Scientific OBS-3+](https://www.campbellsci.com/obs-3plus)

The version of the OBS-3+ that this library supports sends out a simple analog signal between 0 and 2.5V.  (The 5V and 4-20mA versions are _not_ supported by this library.)  To convert the analog signal to a high resolution digital signal, the sensor must be attached to a [TI ADS1115](http://www.ti.com/product/ADS1115) 16-bit ADD converter.  (This module is built into the EnviroDIY Mayfly.)  The TI ADS1115 ADD communicates with the main processor via I2C.  In the majority of break-out boards, and on the Mayfly, the I2C address of the ADS1x15 is set as 0x48 by tying the address pin to ground.  Up to four of these ADD's be used by changing the address value by changing the connection of the address pin on the ADS1x15.  The ADS1x15 requires an input voltage of 2.0-5.5V, but this library assumes the ADS is powered with 3.3V.  The OBS-3 itself requires a 5-15V power supply, which can be turned off between measurements.  (It will actually run on power as low as 3.3V.)  The power supply is connected to the red wire, low range output comes from the blue wire, high range output comes from the white wire, and the black, green, and silver/unshielded wires should all be connected to ground.

The Arduino pin controlling power on/off, analog data pin _on the TI ADS1115_, and calibration values _in Volts_ for Ax^2 + Bx + C are required for the sensor constructor.  A custom variable code can be entered as a second argument in the variable constructors, and it is very strongly recommended that you use this otherwise it will be very difficult to determine which return is high and which is low range on the sensor.  If your ADD converter is not at the standard address of 0x48, you can enter its actual address as the third argument.  Do NOT forget that if you want to give a number of measurements to average, that comes _after_ the i2c address in the constructor!

Note that to access both the high and low range returns, two instances must be created, one at the low range return pin and one at the high pin.

The main constructor for the sensor object is (called once each for high and low range):

```cpp
#include <sensors/CampbellOBS3.h>
// Create and return the low-range sensor object
CampbellOBS3 osb3low(OBS3Power, OBSLowPin, OBSLow_x2_coeff_A, OBSLow_x1_coeff_B, OBSLow_x0_coeff_C, ADS1x15_i2cAddress, measurementsToAverage);
// Create the high-range sensor object
CampbellOBS3 osb3high(OBS3Power, OBSHighPin, OBSHigh_x2_coeff_A, OBSHigh_x1_coeff_B, OBSHigh_x0_coeff_C, ADS1x15_i2cAddress, measurementsToAverage);
```

The two available variables are (called once each for high and low range):

```cpp
// Create and return the low-range variable object and return a variable-type pointer to it
Variable *obs3lowTurbid = new CampbellOBS3_Turbidity(&osb3low, "UUID", "customLowVarCode");  // Low Range Turbidity in NTU
// Create and return the low-range variable object and return a variable-type pointer to it
Variable *obs3lowVotage = new CampbellOBS3_Voltage(&osb3low, "UUID", "customLowVarCode");  // Raw voltage in volts
// Create the high-range variable object and return a variable-type pointer to it
Variable *obs3highTurbid = new CampbellOBS3_Turbidity(&osb3high, "UUID", "customHighVarCode");  // High Range Turbidity in NTU
// Create and return the low-range variable object and return a variable-type pointer to it
Variable *obs3highVotage = new CampbellOBS3_Voltage(&osb3high, "UUID", "customLowVarCode");  // Raw voltage in volts
//  Ranges: (depends on sediment size, particle shape, and reflectivity)
//      Turbidity (low/high): 250/1000 NTU; 500/2000 NTU; 1000/4000 NTU
//      Mud: 5000 to 10,000 mg L–1
//      Sand: 50,000 to 100,000 mg L–1
//  Accuracy: (whichever is larger)
//      Turbidity: 2% of reading or 0.5 NTU
//      Mud: 2% of reading or 1 mg L–1
//      Sand: 4% of reading or 10 mg L–1
// Resolution:
//    16-bit ADC (Supported via TI ADS1115)
//        Turbidity: 0.004/0.01 NTU; 0.008/0.03 NTU; 0.01/0.06 NTU
//    12-bit ADC (Not currently supported)
//        Turbidity: 0.06/0.2 NTU; 0.1/0.5 NTU; 0.2/1.0 NTU
```
