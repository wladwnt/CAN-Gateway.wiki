# CAN-Gateway Software flashen

Wewnn man ein CAN-Gateway Board selbst aufgebaut oder ein Olimex ESP32-EVB Board erworben hat und möchste darauf eine Demo-Version der CAN-Gateway Software flashen, dann geht man wie folgt vor:

## Option 1 (empfohlen): CAN-Gateway Web Flasher (mit Google Chrome oder Microsoft Edge)

https://wladwnt.github.io/

## Option 2: unter Windows mit CAN-Gateway Flasher

Der einfachste Weg ist CAN-Gateway Flasher (basiert auf ESPHome Flasher) zu verwenden:

1) [CANGateway_Flasher.exe](https://raw.githubusercontent.com/wladwnt/CAN-Gateway/master/Software/Version28/CANGateway-Flasher.exe) herunterladen
2) USB Treiber für CAN-Gateway / Olimex Board installieren (CP210x or CH340, Details in [Bedienungsanleitung.pdf](https://raw.githubusercontent.com/wladwnt/CAN-Gateway/master/Bedienungsanleitung.pdf))
3) Das Board an PC/Laptop anschliessen
5) CANGateway_Flasher.exe ausführen
6) COM Port und Firmware auswählen
7) Auf "Flash ESP" klicken

**Achtung!!!**
1) CANGateway_Flasher.exe wird von vielen Antivirus Programmen als Malware/Trojan eingestufft. Es ist ein falsh-positives Ergebnis. Die Ursache ist dass CANGateway_Flasher.exe ist in Python programmiert und benutzt PyInstaller um .exe Datei zu erzeigen. Leider wird PyInstaller oft von Malware Verbreitern verwendet und daher werden alle darauf basierten Programme oft fälschlicherweise als Malware eingestufft.
Sie können z.B. den Service https://opentip.kaspersky.com/ nutzen um die Datei auf Viren zu prüfen. Wenn Sie doch Zweifel haben, nutzen Sie bitte eine andere Option zum Flashen, Details in [Bedienungsanleitung.pdf](https://github.com/wladwnt/CAN-Gateway/blob/master/Bedienungsanleitung.pdf)
Sie können auch eine installierbare Version [CANGatewayFlasherSetup.exe](https://raw.githubusercontent.com/wladwnt/CAN-Gateway/master/Software/Version28/CANGatewayFlasherSetup.exe) ausprobieren, diese wird von Antivirus Programmen seltener als Malware eingestufft.

3) Sie müssen Internet Zugang haben um CANGateway_Flasher.exe zu verwendet, weil er die notwendigen Firmware Dateien vom Github runterlädt.

## Option 3: unter Windows, MacOS, Linux

Sie können ESP32 Downlaoder von Espressif oder esptool verwenden. Details dazu in [Bedienungsanleitung.pdf](https://raw.githubusercontent.com/wladwnt/CAN-Gateway/master/Bedienungsanleitung.pdf)