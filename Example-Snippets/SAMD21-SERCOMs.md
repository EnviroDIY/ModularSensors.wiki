## SAMD21 SERCOM examples

#### A Serial2

```cpp
// Set up a 'new' UART for modbus communication - in this case, using SERCOM1
// In this case, the Rx will be on digital pin 11, which is SERCOM1's Pad #0
// The Tx will be on digital pin 10, which is SERCOM1's Pad #2
// NOTE:  SERCOM1 is undefinied on a "standard" Arduino Zero and many clones,
//        but not all!  Please check the variant.cpp file for you individual board!
//        Sodaq Autonomo's and Sodaq One's do NOT follow the 'standard' SERCOM definitions!
#include <wiring_private.h> // Needed for SAMD pinPeripheral() function
Uart Serial2(&sercom1, 11, 10, SERCOM_RX_PAD_0, UART_TX_PAD_2);
// Hand over the interrupts to the sercom port
void SERCOM1_Handler()
{
    Serial2.IrqHandler();
}
// This is just a pointer to help me remember the port name
HardwareSerial &modbusSerial = Serial2;
```
Then in the ```setup()``` function:

```cpp
// Assign pins SERCOM functionality
pinPeripheral(10, PIO_SERCOM);  // Serial2 Tx = SERCOM1 Pad #2
pinPeripheral(11, PIO_SERCOM);  // Serial2 Rx = SERCOM1 Pad #0
```

#### A Serial3

```cpp
// Set up a 'new' UART for receiving sonar data - in this case, using SERCOM2
// In this case, the Rx will be on digital pin 5, which is SERCOM2's Pad #3
// Although the MaxBotix cannot use it, the Tx will be on digital pin 2, which is SERCOM2's Pad #2
// NOTE:  SERCOM2 is undefinied on a "standard" Arduino Zero and many clones,
//        but not all!  Please check the variant.cpp file for you individual board!
//        Sodaq Autonomo's and Sodaq One's do NOT follow the 'standard' SERCOM definitions!
#include <wiring_private.h> // Needed for SAMD pinPeripheral() function
Uart Serial3(&sercom2, 5, 2, SERCOM_RX_PAD_3, UART_TX_PAD_2);
// Hand over the interrupts to the sercom port
void SERCOM2_Handler()
{
    Serial3.IrqHandler();
}
// This is just a pointer to help me remember the port name
HardwareSerial &sonarSerial = Serial3;
```
```
Then in the ```setup()``` function:

```cpp
// Assign pins SERCOM functionality
pinPeripheral(2, PIO_SERCOM);  // Serial3 Tx = SERCOM2 Pad #2
pinPeripheral(5, PIO_SERCOM);  // Serial3 Rx = SERCOM2 Pad #3
```
