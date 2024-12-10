Hierunter kommen alle Infos, wie man ein Gerät auf den verschiedenen Plattform zur Kommisionierung freigibt (wenn bereits gepaired) oder ein Gerät grundlegend neu kommisioniert.


# Unverknüpftes Matter Gerät mit ioBroker Matter Controller verbinden
Um ein unverknüpftes Matter Gerät (Gerät ist entweder neu oder auf die Werkseinstellungen zurückgesetzt) am ioBroker Matter Controller anzulernen müssen folgende Schritte durchgeführt werden

Vorraussetzungen:
* ioBroker VISU App ist installiert 
* ioBroker Assistenten Lizenz ist vorhanden und in der ioBroker VISU App konfiguriert 
* ioBroker iot Adapter ist installiert und konfiguriert
* Siehe auch https://github.com/ioBroker/ioBroker.matter/wiki/Einleitung#iobroker

Anleitung
* ioBroker VISU App starten und im Burger Menü "Matter" auswählen
* Auswahl "Nein, das Gerät ist neu." betätigen
* Matter-Instanz wählen (in der Regel matter.0) und Button "Gerät hinzufügen" auswählen
* Matter QR-Code am Matter Gerät scannen oder Kopplungscode vom Matter Gerät manuell eingeben
* Einrichtungsdialog am Handy bis zur Fertigstellung weiter befolgen
* Nach erfolgreicher Bestätigung in der Handy App ist das Gerät im ioBroker Controller jetzt sichtbar


# Geräte per Pairing-Code oder QR-Code hinzufügen
Über dieses Menü wird ein Matter Gerät, welches bereits mit einem Matter fähgiem Ökosytem verbunden ist (z.B. Google Home) mit dem ioBroker Matter Controller verbunden.

## Kopplungscode / QR Code 
Um das bereits verknüpfte Matter Gerät mit dem ioBroker Matter Controller zu verbinden, wird der Kopplungscode / QR Code benötigt, welcher durch die Hersteller App vom Matter Ökosystem (z.B. Google Home) bereit gestellt wird.
Der Kopplungscode / QR Code, welcher auf dem Matter Gerät aufgedruckt ist, kann hier nicht verwendet werden.

### Kopplungscode / QR Code ermitteln in Google Home
* Öffne die App "Google Home"
* Tab "Einstellungen"
* Klicke auf das Gerät, welches mit dem ioBroker Matter Controller verbunden werden soll
* Klicke auf "Verknüpfte Matter-Apps und -Dienste"
* Klicke auf "Apps & Dienste verknüpfen"
* Wähle "Kopplungscode verwenden" oder "Per QR-Code teilen"
* Kopplungscode oder QR-Code im ioBroker Matter Controller Popup eingeben
* Das Matter Gerät wird jetzt im ioBroker Matter Controller hinzugefügt und als Node + Device angezeigt
