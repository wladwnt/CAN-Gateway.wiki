# About CAN-Gateway

CAN-Gateway is developed for the communication with „TopTronic® E“ devices manufactured by Hoval AG (*). With CAN-Gateway you can:
1. **Integrate your Hoval diveces into your home automation system (Home Assistant, ioBroker, OpenHAB, Domoticz, Loxone etc.).** Supported protocolls / features:
    * MQTT Protocoll
    * REST API
    * Modbus TCP
    * Home Assistant MQTT Auto Discovery
    * KNX IP multicast/routing (no tunneling support, no secure mode support)
2. **Observe and control your Hoval devices online from anywhere using the <a href='https://play.google.com/store/apps/details?id=com.wladwnt.myhome_for_hoval_devices'>Android app</a> / [Windows x64 App](https://raw.githubusercontent.com/wladwnt/CAN-Gateway/master/App/WindowsApp/MyHomeAppSetup_Windows10_x64_v1.1.0.exe)  (\**).** Features:
    * Encrypted end-to-end communication via internet.
    * No cloud/server in-between: the app connects directly to your system. Therefore, it is extremely fast.
3. **Log data to the SD-Card, for example to analyse them later or to search for error sources.** Features:
    * Data storage can be configured flexibly
    * Different data format options

Using CAN-Gateway you can observe and control at the same time up to 40 different parameters of your Hoval devices.

More info in detailed operating manual: [Operating_manual.pdf](https://raw.githubusercontent.com/wladwnt/CAN-Gateway/master/Operating_manual.pdf)

<img src="https://github.com/wladwnt/CAN-Gateway/blob/master/img/cangw_1.jpg" width="500" />

(*) TopTronic® E is a registered trademark of Hoval AG

(**) For access via the Internet, your in-house network must have a public IPv4 address (dynamic or static). There are now some internet providers who only offer a so-called Dual-Stack **Lite** by default (e.g. Vodafone / Kabel Deutschland, Unitymedia). In this case your in-house network only gets public IPv6 address and no IPv4 address that would be only yours. Therefore it is not possible to easily establish a connection from the Android / Windows app to the CAN-Gateway. Experience has shown that you can ask for the network only activation of the dual stack (**normal**, not **Lite**).
