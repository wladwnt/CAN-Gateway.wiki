# Inbetriebnahme

Wenn man bereits ein CAN-Gateway Board oder ein Olimex ESP32-EVB(-EA) Board mit installierter CAN-Gateway Software hat und möchte es in Betrieb nehmen,
ist folgende Vorgehensweise empfohlen:
1. CAN-Gateway über Micro-USB Buchse mit dem Strom versorgen, z.B. an ein PC/Laptop USB Port oder ein USB Netzteil anschliessen.
2. Im initialen Zustand wenn CAN-Gateway gestartet wird, erzeugt er einen WLAN Zugangspunkt (Access Point). Man muss ein PC/Laptop/Tablett mit diesem WLAN verbinden (WLAN Name: cangateway, Netzwerkschlüssel: 000999555), dann einen Internet Browser öffnen und zu Adresse http://192.168.1.1 gehen (wenn es nicht automatisch passiert).
3. Es öffnet sich der WEB-Interface vom CAN-Gateway. Klicken Sie auf „_Einstellungen_“ und lesen Sie dann aufmerksam die Nutzungsbestimmungen. Sind Sie damit einverstanden, können Sie auf „Ich akzeptiere diese Bedingungen und möchte weiter zu Einstellungen gehen.“ klicken.
4. Auf nächster Seite klicken Sie zuerst auf „_Aktuelle Einstellungen vom CAN-Gateway runterladen und anzeigen_“. Als erstes können Sie Ihre Heim-WLAN Name und Password (Netzwerkschlüssel) eingeben (WiFi Name/Password). Alle andren Einstellungen können Sie erstmal so lassen wie es ist. Danach klicken Sie auf „Einstellungen speichern (auf CAN-Gateway hochladen) & Restart“. Jetzt können Sie sich vom cangateway Access Point trennen und sich wieder mit Ihrem Heim-Netzwerk verbinden. CAN-Gateway verbindet sich dann auch mit Ihrem Heim-Netzwerk. **Achtung:** sobald Netzwerkname auf einen anderen als „cangateway“ geändert wird, geht die Software davon aus, dass es ein existierendes WLAN ist und erzeugt kein Access Point mehr, sondern versucht sich mit diesem Netzwerk zu verbinden.
5. Nun Ist der CAN-Gateway mit Ihrem Heim-Netzwerk verbunden. Um auf CAN-Gateway zu zugreifen, müssen Sie aber erst die IP Adresse von Ihrem CAN-Gateway ermitteln. Die IP Adresse hat dem CAN-Gateway Ihr WiFi Router zugewiesen. Daher am sichersten erfahren Sie die IP Adresse über die Steueroberfläche Ihres WiFi Routers. Ansonsten können Sie auch über http://cangateway (Wenn Sie als Router z.B. Fritzbox haben) oder http://cangateway.local (bei Mac OS) versuchen. Unter Windows wird CAN-Gateway auch in „Netzwerk“ gelistet. Mit dem rechten Mausklick auf dem CAN-Gateway gelangt man zu „Eigenschaften“ und dort kann man die IP-Adresse des CAN-Gateways ablesen.
6. Sie können nun Ihren Internet Browser öffnen und zu der ermittelten IP Adresse gehen.
7. Als nächstes können Sie CAN-Gateway dann vom USB trennen und an Ihre Hoval Geräte anschliessen um alles Weiteres zu konfigurieren.

Mehr Details findet man in [Bedienungsanleitung.pdf](https://raw.githubusercontent.com/wladwnt/CAN-Gateway/master/Bedienungsanleitung.pdf)
 
