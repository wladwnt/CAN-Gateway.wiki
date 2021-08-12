# Hardware Optionen

CAN-Gateway Software läuft auf einem speziellen Mikrocontroller-Board. Dabei gibt es zwei Optionen:

* [CAN-Gateway Board V5](#can-gateway-board-v5)
* [Olimex ESP32-EVB(-EA) Board](#olimex-esp32-evb-ea-board)

## CAN-Gateway Board V5

Das ist ein von mir entwickleltes Board, speziell für CAN-Gateway Software.

Aktuell verkaufe ich  für **129 €** mein zweites CAN-Gateway, vollständig aufgebaut und mit Vollversion der Software hier: [zu Ebay Kleinanzeigen](https://www.ebay-kleinanzeigen.de/s-anzeige/can-gateway-hoval-toptronic-r-tte-geraete-in-smarthome-connect/1799131510-168-16390) oder einfach mich kontaktieren: cangateway@gmx.de

<img src="https://github.com/wladwnt/CAN-Gateway/blob/master/KiCAD/Version5/HW_V5_Pic.jpg" width="500" />

Schaltplan/Layout hier: [CAN-Gatewax HW V5](https://github.com/wladwnt/CAN-Gateway/tree/master/KiCAD/Version5)

## Olimex ESP32-EVB(-EA) Board

CAN-Gateway Software kann auf einem ESP32-EVB(-EA) Board von Olimex installiert werden.
Sie können ESP32-EVB(-EA) Board von [Olimex](https://www.olimex.com/Products/IoT/ESP32/ESP32-EVB/open-source-hardware) erwerben und darauf selbst die DEMO Version des CAN-Gateways installieren.

Vorteile of ESP32-EVB(-EA) Board im Vergleich zu CAN-Gateway Board V5:
* Ethernet (LAN) als Alternative zu WLAN verfügbar (initiale Konfiguration ist immer über WLAN, man kann aber später auf LAN umschalten)
* **-EA** Version mit externer WLAN Antenne
* Metallisches Gehäuse von Olimex ist für **-EA** Version verfügbar

Nachteile von ESP32-EVB(-EA) Board im Vergleich zu CAN-Gateway Board V5:
* keine RJ45 Schnittstellen für Hoval CAN-Bus, nur Schraubklemmen
* SD-Karte: kein automatisches Montieren beim Einstecken
* Externe Stromversorgung notwendig, keine Versorgung über Hoval CAN-Bus
* Keine Option für BG02E Interface (für viele nicht relevant)

<img src="https://github.com/wladwnt/CAN-Gateway/blob/master/onOlimexBoard/olimex_as_cangw.jpg" width="500" />