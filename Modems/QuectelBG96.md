[//]: # ( @page bg96_page Quectel BG96 )
# [Quectel BG96](https://www.quectel.com/product/bg96.htm)

The Quectel BG96 is another LTE CatM1/NB1 chip.
This same constructor should work for most boards based on this chip, including the [Dragino](https://www.dragino.com/products/nb-iot/item/132-nb-iot-bee.html) and [Nimbelink](https://nimbelink.com/products/4g-lte-m-global-quectel/) boards.

This is the **only** cellular module that I have found to function well on only a 500mA power supply - provided the cellular signal is strong and 2G fallback isn't required.  To enable 2G fallback, expect power draws of up to 2A.

Example code for a BG96 can be found in the [menu a la carte example](https://envirodiy.github.io/ModularSensors/menu_walkthrough.html#menu_bg96).

Full class documentation can be found here:  https://envirodiy.github.io/ModularSensors/class_quectel_b_g96.html
____


## Connecting a BG96 to a Mayfly

To my knowledge, there are not any Quectel BG96 modules available that can directly connect to a Mayfly.
Although both the Dragino and Nimbelink boards linked above would fit the physical XBee footprint on the Mayfly, neither will work without some additional interface or other modifications.
The Dragino module comes really close, but it will not actually work because the BG96 requires more power than the Mayfly can provide on its own but _cannot_ be connected directly to a LiPo because it cannot handle a voltage over 3.6V.
The Nimbelink module has the same power supply problem, voltage reference problems, and requires 3 extra ground pins that aren't available on the Mayfly.
