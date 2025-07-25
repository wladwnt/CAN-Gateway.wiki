# Was ist CAN-Gateway?

CAN-Gateway ist für die Kommunikation mit der Geräten neuester Generation „TopTronic® E“ (oft haben Bezeichnung "2 - TopTronic E - xxx") der Firma Hoval AG entwickelt (*). Es erlaubt:
1. **Die Geräte in das Hausautomatisierungssystem einzubinden (z.B.Home Assistant, ioBroker, OpenHAB, Domoticz, Loxone etc.).** Unterstützte Protokolle / Eigenschaften:
    * MQTT Protokoll
    * REST API
    * Modbus TCP
    * Home Assistant MQTT Auto Discovery
    * KNX IP Multicast/Routing (kein Tunneling, kein Secure Modus)

2. **Die Geräte von überall online über die dazugehörige <a href='https://play.google.com/store/apps/details?id=com.wladwnt.myhome_for_hoval_devices'>Android App</a> / [Windows x64 App](https://raw.githubusercontent.com/wladwnt/CAN-Gateway/master/App/WindowsApp/MyHomeAppSetup_Windows10_x64_v1.1.0.exe) zu steuern und die aktuellen Daten auszulesen (\**).** Eigenschaften:
    * Verschlüsselte End-to-End Verbindung über Internet.
    * Kein Cloud/Server dazwischen: App greift direkt auf Ihr System zu. Daher sehr schnell.
3. **Daten zu loggen und auf eine SD-Karte zu speichern, z.B. für System- oder Fehleranalyse.** Eigenschaften:
    * Datenspeicherung flexibel einstellbar
    * Verschiedene Datenformate

Mit dem CAN-Gateway können Sie gleichzeitig bis zu 40 Parameter in Ihren Hoval Geräten überwachen und steuern.

Mehr Details findet man in [Bedienungsanleitung.pdf](https://raw.githubusercontent.com/wladwnt/CAN-Gateway/master/Bedienungsanleitung.pdf)

<img src="https://github.com/wladwnt/CAN-Gateway/blob/master/img/cangw_1.jpg" width="500" />

(*) TopTronic® E ist die geschützte und eingetragene Marke der Firma Hoval AG

(**) Für einen Zugriff über Internet muss Ihr Hausnetz eine öffentliche IPv4 Adresse (dynamisch oder statisch) besitzen. Es gibt mittlerweile einige Internet Provider, die standartmäßig nur ein sogenanntes Dual-Stack **Lite** anbieten (z.B. Vodafone/Kabel Deutschland, Unitymedia). In diesem Fall kann man nicht ohne weiteres eine Verbindung vom Android/Windows App zu CAN-Gateway aufbauen. Erfahrungsgemäß kann man aber um die Aktivierung des Dual Stacks (**normal**, nicht **Lite**) bitten.
