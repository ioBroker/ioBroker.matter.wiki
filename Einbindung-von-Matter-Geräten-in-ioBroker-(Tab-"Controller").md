Hierunter kommen alle Infos, wie man ein Gerät auf den verschiedenen Plattform zur Kommisionierung freigibt (wenn bereits gepaired) oder ein Gerät grundlegend neu kommisioniert.


# Unverknüpftes Matter Gerät mit ioBroker Matter Controller verbinden
Um ein unverknüpftes Matter Gerät (Gerät ist entweder neu oder auf die Werkseinstellungen zurückgesetzt) am ioBroker Matter Controller anzulernen müssen folgende Schritte durchgeführt werden

Vorraussetzungen:
* ioBroker VISU App ist installiert 
* ioBroker Assistenten Lizenz ist vorhanden und in der ioBroker VISU App konfiguriert 
* ioBroker iot Adapter ist installiert und konfiguriert
* Siehe auch https://github.com/ioBroker/ioBroker.matter/wiki/Einleitung-und-wichtige-Hinweise#iobroker

Anleitung
* ioBroker VISU App starten und im Burger Menü "Matter" auswählen
* Auswahl "Nein, das Gerät ist neu." betätigen
* Matter-Instanz wählen (in der Regel matter.0) und Button "Gerät hinzufügen" auswählen
* Matter QR-Code am Matter Gerät scannen oder Kopplungscode vom Matter Gerät manuell eingeben
* Einrichtungsdialog am Handy bis zur Fertigstellung weiter befolgen
* Nach erfolgreicher Bestätigung in der Handy App ist das Gerät im ioBroker Controller jetzt sichtbar


# Geräte erkennen und koppeln
Damit Geräte automatisch erkannt werden können, müssen folgende Bedingungen erfüllt sein:  
* Das Gerät muss erfolgreich mit dem Matter Ökosystem verbunden sein, z.B. Google Home, Alexa, Apple, ...
* In der App des Matter Ökosystems muss der „Commission Modus“ für das Gerät geöffnet werden. Dies ist der Modus, wo der QR Code und Kopplungscode für das jeweilige Gerät angezeigt wird (siehe Beispielhaft der Abschnitt "Kopplungscode / QR Code ermitteln in Google Home")



# Geräte per Pairing-Code oder QR-Code hinzufügen
Über dieses Menü wird ein Matter Gerät, welches bereits mit einem Matter fähgiem Ökosytem verbunden ist (z.B. Google Home) mit dem ioBroker Matter Controller verbunden. Die Kopplung erfolgt über die manuelle Eingabe des Kopplungscode oder scannen des QR-Codes.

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



## Usage information
TBD

### Wording: Node vs Device
TBD

### Using the Matter Controller
TBD

#### Pairing nodes
TBD

#### Overview of the nodes and devices (UI)
TBD

#### Overview of the devices (Objects)
TBD

#### Using the devices (ioBroker Device compatible states)
This is the default mode for all supported device types where ioBroker has a matching own device type.
In this case, the functionality is conveniently abstracted as defined in ioBroker and how it is mapped for many other adapter states.
The exposed functionality is limited to what ioBroker defines for the device type and should allow all normal operations.

If you need more granularity and access to device-specific functionality or settings, you can enable the "Application Cluster states" for this node or device to gain access (see below).


Dies ist der Standardmodus für alle unterstützten Gerätetypen, zu denen ioBroker einen passenden eigenen Gerätetyp hat.
In diesem Fall ist die Funktionalität abstrahiert, wie sie in ioBroker definiert ist und wie sie für viele andere Adapterzustände abgebildet wird.
Die exponierte Funktionalität ist auf das beschränkt, was ioBroker für den Gerätetyp definiert und sollte alle normalen Operationen ermöglichen.

Wenn Sie mehr Granularität und Zugriff auf gerätespezifische Funktionen oder Einstellungen benötigen, können Sie die „Application Cluster States“ für diesen Knoten oder dieses Gerät aktivieren, um Zugriff zu erhalten (siehe unten).



#### Verwendung der "Application Cluster states" (müssen seperat aktiviert werden!)
Hinweis: Nur für fortgeschrittene Anwender!

Sometimes it might be handy to also see more internal details of the device or to access more specific functionality of the device.
In this case, you can enable the "Application Cluster states" for the node or device.
This, e.g., allows setting the sensitivity for a motion sensor.
When enabled for a node (valid then for all devices exposed by the node) or a device, you will see a lot of additional states in an object's folder `data`. 

The details are structured by the application cluster and separated in attributes (data states) and commands.
The exact meaning, units and allowed values and ranges for the data can be taken from the Matter Application Specification document.
When commands are exposed as a "button" then the action can be triggered by just setting a boolean value to the state.
But most commands require more data (these are "json" strings) and require that a JSON string with all command fields are provided.
The exact definition of the command fields can be taken from the Matter Application Specification document.

#### Verwendung der "System Cluster states" (müssen seperat aktiviert werden!)
Hinweis: Nur für Experten!

In all normal end user cases, you should not need to use the System Cluster states.
They are only needed for special cases and for debugging or to deeply explore the Matter cluster data.
If you enable them, you will see a lot of additional states that are not needed for normal operation.
Any changes to the writable states can break the functionality of the devices.
So please only use them if you know what you are doing!


In allen normalen Anwendungsfällen sollten die System-Cluster-States nicht verwenden müssen.
Die System-Cluster-States werden nur in besonderen Fällen und zur Fehlersuche oder zur eingehenden Untersuchung der Matter-Cluster-Daten benötigt.
Wenn diese States aktiviert werden, werden eine Menge zusätzlicher Zustände angezeigt, welche für den normalen Betrieb nicht benötigt werden.
Jegliche Änderungen an den beschreibbaren Zuständen können die Funktionalität der Geräte beeinträchtigen.
Verwenden diese States also nur, wenn du weißt, was du tust!
