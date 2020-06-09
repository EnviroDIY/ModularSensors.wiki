[//]: # ( @page monarch_page Sequans Monarch VZM20Q )
# [Sequans Monarch VZM20Q](https://www.sequans.com/products-solutions/streamlitelte/monarch-lte-platform/ezlinklte-vzm20q/)

The Sequans Monarch [VZM20Q](https://www.sequans.com/products-solutions/streamlitelte/monarch-lte-platform/ezlinklte-vzm20q/) is another LTE CatM1 chip.
It's available in "Skywire" (XBee-like) format from  [Nimbelink](https://nimbelink.com/products/4g-lte-m-verizon-sequans/).

Example code for the Sequans Monarch can be found in the [menu a la carte example](https://envirodiy.github.io/ModularSensors/menu_walkthrough.html#menu_monarch).

Full class documentation can be found here:  https://envirodiy.github.io/ModularSensors/class_sequans_monarch.html
____


## Connecting a Monarch to a Mayfly

To my knowledge, there are not any Sequans modules available that can directly connect to a Mayfly.
Although the Nimbelink board linked above would fit the physical XBee footprint on the Mayfly, it will _not_ work without some additional interface or other modifications.
The power supply on the Mayfly is insufficient, the voltage reference is not implemented on the Mayfly, and the Nimbelink board requires 3 extra ground pins that aren't available on the Mayfly.
