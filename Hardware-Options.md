# Hardware options

CAN-Gateway sofware is running on a special microcontroller board. Thereby there are three options:
* Recommended: [CAN-Gateway development board](http://wled.shop/wp-content/uploads/2021/11/CAN_Gateway_Nutzungsinformationen.pdf), is sold at [WLED SHOP](https://wled.shop/produkt/wladis-can-gateway/) for 45,90 € (incl. enclosure) plus shipment costs.
* Recommended: [CAN-Gateway Basis-Board (without uC)](https://shop.myhome-control.de/CAN-Gateway-Basis-Board-ohne-ESP32-uC/HW10001.2) + ESP32 DevKit board (available at various seller on the market)
* [CAN-Gateway Board V5](#can-gateway-board-v5)
* [Olimex ESP32-EVB(-EA) Board](#olimex-esp32-evb-ea-board)

## CAN-Gateway development board

This is the recommended option. [The datasheet can be found there](http://wled.shop/wp-content/uploads/2021/11/CAN_Gateway_Nutzungsinformationen.pdf). The CAN-Gateway software can be installed on this board with a just few clicks. No special software skills are required. This board has ethernet interface, "plug-and-play" CAN RJ45 interfaces, micro SD card slot, USB interface, enclosure. Attention! The additional CAN interface on this board is not equipped as standard: a special BG02E interface is only possible with additional components soldered!

## 3.2	CAN-Gateway Basis-Board (ohne uC)

This is another recommended option. Can be purchased in [my shop](https://shop.myhome-control.de/CAN-Gateway-Basis-Board-ohne-ESP32-uC/HW10001.2). In addition, an ESP32 DevKit Board (30-pin version, various suppliers) is required. The board has an Ethernet interface, "Plug-and-Play" CAN RJ45 interfaces, micro-SD slot, USB socket (only for power supply, no data, data interface via ESP32 DevKit Board!), housing, DIP switch for CAN termination. Additional equipment for the second CAN interface is available for a surcharge (only relevant for BG02E interface). The SW variant is the same as for the CAN gateway development board from wled.shop. Enclosure is available additionally.


## CAN-Gateway Board V5

This board is specially developed for CAN-Gateway software.

<img src="https://github.com/wladwnt/CAN-Gateway/blob/master/KiCAD/Version5/HW_V5_Pic.jpg" width="500" />

Schematics / layout: [CAN-Gatewax HW V5](https://github.com/wladwnt/CAN-Gateway/tree/master/KiCAD/Version5)

## Olimex ESP32-EVB(-EA) Board

CAN-Gateway software can be installed (flashed) on ESP32-EVB(-EA) board from Olimex.
You can by ESP32-EVB(-EA) board from [Olimex](https://www.olimex.com/Products/IoT/ESP32/ESP32-EVB/open-source-hardware) and then install the demo version of CAN-Gateway software by yourself.

Advantages of ESP32-EVB(-EA) board compared to CAN-Gateway board v5:
* Ethernet (LAN) as an alternative to WiFi (initial configuration is always via WiFi, but then you can switch to ethernet/LAN)
* **-EA** version with external WiFi antenna
* Metal box is available from Olimex for **-EA** version

Drawbacks of ESP32-EVB(-EA) board compared to CAN-Gateway board v5:
* No RJ45 connectors for Hoval CAN-Bus, only screw terminals
* SD-Card: no reliable automatic mount/unmount on insert (but can be done manually, after reset is always automatically)
* External power source is required, no option for power supply by Hoval CAN-Bus (5V/1A USB power supply does the job)
* No BG02E interface option (not relevant for most of the users)
* nu jumper for CAN terminating resistance, soldering iron would be required, but is not needed in most cases

<img src="https://github.com/wladwnt/CAN-Gateway/blob/master/onOlimexBoard/olimex_as_cangw.jpg" width="500" />