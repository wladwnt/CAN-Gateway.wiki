# Hardware Optionen

CAN-Gateway Software läuft auf einem speziellen Mikrocontroller-Board. Dabei gibt es drei Optionen:

* Empfohlen: [CAN-Gateway development board](http://wled.shop/wp-content/uploads/2021/11/CAN_Gateway_Nutzungsinformationen.pdf), zu kaufen z.B. bei [WLED SHOP](https://wled.shop/produkt/wladis-can-gateway/) für 45,90 € (inkl. Gehäuse) zzgl. Versand
* [CAN-Gateway Board V5](#can-gateway-board-v5) zum selber bauen
* [Olimex ESP32-EVB(-EA) Board](#olimex-esp32-evb-ea-board)

## CAN-Gateway development board

Das ist die empfohlene Variante. [Hier findet man das Produktdatenblatt](http://wled.shop/wp-content/uploads/2021/11/CAN_Gateway_Nutzungsinformationen.pdf). Zu kaufen z.B. bei [WLED SHOP](https://wled.shop/produkt/wladis-can-gateway/) für 45,90 € (inkl. Gehäuse) zzgl. Versand. Die CAN-Gateway Software kann auf diesem Board sehr leicht mit weniger Klicks ohne spezielle Kenntnisse installiert werden. Das Board hat eine Ethernet Schnittstelle, "Plug-and-Play" CAN RJ45 Schnittstellen, Mikro-SD Slot, USB Interface, Gehäuse, DIP-Schalter für CAN-Terminierung. Also nur Vorteile :) Achtung: Zusatz-CAN-Interface bei diesem Board ist per default nicht bestückt: also spezieller BG02E Interface (für HomeVents mit Drehregler-Bedienpanel) nur mit Zusatzbestückung möglich! (verfügbar bei [MyHome-Control Shop](https://shop.myhome-control.de/CAN-Gateway-development-board/HW10018))


## CAN-Gateway Basis-Board (ohne uC) + ESP32 DevKit board

Das ist eine weitere empfohlene Option. Zu kaufen in [meinem Shop](https://shop.myhome-control.de/CAN-Gateway-Basis-Board-ohne-ESP32-uC/HW10001.2). Zusätzlich wird ein ESP32 DevKit Board (30-Pin-Variante, diverse Anbieter) benötigt. Das Board verfügt über eine Ethernet-Schnittstelle, „Plug-and-Play“ CAN RJ45-Schnittstellen, Micro-SD-Slot, USB-Buchse (nur zur Stromversorgung, keine Daten, Datenschnittstelle über ESP32 DevKit Board!), Gehäuse, DIP-Schalter für CAN-Terminierung. Zusatzausstattung für die zweite CAN-Schnittstelle ist gegen Aufpreis erhältlich (nur relevant für BG02E-Schnittstelle). Die SW-Variante ist die gleiche wie beim CAN-Gateway-Entwicklungsboard von wled.shop. Passendes Gehäuse wird auch zusätzlich angeboten.

## CAN-Gateway Board V5

<img src="https://github.com/wladwnt/CAN-Gateway/blob/master/KiCAD/Version5/HW_V5_Pic.jpg" width="500" />

Schaltplan/Layout hier: [CAN-Gatewax HW V5](https://github.com/wladwnt/CAN-Gateway/tree/master/KiCAD/Version5)

## Olimex ESP32-EVB(-EA) Board

CAN-Gateway Software kann auf einem ESP32-EVB(-EA) Board von Olimex installiert werden. Funktionsumfang ist dann identisch zu CAN-Gateway Board V5.
Sie können ESP32-EVB(-EA) Board von [Olimex](https://www.olimex.com/Products/IoT/ESP32/ESP32-EVB/open-source-hardware) erwerben und darauf selbst die DEMO Version des CAN-Gateways installieren.

Vorteile of ESP32-EVB(-EA) Board im Vergleich zu CAN-Gateway Board V5:
* Ethernet (LAN) als Alternative zu WLAN verfügbar (initiale Konfiguration ist immer über WLAN, man kann aber später auf LAN umschalten)
* **-EA** Version mit externer WLAN Antenne
* Metallisches Gehäuse von Olimex ist für **-EA** Version verfügbar (-EA Version mit dem Gehäuse kosten aber auch einiges mehr).

Nachteile von ESP32-EVB(-EA) Board im Vergleich zu CAN-Gateway Board V5:
* keine RJ45 Schnittstellen für Hoval CAN-Bus, nur Schraubklemmen
* SD-Karte: kein zuverlässiges automatisches Montieren beim Einstecken (man kann aber immer manuell machen, nach Reboot ist auch immer automatisch)
* Externe Stromversorgung notwendig, keine Versorgung über Hoval CAN-Bus (5V/1A USB Netzteil reicht aber aus)
* Keine Option für BG02E Interface (für viele nicht relevant)
* Boardinterne CAN-Terminierung nur mit einem Lötkolben (Lötpunkt schliessen), kein einfaches Jumper (braucht man allerdings meistens nicht)

<img src="https://github.com/wladwnt/CAN-Gateway/blob/master/onOlimexBoard/olimex_as_cangw.jpg" width="500" />