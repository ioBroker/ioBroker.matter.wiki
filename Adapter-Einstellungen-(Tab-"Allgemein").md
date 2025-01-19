Auf dieser Seite werden die Einstellungen  im Tab "Allgemein" der ioBroker.matter Instanz beschrieben


# Netzwerkkonfiguration
## Schnittstelle
Wenn der ioBroker Host über mehr als eine aktive Netzwerkschnittstelle verfügt soll hier die zu verwendende Netzwerkschnittstelle ausgewählt werden.

## Standard Bridge
Diese Option ist nur für das Alexa Ökosystem relevant

Das Alexa Ökosysteme unterstützt aktuell nur eine ioBroker Matter Bridge (über Port 5540). Mit dieser Einstellung wird festgelegt, welche ioBroker Matter Bridge die "Standard Brigde" ist, welche ins Alexa Ökosystem integriert werden kann.

# Controller-Einstellungen
## Controller-Fabric-Label
Mit diesem Label kann ein individueller ioBroker Matter Controller Name (Matter Fabric) vergeben werden. Dieses Label hat nur einen einfluss auf den ioBroker Matter Controller.
Wenn kein Wert eingetragen ist, wird als Defaultwert für den ioBroker Matter Controller Namen "iobroker matter.[Instanznummer]" verwendet.
Ist ein Matter-Gerät mit einem Matter Ökosystem verbunden sowie mit dem ioBroker Matter Controller, dann wird in der App vom Matter Ökosystem bei den Verknüpfungseigenschaften neben dem Anbieter z.B. Google Home auch "ioBroker matter.0" oder der individuell vergebenene Name vom ioBroker Matter Controller angezeigt

![grafik](https://github.com/user-attachments/assets/74b8db6c-0e07-4e56-ac54-26d28b839b2c)



# Cloud-Konto
In diesem Bereich werden die ioBroker.pro-Cloud-Anmeldeinformationen eingegeben.
Die Anwendungsfälle, wann eine ioBroker Assistenzlizen benötigt wird sind [hier](https://github.com/ioBroker/ioBroker.matter/wiki/Einleitung-und-wichtige-Hinweise#iobroker) dokumentiert.


# Protokollierung
Die Option "Erweitertes Debug-Logging für das Matter-Protokoll aktivieren" soll nach Aufforderung durch den Entwickler im Rahmen von Fehleranalysen aktiviert werden. Wenn diese Option aktiviert ist, werden zusätzliche Informationen zum Matter-Protokoll im ioBroker Log Protokoll ausgegeben.

Damit diese zusätzlichen Informationen zum Matter-Protokoll im ioBroker Log dargestellt werden, muss das Log Level von der matter Instanz auf "debug" gestellt werden. 

# Wartungseinstellungen
Nach dem Betätigen dieses Buttons (und einer erneuten Sicherheitsabfrage) wird der ioBroker Matter Controller und alle Geräte und Bridges auf die Werkseinstellungen zurückgesetzt.