# CAN-Gateway Software flashen

Wewnn man ein CAN-Gateway Board erworben / selbst aufgebaut oder ein Olimex ESP32-EVB Board erworben hat und möchste darauf eine Demo-Version der CAN-Gateway Software flashen, dann geht man wie folgt vor:

## Option 1 (empfohlen): CAN-Gateway Web Flasher (mit Google Chrome oder Microsoft Edge)

Sie verbinden Ihr Board mit dem PC/Laptop über USB. Danach gehen Sie zu dieser Webseite und führen die dort beschriebenen Schritte.
https://wladwnt.github.io/

## Option 2 (empfohlen): nur für ein erworbenes CAN-Gateway developemnt board

Die Software können Sie auf der Webseite https://wladwnt.github.io/ herunterladen.
CAN-Gateway developemnt board, sobald z.B. über USB mit Strom versorgt, erzeugt ein Access Point (Hotspot) mit dem Namen "cangateway" und Password: "000999555". Verbinden Sie Ihr PC/Laptop mit diesem Hotspot. Dann öffnet sich in Ihrem Browser das WEB-Interface von dem development board. Hier können Sie die vorher heruntergeladene Software installieren.

## Option 3: unter Windows, MacOS, Linux

Sie können ESP32 Downlaoder von Espressif oder esptool verwenden. Details dazu in [Bedienungsanleitung.pdf](https://raw.githubusercontent.com/wladwnt/CAN-Gateway/master/Bedienungsanleitung.pdf)