Die Anzahl und die Bezeichnungen der verfügbaren Parameter (Datenpunkte) könnte etwas verwirrend sein. Insbesondere kommen öfter Fragen, wie man die Geräte steuern kann. Als Hilfestellung werden im Folgenden einige Anwendungsfälle beschrieben. Diese Angaben beschreiben nur den minimalen Umfang. Es gibt viel mehr mögliche Steuerungsoptionen, die jedoch deutlich komplizierter und ein tieferes Verständnis der Anlage benötigen. 

### 1. TTE-WEZ (z.B. Wärmepumpe): Sollwertvorgabe für Raumtemperatur und Warmwasser-Temperatur
Sie haben in Ihrer Anlage üblicherweise ein oder mehrere Heizkreise sowie ein oder mehrere Warmwasserkreise. Für jeden Kreis kann die Solltemperatur übe CAN-Gateway vorgegeben werden. 
* Vorgabe der Raumsolltemperatur. Das muss in zwei Schritten erfolgen. Zuerst muss man über den Parameter „Betriebswahl Heizung“ (ID=3050) den Heizkreis in den Modus „Konstant“ (Wert=4) setzen. In diesem Modus kann dann die Sollwertvorgabe über den Parameter „Normal-Raumtemperatur Heizbetrieb“ (ID=3051) erfolgen.
Die Vorlaufsolltemperatur wird unter anderem aus der Raumsolltemperatur und der Heizungskennlinie automatisch durch den Heizungsregler berechnet und kann normalerweise nicht direkt geändert werden. Die direkte Änderung ist nur durch ein spezielles Umkonfigurieren der Anlageparameter möglich.

* Vorgabe der Warmwassersolltemperatur: Das muss in zwei Schritten erfolgen. Zuerst muss man über den Parameter „Betriebswahl Warmwasser“ (ID=5050) den Warmwasserkreis in den Modus „Konstant“ (Wert=4) setzen. In diesem Modus kann dann die Sollwertvorgabe über den Parameter „Normal-Warmwassertemperatur“ (ID=5051) erfolgen.

**Für erfahrene Nutzer**: Detaillierte Information über die Heizungscharakteristik (Datenpunkt ID, Name):
* 03000, Room protection temperature
* 03001, Base point flow temperature heating operation
* 03002, Energy-saving operation heating limit
* 03011, Base point outside temperature
* 03012, Configuration point outside temperature heating operation
* 03013, Configuration flow temperature
* 03021, Heating limit normal operation
* 03051, Normal room temperature or according to time program
* 03053, Room temperature reference value heating operation or according to time program
* 07008, Flow temperature limit
* 07002, Minimum flow temperature

**Anmerkung zu Wärmeerzeuger** (Funktionsgruppe 10=“Wärmeerzeuger“, Funktionsnummer 1=„Wärmeerzeuger“): Es gibt theoretisch die Möglichkeit, dem Wärmeerzeuger den Sollwert direkt vorzugeben (über Parameter mit ID=9075 „Betriebswahl Wärmeerzeuger“ den Wert auf 4 „Heizen“ setzen, dann optional über Parameter mit ID=9058 „Handbetrieb Leistung Sollwert“ den Sollwert in % der Leistung vorzugeben – bei zweistufigen Wärmeerzeuger bis 49% erste Stufe, bis 100% zwei Stufen – ,  und dann den Sollwert über Parameter mit ID=9020 „Handbetrieb Temperatursollwert“ einstellen). Das wird jedoch für normale Nutzer/gewöhnliche Hausanlagen nicht empfohlen.

### 2) TTE-HV (HomeVent Lüftung): Sollwertvorgabe für Luftfeuchtigkeit und Luftmenge
Im ersten Schritt schalten Sie die Anlage in Konstantbetrieb (Wert=4) mit dem Parameter „Betriebswahl Lüftung“ (ID=40650, Funktionsgruppe 50=„Luftung“, Funktionsnummer 0=„Luftung“).
Danach können Sie die Luftmenge mit dem Parameter „Normal-Luftungsmodulation“ (ID=40651) steuern. Die Luftfeuchtigkeit stellt man mit dem Parameter „Feuchte Sollwert“ (ID=40687) ein. Ist die Luftfeuchtigkeit zu hoch, erhöht HomeVent die Luftungsmodulation automatisch, so dass diese real auch über dem eingestellten Wert „Normal-Luftungsmodulation“ liegen kann.

**Hinweis**: es gibt noch den Parameter „Luftungsmodulation“ mit (ID=38606). Dieser berechnet sich automatisch aus dem aktuellen Modus und anderen Solwertvorgaben und kann nicht direkt geändert werden.
